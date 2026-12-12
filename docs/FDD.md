### FDD: Sistema de Webhooks de Notificação de Pedidos

Versão: 1.0 (rascunho para implementação)  
Data: após a reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data do calendário)  
Responsável: Larissa (Tech Lead), que se comprometeu a abrir o documento de design ([09:50] Larissa)

Documentos relacionados: [PRD](PRD.md) · [RFC](RFC.md) · [ADRs](adrs/README.md) · [Tracker](TRACKER.md) · fonte: [TRANSCRICAO.md](../TRANSCRICAO.md)

> **Como ler este documento.** Cada regra traz um de dois rótulos:
> - **Decidido [hh:mm] Nome:** fechado na reunião, com a fala de origem.
> - ***Proposta, pendente de validação.*** Origem: [hh:mm] Nome. É um detalhe que a reunião **não** definiu, mas que é necessário para codar. A fala citada é a que originou a regra detalhada. Corresponde a "hipótese" no método de entrevista do FDD. Nada com esse rótulo está aprovado. As questões correspondentes estão no [RFC §5](RFC.md#5-questões-em-aberto) (D1 a D8) e na seção 12 deste FDD.

---

### 1. Contexto e motivação técnica

**Problema técnico.** Clientes B2B descobrem mudanças de status fazendo polling em `GET /orders` ([09:00] Marcos). A feature troca esse polling por **webhooks outbound** disparados a cada mudança de status ([09:02] Marcos, [09:03] Sofia).

**Ponto de partida no código.** `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) roda num único `prisma.$transaction` que:

1. lê o pedido com os itens;
2. valida a transição com `canTransition` (`src/modules/orders/order.status.ts`);
3. debita ou repõe estoque (`debitStock` / `replenishStock`);
4. atualiza `orders`;
5. insere em `order_status_history`.

Chamar HTTP dentro dessa transação está descartado ([09:04] Bruno, [09:06] Diego).

**Encaixe na arquitetura.** O repositório não tem HLD formal. O encaixe é descrito em relação à arquitetura atual:

- API Express montada em `src/app.ts` sob `/api/v1`;
- módulos por domínio em `src/modules`;
- MySQL 8.0 via Prisma 5.22;
- logs com Pino;
- validação com Zod.

A feature acrescenta um módulo `src/modules/webhooks` e um segundo processo Node, o worker. A arquitetura escolhida está no [RFC](RFC.md) e nos ADRs 001 a 007.

**Atores**

| Ator | Papel | Origem |
|---|---|---|
| Usuário autenticado que representa o cliente | Cadastra e gerencia webhooks pela API | [09:32] Marcos |
| Administrador (role ADMIN) | Reprocessa eventos da DLQ | [09:36] Sofia |
| `OrderService.changeStatus` | Produtor dos eventos | [09:40] Bruno |
| Worker (processo separado) | Consome a outbox e entrega | [09:11] Diego |
| Endpoint HTTPS do cliente | Destino das entregas | [09:23] Sofia |

**Limites.** Só notificações de saída ([09:02] Marcos). Só mudanças feitas por `changeStatus`; a criação do pedido não foi discutida (seção 3).

**Suposições**

- **S1.** O payload nunca chega perto de 64KB ([09:24] Diego).
- **S2.** Existe um único worker em execução ([09:12] Diego).
- **S3.** Os clientes aceitam at-least-once e deduplicam ([09:25] Diego, [09:26] Marcos).
- **S4.** Cada customer tem poucos webhooks cadastrados, o que permite filtrar `events` em memória. ***Proposta, pendente de validação.*** Origem: [09:34] Bruno.

**Restrições**

- **R-1.** Sem infraestrutura nem biblioteca nova ([09:07] Diego, [09:29] Bruno).
- **R-2.** A transação de `changeStatus` já é pesada ([09:04] Bruno).
- **R-3.** O `error.middleware.ts` não deve mudar ([09:29] Bruno).
- **R-4.** A assinatura `publishWebhookEvent(tx, order, fromStatus, toStatus)` está decidida ([09:41] Bruno).
- **R-5.** IDs são UUID ([09:51] Larissa).
- **R-6.** URL de webhook só HTTPS ([09:23] Sofia).

---

### 2. Objetivos técnicos

- **OT-1. Latência.** Commit da mudança de status até a primeira tentativa de entrega < 10s; o polling contribui com até 2s. **Medida:** idade do pendente mais antigo. A meta só vale com o worker livre; clientes lentos no mesmo lote atrasam os demais (4.3, R10). Decidido [09:02] Marcos, [09:10] Larissa.
- **OT-2. Atomicidade.** **Invariante:** existe evento na outbox se e somente se a mudança de status commitou. Decidido [09:06] Diego, [09:40] Bruno.
- **OT-3. Reentrega.** **Medida:** 1 envio + 5 retries (1m/5m/30m/2h/12h) e depois DLQ. Decidido [09:17] Larissa; a leitura "1 + 5" foi validada pelo responsável do projeto (RFC D1).
- **OT-4. Timeout.** **Medida:** 10s por chamada HTTP. Decidido [09:42] Diego.
- **OT-5. Tamanho.** **Invariante:** nenhuma entrega com corpo acima de 64KB; acima disso, erro, sem truncar. Decidido [09:24] Diego/Larissa.
- **OT-6. Autenticidade.** **Invariante:** 100% das entregas assinadas com HMAC-SHA256. Decidido [09:22] Sofia.
- **OT-7. Isolamento.** **Invariante:** reiniciar a API não interrompe a entrega. Decidido [09:11] Diego.
- **OT-8. Zero dependência nova.** **Medida:** nenhum pacote novo em `package.json`. Decidido [09:07] Diego, [09:29] Bruno, [09:30] Larissa.

---

### 3. Escopo e exclusões

**Incluído**

- CRUD de configuração de webhooks por customer, com filtro de status ([09:31]–[09:33] Marcos/Bruno).
- Rotação de secret com grace period de 24h ([09:21] Sofia).
- Publicação transacional na outbox a partir de `changeStatus` ([09:40] Bruno).
- Worker separado com polling de 2s, retry, DLQ e replay admin ([09:09]–[09:18] Diego).
- Histórico de entregas por webhook, com as últimas 100 ([09:34] Marcos).

**Excluído**

| Item | Situação | Origem |
|---|---|---|
| Webhooks inbound (o cliente envia para nós) | Fora | [09:02] Marcos, [09:03] Sofia |
| Email ao cliente quando o webhook falha | Próxima fase | [09:37] Larissa |
| Dashboard visual para o cliente | Projeto separado do time de frontend | [09:40] Larissa |
| Rate limiting de envio | Observar e decidir depois | [09:39] Diego/Larissa |
| Múltiplos workers e ordenação global | Futuro; limitação conhecida | [09:13] Diego/Larissa |
| Arquivamento de linhas entregues (~30 dias) | Fora desta feature | [09:08] Diego |
| Restringir o CRUD por role ou por vínculo usuário-customer | Futuro | [09:37] Sofia |
| Itens do pedido no payload | Descartado; o cliente usa `GET /orders/:id` | [09:43] Diego |

**Não discutido, portanto não especificado:** publicar evento na **criação** do pedido (status inicial `PENDING`, em `OrderService.create`). A reunião tratou apenas `changeStatus` ([09:38]–[09:41] Bruno/Diego). Depende de decisão de produto (FDD-4).

---

### 4. Fluxos detalhados e diagramas

**Fluxo principal**

1. Um usuário chama `PATCH /api/v1/orders/:id/status`. `changeStatus` abre a transação, valida a transição, mexe no estoque, atualiza `orders` e grava `order_status_history` (comportamento atual).
2. Ainda na transação, `publishWebhookEvent(tx, order, from, to)` busca os webhooks ativos do customer inscritos em `to`. Se houver, grava o evento renderizado (snapshot) na `webhook_outbox` como `PENDING` (4.2).
3. A transação faz commit. A resposta ao usuário não muda.
4. Em até 2s, o worker reivindica o lote de pendentes mais antigos (4.3).
5. Para cada linha, o worker valida: webhook ativo, secret presente e payload ≤ 64KB.
6. O worker assina o corpo (HMAC-SHA256) e faz `POST` HTTPS para a URL do webhook, com timeout de 10s (5.10).
7. Se a resposta for 2xx, a linha vira `DELIVERED` e a tentativa é registrada em `webhook_deliveries`.

**Fluxos alternativos e exceções**

- **Nenhum webhook inscrito no status:** nada é gravado e o fluxo termina no passo 3 ([09:34] Bruno).
- **Falha na gravação da outbox:** a transação inteira sofre rollback e o status não muda ([09:40] Bruno).
- **Falha transitória** (timeout, erro de rede ou resposta não-2xx): retry com backoff (4.4).
- **Retries esgotados:** o evento vai para a DLQ (4.5).
- **Falha permanente** (payload acima de 64KB, webhook sem secret, webhook inativo): DLQ direto, sem retry (4.5).
- **Replay manual da DLQ por um ADMIN** (4.6).
- **Rotação de secret, com assinatura durante o grace period** (4.7).
- **Worker reiniciado no meio de um lote:** as linhas `PROCESSING` voltam para `PENDING` (4.3).

**Diagramas**

Ciclo de vida de uma linha da outbox. ***Proposta, pendente de validação***, segue a opção A de RFC D7. Origem: [09:08] Diego.

```mermaid
stateDiagram-v2
    [*] --> PENDING: inserida em changeStatus
    PENDING --> PROCESSING: worker reivindica o lote
    PROCESSING --> DELIVERED: resposta 2xx
    PROCESSING --> PENDING: falha transitória com retries restantes
    PROCESSING --> FAILED: retries esgotados ou falha permanente (copiada para a DLQ)
    PROCESSING --> PENDING: worker reiniciado (recuperação)
    FAILED --> PENDING: replay por ADMIN
    DELIVERED --> [*]
```

Os diagramas de sequência e de fluxo estão em 4.2 e 4.3.

#### 4.1 Persistência (modelo de dados)

> **Status geral:** os nomes `webhook_outbox` e `webhook_dead_letter` e os campos citados na coluna "Campos decididos" são **Decididos**. Os demais nomes de tabela, colunas, tipos e índices compostos são ***Proposta, pendente de validação***. Todos seguem o padrão de `prisma/schema.prisma` ([09:51] Larissa: "Tudo é uuid").

| Tabela | Campos decididos | Origem | Campos propostos (pendentes de validação) |
|---|---|---|---|
| `webhooks` (configuração; nome proposto) | `url`, `secret`, `customer_id`, estado ativo, lista de status de interesse | [09:21] Bruno/Sofia, [09:33] Marcos | `previous_secret`, `previous_secret_expires_at` (para as 24h de [09:21]); `deleted_at`; timestamps |
| `webhook_outbox` | Status (pendente, processando, falhou, entregue); índices em `status` e `created_at`; UUID; payload renderizado; `event_id` UUID | [09:08] Diego, [09:51] Larissa, [09:52] Larissa/Diego/Bruno, [09:25] Diego | `webhook_id` (granularidade D6), `attempts`, `next_attempt_at`, `last_error`, `request_id` (só com FDD-5 opção A), `delivered_at` |
| `webhook_dead_letter` | Payload, motivo da falha, timestamp | [09:18] Diego | `outbox_id`, `webhook_id`, `event_id`, `replayed_at`, `replayed_by_id` (auditoria de [09:36] Sofia) |
| `webhook_deliveries` (histórico; nome proposto) | Sucesso ou falha, payload, resposta, tempo de resposta | [09:34] Marcos | `attempt`, `response_status`, `response_body` (truncado em 4KB), `error_code` |

Esboço Prisma. ***Proposta, pendente de validação***; a granularidade da outbox segue a opção A de D6, com uma linha por par (evento, webhook).

```prisma
enum WebhookOutboxStatus {
  PENDING     // "pendente"   [09:08] Diego
  PROCESSING  // "processando"
  FAILED      // "falhou"     (semântica em aberto: RFC D7)
  DELIVERED   // "entregue"
}

model Webhook {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  secret                  String    @db.VarChar(128)   // recuperável: o worker assina com ela (ADR-004)
  previousSecret          String?   @db.VarChar(128)
  previousSecretExpiresAt DateTime?
  events                  Json                          // lista de OrderStatus
  active                  Boolean   @default(true)
  deletedAt               DateTime?
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer Customer @relation(fields: [customerId], references: [id])

  @@index([customerId, active])
  @@map("webhooks")
}

model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36)
  eventId       String              @db.Char(36)
  webhookId     String              @db.Char(36)
  customerId    String              @db.Char(36)
  orderId       String              @db.Char(36)       // sem FK: o snapshot é independente do pedido
  eventType     String              @db.VarChar(64)
  payload       Json
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime            @default(now())
  lastError     String?             @db.VarChar(500)
  requestId     String?             @db.VarChar(64)    // só se FDD-5 (opção A) for aprovada
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt
  deliveredAt   DateTime?

  @@unique([eventId, webhookId])
  @@index([status])                    // decidido [09:08]
  @@index([createdAt])                 // decidido [09:08]
  @@index([status, nextAttemptAt, createdAt])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id             String   @id @default(uuid()) @db.Char(36)
  webhookId      String   @db.Char(36)
  outboxId       String   @db.Char(36)
  eventId        String   @db.Char(36)
  attempt        Int
  success        Boolean
  requestPayload Json
  responseStatus Int?
  responseBody   String?  @db.Text
  durationMs     Int
  errorCode      String?  @db.VarChar(64)
  createdAt      DateTime @default(now())

  @@index([webhookId, createdAt])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id            String    @id @default(uuid()) @db.Char(36)
  outboxId      String    @db.Char(36)
  webhookId     String    @db.Char(36)
  eventId       String    @db.Char(36)
  payload       Json
  failureReason String    @db.VarChar(500)
  failedAt      DateTime  @default(now())
  replayedAt    DateTime?
  replayedById  String?   @db.Char(36)

  @@index([failedAt])
  @@map("webhook_dead_letter")
}
```

#### 4.2 Publicação na outbox (dentro de `changeStatus`)

```mermaid
sequenceDiagram
    participant C as Cliente da API
    participant OS as OrderService.changeStatus
    participant TX as prisma.$transaction (tx)
    participant PW as publishWebhookEvent(tx, ...)
    C->>OS: PATCH /api/v1/orders/:id/status
    OS->>TX: inicia transação
    TX->>TX: findUnique(order) + canTransition(from, to)
    TX->>TX: debitStock / replenishStock (se aplicável)
    TX->>TX: order.update(status = to)
    TX->>TX: orderStatusHistory.create(from, to)
    OS->>PW: publishWebhookEvent(tx, order, from, to)
    PW->>TX: webhooks ativos do customer inscritos em "to"
    alt nenhum inscrito
        PW-->>OS: retorna sem inserir
    else há inscritos
        PW->>TX: insere linha(s) em webhook_outbox (payload snapshot, PENDING)
    end
    TX-->>OS: commit (ou rollback total se qualquer passo falhar)
    OS-->>C: 200 OK (resposta inalterada)
