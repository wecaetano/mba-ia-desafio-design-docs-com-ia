# ADR-006: Reuso máximo dos padrões existentes do projeto no módulo de webhooks

- **Status:** Aceito
- **Data:** Reunião técnica de quinta-feira, 09:00 ([TRANSCRICAO.md](../../TRANSCRICAO.md))
- **Decisores:** Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma), Sofia (Segurança)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)

## Contexto

A codebase do OMS já tem convenções claras e consistentes:

- **Módulos por domínio** em `src/modules/<domínio>/`, com `*.controller.ts`, `*.service.ts`, `*.repository.ts`, `*.routes.ts` e `*.schemas.ts`. Exemplos: `src/modules/orders/`, `src/modules/customers/`, `src/modules/products/`.
- **Erros de domínio** que estendem `AppError` (`src/shared/errors/app-error.ts`) por meio das classes de `src/shared/errors/http-errors.ts`. Cada um tem um código em `UPPER_SNAKE_CASE`, como `INSUFFICIENT_STOCK` e `INVALID_STATUS_TRANSITION`.
- **Tratamento centralizado de erros** em `src/middlewares/error.middleware.ts`. Ele converte `AppError`, `ZodError` e `Prisma.PrismaClientKnownRequestError` (P2002/P2025) no envelope `{ error: { code, message, details? } }`.
- **Validação com Zod** via `validate({ body, query, params })` em `src/middlewares/validate.middleware.ts`.
- **Autenticação** via `authenticate` e autorização via `requireRole(...)` em `src/middlewares/auth.middleware.ts`.
- **Logging estruturado com Pino** em `src/shared/logger/index.ts`, com `redact` de campos sensíveis. O `requestId` é propagado por `src/middlewares/request-logger.middleware.ts`.
- **Composição manual de dependências** em `buildControllers` (`src/app.ts`) e **registro de rotas** em `buildApiRouter` (`src/routes/index.ts`), sob o prefixo `/api/v1`.
- **IDs UUID** em todos os models (`@id @default(uuid()) @db.Char(36)` em `prisma/schema.prisma`).
- **Paginação** padronizada por `paginated()` em `src/shared/http/response.ts`.

O time é pequeno ([09:07] Diego) e a feature precisa sair em três sprints ([09:46] Larissa). Introduzir novas bibliotecas ou estilos aumentaria o custo de revisão e manutenção.

## Decisão

O módulo de webhooks segue **exatamente os padrões existentes**, sem dependências novas de infraestrutura ([09:30] Larissa: "reuso máximo do que já existe").

1. **Estrutura.** O módulo novo fica em **`src/modules/webhooks/`** (a criar), com controller, service, repository, routes e schemas, igual aos outros domínios ([09:27] Bruno). A lógica do worker também fica no módulo, em `webhook.worker.ts` ou `webhook.processor.ts` ([09:28] Bruno).
2. **Erros.** As novas classes estendem `AppError` e as classes de `http-errors.ts` (`NotFoundError`, `ValidationError`, `ConflictError`, `UnprocessableEntityError`). Todos os códigos do módulo usam o **prefixo `WEBHOOK_`**, por exemplo `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` ([09:28] Bruno, [09:29] Larissa). O `error.middleware.ts` passa a tratá-los **sem alteração** ([09:29] Bruno).
3. **Logging.** Usa o **Pino** que já existe (`logger` de `src/shared/logger/index.ts`). Nenhuma biblioteca nova de log ([09:29] Bruno).
4. **Validação.** Schemas Zod em `webhook.schemas.ts`, aplicados com `validate(...)`, seguindo o modelo de `src/modules/orders/order.schemas.ts`. Isso inclui a regra de URL `https` ([09:23] Sofia).
5. **Autorização.** As rotas usam `authenticate`. O replay da DLQ exige `requireRole('ADMIN')`, reaproveitando o middleware existente ([09:36] Larissa). O CRUD de configuração aceita qualquer role autenticada ([09:37] Sofia).
6. **Integração com pedidos.** Por uma **função** `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o `Prisma.TransactionClient` (alias `TxClient` em `order.service.ts`). Não se injeta um repository inteiro no `OrderService` ([09:41] Bruno, [09:41] Diego).
7. **Banco.** O worker usa a mesma `DATABASE_URL`, com PrismaClient próprio criado por `createPrismaClient()` de `src/config/database.ts` ([09:30] Bruno).
8. **IDs.** UUID em todas as novas tabelas ([09:51] Larissa: "Tudo é uuid").

## Alternativas Consideradas

### 1. Injetar um `WebhookRepository` completo no `OrderService`

Considerada e preterida ([09:41] Bruno, [09:41] Diego). Aumentaria o acoplamento do domínio de pedidos com o de webhooks. Uma função pura que recebe o `tx` resolve com uma superfície mínima.

### 2. Introduzir ferramentas próprias para o módulo (outro logger, outro formato de erro)

Descartada ([09:29] Bruno: "Não vamos botar nada novo"). Criaria dois estilos na mesma codebase e exigiria mudar o error middleware.

### 3. Compartilhar a instância de PrismaClient entre API e worker

Inviável ([09:30] Bruno). PrismaClient é por processo e o worker é outro processo Node, conforme o [ADR-002](ADR-002-worker-separado-em-polling.md).

## Consequências

### Positivas

- **Curva de aprendizado e revisão mínimas.** Quem conhece um módulo conhece o de webhooks.
- **Respostas de erro idênticas ao resto da API,** com o mesmo envelope e códigos padronizados.
- **Nenhuma dependência nova** para auditar ou atualizar.
- **Acoplamento mínimo com pedidos,** por uma única função transacional.

### Negativas

- **O módulo herda as limitações dos padrões atuais.** Não existe vínculo entre `User` e `Customer` em `prisma/schema.prisma`, então nada no código impede um usuário autenticado de gerenciar webhooks de outro customer. Isso foi aceito "por enquanto" ([09:37] Sofia).
- **`OrderService` passa a importar uma função do módulo de webhooks:** uma dependência nova entre domínios.
- **O padrão de composição manual em `src/app.ts`** exige registrar à mão o controller e o router novos.

### Trade-off

Abrimos mão de otimizar o módulo isoladamente em troca de **consistência com a base existente e menor custo de manutenção** para um time pequeno.

## Referências

- Transcrição: [09:07] Diego, [09:23] Sofia, [09:27]–[09:30] Bruno/Diego/Larissa, [09:36]–[09:37] Larissa/Sofia, [09:41] Bruno/Diego, [09:46] Larissa, [09:51] Larissa
- Código: `src/modules/orders/order.service.ts`, `src/modules/orders/order.schemas.ts`, `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/validate.middleware.ts`, `src/middlewares/auth.middleware.ts`, `src/middlewares/request-logger.middleware.ts`, `src/shared/logger/index.ts`, `src/config/database.ts`, `src/app.ts`, `src/routes/index.ts`, `src/shared/http/response.ts`, `prisma/schema.prisma`
