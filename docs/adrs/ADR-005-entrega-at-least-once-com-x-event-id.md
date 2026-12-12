# ADR-005: Garantia de entrega at-least-once com deduplicação pelo cliente via `X-Event-Id`

- **Status:** Aceito
- **Data:** Reunião técnica de quinta-feira, 09:00 ([TRANSCRICAO.md](../../TRANSCRICAO.md))
- **Decisores:** Diego (Plataforma), Larissa (Tech Lead), Sofia (Segurança), Bruno (Pedidos), Marcos (PM)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)

## Contexto

Com outbox, worker e retry ([ADR-001](ADR-001-outbox-no-mysql.md) a [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)), há situações em que o mesmo evento pode chegar mais de uma vez ao cliente:

- o cliente processa a requisição, mas responde depois do timeout de 10s ([09:42] Diego), e o worker agenda um retry;
- o worker cai depois de enviar e antes de marcar a linha como entregue;
- um ADMIN reprocessa um evento da DLQ que, na verdade, tinha chegado ao cliente.

Era preciso decidir qual garantia de entrega assumir e como o cliente reconhece duplicatas.

## Decisão

1. **At-least-once.** A plataforma garante que cada evento é entregue **pelo menos uma vez**, e o cliente pode recebê-lo mais de uma vez ([09:24] Diego; decidido em [09:26] Larissa).
2. **Identificador de deduplicação.** Toda entrega leva o header **`X-Event-Id`** com um **UUID gerado quando o evento entra na outbox**, único por evento ([09:25] Diego). O cliente deduplica por esse valor do lado dele.
3. **Estabilidade do identificador** (consequência lógica). O UUID é gerado quando o evento entra na outbox e é "único por evento" ([09:25] Diego). Logo, é o mesmo em todas as tentativas de um mesmo evento: envio inicial, retries e replay da DLQ. Sem isso, a deduplicação pelo cliente não funcionaria.
4. **Comunicação.** A garantia e a forma de deduplicar são documentadas com destaque no portal do desenvolvedor ([09:26] Marcos).

## Questões para revisão

> Pontos que a reunião **não decidiu**. Nada aqui está aprovado.

### QR-1: `X-Event-Id` quando vários webhooks do mesmo customer recebem o mesmo evento

**O que a reunião definiu:**

- o `event_id` é "único por evento" ([09:25] Diego);
- o `X-Webhook-Id` existe para "cliente que tem vários" cadastros saber qual deles gerou o envio ([09:44] Sofia).

**O que não foi definido:** se dois webhooks do mesmo customer recebem o mesmo `X-Event-Id` para a mesma mudança de status.

**Opções:**

- **A.** Mesmo `event_id` para todos os webhooks. O cliente deduplica pelo par (`X-Event-Id`, `X-Webhook-Id`).
- **B.** Um `event_id` por entrega a cada webhook.

Depende da granularidade da outbox ([ADR-001](ADR-001-outbox-no-mysql.md), QR-1).

## Alternativas Consideradas

### 1. Exactly-once

Descartada ([09:25] Diego). Exigiria coordenação dos dois lados, como confirmação ou transação distribuída, e é muito mais complexa. At-least-once com `event_id` "resolve 99% dos casos".

### 2. At-most-once (enviar uma vez, sem retry)

Alternativa plausível, não adotada. Seria incompatível com a política de retry do [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md) e com o requisito de não perder notificação quando o cliente fica indisponível ([09:14]–[09:17]).

## Consequências

### Positivas

- **Modelo simples e padrão de mercado,** com precedente citado em Stripe e GitHub ([09:25] Diego).
- **Combina naturalmente com outbox e retry:** na dúvida, reenvia.
- **Nenhum evento commitado se perde** por falha transitória.

### Negativas

- **Transfere ao cliente a responsabilidade pela idempotência** ([09:25] Sofia: "Isso joga responsabilidade pro cliente"). Um cliente que não deduplicar pode processar a mesma mudança de status duas vezes.
- **Depende de documentação clara para os integradores** ([09:26] Marcos).

### Trade-off

Aceitamos **duplicatas ocasionais e responsabilidade de dedup no cliente** em troca de **simplicidade e de nunca perder um evento commitado**.

## Referências

- Transcrição: [09:24]–[09:26] Diego/Bruno/Sofia/Marcos/Larissa, [09:42] Diego, [09:44] Sofia, [09:52] Larissa/Diego/Bruno