```

| Passo | Regra | Status |
|---|---|---|
| 1 | A chamada fica **dentro** do `$transaction`, depois de `orderStatusHistory.create`, e recebe o `tx` | Decidido [09:40]–[09:41] Bruno/Diego |
| 2 | Assinatura `publishWebhookEvent(tx, order, fromStatus, toStatus)`: uma função, sem injetar repository (contrato 1) | Decidido [09:41] Bruno, [09:41] Diego |
| 3 | Filtro: só webhooks do `order.customerId` que estejam ativos e tenham `to` na lista `events`. Sem inscritos, não insere | Decidido [09:33] Marcos, [09:34] Bruno |
| 3a | A consulta indexada busca os webhooks ativos do customer (`customerId, active`). O teste "`to` está em `events`" é feito em memória, porque `events` é JSON (S4) | ***Proposta, pendente de validação.*** Origem: [09:34] Bruno |
| 4 | Payload renderizado agora (snapshot), com os campos de [09:43] (contrato 9) | Decidido [09:52] Larissa/Diego/Bruno |
| 4a | O campo `timestamp` do payload é o instante da publicação (`new Date()` dentro da transação), que coincide com o momento da mudança de status | ***Proposta, pendente de validação.*** Origem: [09:43] Diego ("timestamp ISO 8601") |
| 5 | `event_id` = UUID v4 gerado aqui | Decidido [09:25] Diego. Uso da biblioteca `uuid` já instalada: *proposta, pendente de validação* |
| 6 | Uma linha por webhook inscrito, com o mesmo `event_id` | ***Proposta, pendente de validação*** (RFC D6). Origem: [09:34] Bruno, [09:44] Sofia, [09:25] Diego |
| 7 | Correlação com a requisição de origem. A assinatura decidida não recebe o `requestId`, e `changeStatus(id, input, userId)` também não. **A.** Acrescentar `context: { requestId }`, propagado desde `order.controller.ts` (`req.id`), o que altera a assinatura de [09:41]. **B.** Não gravar o `requestId` e correlacionar por `order_id` e horário. Proposta de trabalho: **B** | ***Proposta, pendente de validação*** (FDD-5). Origem: [09:41] Bruno, [09:29] Bruno |
| 8 | Qualquer erro na inserção propaga e desfaz a mudança de status | Decidido [09:40] Bruno |

#### 4.3 Processamento pelo worker

Bootstrap em `src/worker.ts` (a criar), no modelo de `src/server.ts`. A lógica fica em `src/modules/webhooks/webhook.worker.ts` (a criar) ([09:28] Bruno).

```mermaid
flowchart TD
    S[start: createPrismaClient] --> R[recupera linhas PROCESSING órfãs para PENDING]
    R --> T{{"tick a cada 2s"}}
    T --> Q["SELECT PENDING com next_attempt_at <= now()<br/>ORDER BY created_at LIMIT batch"]
    Q -->|vazio| T
    Q --> M["UPDATE para PROCESSING<br/>WHERE status = PENDING (reivindicação atômica)"]
    M --> L[para cada linha reivindicada, em ordem de created_at]
    L --> V{"webhook ativo,<br/>com secret e payload <= 64KB?"}
    V -->|não| P[falha permanente: DLQ]
    V -->|sim| H["POST HTTPS assinado<br/>timeout 10s"]
    H -->|2xx| D[DELIVERED + registro em webhook_deliveries]
    H -->|erro, timeout ou não-2xx| F[registro em webhook_deliveries + retry 4.4]
    D --> L
    F --> L
    P --> L
    L -->|fim do lote| T
