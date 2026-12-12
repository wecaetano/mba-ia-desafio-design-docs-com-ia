# Architectural Decision Records

Este diretório guarda os ADRs (Architectural Decision Records) da feature **Sistema de Webhooks de Notificação de Pedidos**. Cada decisão arquitetural fica num arquivo individual, no formato MADR. O nome segue o padrão `ADR-NNN-titulo-em-kebab-case.md`.

Todos os ADRs foram tomados na reunião técnica registrada em [TRANSCRICAO.md](../../TRANSCRICAO.md). A proposta consolidada está no [RFC](../RFC.md) e o detalhamento de implementação, no [FDD](../FDD.md).

| ADR | Decisão | Status |
|---|---|---|
| [ADR-001](ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL, na mesma transação de `changeStatus` | Aceito |
| [ADR-002](ADR-002-worker-separado-em-polling.md) | Worker em processo separado, com polling de 2s | Aceito |
| [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md) | Retry com backoff 1m/5m/30m/2h/12h e DLQ em tabela separada | Aceito |
| [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h | Aceito |
| [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com deduplicação via `X-Event-Id` | Aceito |
| [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões existentes do projeto | Aceito |
| [ADR-007](ADR-007-payload-snapshot-na-insercao.md) | Payload gravado como snapshot na inserção, enxuto e limitado a 64KB | Aceito |
