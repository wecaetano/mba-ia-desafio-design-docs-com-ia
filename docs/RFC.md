# RFC-001: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Autora** | Larissa (Tech Lead), que se comprometeu a abrir o documento de design ([09:50] Larissa) |
| **Status** | Em revisão |
| **Data** | Pós-reunião técnica de quinta-feira, 09:00 ([TRANSCRICAO.md](../TRANSCRICAO.md)) |
| **Revisores** | Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Eng. de Segurança) |
| **Documentos relacionados** | [PRD](PRD.md) · [FDD](FDD.md) · [ADRs](adrs/README.md) · [Tracker](TRACKER.md) |

## 1. Resumo executivo (TL;DR)

Propomos notificar clientes B2B por **webhooks outbound** sempre que o status de um pedido mudar. As peças são estas:

- **Registro do evento.** Fica numa tabela **outbox no MySQL**, gravada na mesma transação de `OrderService.changeStatus`.
- **Entrega.** É feita por um **worker em processo separado**, que faz polling na outbox a cada 2 segundos.
- **Assinatura.** Cada entrega é assinada com **HMAC-SHA256**, com uma secret por endpoint.
- **Garantia.** A entrega é **at-least-once**, e o cliente deduplica pelo header `X-Event-Id`.
- **Falhas.** São retentadas com backoff exponencial (1m/5m/30m/2h/12h). Ao esgotar, o evento vai para uma **DLQ**, que só um ADMIN pode reprocessar.

Tudo isso roda sobre a infraestrutura e os padrões que já existem: MySQL, Prisma, Pino, `AppError`, Zod e módulos em `src/modules`. Não entra infraestrutura nova.

## 2. Contexto e problema

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser notificados quando o status dos pedidos muda. Hoje eles fazem polling periódico em `GET /orders`, o que deixa a integração lenta e cara. A Atlas sinalizou que pode migrar para um concorrente se a entrega atrasar ([09:00] Marcos).

Para esses clientes, "tempo real" é qualquer coisa **abaixo de 10 segundos** ([09:02] Marcos). O fluxo é só de saída: os clientes recebem eventos e não enviam nada ([09:02] Marcos, [09:03] Sofia).

O OMS não tem nenhum mecanismo de eventos, filas ou notificação externa. A mudança de status é uma transação única em `src/modules/orders/order.service.ts`, que atualiza `orders`, grava em `order_status_history` e mexe no estoque. O Bruno a descreveu como "já pesada" ([09:04]). As transições válidas estão em `src/modules/orders/order.status.ts`.

A solução precisa cumprir três condições: não travar nem desfazer mudanças de status por causa de clientes externos ([09:04] Bruno), não perder eventos de transações commitadas e não emitir eventos de transações desfeitas ([09:06] Diego).

## 3. Proposta técnica

### 3.1 Visão geral

```mermaid
flowchart LR
    A["PATCH /orders/:id/status<br/>OrderService.changeStatus"] -->|mesma transação| B[("webhook_outbox<br/>MySQL")]
    B -->|polling 2s| C["Worker<br/>processo separado"]
    C -->|"HTTPS POST assinado<br/>timeout 10s"| D["Endpoint do cliente"]
    C -->|falha| E{"retries<br/>restantes?"}
    E -->|sim: 1m/5m/30m/2h/12h| B
    E -->|não| F[("webhook_dead_letter")]
    F -->|"replay manual<br/>role ADMIN"| B
```

### 3.2 Componentes