```

| Regra | Status |
|---|---|
| Processo separado, executado por `npm run worker` | Decidido [09:11] Larissa/Diego |
| PrismaClient próprio via `createPrismaClient()` (`src/config/database.ts`), mesma `DATABASE_URL` | Decidido [09:30] Bruno |
| Polling a cada 2s, eventos pendentes mais antigos primeiro (`created_at`), em batch pequeno | Decidido [09:08]–[09:09] Diego |
| Tamanho do batch: 10, configurável (`WEBHOOK_WORKER_BATCH_SIZE`) | ***Proposta, pendente de validação.*** Origem: [09:08] Diego ("batch pequeno") |
| Reivindicação do lote: `UPDATE ... SET status = 'PROCESSING' WHERE id IN (...) AND status = 'PENDING'`, processando só as linhas efetivamente atualizadas. Protege contra duas instâncias acidentais (R11) | ***Proposta, pendente de validação.*** Origem: [09:12] Diego, [09:13] Diego |
| Linhas do lote processadas **sequencialmente**, para preservar a ordem por pedido | ***Proposta, pendente de validação.*** Origem: [09:12] Diego |
| **Bloqueio em fila (head-of-line), consequência lógica.** Worker único ([09:12] Diego), processamento sequencial e timeout de 10s ([09:42] Diego) fazem um lote com clientes lentos levar até batch × 10s (100s com batch 10). Nesse tempo, eventos de **outros** clientes esperam e a meta de OT-1 é violada. O pior caso de 2s aceito em [09:10] (Larissa) pressupõe o worker livre | Consequência lógica; tratamento em aberto (R10, FDD-6) |
| Só considera linhas `PENDING` com `next_attempt_at <= now()`, para respeitar o backoff | ***Proposta, pendente de validação.*** Origem: [09:15], [09:17] Diego |
| **Sucesso = resposta HTTP 2xx.** Redirecionamentos (3xx) não são seguidos e contam como falha | ***Proposta, pendente de validação.*** Origem: [09:34] Marcos (o histórico registra sucesso ou falha) e [09:23] Sofia (só HTTPS) |
| Na partida, linhas em `PROCESSING` (o worker morreu no meio) voltam para `PENDING`. Isso pode reenviar eventos, o que o at-least-once cobre | ***Proposta, pendente de validação.*** Origem: [09:24] Diego, [09:11] Diego |
| Graceful shutdown: com `SIGINT`/`SIGTERM`, termina a linha em curso, para o loop e chama `prisma.$disconnect()`, como em `src/server.ts` | ***Proposta, pendente de validação.*** Origem: [09:11] Larissa |
| Cada tentativa gera um registro em `webhook_deliveries` (sucesso ou falha, payload, resposta, tempo) | Decidido [09:34] Marcos |

#### 4.4 Retry com backoff

Em falha transitória (timeout de 10s, erro de rede ou resposta não-2xx), o worker incrementa `attempts`, define `next_attempt_at` e devolve a linha para `PENDING`.

| Tentativa | Quando | Acumulado desde a 1ª falha |
|---|---|---|
| Envio inicial | No primeiro tick após o commit (≤ 2s) | 0 |
| Retry 1 | +1 min | 1 min |
| Retry 2 | +5 min | 6 min |
| Retry 3 | +30 min | 36 min |
| Retry 4 | +2 h | 2h36min |
| Retry 5 | +12 h | 14h36min |
| Retry 5 falhou | Move para a DLQ (4.5) | n/a |

- **Intervalos:** decidido [09:17] Diego/Larissa.
- **Leitura "1 envio + 5 retries":** validada pelo responsável do projeto, pendente de confirmação (RFC D1, [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)).
- **Mecanismo `attempts` + `next_attempt_at`:** *proposta, pendente de validação*. Origem: [09:15] Diego.
- **Backoff fixo, sem jitter:** os intervalos foram definidos literalmente ([09:17] Diego).

**Limitação conhecida (consequência lógica, [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)).** Um evento em retry não bloqueia eventos posteriores do mesmo pedido, que podem chegar fora de ordem. O cliente usa `from_status`, `to_status` e `timestamp` para reconhecer isso ([09:43] Diego).

#### 4.5 Dead Letter Queue

1. Quando o retry 5 falha, grava-se em `webhook_dead_letter` o payload, o motivo (`WEBHOOK_RETRIES_EXHAUSTED` mais o último erro) e o timestamp. **Decidido** [09:18] Diego; o nome do código é *proposta, pendente de validação*.
2. A linha da outbox fica `FAILED` e sai da leitura do worker. ***Proposta, pendente de validação*** (RFC D7, opção A). Origem: [09:08], [09:18] Diego.
3. **Falhas permanentes** vão direto para a DLQ, sem retry, porque repetir não muda o resultado:
   - payload acima de 64KB (`WEBHOOK_PAYLOAD_TOO_LARGE`);
   - webhook sem secret (`WEBHOOK_SECRET_REQUIRED`);
   - webhook inativo ou removido (`WEBHOOK_INACTIVE`).

   ***Proposta, pendente de validação*** (RFC D5, opção B). Origem: [09:23]–[09:24] Sofia/Diego, [09:21] Bruno.

#### 4.6 Replay manual da DLQ

`POST /api/v1/admin/webhooks/dead-letter/:id/replay` (contrato 8).

1. `authenticate` e depois `requireRole('ADMIN')`. **Decidido** [09:36] Sofia/Larissa.
2. Carrega o registro da DLQ. Inexistente: `WEBHOOK_DEAD_LETTER_NOT_FOUND`. Já reprocessado: `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`. ***Proposta, pendente de validação.*** Origem: [09:18] Diego.
3. Numa transação, a linha original da outbox volta para `PENDING`, com `attempts = 0` e `next_attempt_at = now()`, mantendo o mesmo `event_id`. O registro da DLQ recebe `replayed_at` e `replayed_by_id`.
   - Recolocar como pendente: **Decidido** [09:18] Diego.
   - `event_id` estável: consequência lógica de [09:25] Diego.
   - Reativar a linha em vez de criar outra: ***proposta, pendente de validação*** (RFC D7).
4. Log de auditoria `webhook_dlq_replayed`, com `userId` (de `req.user.id`), `deadLetterId`, `eventId` e `webhookId`. **Decidido** [09:36] Sofia ("logar quem fez o replay").
5. Se o evento reprocessado esgotar as tentativas de novo, é criado um **novo** registro na DLQ, com outro `id`, que pode ser reprocessado. O registro antigo continua marcado como reprocessado. ***Proposta, pendente de validação*** (RFC D7). Origem: [09:18] Diego.

#### 4.7 Rotação de secret

1. Gera uma secret nova com `crypto.randomBytes(32)` em hex. ***Proposta, pendente de validação.*** Origem: [09:31] Marcos (secret gerada pela plataforma) e [09:46] Sofia (a geração de secret será revisada).
2. Move a secret atual para `previous_secret`, com `previous_secret_expires_at = now() + 24h`. **Decidido** (24h em paralelo) [09:21] Sofia; as colunas são proposta.
   - **Rotação dentro do grace period:** permitida. A secret atual passa a ser a anterior, com novas 24h, e a mais antiga expira na hora. Assim o cliente reage se a nova também vazar. ***Proposta, pendente de validação.*** Origem: [09:21] Sofia, [09:22] Diego.
3. Durante as 24h, o worker envia as duas assinaturas em `X-Signature` (contrato 9). ***Proposta, pendente de validação*** (RFC D2, opção A). Origem: [09:21] Sofia.
4. Depois que a anterior expira, só a nova assina. **Decidido** [09:21] Sofia ("Depois disso, a antiga morre").

---

### 5. Contratos públicos (assinaturas, endpoints, headers, exemplos)

**Convenções**

- **Base:** `/api/v1`, montada em `src/app.ts`.
- **Autenticação:** `Authorization: Bearer <JWT>`, validado pelo middleware `authenticate` (`src/middlewares/auth.middleware.ts`).
- **Envelope de erro** (`src/middlewares/error.middleware.ts`): `{ "error": { "code": "...", "message": "...", "details": ... } }`.
- **Corpo das requisições:** JSON de até 1MB, limite do `express.json({ limit: '1mb' })` em `src/app.ts`.
- **Campos da API em camelCase** ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)). **Campos do payload enviado ao cliente em snake_case**, como listados em [09:43] (Diego).
- **Customer no path** para cadastrar e listar (`/customers/:customerId/webhooks`). **Proposta validada pelo responsável do projeto**, pendente de confirmação dos revisores (RFC Q3). Origem: [09:32] Larissa ("no body ou no path"). As demais operações usam o `id` do webhook, como em [09:34] (Marcos).
- **Autorização:** o CRUD aceita qualquer role autenticada ([09:37] Sofia); o replay exige ADMIN ([09:36] Sofia).
- **Taxa:** nenhum endpoint tem rate limiting nesta fase ([09:39] Larissa).

| # | Contrato | Tipo | Status | Origem |
|---|---|---|---|---|
| 1 | `publishWebhookEvent(tx, order, fromStatus, toStatus)` | function | Decidido | [09:41] Bruno |
| 2 | `POST /api/v1/customers/:customerId/webhooks` | endpoint | Endpoint decidido; path: proposta validada pelo responsável do projeto | [09:31] Marcos, [09:32] Larissa |
| 3 | `GET /api/v1/customers/:customerId/webhooks` | endpoint | Endpoint decidido; path: proposta validada pelo responsável do projeto | [09:33] Bruno |
| 4 | `PATCH /api/v1/webhooks/:id` | endpoint | Endpoint decidido; path: *proposta, pendente de validação* | [09:33] Bruno |
| 5 | `DELETE /api/v1/webhooks/:id` | endpoint | Endpoint decidido; path: *proposta, pendente de validação* | [09:33] Bruno |
| 6 | `GET /api/v1/webhooks/:id/deliveries` | endpoint | Decidido | [09:34] Marcos |
| 7 | `POST /api/v1/webhooks/:id/rotate-secret` | endpoint | Endpoint decidido; path: *proposta, pendente de validação* | [09:21] Sofia |
| 8 | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` | endpoint | Decidido | [09:18] Diego, [09:36] Sofia |
| 9 | Entrega ao cliente (`POST` na URL cadastrada) | endpoint (outbound) | Decidido nos headers e campos; detalhes rotulados | [09:43]–[09:45] Diego/Sofia |

**Contrato 1: publicação do evento**

- Tipo: function
- Assinatura: `publishWebhookEvent(tx: Prisma.TransactionClient, order: Order, fromStatus: OrderStatus, toStatus: OrderStatus): Promise<void>`. Nome e parâmetros decididos em [09:41] (Bruno); tipos TypeScript: *proposta, pendente de validação*, com `Order` e `OrderStatus` de `@prisma/client`.
- Semântica:
  - não retorna valor;
  - não grava nada se nenhum webhook estiver inscrito;
  - qualquer exceção propaga e desfaz a transação do chamador ([09:40] Bruno).
