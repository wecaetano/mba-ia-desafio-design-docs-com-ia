# ADR-007: Payload do evento gravado como snapshot na inserção da outbox, enxuto e limitado a 64KB

- **Status:** Aceito
- **Data:** Reunião técnica de quinta-feira, 09:00 ([TRANSCRICAO.md](../../TRANSCRICAO.md))
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Sofia (Segurança)
- **Relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)

## Contexto

Entre a mudança de status e a entrega efetiva podem passar segundos (polling, [ADR-002](ADR-002-worker-separado-em-polling.md)) ou horas (retry, [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)). Nesse intervalo, o pedido pode mudar de novo.

Duas perguntas ficaram em aberto até o fim da reunião:

- **O que** vai no corpo do evento ([09:43] Marcos)?
- **Quando** ele é montado: na inserção ou no envio ([09:51] Bruno)?

Também havia a preocupação com eventos anormalmente grandes ([09:23] Sofia).

## Decisão

1. **Snapshot na inserção.** O payload é **montado e gravado na outbox no momento da inserção**, dentro da transação de `changeStatus`. Não se guarda só o `order_id` para montar na hora do envio. Assim o evento reflete o estado do pedido **no instante da mudança de status** ([09:52] Larissa, [09:52] Diego, [09:52] Bruno: "snapshot. Decidido").
2. **Payload enxuto em JSON** ([09:43] Diego), com os campos:
   - `event_id` (UUID; o mesmo valor do header `X-Event-Id`, ver [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md));
   - `event_type` (`"order.status_changed"`);
   - `timestamp` (ISO 8601);
   - `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`;
   - campos básicos do pedido, como `total_cents` (a lista fechada está em aberto, QR-2).
3. **Sem itens.** O payload **não inclui `items`**. Quem precisar de detalhes consulta `GET /orders/:id` ([09:43] Diego, [09:44] Bruno).
4. **Limite de 64KB.** Um payload acima disso **não é enviado e gera erro**. Ele não é truncado ([09:23] Sofia, [09:24] Diego; registrado como requisito não funcional em [09:24] Larissa).

### Consequências lógicas das decisões

- **Origem dos campos.** Os campos listados em [09:43] (Diego) correspondem a colunas do model `Order` em `prisma/schema.prisma` (`id`, `orderNumber`, `customerId`, `totalCents`) e ao par `from`/`to` que `changeStatus` já calcula em `src/modules/orders/order.service.ts`.
- **Nomes em snake_case.** A reunião listou os campos em snake_case ([09:43] Diego), diferente do camelCase da API interna. Como é um contrato público separado, o payload segue a grafia citada.

## Questões para revisão

> Pontos que a reunião **não decidiu**. Nada aqui está aprovado.

### QR-1: Onde aplicar o limite de 64KB e o que acontece com o evento

**O que a reunião definiu:**

- limite de 64KB ([09:24] Diego);
- um evento acima do limite não é enviado e "erra", não trunca ([09:23] Sofia, [09:24] Larissa).

**O que não foi definido:** em que ponto o limite é verificado e o destino do evento rejeitado.

**Opções:**

- **A. Na inserção, dentro da transação.** O erro desfaz a mudança de status. É coerente com "se a outbox falhar de inserir, rollback" ([09:40] Bruno), mas faz um problema de notificação bloquear o pedido, o que é a preocupação de [09:04] (Bruno).
- **B. No worker, antes do envio.** O evento não é enviado e é registrado como falha permanente, por exemplo direto na DLQ e sem retries, porque a falha é determinística. O pedido não é afetado.

Com o payload enxuto, "nenhum evento nosso vai chegar perto disso" ([09:24] Diego), então a escolha tem baixo impacto prático. Revisores sugeridos: Larissa e Bruno.

### QR-2: Campos básicos do pedido além de `total_cents`

**O que a reunião definiu:** "os campos básicos da order tipo total_cents" ([09:43] Diego).

**O que não foi definido:** a lista fechada desses campos. Até haver decisão, só os campos citados nominalmente entram no contrato.

## Alternativas Consideradas

### 1. Guardar só o `order_id` e montar o payload no envio

Descartada ([09:51] Bruno levantou, [09:52] Larissa rejeitou). Se o pedido mudasse entre a inserção e o envio, o evento descreveria um estado diferente daquele que o gerou, o "caso esquisito" citado pela Larissa. Em retries de horas, isso seria frequente.

### 2. Incluir os itens do pedido no payload

Descartada ([09:43] Diego). Inflaria o payload sem necessidade, já que o cliente tem `GET /orders/:id` para detalhes.

### 3. Truncar payloads acima do limite

Descartada ([09:23] Sofia: "Eu sou a favor de erra. Se chegou nesse tamanho, tem algo errado"). Um payload truncado chegaria corrompido e com uma assinatura enganosa.

## Consequências

### Positivas

- **Fidelidade histórica.** O cliente recebe exatamente o estado da transição, mesmo em retries tardios.
- **Payload pequeno,** com envio rápido e baixo risco de atingir o limite.
- **Worker simples.** Não consulta pedidos; apenas lê, assina e envia.
- **A assinatura HMAC é calculada sobre um corpo estável,** o mesmo em todas as tentativas ([ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md)).

### Negativas

- **A outbox armazena JSON por evento,** então ocupa mais espaço que guardar só o `order_id`.
- **O snapshot pode ficar "velho".** Um retry após 12h entrega um estado que já não é o atual. O cliente precisa usar `GET /orders/:id` se quiser o estado presente.
- **O cliente precisa de uma chamada extra para obter os itens.**
- **Mudar o formato exige versionar o contrato.** O payload é público e consumido por terceiros.

### Trade-off

Trocamos **espaço em disco e a "frescura" do dado** por **fidelidade ao momento da transição e um worker sem dependência do estado atual do pedido**.

## Referências

- Transcrição: [09:04] Bruno, [09:23]–[09:24] Sofia/Diego/Larissa, [09:43]–[09:44] Marcos/Diego/Bruno, [09:51]–[09:52] Bruno/Larissa/Diego
- Código: `prisma/schema.prisma` (model `Order`), `src/modules/orders/order.service.ts` (`changeStatus`, variáveis `from`/`to`)