| Componente | Papel | Origem | Decisão |
|---|---|---|---|
| Configuração de webhooks | O cliente cadastra, lista, edita e remove endpoints pela API autenticada. Cada cadastro tem URL HTTPS, lista de status de interesse, secret própria gerada pela plataforma e estado ativo. Também há histórico das últimas 100 entregas | [09:21] Sofia, [09:23] Sofia, [09:31]–[09:34] Marcos/Bruno | (sem ADR próprio; ver FDD §5) |
| Publicação transacional | `publishWebhookEvent(tx, order, fromStatus, toStatus)`, chamada dentro de `changeStatus`. Grava o evento renderizado (snapshot) só se algum webhook do customer quiser o novo status. Uma falha faz rollback da mudança de status | [09:34] Bruno, [09:40]–[09:41] Bruno, [09:52] Larissa | [ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md) |
| Worker de entrega | Processo separado (`src/worker.ts`, a criar; `npm run worker`) com PrismaClient próprio. A cada 2s lê os pendentes mais antigos, assina, envia e registra o resultado | [09:09] Diego, [09:11] Larissa, [09:30] Bruno | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| Segurança | HMAC-SHA256 sobre o corpo, em `X-Signature`. Secret por endpoint, rotacionável, com a anterior válida por 24h | [09:20]–[09:22] Sofia | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) |
| Resiliência | Timeout de 10s. 5 retries (1m/5m/30m/2h/12h, ~15h; leitura "1 + 5" validada pelo responsável do projeto, D1). Depois, DLQ em tabela separada, com replay manual restrito a ADMIN e auditado | [09:17]–[09:18] Diego, [09:36] Sofia, [09:42] Diego | [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| Padrões do projeto | Módulo `src/modules/webhooks/` com controller/service/repository/routes/schemas. Reusa `AppError` (códigos `WEBHOOK_*`), Pino, `error.middleware.ts` sem alteração, `authenticate`/`requireRole`. Detalhe arquivo por arquivo no [FDD §11](FDD.md) | [09:27]–[09:30] Bruno/Larissa | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |

### 3.3 Garantias oferecidas

| Propriedade | Garantia | Origem |
|---|---|---|
| Entrega | At-least-once; o cliente deduplica pelo `X-Event-Id` ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)) | [09:24]–[09:26] Diego/Larissa |
| Latência | Até ~2s de polling mais o tempo de envio, dentro de <10s **com o worker livre**. Clientes lentos podem atrasar os demais (ver §6) | [09:02] Marcos, [09:10] Larissa |
| Ordenação | Por `order_id`, só com worker único; nunca global. O retry quebra essa ordem (consequência lógica, ADR-003) | [09:12]–[09:13] Diego/Larissa, [09:15] Diego |
| Atomicidade | Evento registrado se e somente se a mudança de status commitar | [09:06] Diego, [09:40] Bruno |
| Tamanho | Payload de no máximo 64KB; acima disso, erro, sem truncar | [09:24] Diego/Larissa |

## 4. Alternativas consideradas

| # | Alternativa | Por que foi descartada (trade-off) | Origem |
|---|---|---|---|
| 1 | **HTTP síncrono dentro de `changeStatus`** | Teria a menor latência, mas acopla a disponibilidade do cliente à transação de pedidos: um cliente lento trava outros pedidos, e um cliente fora do ar obrigaria a perder o evento ou desfazer o status | [09:04] Bruno, [09:06] Diego |
| 2 | **Fila dedicada (Redis Streams ou Redis Cluster)** | Seria mais reativa e escalável, mas é infraestrutura nova para um time pequeno ("overengineering") e, sozinha, não garante atomicidade com o commit | [09:07] Larissa/Diego |
| 3 | **Trigger no MySQL para acordar o worker** | Seria mais reativo, mas o MySQL não tem `LISTEN/NOTIFY`; avisar um processo externo exigiria gambiarras. O polling de 2s já cumpre os 10s | [09:09] Bruno/Diego |
| 4 | **Worker dentro do processo da API** | Seria um processo a menos, mas um restart da API derrubaria a entrega | [09:11] Diego |
| 5 | **Retry indefinido / só 3 tentativas** | Retry indefinido deixa eventos pendurados para sempre; 3 tentativas (~30 min) não sobrevivem a uma manutenção de 2h | [09:15]–[09:16] Diego/Bruno |
| 6 | **Exactly-once** | Eliminaria duplicatas, mas exige coordenação dos dois lados; at-least-once com `event_id` é o padrão de mercado | [09:25] Diego |
| 7 | **Secret global** | Seria mais simples, mas um único vazamento compromete todos os clientes | [09:21] Sofia |