- Limites: payload renderizado esperado bem abaixo de 64KB (S1).
- Versionamento: contrato interno ao monorepo.

**Exemplo de chamada** (dentro de `changeStatus`)

```ts
await tx.orderStatusHistory.create({ data: { orderId: id, fromStatus: from, toStatus: to, changedById: userId, reason: input.reason ?? null } });
await publishWebhookEvent(tx, order, from, to);
```

**Contrato 2: cadastrar webhook**

- Tipo: endpoint
- Rota: `POST /api/v1/customers/:customerId/webhooks`
- Método: POST
- Semântica de status/headers:
  - `201`: criado. A `secret` aparece **somente** nesta resposta e na rotação ([09:31] Marcos; restrição a essas duas respostas: *proposta, pendente de validação*, RFC D4).
  - `400 VALIDATION_ERROR`: URL não-HTTPS ou `events` inválido, com detalhe `WEBHOOK_INVALID_URL` ou `WEBHOOK_INVALID_EVENTS` (6.1).
  - `401 UNAUTHORIZED`: sem token ou token inválido.
  - `404 WEBHOOK_CUSTOMER_NOT_FOUND`.
- Regras dos campos:
  - `url`: obrigatório e precisa começar com `https://` ([09:23] Sofia).
  - `events`: lista não vazia de valores de `OrderStatus` ([09:33] Marcos). Ser não vazia é *proposta, pendente de validação*.
  - **`PENDING` é recusado.** Consequência do código: nenhuma transição em `src/modules/orders/order.status.ts` termina em `PENDING`, e a criação do pedido não publica evento. Recusar com `WEBHOOK_INVALID_EVENTS` é ***proposta, pendente de validação*** (FDD-4).
  - **A secret não é enviada pelo cliente:** a plataforma gera ([09:31] Marcos).
- Limites: corpo até 1MB (`src/app.ts`); sem rate limiting.

**Exemplo de requisição**

```json
{
  "url": "https://integracao.atlascomercial.example/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"]
}
```

**Exemplo de resposta** (`201 Created`)

```json
{
  "id": "9b2e4d6f-1a3c-4b5d-8e7f-0a1b2c3d4e5f",
  "customerId": "3f8a1c2e-5b6d-4e7f-9a0b-1c2d3e4f5a6b",
  "url": "https://integracao.atlascomercial.example/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "4b1f0c9e7a2d5f3e8c6b1a0d9e7f2c4b5a3d1e0f9c8b7a6d5e4f3a2b1c0d9e8f",
  "createdAt": "2026-11-03T13:05:12.481Z",
  "updatedAt": "2026-11-03T13:05:12.481Z"
}
```

**Contrato 3: listar webhooks de um customer**

- Tipo: endpoint
- Rota: `GET /api/v1/customers/:customerId/webhooks?page=1&pageSize=20`
- Método: GET
- Semântica de status/headers:
  - `200`: OK, inclusive com lista vazia. Envelope de `paginated()` (`src/shared/http/response.ts`): *proposta, pendente de validação*.
  - `401 UNAUTHORIZED`.
  - `404 WEBHOOK_CUSTOMER_NOT_FOUND`.
- A `secret` não é devolvida (*proposta, pendente de validação*, RFC D4).
- `secretRotationInProgress` indica se ainda existe uma secret anterior dentro das 24h (*proposta, pendente de validação*; origem [09:21] Sofia).

**Exemplo de requisição**

```json
{}
```

**Exemplo de resposta** (`200 OK`)

```json
{
  "data": [
    {
      "id": "9b2e4d6f-1a3c-4b5d-8e7f-0a1b2c3d4e5f",
      "customerId": "3f8a1c2e-5b6d-4e7f-9a0b-1c2d3e4f5a6b",
      "url": "https://integracao.atlascomercial.example/webhooks/pedidos",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "secretRotationInProgress": false,
      "createdAt": "2026-11-03T13:05:12.481Z",
      "updatedAt": "2026-11-03T13:05:12.481Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

**Contrato 4: editar webhook**

- Tipo: endpoint
- Rota: `PATCH /api/v1/webhooks/:id`
- Método: PATCH
- Semântica de status/headers:
  - `200`: atualizado; mesmo formato do item do contrato 3.
  - `400 VALIDATION_ERROR`: com detalhe `WEBHOOK_INVALID_URL` ou `WEBHOOK_INVALID_EVENTS`.
  - `401 UNAUTHORIZED`.
  - `404 WEBHOOK_NOT_FOUND`.
- Campos `url`, `events` e `active` são todos opcionais, mas pelo menos um é obrigatório (*proposta, pendente de validação*).
- A alteração vale para **eventos futuros**. O filtro é aplicado na inserção ([09:34] Bruno), então o que já está na outbox não é refiltrado.
- `active: false` faz os pendentes desse webhook irem para a DLQ como `WEBHOOK_INACTIVE` (4.5).

**Exemplo de requisição**

```json
{
  "events": ["PAID", "SHIPPED", "DELIVERED", "CANCELLED"],
  "active": true
}
```

**Exemplo de resposta** (`200 OK`)

```json
{
  "id": "9b2e4d6f-1a3c-4b5d-8e7f-0a1b2c3d4e5f",
  "customerId": "3f8a1c2e-5b6d-4e7f-9a0b-1c2d3e4f5a6b",
  "url": "https://integracao.atlascomercial.example/webhooks/pedidos",
  "events": ["PAID", "SHIPPED", "DELIVERED", "CANCELLED"],
  "active": true,
  "secretRotationInProgress": false,
  "createdAt": "2026-11-03T13:05:12.481Z",
  "updatedAt": "2026-11-03T16:40:02.117Z"
}
```

**Contrato 5: remover webhook**

- Tipo: endpoint
- Rota: `DELETE /api/v1/webhooks/:id`
- Método: DELETE
- Semântica de status/headers:
  - `204`: removido, sem corpo, igual a `DELETE /orders/:id` em `order.controller.ts`.
  - `401 UNAUTHORIZED`.
  - `404 WEBHOOK_NOT_FOUND`: inexistente ou já removido.
- ***Proposta, pendente de validação*** (FDD-2). Origem: [09:33] Bruno, [09:18] Diego.
  - A remoção é **lógica** (`deleted_at` e `active = false`), para preservar o histórico e a DLQ como evidência.
  - Os pendentes desse webhook vão para a DLQ como `WEBHOOK_INACTIVE`.

**Exemplo de requisição**

```json
{}
```

**Exemplo de resposta** (`204 No Content`)

```json
{}
```

**Contrato 6: histórico de entregas**

- Tipo: endpoint
- Rota: `GET /api/v1/webhooks/:id/deliveries`
- Método: GET
- Semântica de status/headers:
  - `200`: as últimas 100 tentativas, da mais recente para a mais antiga, com sucesso ou falha, payload, resposta e tempo ([09:34] Marcos).
  - `401 UNAUTHORIZED`.
  - `404 WEBHOOK_NOT_FOUND`.
- `responseBody` é truncado em 4KB (*proposta, pendente de validação*).

**Exemplo de requisição**

```json
{}
```

**Exemplo de resposta** (`200 OK`)

```json
{
  "data": [
    {
      "id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
      "eventId": "7f1c2a9e-3b4d-4e5f-8a6b-1c2d3e4f5a6b",
      "attempt": 2,
      "success": true,
      "responseStatus": 200,
      "responseBody": "{\"received\":true}",
      "durationMs": 184,
      "errorCode": null,
      "requestPayload": {
        "event_id": "7f1c2a9e-3b4d-4e5f-8a6b-1c2d3e4f5a6b",
        "event_type": "order.status_changed",
        "timestamp": "2026-11-03T14:32:05.123Z",
        "order_id": "5e6f7a8b-9c0d-4e1f-a2b3-c4d5e6f7a8b9",
        "order_number": "ORD-000123",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "customer_id": "3f8a1c2e-5b6d-4e7f-9a0b-1c2d3e4f5a6b",
        "total_cents": 18000
      },
      "createdAt": "2026-11-03T14:33:07.402Z"
    },
    {
      "id": "b0c1d2e3-f4a5-4b6c-7d8e-9f0a1b2c3d4e",
      "eventId": "7f1c2a9e-3b4d-4e5f-8a6b-1c2d3e4f5a6b",
      "attempt": 1,
      "success": false,
      "responseStatus": null,
      "responseBody": null,
      "durationMs": 10000,
      "errorCode": "WEBHOOK_DELIVERY_TIMEOUT",
      "requestPayload": { "...": "mesmo payload" },
      "createdAt": "2026-11-03T14:32:07.010Z"
    }
  ]
}
```

**Contrato 7: rotacionar secret**

- Tipo: endpoint
- Rota: `POST /api/v1/webhooks/:id/rotate-secret`
- Método: POST
- Semântica de status/headers:
  - `200`: rotacionada, inclusive dentro do grace period de uma rotação anterior (4.7). A nova secret é devolvida uma vez, e a anterior continua válida até `previousSecretExpiresAt` ([09:21] Sofia).
  - `401 UNAUTHORIZED`.
  - `404 WEBHOOK_NOT_FOUND`.

**Exemplo de requisição**

```json
{}
```

**Exemplo de resposta** (`200 OK`)

```json
{
  "id": "9b2e4d6f-1a3c-4b5d-8e7f-0a1b2c3d4e5f",
  "secret": "e9d8c7b6a5f4e3d2c1b0a9f8e7d6c5b4a3f2e1d0c9b8a7f6e5d4c3b2a1f0e9d8",
  "previousSecretExpiresAt": "2026-11-04T15:00:00.000Z"
}
```

**Contrato 8: replay de evento da DLQ (ADMIN)**

- Tipo: endpoint
- Rota: `POST /api/v1/admin/webhooks/dead-letter/:id/replay`
- Método: POST
- Semântica de status/headers:
  - `202`: reenfileirado; a entrega acontece de forma assíncrona. Usar `202` é *proposta, pendente de validação*.
  - `401 UNAUTHORIZED`.
  - `403 FORBIDDEN`: o usuário não é ADMIN (`requireRole`, [09:36] Sofia).
  - `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`.
  - `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`.
- **Lacuna:** a reunião não definiu como o ADMIN descobre o `id` do registro na DLQ. Uma listagem não foi pedida e, por isso, não está especificada (FDD-3).

**Exemplo de requisição**

```json
{}
```

**Exemplo de resposta** (`202 Accepted`)

```json
{
  "deadLetterId": "d4e5f6a7-b8c9-4d0e-1f2a-3b4c5d6e7f8a",
  "eventId": "7f1c2a9e-3b4d-4e5f-8a6b-1c2d3e4f5a6b",
  "webhookId": "9b2e4d6f-1a3c-4b5d-8e7f-0a1b2c3d4e5f",
  "outboxStatus": "PENDING",
  "replayedAt": "2026-11-04T09:12:44.903Z",
  "replayedById": "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d"
}
```

**Contrato 9: entrega ao cliente (requisição que o worker envia)**

- Tipo: endpoint (outbound)
- Rota: a URL HTTPS cadastrada no webhook
- Método: POST
- Semântica de status/headers:

| Elemento | Regra | Status |
|---|---|---|
| `Content-Type` | `application/json` | Decidido [09:44] Diego |
| `X-Event-Id` | UUID do evento, igual em todas as tentativas | Decidido [09:25] Diego; estabilidade: consequência lógica |
| `X-Webhook-Id` | `id` do cadastro que gerou o envio | Decidido [09:44] Sofia, [09:45] Diego |
| `X-Timestamp` | Momento **do envio** (ISO 8601). Não entra na assinatura (RFC D3) | Decidido [09:44] Diego |
| `X-Signature` | HMAC-SHA256 do **corpo bruto** com a secret do webhook | Decidido [09:20]–[09:22] Sofia |
| Formato `sha256=<hex>` | Codificação hexadecimal com prefixo do algoritmo | ***Proposta, pendente de validação.*** Origem: [09:20] Sofia |
| Grace period | `X-Signature: sha256=<hex_nova>,sha256=<hex_antiga>` durante as 24h | ***Proposta, pendente de validação*** (RFC D2). Origem: [09:21] Sofia |
| Campos do corpo | `event_id`, `event_type`, `timestamp` (da mudança de status), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents`. Sem `items` | Decidido [09:43] Diego. Lista fechada de "campos básicos": em aberto (RFC D8) |
| Mapeamento | `order.id`, `order.orderNumber`, `order.customerId` e `order.totalCents` do model `Order`; `from`/`to` de `changeStatus` | Consequência lógica (`prisma/schema.prisma`, `order.service.ts`) |
| Resposta esperada | Qualquer 2xx = entregue; o corpo é ignorado e só registrado. Outros status, timeout ou erro de rede = falha (4.4) | ***Proposta, pendente de validação.*** Origem: [09:34] Marcos |

