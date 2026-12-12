# ADR-002: Worker de entrega em processo separado, consumindo a outbox por polling de 2 segundos

- **Status:** Aceito
- **Data:** Reunião técnica de quinta-feira, 09:00 ([TRANSCRICAO.md](../../TRANSCRICAO.md))
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md)

## Contexto

Com o outbox decidido ([ADR-001](ADR-001-outbox-no-mysql.md)), falta definir **como** os eventos são lidos e **onde** esse consumidor roda.

O cliente aceita como "tempo real" qualquer coisa abaixo de 10 segundos ([09:02] Marcos).

O MySQL não tem um mecanismo de notificação para processos externos equivalente ao `LISTEN/NOTIFY` do PostgreSQL. Triggers só executam SQL ([09:09] Diego).

A API hoje tem um único entry-point, `src/server.ts`. Ele sobe o Express com `buildApp` e trata `SIGINT`/`SIGTERM` com `prisma.$disconnect()`. Se o consumidor rodar dentro da API, qualquer restart da API derruba a entrega ([09:11] Diego).

## Decisão

1. **Polling em loop a cada 2 segundos.** O worker busca, em batch pequeno, os eventos pendentes mais antigos, ordenados por `created_at`. Processa cada um e marca o resultado ([09:08]–[09:09] Diego; decidido em [09:10] Larissa).
2. **Processo separado da API.** Novo entry-point `src/worker.ts` (arquivo novo, a criar), executado por um script `npm run worker` ([09:11] Larissa, [09:11] Diego: "Só não pode ser o mesmo processo").
3. **Lógica de processamento dentro do módulo,** em `src/modules/webhooks/webhook.worker.ts` (ou `webhook.processor.ts`), também novo. O `src/worker.ts` só faz o bootstrap ([09:28] Bruno).
4. **Mesmo banco e mesma stack, mas PrismaClient próprio.** O worker usa a mesma `DATABASE_URL` com uma instância nova de PrismaClient, criada via `createPrismaClient()` de `src/config/database.ts`, porque o client é por processo ([09:11] Bruno, [09:30] Bruno).
5. **Single-worker.** Só uma instância roda. Assim a entrega segue a ordem de `created_at` e a ordenação vale **apenas por `order_id`**, nunca global ([09:12] Diego, [09:13] Larissa, [09:14] Marcos).

## Alternativas Consideradas

### 1. Trigger no banco para acionar o worker de forma reativa

Descartada ([09:09] Bruno propôs, [09:09] Diego rejeitou). Trigger no MySQL não notifica processo externo. Para avisar o worker, seria preciso improvisar algo como escrever em arquivo ou chamar um endpoint. O polling de 2s já atende o requisito de menos de 10s.

### 2. Worker rodando dentro do processo da API

Descartada ([09:11] Diego). Um restart da API derrubaria o worker, e a entrega ficaria acoplada ao ciclo de vida do servidor HTTP.

### 3. Múltiplos workers em paralelo

Adiada ([09:12]–[09:13] Diego). Rodar vários workers quebraria a ordenação por pedido. Se for preciso escalar no futuro, as opções citadas são particionar por `order_id` ou usar lock pessimista. Foi registrada como **limitação conhecida** ([09:13] Larissa).

## Consequências

### Positivas

- **Simplicidade.** Um loop, uma query indexada e nenhuma dependência nova.
- **Atende o requisito de latência com folga.** O polling acrescenta no máximo 2s, aceito explicitamente como pior caso ([09:10] Larissa, [09:10] Marcos).
- **Isolamento de falhas.** Um crash ou deploy da API não interrompe entregas, e vice-versa.
- **Ordenação por pedido** sem nenhum mecanismo extra, enquanto houver um único worker.

### Negativas

- **Consulta contínua ao banco** a cada 2s, mesmo sem eventos. É mitigada pelos índices em `status` e `created_at` ([09:08] Diego).
- **Throughput limitado a um processo.** Não escala horizontalmente sem rever a garantia de ordenação.
- **Um processo a mais para implantar, monitorar e reiniciar.**
- **Ponto único de falha da entrega.** Se o worker cair, os eventos acumulam como pendentes até ele voltar. Nada se perde, mas a latência cresce.

### Trade-off

Aceitamos **latência mínima de até 2s, carga constante de polling e escala limitada a um worker** em troca de **simplicidade operacional, ordenação por pedido e independência do ciclo de vida da API**.

## Referências

- Transcrição: [09:02] Marcos, [09:08]–[09:11] Diego/Bruno/Larissa/Marcos, [09:12]–[09:14] Larissa/Diego/Bruno/Marcos, [09:28] Bruno, [09:30] Bruno
- Código: `src/server.ts` (modelo de bootstrap e graceful shutdown), `src/config/database.ts` (`createPrismaClient`), `package.json` (scripts)