## 5. Questões em aberto

### 5.1 Levantadas na reunião

Pontos discutidos na reunião que ficaram sem decisão ou foram adiados.

| # | Questão | Situação | Origem |
|---|---|---|---|
| Q1 | **Rate limiting de envio por cliente.** Com 50 pedidos mudando em um minuto, o cliente recebe 50 chamadas. | Fora desta fase. "Observar e decidir depois". | [09:38] Diego, [09:39] Larissa |
| Q2 | **Escalar para múltiplos workers.** Particionar por `order_id` ou usar lock pessimista, sem perder a ordenação por pedido. | Adiada ("problema do futuro"). Limitação conhecida: worker único. | [09:13] Diego/Larissa |
| Q3 | **Como o `customer_id` chega nos endpoints de configuração.** Ficou definido que não vem do JWT; a reunião citou "no body ou no path" sem escolher. | **Proposta validada pelo responsável do projeto, pendente de confirmação dos revisores:** `customer_id` **no path** para cadastrar e listar (`/customers/:customerId/webhooks`). Editar, remover e consultar entregas usam o `id` do webhook, como em `GET /webhooks/:id/deliveries` ([09:34] Marcos). Alternativa: `customerId` no body e na query. | [09:32] Bruno, [09:32] Larissa, [09:33] Bruno |
| Q4 | **Endurecer a autorização do CRUD de webhooks.** Hoje qualquer role autenticada pode gerenciar; no código, não existe vínculo entre `User` e `Customer` (`prisma/schema.prisma`). | Adiada ("Mais pra frente a gente pode endurecer"). | [09:37] Sofia |
| Q5 | **Notificar o cliente por email quando o webhook falha repetidamente.** | Próxima fase, depois de medir o impacto. | [09:37] Larissa, [09:38] Marcos |
| Q6 | **Arquivar eventos entregues (~30 dias).** | Fora do escopo da feature; responsável e prazo indefinidos. | [09:08] Diego |

### 5.2 Derivadas da formalização (não discutidas na reunião)

Em cada item, a reunião definiu a regra, mas **não o mecanismo**. Nenhum está decidido. O detalhe de cada um está na seção "Questões para revisão" (QR) do ADR indicado.

| # | Questão | O que a reunião definiu | Opções | Revisor |
|---|---|---|---|---|
| D1 | Leitura de "5 tentativas" | 5 intervalos em ~15h ([09:17] Diego); "total 5 tentativas" ([09:48] Larissa) | A: 1 envio + 5 retries (**validada pelo responsável do projeto**). B: 5 chamadas, janela de ~2h36. ADR-003 | Diego |
| D2 | Assinatura no grace period | Secret antiga válida por 24h em paralelo ([09:21] Sofia) | A: duas assinaturas em `X-Signature`. B: assinar com a antiga até expirar. ADR-004 QR-1 | Sofia |
| D3 | `X-Timestamp` fora do HMAC (consequência lógica) | HMAC sobre o corpo ([09:22] Sofia); `X-Timestamp` contra replay ([09:44] Diego) | A: manter. B: assinar também o timestamp, o que altera [09:22]. ADR-004 QR-3 | Sofia |
| D4 | Proteção e exposição da secret | Gerada e devolvida na criação ([09:31] Marcos); vazamento em log ([09:22] Diego) | `redact`, não devolver em GET, criptografia em repouso. ADR-004 QR-2 | Sofia |
| D5 | Onde aplicar o limite de 64KB | "Erra", não trunca ([09:23] Sofia, [09:24] Diego) | A: na inserção, com rollback do status ([09:40] Bruno). B: no worker, como falha permanente. ADR-007 QR-1 | Larissa, Bruno |
| D6 | Granularidade da outbox e `X-Event-Id` com vários webhooks | Filtro na inserção ([09:34] Bruno); `X-Webhook-Id` ([09:44] Sofia); `event_id` único por evento ([09:25] Diego) | A: uma linha por (evento, webhook), mesmo `event_id`. B: uma linha por evento, com fan-out no worker. ADR-001 QR-1, ADR-005 QR-1 | Diego, Bruno |
| D7 | Linha da outbox ao ir para a DLQ, e replay | Status "falhou" ([09:08] Diego); DLQ separada e replay "como pendente" ([09:18] Diego) | A: manter `FAILED` e reativar a linha. B: remover e criar uma linha nova. ADR-003 QR-1/QR-2 | Diego |
| D8 | Lista fechada de "campos básicos" | "campos básicos da order tipo total_cents" ([09:43] Diego) | Só os campos citados até haver decisão. ADR-007 QR-2 | Marcos, Diego |

