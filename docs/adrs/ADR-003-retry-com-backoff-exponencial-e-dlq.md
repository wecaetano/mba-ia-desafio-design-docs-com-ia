# ADR-003: Retry com backoff exponencial (1m/5m/30m/2h/12h) e Dead Letter Queue em tabela separada

- **Status:** Aceito
- **Data:** Reunião técnica de quinta-feira, 09:00 ([TRANSCRICAO.md](../../TRANSCRICAO.md))
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM), Sofia (Segurança)
- **Relacionados:** [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)

## Contexto

O endpoint do cliente pode estar fora do ar, lento ou em manutenção. A empresa já teve cliente com duas horas de indisponibilidade em manutenção planejada ([09:16] Diego).

O worker trata como falha uma chamada que não responde em **10 segundos** ([09:42] Diego).

Precisamos de três coisas:

- uma política de reentrega que cubra indisponibilidades reais sem deixar eventos pendurados para sempre;
- um destino para os eventos que esgotarem as tentativas;
- uma forma de reprocessá-los.

## Decisão

### Política de retry

Após a primeira falha, o evento é reagendado com **backoff exponencial em 5 retries**: **1 min, 5 min, 30 min, 2 h e 12 h** ([09:17] Diego; decidido em [09:17] Larissa).

A janela total entre a primeira falha e a última tentativa é de cerca de **14h36min** (o Diego arredondou para "quase 15 horas", em [09:17]). O Marcos considerou esse prazo aceitável ([09:17]).

> **Nota de interpretação (validada pelo responsável do projeto; confirmar na revisão do RFC, item D1).** A reunião fala em "5 tentativas" ([09:15] Diego; [09:48] Larissa diz "total 5 tentativas") e lista **5 intervalos** ([09:17] Diego). Adotamos a leitura que preserva a janela de ~15h acordada: **1 envio inicial + 5 retries**, uma por intervalo. Com "5 chamadas no total", só 4 intervalos seriam usados e a janela cairia para ~2h36min, o que contradiz [09:16] e [09:17].

### Dead Letter Queue

- **Tabela separada.** Esgotados os retries, o evento é movido para a tabela **`webhook_dead_letter`**, com payload, motivo da falha e timestamp ([09:15] Diego, [09:18] Diego).
- **Replay manual.** O reprocessamento é feito por um endpoint admin, **`POST /admin/webhooks/dead-letter/:id/replay`**, que recoloca o evento na outbox como pendente ([09:18] Diego, [09:35] Diego).
- **Só ADMIN.** O replay exige role **ADMIN**, usando o `requireRole` existente em `src/middlewares/auth.middleware.ts` ([09:36] Sofia, [09:36] Larissa).
- **Auditoria.** O replay registra em log quem o executou ([09:36] Sofia).

## Questões para revisão

> Pontos que a reunião **não decidiu**. Nada aqui está aprovado.

### QR-1: O que acontece com a linha da outbox quando o evento vai para a DLQ

**O que a reunião definiu:**

- existe um status "falhou" na outbox ([09:08] Diego);
- esgotadas as tentativas, o evento "move pra DLQ" ([09:15] Diego);
- a DLQ é uma tabela separada para deixar mais limpa a leitura da outbox ([09:18] Diego).

**O que não foi definido:** o destino da linha original.

**Opções:**

- **A.** Manter a linha na outbox com status `FAILED`, referenciada pela DLQ. O worker só lê pendentes.
- **B.** Remover a linha da outbox e mantê-la só na DLQ. Nesse caso, o status "falhou" de [09:08] precisa de outro significado, por exemplo "tentativa falhou, aguardando retry".

### QR-2: Como o replay "recoloca na outbox como pendente"

**O que a reunião definiu:** o replay recoloca o evento na outbox como pendente ([09:18] Diego).

**O que não foi definido:** se a linha original é reativada ou se uma linha nova é criada, e se o contador de tentativas recomeça.

**Opções:**

- **A.** Reativar a linha original, zerando as tentativas.
- **B.** Inserir uma linha nova com o mesmo payload.

**Consequência lógica, válida nas duas opções:** o `event_id` se mantém, porque o evento continua sendo o mesmo e o identificador é "único por evento" ([09:25] Diego).

Revisores sugeridos: Diego e Bruno.

## Alternativas Consideradas

### 1. Retry indefinido com backoff

Descartada ([09:15] Diego). Um evento ficaria pendurado para sempre se o cliente desaparecesse.

### 2. Apenas 3 tentativas

Descartada ([09:16] Bruno propôs, [09:16] Diego rejeitou). Três tentativas em cerca de 30 minutos matariam o evento durante uma indisponibilidade matinal comum ou uma manutenção planejada de duas horas.

### 3. DLQ como status `failed` na própria outbox

Considerada e preterida ([09:17] Larissa levantou a questão, [09:18] Diego). Uma tabela separada deixa mais limpa a leitura da outbox principal e serve como evidência para debug e reprocessamento.

## Consequências

### Positivas

- **Cobre indisponibilidades de até ~15h**, incluindo manutenções planejadas.
- **Nenhum evento fica pendurado indefinidamente.** Todo evento termina em `DELIVERED` ou na DLQ.
- **A DLQ preserva payload e motivo,** o que permite diagnóstico e replay sem mexer no banco manualmente.
- **Replay restrito a ADMIN e auditado** ([09:36] Sofia).

### Negativas

- **Um evento pode chegar até ~15h atrasado** antes de ir para a DLQ.
- **O retry quebra a ordenação por pedido** (consequência lógica, não discutida na reunião). A ordenação vale por `order_id` porque o worker único processa por `created_at` ([09:12] Diego). Com retry agendado ([09:15] Diego), se o evento A de um pedido falhar e for reagendado, o evento B do mesmo pedido, criado depois, pode ser entregue antes do retry de A. A garantia do [ADR-002](ADR-002-worker-separado-em-polling.md) vale, portanto, só para entregas sem falha. O payload carrega `from_status`, `to_status` e `timestamp` ([09:43] Diego), o que permite ao cliente reconhecer eventos fora de ordem.
- **O reprocessamento é manual.** Depende de um ADMIN agir.
- **Mais uma tabela para modelar e manter.**

### Trade-off

Trocamos a **garantia de entrega eventual ilimitada** por um **limite claro de ~15h** com evidência persistida. E aceitamos que a **ordenação por pedido não é garantida quando há retry**.

## Referências

- Transcrição: [09:14]–[09:18] Larissa/Diego/Bruno/Marcos, [09:35]–[09:36] Diego/Larissa/Sofia, [09:42] Diego, [09:48] Larissa
- Código: `src/middlewares/auth.middleware.ts` (`requireRole`)