- Limites:
  - **payload:** corpo serializado ≤ 64KB (65.536 bytes). Decidido [09:24] Diego/Larissa; ponto de verificação: proposta (RFC D5).
  - **timeout:** 10s. Decidido [09:42] Diego.
  - **taxa:** sem rate limiting nesta fase ([09:39] Larissa).
- Versionamento: pelo `event_type` (`order.status_changed`). Mudanças que quebram o contrato exigem um novo `event_type`. ***Proposta, pendente de validação.*** Origem: [09:43] Diego.

**Exemplo de requisição**

```json
{
  "event_id": "7f1c2a9e-3b4d-4e5f-8a6b-1c2d3e4f5a6b",
  "event_type": "order.status_changed",
  "timestamp": "2026-11-03T14:32:05.123Z",
  "order_id": "5e6f7a8b-9c0d-4e1f-a2b3-c4d5e6f7a8b9",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "3f8a1c2e-5b6d-4e7f-9a0b-1c2d3e4f5a6b",
  "total_cents": 18000
}
```

Headers do exemplo: `X-Event-Id: 7f1c2a9e-3b4d-4e5f-8a6b-1c2d3e4f5a6b`, `X-Webhook-Id: 9b2e4d6f-1a3c-4b5d-8e7f-0a1b2c3d4e5f`, `X-Timestamp: 2026-11-03T14:32:07.002Z`, `X-Signature: sha256=<hex de 64 caracteres>`.

**Exemplo de resposta** (do cliente; qualquer 2xx)

```json
{ "received": true }
```

**Verificação do lado do cliente.** Exemplo para o portal do desenvolvedor. *Proposta, pendente de validação.* Origem: [09:20] Sofia ("Cliente verifica do lado dele").

```ts
import { createHmac, timingSafeEqual } from 'node:crypto';

export function isValidSignature(rawBody: Buffer, header: string, secret: string): boolean {
  const expected = Buffer.from(createHmac('sha256', secret).update(rawBody).digest('hex'), 'hex');
  return header
    .split(',')
    .map((s) => s.trim().replace(/^sha256=/, ''))
    .filter((sig) => /^[0-9a-f]{64}$/i.test(sig))          // descarta valores malformados
    .some((sig) => timingSafeEqual(Buffer.from(sig, 'hex'), expected));
}
// Depois, deduplicar por X-Event-Id (at-least-once, [09:24] Diego).
```

---

### 6. Erros, exceções e fallback

#### 6.1 Matriz de erros previstos (códigos `WEBHOOK_*`)

As classes ficam em `src/modules/webhooks/webhook.errors.ts` (a criar) e estendem as classes de `src/shared/errors/` ([09:28] Bruno). O prefixo `WEBHOOK_` é **Decidido** [09:29] Larissa.

**Restrição do código existente.** `NotFoundError` e `ValidationError` (`src/shared/errors/http-errors.ts`) fixam o código do erro (`NOT_FOUND` e `VALIDATION_ERROR`). Por isso, os 404 do módulo estendem **`AppError` diretamente**, com `statusCode` 404 e código `WEBHOOK_*`. `BadRequestError`, `ConflictError` e `UnprocessableEntityError` aceitam o código como parâmetro e podem ser estendidas.

**Erros da API (resposta HTTP)**

