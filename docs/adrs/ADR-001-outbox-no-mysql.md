# ADR-001: Padrão Outbox no MySQL para registrar eventos de webhook

- **Status:** Aceito
- **Data:** Reunião técnica de quinta-feira, 09:00 ([TRANSCRICAO.md](../../TRANSCRICAO.md))
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Sofia (Segurança), Marcos (PM)
- **Relacionados:** [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-007](ADR-007-payload-snapshot-na-insercao.md)

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) querem ser notificados quando o status dos pedidos muda, em vez de fazer polling em `GET /orders` ([09:00] Marcos). A notificação é só de saída, da plataforma para o cliente ([09:02] Marcos, [09:03] Sofia).

Hoje a mudança de status acontece em `OrderService.changeStatus`, em `src/modules/orders/order.service.ts`, dentro de um único `prisma.$transaction`. Essa transação:

1. lê o pedido;
2. valida a transição (`canTransition` em `src/modules/orders/order.status.ts`);
3. debita ou repõe estoque;
4. atualiza `orders`;
5. insere em `order_status_history`.

O Bruno descreveu essa transação como "já pesada" ([09:04]).

A aplicação não tem filas, eventos nem broker. A única infraestrutura de dados é o MySQL 8.0 (`docker-compose.yml`, `prisma/schema.prisma`).

Precisamos de uma forma de disparar a notificação que atenda três condições:

- não acoplar a latência do cliente externo à transação de status;
- não gerar evento fantasma: se o status deu rollback, o evento não pode sair;
- não perder evento: se o status commitou, o evento precisa sair.

## Decisão

Adotar o **padrão Outbox numa tabela `webhook_outbox` no MySQL que a aplicação já usa** ([09:06] Diego; decidido em [09:08] Larissa).

- **Mesma transação.** A linha de outbox é inserida dentro do mesmo `prisma.$transaction` de `changeStatus`, usando o `tx` da transação corrente. Se a inserção falhar, toda a mudança de status sofre rollback ([09:40] Bruno, [09:41] Diego).
- **Ponto de integração.** A inserção é feita por uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, exportada pelo módulo de webhooks e chamada pelo `order.service`. Não se injeta um repository inteiro ([09:41] Bruno, [09:41] Diego).
- **Filtro na inserção.** Só se insere linha se existir ao menos um webhook ativo do customer do pedido inscrito no `to_status`. Se nenhum quiser aquele status, nada é gravado ([09:33] Marcos, [09:34] Bruno, [09:34] Diego).
- **Ciclo de vida.** A linha tem status pendente, processando, falhou e entregue, e índices em `status` e `created_at` ([09:08] Diego). Os nomes `PENDING`, `PROCESSING`, `FAILED` e `DELIVERED` só traduzem essas palavras, seguindo a convenção do enum `OrderStatus`.
- **Chave primária.** UUID, seguindo o padrão `@id @default(uuid()) @db.Char(36)` de todos os models de `prisma/schema.prisma` ([09:51] Larissa).
- **Consumo.** Um worker separado lê a tabela, conforme o [ADR-002](ADR-002-worker-separado-em-polling.md).

O arquivamento de linhas entregues (por volta de 30 dias) **não faz parte desta feature** ([09:08] Diego).

## Questões para revisão

> Pontos que a reunião **não decidiu**. Nada aqui está aprovado.

### QR-1: Granularidade da outbox quando vários webhooks do mesmo customer querem o mesmo status

**O que a reunião definiu:**

- o evento entra na outbox dentro da transação ([09:06] Diego);
- a inserção é filtrada pelos webhooks interessados ([09:34] Bruno);
- cada entrega leva `X-Webhook-Id` para o cliente saber qual cadastro a gerou ([09:44] Sofia);
- o `X-Event-Id` é "único por evento" ([09:25] Diego).

**O que não foi definido:** quantas linhas são gravadas quando há mais de um webhook inscrito.

**Opções:**

- **A.** Uma linha por par (evento, webhook inscrito), todas com o mesmo `event_id`. Cada endpoint tem estado de entrega e de retry independente.
- **B.** Uma única linha por evento. O worker distribui para os webhooks e guarda o estado de cada entrega em outra estrutura.

A escolha afeta o retry ([ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)) e a unicidade do `X-Event-Id` ([ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)). Revisores sugeridos: Diego e Bruno.

## Alternativas Consideradas

### 1. Disparo HTTP síncrono dentro de `changeStatus`

Descartada ([09:04] Bruno, [09:06] Diego: "Síncrono está fora de questão"). Um cliente lento travaria a transação de status e, com ela, mudanças de outros pedidos. E se o cliente estiver fora do ar, não faz sentido dar rollback na mudança de status ([09:04] Bruno).

### 2. Fila externa (Redis Streams ou Redis Cluster)

Descartada ([09:07] Larissa, [09:07] Diego). Exigiria subir e operar infraestrutura nova para um time pequeno, o que o Diego chamou de "overengineering". Também não resolve, sozinha, a atomicidade entre o commit do status e a publicação do evento: seria preciso um dual-write ou o próprio outbox antes da fila.

## Consequências

### Positivas

- **Atomicidade total entre mudança de status e registro do evento.** Commit implica evento registrado; rollback implica evento descartado ([09:06] Diego: "Não tem inconsistência possível").
- **Nenhuma infraestrutura nova.** Usa o mesmo MySQL, o mesmo Prisma e a mesma stack.
- **A latência do cliente sai do caminho crítico** da API de pedidos.
- **O filtro na inserção economiza linhas.** Só entra na tabela evento que alguém vai receber ([09:34] Bruno).

### Negativas

- **A transação de `changeStatus` fica um pouco mais pesada.** Ganha uma consulta aos webhooks inscritos e uma inserção.
- **Uma falha na outbox passa a bloquear a mudança de status.** É intencional ([09:40] Bruno: "Não pode ter caso de status mudar e evento não sair"), mas cria uma dependência nova no fluxo de pedidos.
- **A tabela cresce sem limite** enquanto o arquivamento não for feito, porque ele está fora de escopo ([09:08] Diego).
- **A latência mínima de entrega fica atrelada ao intervalo do consumidor**, conforme o [ADR-002](ADR-002-worker-separado-em-polling.md).

### Trade-off

Trocamos entrega imediata e infraestrutura dedicada de mensageria por **consistência transacional garantida e zero infraestrutura nova**, aceitando polling no banco e crescimento da tabela.

## Referências

- Transcrição: [09:00] Marcos, [09:04] Bruno, [09:06] Diego, [09:07] Larissa/Diego, [09:08] Diego/Larissa, [09:33]–[09:34] Marcos/Bruno/Diego, [09:40]–[09:41] Bruno/Diego, [09:51] Larissa
- Código: `src/modules/orders/order.service.ts` (`changeStatus`), `src/modules/orders/order.status.ts`, `prisma/schema.prisma`