O [FDD](FDD.md) adota uma opção de trabalho para cada item, rotulada como **"proposta, pendente de validação"**.

## 6. Impacto e riscos

**Impacto:**

- **`changeStatus`** ganha uma consulta e uma inserção, e uma falha na outbox passa a bloquear a mudança de status, de forma intencional ([09:40] Bruno).
- **Banco:** tabelas novas de configuração, outbox, DLQ e entregas. Polling a cada 2s. A outbox cresce sem arquivamento nesta fase ([09:08] Diego).
- **Operação:** um processo novo, o worker ([09:11] Diego).
- **Clientes** precisam validar o HMAC ([09:20] Sofia) e deduplicar por `X-Event-Id`. O portal do desenvolvedor documenta a deduplicação ([09:26] Marcos).

**Riscos principais.** A matriz com probabilidade e impacto está no PRD e no FDD §10.

| Risco | Mitigação |
|---|---|
| Worker parado acumula eventos | Processo dedicado ([09:11] Diego). *Proposta, pendente de validação:* reinício automático e alerta de idade do pendente mais antigo |
| Bloqueio em fila: worker único e sequencial ([09:12] Diego) com timeout de 10s ([09:42] Diego) faz clientes lentos atrasarem todos (consequência lógica) | Medir a idade do pendente mais antigo. Concorrência entre webhooks conversa com Q2. *Proposta, pendente de validação* (FDD R10) |
| Cliente não deduplica e processa duas vezes | `X-Event-Id` único ([09:25] Diego) e portal ([09:26] Marcos) |
| Vazamento de secret ([09:22] Diego) | Secret por endpoint, rotação com 24h ([09:21] Sofia), revisão de segurança ([09:46] Sofia), `redact` (D4) |
| SSRF: POST para URLs internas cadastradas (consequência lógica de [09:19] Sofia) | Revisão de segurança ([09:46] Sofia). *Proposta, pendente de validação:* bloquear destinos privados (FDD R12) |
| Entrega fora de ordem após retry | `from_status`, `to_status` e `timestamp` no payload ([09:43] Diego); limitação documentada (ADR-003) |
| Prazo de três sprints mais 2 dias úteis de revisão de segurança ([09:46] Larissa/Sofia) | Entregas por sprint: outbox e DLQ, depois worker e retry, depois CRUD, integração e testes ([09:46] Larissa) |

## 7. Decisões relacionadas

| ADR | Decisão |
|---|---|
| [ADR-001](adrs/ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL, na mesma transação de `changeStatus` |
| [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) | Worker em processo separado, com polling de 2s |
| [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) | Retry com backoff 1m/5m/30m/2h/12h e DLQ em tabela separada |
| [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h |
| [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | At-least-once com deduplicação via `X-Event-Id` |
| [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões existentes do projeto |
| [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md) | Payload como snapshot na inserção, enxuto e limitado a 64KB |