| Código | HTTP | Classe base | Condição | Tratamento | Status |
|---|---|---|---|---|---|
| `WEBHOOK_NOT_FOUND` | 404 | `AppError` | Webhook inexistente ou removido (contratos 4 a 7) | Resposta de erro; nada muda | Nome decidido [09:28] Bruno |
| `WEBHOOK_INVALID_URL` | 400 | Ver nota | URL malformada ou não-HTTPS (contratos 2 e 4) | Recusa o cadastro ou a edição | Nome decidido [09:28] Bruno; regra HTTPS [09:23] Sofia |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | `AppError` | `customerId` do path não existe (contratos 2 e 3) | Resposta de erro | *Proposta, pendente de validação.* Origem: [09:29] Larissa, [09:32] Larissa |
| `WEBHOOK_INVALID_EVENTS` | 400 | Ver nota | `events` vazio, fora de `OrderStatus` ou com `PENDING` | Recusa o cadastro ou a edição | *Proposta, pendente de validação.* Origem: [09:33] Marcos |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | `AppError` | Registro da DLQ inexistente (contrato 8) | Resposta de erro | *Proposta, pendente de validação.* Origem: [09:18] Diego |
| `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | `ConflictError` | Replay repetido do mesmo registro | Resposta de erro; nada é reenfileirado | *Proposta, pendente de validação.* Origem: [09:18] Diego |
| `FORBIDDEN` (reuso) | 403 | `ForbiddenError` via `requireRole` | Replay por quem não é ADMIN | Resposta de erro | Decidido [09:36] Sofia/Larissa |
| `UNAUTHORIZED` (reuso) | 401 | `UnauthorizedError` via `authenticate` | Sem token ou token inválido | Resposta de erro | Código existente (`auth.middleware.ts`) |

> **Nota: tensão entre [09:23] e [09:28].** A Sofia definiu a regra HTTPS como "validação no schema Zod" ([09:23]). Mas `validate()` (`src/middlewares/validate.middleware.ts`) converte todo `ZodError` em `ValidationError`, cujo código é sempre `VALIDATION_ERROR`.
> - **Opção A.** Checar no Zod com `.url().refine(u => u.startsWith('https://'), { message: 'WEBHOOK_INVALID_URL' })`. A resposta sai como `400 VALIDATION_ERROR`, com `details: [{ path: "url", message: "WEBHOOK_INVALID_URL" }]`.
> - **Opção B.** O Zod checa só o formato, e o service lança `BadRequestError('...', 'WEBHOOK_INVALID_URL')`, com o código no topo.
>
> Proposta de trabalho: **A**, porque respeita [09:23] e não exige mudar o middleware ([09:29] Bruno). *Proposta, pendente de validação* (FDD-1). O mesmo vale para `WEBHOOK_INVALID_EVENTS`.

**Erros do worker** (não são resposta HTTP; ficam em `webhook_deliveries.error_code` e no motivo da DLQ)

| Código | Condição | Tratamento | Status |
|---|---|---|---|
| `WEBHOOK_DELIVERY_TIMEOUT` | O cliente não respondeu em 10s | Retry (4.4) | Regra decidida [09:42] Diego; nome: *proposta, pendente de validação* |
| `WEBHOOK_DELIVERY_HTTP_ERROR` | Resposta não-2xx (inclui 3xx) | Retry | *Proposta, pendente de validação.* Origem: [09:14]–[09:15] Larissa/Diego |
| `WEBHOOK_DELIVERY_NETWORK_ERROR` | DNS, conexão recusada, falha de TLS | Retry | *Proposta, pendente de validação.* Origem: [09:14] Larissa ("cliente tá offline") |
| `WEBHOOK_RETRIES_EXHAUSTED` | Retry 5 falhou | DLQ | Regra decidida [09:17]–[09:18] Diego; nome: *proposta, pendente de validação* |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | Corpo acima de 64KB | DLQ direto, sem retry | Regra decidida [09:24] Diego/Larissa; ponto de aplicação: *proposta, pendente de validação* (RFC D5) |
| `WEBHOOK_SECRET_REQUIRED` | Webhook sem secret no momento do envio (salvaguarda, já que toda entrega precisa ser assinada) | DLQ direto, sem retry | Nome decidido [09:28] Bruno; uso: *proposta, pendente de validação*. A secret é gerada pela plataforma ([09:31] Marcos), então o cliente nunca a envia |
| `WEBHOOK_INACTIVE` | Webhook desativado ou removido com eventos pendentes | DLQ direto, sem retry | *Proposta, pendente de validação.* Origem: [09:21] Bruno ("estado ativo") |

**Erro na inserção da outbox** dentro de `changeStatus` (por exemplo, uma falha de banco): não ganha código próprio. Propaga, desfaz a transação ([09:40] Bruno) e chega ao `error.middleware.ts` como erro não tratado, resultando em `500 INTERNAL_SERVER_ERROR` e log `Unhandled error in request`. É o comportamento atual.

#### 6.2 Estratégias de resiliência

| Estratégia | Aplicação | Status |
|---|---|---|
| Timeouts | 10s por chamada, com `fetch` nativo do Node ≥ 20 e `AbortSignal.timeout(10_000)`, configurável (`WEBHOOK_HTTP_TIMEOUT_MS`) | Valor decidido [09:42] Diego; mecanismo: *proposta, pendente de validação* (sem biblioteca nova, [09:29] Bruno) |
| Retries | 5 retries | Decidido [09:17] Larissa (leitura "1 + 5": RFC D1) |
| Backoff | Fixo e exponencial: 1m/5m/30m/2h/12h | Decidido [09:17] Diego |
| Circuit breaker | Não adotado. Não foi discutido, e o backoff já espaça as tentativas por endpoint | *Premissa, pendente de validação.* Origem: [09:15] Diego |
| Recuperação de crash | Na partida, `PROCESSING` volta para `PENDING` | *Proposta, pendente de validação.* Origem: [09:24] Diego, [09:11] Diego |
| Banco indisponível no tick | Loga o erro e tenta de novo no próximo tick de 2s, sem derrubar o processo | *Proposta, pendente de validação.* Origem: [09:09] Diego |
| Cliente lento | Não afeta a API, porque a entrega é assíncrona. Afeta outros clientes no worker (R10) | Decidido [09:04] Bruno, [09:42] Diego |
| Isolamento API × worker | Processos separados, cada um com seu PrismaClient | Decidido [09:11] Diego, [09:30] Bruno |
| Escala | Worker único. Escalar depende de particionar por `order_id` ou de lock pessimista (adiado) | Decidido [09:12]–[09:13] Diego |

#### 6.3 Política de fallback

- **Fallback para falhas definitivas:** DLQ persistida e replay manual por ADMIN ([09:18] Diego, [09:36] Sofia).
- **Fallback por email: fora desta fase** ([09:37] Larissa).
- **Fallback para o cliente:** consultar `GET /orders/:id`, que a reunião indicou para obter detalhes do pedido ([09:43] Diego). Usar essa consulta também para conferir o estado atual quando um evento se perde ou chega fora de ordem é *proposta, pendente de validação*.

#### 6.4 Invariantes

- **I1.** Existe linha na outbox se e somente se a mudança de status commitou ([09:06] Diego, [09:40] Bruno).
- **I2.** O `event_id` de um evento nunca muda entre tentativas e replays ([09:25] Diego; consequência lógica).
- **I3.** Nenhuma entrega sai sem `X-Signature` ([09:22] Sofia).
- **I4.** Nenhuma entrega sai com corpo acima de 64KB ([09:24] Diego/Larissa).
- **I5.** O payload gravado é imutável depois da inserção ([09:52] Larissa).
- **I6.** Todo evento termina em `DELIVERED` ou na DLQ; nenhum fica pendente para sempre ([09:15] Diego).
- **I7.** A secret nunca aparece em logs nem em respostas de leitura (*proposta, pendente de validação*, RFC D4).

---

### 7. Observabilidade

O projeto já usa **Pino** (`src/shared/logger/index.ts`) com `redact`, e um `requestId` por requisição (`src/middlewares/request-logger.middleware.ts`, header `X-Request-Id`). Não há biblioteca de métricas nem de tracing no `package.json`. Seguindo [09:29] (Bruno: "Não vamos botar nada novo"), métricas e tracing são **derivados de logs estruturados e de consultas às tabelas**. Toda esta seção é ***proposta, pendente de validação***, exceto onde indicado.

**Métricas**

| Métrica | Fonte | Para quê | Origem |
|---|---|---|---|
| `webhook_outbox_pending_count` | `COUNT(*)` de `PENDING` | Tamanho do backlog | [09:07] Bruno ("se acumular muito evento") |
| `webhook_outbox_oldest_pending_age_seconds` | `now() - MIN(created_at)` dos `PENDING` com `attempts = 0` | Latência contra a meta de 10s (OT-1) | [09:02] Marcos |
| `webhook_delivery_success_ratio` | `webhook_deliveries` (sucesso / total, por janela) | Saúde das entregas | [09:34] Marcos |
| `webhook_delivery_duration_ms` (p50/p95) | `webhook_deliveries.duration_ms` | Clientes lentos, perto dos 10s | [09:42] Diego |
| `webhook_dead_letter_count` | `COUNT(*)` de `webhook_dead_letter` sem replay | Falhas definitivas acumuladas | [09:18] Diego |
| `webhook_events_per_customer_per_minute` | `webhook_outbox` agrupado por `customer_id` | Dado para a decisão adiada de rate limiting | [09:39] Diego/Larissa ("observar") |

**Logs**

- **Formato:** JSON do Pino, com `service`, `env` e timestamp ISO, como já configurado em `src/shared/logger/index.ts`. O worker usa `logger.child({ component: 'webhook-worker' })`, sem alterar o logger base.

| Evento de log | Nível | Campos | Origem |
|---|---|---|---|
| `webhook_event_picked` | info | `eventId`, `webhookId`, `orderId`, `attempt`, `ageMs`. Emitido pelo worker ao reivindicar a linha. A inserção não é logada dentro de `publishWebhookEvent`, porque o log sairia antes do commit e mentiria num rollback | [09:41] Bruno, [09:02] Marcos |
| `webhook_delivery_succeeded` | info | `eventId`, `webhookId`, `attempt`, `responseStatus`, `durationMs` | [09:34] Marcos |
| `webhook_delivery_failed` | warn | os mesmos campos, mais `errorCode` e `nextAttemptAt` | [09:15] Diego |
| `webhook_moved_to_dlq` | error | `eventId`, `webhookId`, `deadLetterId`, `reason` | [09:18] Diego |
| `webhook_dlq_replayed` | info | `userId`, `deadLetterId`, `eventId`, `webhookId` (**auditoria, decidido** [09:36] Sofia) | [09:36] Sofia |
| `webhook_secret_rotated` | info | `webhookId`, `previousSecretExpiresAt` (nunca a secret) | [09:21] Sofia |
| `webhook_worker_tick_failed` | error | `err` | [09:09] Diego |

**Tracing**

- **Spans:** não há tracer no projeto. Adotar OpenTelemetry seria uma dependência nova ([09:29] Bruno). A correlação ponta a ponta usa identificadores, no lugar de spans:
  1. **`order_id` e horário** ligam o log `http_request` de `PATCH /orders/:id/status` (de `request-logger.middleware.ts`) à linha da outbox. Gravar o `requestId` na outbox depende de FDD-5.
  2. **`eventId`**, estável, liga o evento a todas as entregas, à DLQ e ao replay.
  3. **`X-Event-Id` e `X-Webhook-Id`**, enviados ao cliente, permitem cruzar um chamado de suporte com os logs e com `webhook_deliveries`.
- **Se o tracing for adotado no futuro,** os spans sugeridos são `webhook.publish` (dentro de `changeStatus`), `webhook.worker.tick` e `webhook.deliver` (por tentativa).
- **Amostragem:** 100% dos logs de entrega. O volume é proporcional às mudanças de status, que é baixo.

**Dashboards e alertas**

- **Painel mínimo:**
  - backlog;
  - idade do pendente mais antigo;
  - taxa de sucesso;
  - p95 de duração;
  - tamanho da DLQ;
  - eventos por cliente por minuto.
- **Alertas:**
  - idade do pendente mais antigo acima de 10s por alguns minutos (OT-1);
  - DLQ crescendo;
  - worker sem tick há mais de 30s.

  Os limiares devem ser calibrados em produção.

**Proteção de dados sensíveis e cardinalidade**

- Acrescentar `*.secret` e `*.previousSecret` ao `redactPaths` de `src/shared/logger/index.ts` (RFC D4; origem [09:22] Diego).
- Os logs não incluem o payload completo; ele fica em `webhook_deliveries`.
- As métricas não são rotuladas por `eventId` nem por `orderId`, para evitar cardinalidade alta. No máximo, por `customer_id`.

---

### 8. Dependências e compatibilidade

| Componente | Versão mínima | Observações |
|---|---|---|
| Node.js | 20 | `engines` em `package.json`. Fornece `fetch`, `AbortSignal.timeout` e `crypto` (HMAC, `randomBytes`) nativos |
| MySQL | 8.0 | `docker-compose.yml`. Tabelas novas na mesma base |
| Prisma (`@prisma/client`, `prisma`) | 5.22.0 | Modelos, migration e `$transaction` |
| Express | 4.21.1 | Rotas novas e `Router({ mergeParams: true })` |
| Zod | 3.23.8 | Schemas de `webhook.schemas.ts` |
| Pino | 9.5.0 | Logs do módulo e do worker |
| uuid | 11.0.3 | `event_id`; já usado em `request-logger.middleware.ts` |

**Dependências organizacionais**

- Revisão de segurança da Sofia, com pelo menos 2 dias úteis antes do deploy, focada em HMAC e geração de secret ([09:46] Sofia).
- Portal do desenvolvedor, pelo Marcos: at-least-once com deduplicação ([09:26] Marcos) e integração via API ([09:40] Marcos). Incluir HMAC e headers é *proposta, pendente de validação*.

**Garantias de compatibilidade**

- **API existente:** nenhum endpoint muda de contrato. `PATCH /orders/:id/status` responde exatamente como hoje.
- **Banco:** a migration é só aditiva. O rollback da feature é parar o worker e remover a chamada de `publishWebhookEvent`, mantendo as tabelas.
- **Comportamento novo em `changeStatus`:** uma falha ao gravar na outbox passa a impedir a mudança de status. É intencional ([09:40] Bruno).
- **Payload público:** versionado pelo `event_type` (contrato 9). *Proposta, pendente de validação.*

---

### 9. Critérios de aceite técnicos

**Funcional**

- **CA-01. Atomicidade.** Um `changeStatus` com webhook inscrito no `to` gera exatamente as linhas `PENDING` esperadas. Uma transação que falha (por exemplo, com `InsufficientStockError`) não gera nenhuma linha. Uma falha simulada na inserção desfaz a mudança de status ([09:06] Diego, [09:40] Bruno).
- **CA-02. Filtro.** Sem webhook ativo inscrito no `to`, nenhuma linha é inserida ([09:34] Bruno).
- **CA-03. Snapshot.** Alterar o pedido depois da inserção não altera o payload entregue ([09:52] Larissa).
- **CA-04. Contrato de entrega.** Toda requisição tem `Content-Type`, `X-Event-Id`, `X-Webhook-Id`, `X-Timestamp` e `X-Signature`. A assinatura confere com o HMAC-SHA256 do corpo bruto ([09:44] Diego/Sofia, [09:22] Sofia).
- **CA-05. Histórico.** `GET /webhooks/:id/deliveries` retorna no máximo 100 registros, com sucesso ou falha, payload, resposta e tempo ([09:34] Marcos).

**Performance**

- **CA-06. Latência.** Com o worker ocioso, o primeiro envio acontece em ≤ 2s mais o tempo de rede depois do commit, abaixo de 10s ([09:02] Marcos, [09:10] Larissa). Com o worker ocupado por clientes lentos, a latência é medida pela idade do pendente mais antigo (R10).
- **CA-07. Timeout.** Um cliente que demora mais de 10s gera `WEBHOOK_DELIVERY_TIMEOUT` e um retry agendado ([09:42] Diego).

**Resiliência**

- **CA-08. Retry.** Um cliente que responde 500 recebe tentativas em +1m, +5m, +30m, +2h e +12h, testadas com relógio controlado. Depois do retry 5, o evento está em `webhook_dead_letter` com payload, motivo e timestamp ([09:17]–[09:18] Diego).
- **CA-09. Replay.** O replay por ADMIN recoloca o evento como `PENDING` com o mesmo `event_id` e grava o log de auditoria com `userId`. Por OPERATOR, retorna `403 FORBIDDEN` ([09:36] Sofia).
- **CA-10. Isolamento.** Reiniciar a API não interrompe o worker. Reiniciar o worker com linhas `PROCESSING` leva ao reenvio, sem perda ([09:11] Diego, [09:24] Diego).
- **CA-11. Tamanho.** Um payload acima de 64KB não é enviado e gera `WEBHOOK_PAYLOAD_TOO_LARGE` ([09:24] Diego/Larissa).

**Segurança**

- **CA-12. Rotação.** Depois da rotação, as entregas das próximas 24h são verificáveis com a secret antiga e com a nova; depois de 24h, só com a nova ([09:21] Sofia). O mecanismo segue RFC D2.
- **CA-13. Validação.** URL `http://` é recusada com 400 ([09:23] Sofia). A `secret` não aparece em logs nem em respostas de leitura (RFC D4).

**Observabilidade**

- **CA-14.** Cada tentativa gera um log `webhook_delivery_succeeded` ou `webhook_delivery_failed`, com `eventId` e `webhookId`. As métricas de backlog e de idade do pendente mais antigo são consultáveis (seção 7).

**Regressão**

- **CA-15.** Os testes atuais de `tests/orders.test.ts` continuam passando, e as respostas dos endpoints de pedidos não mudam.

---

### 10. Riscos e mitigação

> Os planos de contingência e as mitigações sem fala de origem são ***proposta, pendente de validação***.

#### R1. O worker para (crash ou deploy) e o backlog estoura a meta de 10s

- **Probabilidade:** média
- **Impacto:** alto. Notificações atrasam para todos os clientes ([09:02] Marcos).
- **Mitigação:**
    - processo dedicado ([09:11] Diego), com reinício automático;
    - alerta de idade do pendente mais antigo (seção 7);
    - recuperação de `PROCESSING` na partida (4.3).
- **Plano de contingência:** reiniciar o worker. Os eventos continuam `PENDING` na outbox e saem na volta, sem perda (I1).

#### R2. O cliente não deduplica e processa o evento duas vezes

- **Probabilidade:** média
- **Impacto:** médio. Uma ação duplicada no sistema do cliente ([09:25] Sofia).
- **Mitigação:**
    - `X-Event-Id` estável (I2);
    - documentação destacada no portal ([09:26] Marcos).
- **Plano de contingência:** o suporte usa o histórico (contrato 6) para mostrar ao cliente os envios repetidos e o `event_id` comum.

#### R3. Vazamento de secret

- **Probabilidade:** baixa
- **Impacto:** alto. Um terceiro forja entregas para aquele endpoint ([09:22] Diego).
- **Mitigação:**
    - secret por endpoint e rotação com 24h ([09:21] Sofia);
    - `redact` nos logs (RFC D4);
    - revisão de segurança ([09:46] Sofia).
- **Plano de contingência:** rotacionar de novo (permitido dentro do grace period, 4.7) ou desativar o webhook com `PATCH active: false`.

#### R4. A transação de `changeStatus` fica mais lenta ou passa a falhar por causa da outbox

- **Probabilidade:** baixa
- **Impacto:** alto. A operação central de pedidos fica afetada ([09:04] Bruno, [09:40] Bruno).
- **Mitigação:**
    - uma consulta indexada (`customerId, active`) e uma inserção por webhook inscrito;
    - teste de regressão (CA-15).
- **Plano de contingência:** rollback da feature (seção 8): parar o worker e remover a chamada a `publishWebhookEvent`.

#### R5. A outbox cresce sem limite (arquivamento fora de escopo) e o polling degrada

- **Probabilidade:** média
- **Impacto:** médio ([09:07] Bruno, [09:08] Diego).
- **Mitigação:**
    - índices em `status` e `created_at` ([09:08] Diego);
    - consulta só de `PENDING`, com `LIMIT`.
- **Plano de contingência:** limpeza manual de linhas `DELIVERED` antigas até o arquivamento ser planejado.

#### R6. Entrega fora de ordem depois de um retry

- **Probabilidade:** média
- **Impacto:** baixo. Os clientes não exigiram ordem global ([09:14] Marcos).
- **Mitigação:**
    - payload com `from_status`, `to_status` e `timestamp` ([09:43] Diego);
    - limitação documentada (4.4).
- **Plano de contingência:** o cliente consulta `GET /orders/:id` para obter o estado atual (6.3).

#### R7. Muitas mudanças de status sobrecarregam o endpoint do cliente (sem rate limiting)

- **Probabilidade:** baixa
- **Impacto:** médio ([09:38] Diego).
- **Mitigação:**
    - métrica de eventos por cliente por minuto, para embasar a decisão adiada ([09:39] Larissa).
- **Plano de contingência:** desativar o webhook temporariamente, a pedido do cliente, e priorizar a decisão de rate limiting.

#### R8. Qualquer usuário autenticado gerencia webhooks de qualquer customer

- **Probabilidade:** média
- **Impacto:** médio. Não há vínculo `User`–`Customer` em `prisma/schema.prisma`. Aceito "por enquanto" ([09:37] Sofia).
- **Mitigação:**
    - auditoria pelo log `http_request`, que já registra `userId` (`request-logger.middleware.ts`).
- **Plano de contingência:** endurecer a autorização quando o vínculo existir (RFC Q4).

#### R9. O prazo de três sprints não comporta a revisão de segurança

- **Probabilidade:** média
- **Impacto:** alto ([09:46] Larissa/Sofia).
- **Mitigação:**
    - reservar 2 dias úteis da Sofia no fim do plano ([09:47] Larissa).
- **Plano de contingência:** o PM renegocia a data com a Atlas ([09:47] Marcos).

#### R10. Bloqueio em fila: clientes lentos atrasam a entrega para todos

- **Probabilidade:** média
- **Impacto:** alto. A meta de menos de 10s é violada para clientes saudáveis ([09:12] Diego, [09:42] Diego).
- **Mitigação** (opções em FDD-6):
    - métricas de idade do pendente mais antigo e de duração;
    - batch menor;
    - concorrência entre **webhooks diferentes**, mantendo a sequência por pedido, que conversa com a decisão adiada de escalar (RFC Q2).
- **Plano de contingência:** reduzir `WEBHOOK_WORKER_BATCH_SIZE` e `WEBHOOK_HTTP_TIMEOUT_MS` por configuração, sem deploy de código.

#### R11. Duas instâncias do worker ao mesmo tempo (sobreposição num deploy)

- **Probabilidade:** baixa
- **Impacto:** médio. Duplicatas e quebra de ordem ([09:12]–[09:13] Diego).
- **Mitigação:**
    - reivindicação atômica do lote (4.3);
    - deploy do tipo "para e depois sobe".
- **Plano de contingência:** parar uma das instâncias. As duplicatas já enviadas são cobertas pelo at-least-once ([09:24] Diego).

#### R12. SSRF: o worker faz POST para qualquer URL cadastrada

- **Probabilidade:** média
- **Impacto:** alto. Requisições a `https://localhost`, IPs internos ou de metadados da infraestrutura ([09:19] Sofia: endpoint "fora da nossa infra").
- **Mitigação:**
    - recusar, no cadastro e no envio, hosts que resolvem para endereços privados, loopback ou link-local (FDD-7, revisão da Sofia, [09:46]).
- **Plano de contingência:** desativar imediatamente o webhook suspeito com `PATCH active: false`.

---

### 11. Integração com o sistema existente

> Seção obrigatória do desafio. Descreve, arquivo por arquivo, como o módulo de webhooks se integra ao código atual.

| # | Arquivo existente | Como o módulo de webhooks se integra | Status |
|---|---|---|---|
| 1 | `src/modules/orders/order.service.ts` | Em `changeStatus`, dentro do callback de `this.prisma.$transaction(async (tx) => ...)`, logo **depois** de `tx.orderStatusHistory.create(...)` e **antes** do `findUnique` final, chamar `await publishWebhookEvent(tx, order, from, to)`. O `order` carregado no início já tem `customerId`, `orderNumber` e `totalCents`. O `tx` usa o alias `TxClient = Prisma.TransactionClient` que já existe no arquivo. Exceções propagam e desfazem tudo. A resposta não muda. `create()` não é alterado (seção 3) | Decidido [09:38]–[09:41] Bruno/Diego |
| 2 | `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts` | Base de `webhook.errors.ts`. Os 404 estendem `AppError`, porque `NotFoundError` fixa `NOT_FOUND`. Os 409 estendem `ConflictError(message, code)`. Nada muda nesses arquivos | Decidido [09:28] Bruno; classes base: consequência do código |
| 3 | `src/middlewares/error.middleware.ts` | **Sem alteração.** Os erros novos são `instanceof AppError` e já viram `{ error: { code, message, details } }` com o status certo. `ZodError` e Prisma (P2002/P2025) continuam tratados | Decidido [09:29] Bruno |
| 4 | `src/middlewares/auth.middleware.ts` | `router.use(authenticate)` nos routers do módulo, como em `order.routes.ts`. O replay usa `requireRole('ADMIN')`, como em `user.routes.ts`. `req.user.id` alimenta `replayed_by_id` e o log de auditoria | Decidido [09:36] Sofia/Larissa |
| 5 | `src/middlewares/validate.middleware.ts` | `validate({ params, body, query })` com os schemas de `webhook.schemas.ts`. `z.nativeEnum(OrderStatus)` para `events`, como em `order.schemas.ts` | Decidido [09:23] Sofia, [09:30] Larissa |
| 6 | `src/routes/index.ts` | Acrescentar `webhooks` ao tipo `Controllers` e montar `router.use('/customers/:customerId/webhooks', ...)` (com `Router({ mergeParams: true })`), `router.use('/webhooks', ...)` e `router.use('/admin/webhooks', ...)`. Não conflita com `src/modules/customers/customer.routes.ts`, cujas rotas (`/`, `/:id`) não casam com `/:id/webhooks` | Módulo decidido [09:27] Bruno; paths: proposta (seção 5) |
| 7 | `src/app.ts` | Em `buildControllers`, instanciar `WebhookRepository(prisma)`, `WebhookService` e `WebhookController`, no padrão manual dos outros módulos | Decidido [09:30] Larissa |
| 8 | `src/server.ts` | Modelo do novo `src/worker.ts` (a criar): função `bootstrap()`, handlers de `SIGINT`/`SIGTERM`, `prisma.$disconnect()` e `logger.fatal` em falha de bootstrap | Decidido [09:11] Larissa |
| 9 | `src/config/database.ts` | O worker chama `createPrismaClient()` para ter sua própria instância, com a mesma `DATABASE_URL` | Decidido [09:30] Bruno |
| 10 | `src/config/env.ts` | Acrescentar ao `envSchema` variáveis opcionais com default: `WEBHOOK_POLL_INTERVAL_MS=2000`, `WEBHOOK_HTTP_TIMEOUT_MS=10000`, `WEBHOOK_WORKER_BATCH_SIZE=10` | *Proposta, pendente de validação.* Origem: [09:09], [09:42], [09:08] Diego |
| 11 | `src/shared/logger/index.ts` | Reusar `logger` (e `logger.child` no worker). Acrescentar `*.secret` e `*.previousSecret` a `redactPaths` | Pino decidido [09:29] Bruno; redact: *proposta, pendente de validação* (RFC D4) |
| 12 | `src/middlewares/request-logger.middleware.ts` | Sem alteração. O log `http_request` (com `requestId`, `path` e `userId`) é a ponta inicial da correlação. Propagar o `req.id` até a outbox exigiria alterar a assinatura de [09:41] (FDD-5) | *Proposta, pendente de validação* |
| 13 | `src/modules/orders/order.status.ts` | Sem alteração. `OrderStatus` define os valores aceitos em `events` e os pares `from`/`to` publicados. Nenhuma transição termina em `PENDING` (contrato 2) | Consequência do código |
| 14 | `src/shared/http/response.ts` | `paginated()` na listagem (contrato 3) | *Proposta, pendente de validação* ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)) |
| 15 | `prisma/schema.prisma` e nova migration em `prisma/migrations/` | Modelos de 4.1 e relação `webhooks Webhook[]` em `Customer`. Migration aditiva, sem alterar tabelas existentes | Tabelas decididas [09:06], [09:18] Diego; esquema detalhado: proposta |
| 16 | `package.json` | Script `"worker"` (`node --env-file=.env dist/worker.js`, como `start`) e `"worker:dev"` (`tsx watch --env-file=.env src/worker.ts`, como `dev`). `tsconfig.build.json` já compila `src/` para `dist/` | Nome `npm run worker` decidido [09:11] Larissa; comandos: proposta |
| 17 | `tests/setup.ts` e `tests/helpers/factories.ts` | O `beforeEach` apaga tabelas em ordem fixa por causa das FKs. As tabelas novas precisam ser apagadas **antes** de `customer.deleteMany()`. Nova factory `createTestWebhook` | Consequência do código |

**Estrutura do módulo novo** (a criar, seguindo [09:27]–[09:28] Bruno)

```text
src/worker.ts                              # entry-point do worker (novo)
src/modules/webhooks/
  webhook.routes.ts                        # routers: customer-scoped, webhook-scoped, admin
  webhook.controller.ts
  webhook.service.ts                       # CRUD, rotação, replay
  webhook.repository.ts
  webhook.schemas.ts                       # Zod: https, events (OrderStatus), params
  webhook.errors.ts                        # classes WEBHOOK_*
  webhook.publisher.ts                     # publishWebhookEvent(tx, order, from, to)
  webhook.signer.ts                        # HMAC-SHA256
  webhook.worker.ts                        # loop de polling, envio, retry, DLQ
```

A separação entre `publisher` e `signer` é *proposta, pendente de validação*. A reunião citou apenas `webhook.worker.ts` ou `webhook.processor.ts` ([09:28] Bruno).

---

### 12. Pendências antes de codar

Cada item tem uma proposta de trabalho neste FDD. Nenhum está decidido.

| Ref. | Pendência | Proposta de trabalho | Revisor sugerido |
|---|---|---|---|
| RFC D1 | Leitura de "5 tentativas" | 1 + 5 (validada pelo responsável do projeto) | Diego |
| RFC D2 | Assinatura durante o grace period | Duas assinaturas em `X-Signature` | Sofia |
| RFC D3 | `X-Timestamp` fora do HMAC | Manter como decidido | Sofia |
| RFC D4 | Proteção e exposição da secret | `redact` e não devolver em GET | Sofia |
| RFC D5 | Onde aplicar o limite de 64KB | No worker, direto para a DLQ | Larissa, Bruno |
| RFC D6 | Granularidade da outbox | Uma linha por (evento, webhook), mesmo `event_id` | Diego, Bruno |
| RFC D7 | Linha da outbox na DLQ e replay | Manter `FAILED` e reativar a linha | Diego |
| RFC D8 | Lista fechada de "campos básicos" | Só os campos citados | Marcos, Diego |
| RFC Q3 | `customer_id` no path ou no body | Path (validado pelo responsável do projeto) | Revisores |
| FDD-1 | Erro de URL: `VALIDATION_ERROR` com detalhe ou código no topo (6.1) | Opção A (Zod) | Bruno, Sofia |
| FDD-2 | Remoção lógica ou física do webhook (contrato 5) | Lógica | Bruno |
| FDD-3 | Como o ADMIN descobre o `id` da DLQ (contrato 8) | Não especificado | Larissa |
| FDD-4 | Publicar evento na criação do pedido (e, com isso, `PENDING` em `events`) | Não especificado; `PENDING` recusado | Marcos |
| FDD-5 | Correlação por `requestId`, que exige alterar a assinatura decidida em [09:41] | Não alterar; correlacionar por `order_id` e horário | Bruno, Diego |
| FDD-6 | Bloqueio em fila no worker único e sequencial (R10) | Medir antes; opções em R10 | Diego, Larissa |
| FDD-7 | SSRF em URLs cadastradas pelo cliente (R12) | Bloquear destinos privados e internos | Sofia |
