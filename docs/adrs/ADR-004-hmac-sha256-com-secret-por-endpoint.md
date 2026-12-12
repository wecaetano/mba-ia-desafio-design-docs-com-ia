# ADR-004: Autenticação das entregas com HMAC-SHA256 e secret única por endpoint, com rotação e grace period de 24h

- **Status:** Aceito
- **Data:** Reunião técnica de quinta-feira, 09:00 ([TRANSCRICAO.md](../../TRANSCRICAO.md))
- **Decisores:** Sofia (Segurança), Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **Relacionados:** [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md), [ADR-007](ADR-007-payload-snapshot-na-insercao.md)

## Contexto

Os webhooks vão enviar dados de pedidos para endpoints fora da nossa infraestrutura. O cliente precisa conseguir verificar duas coisas: que a requisição veio da plataforma e que o payload não foi adulterado no caminho ([09:19] Sofia).

Clientes já vazaram secrets em logs da própria aplicação ([09:22] Diego). Por isso, o desenho precisa limitar o impacto de um vazamento e permitir trocar a secret sem downtime.

## Decisão

1. **Assinatura.** Cada entrega é assinada com **HMAC-SHA256 sobre o corpo do request**. A assinatura vai no header **`X-Signature`** ([09:20] Sofia; decidido em [09:22] Sofia).
2. **Secret por endpoint.** Cada endpoint de webhook cadastrado tem uma **secret única**. Não existe secret global da plataforma ([09:21] Sofia).
3. **Armazenamento.** A configuração do webhook guarda `url`, `secret`, `customer_id` e o estado ativo ([09:21] Bruno, [09:21] Sofia).
4. **Geração.** A secret é **gerada pela plataforma e devolvida na criação** do webhook ([09:31] Marcos).
5. **Rotação.** Um endpoint da API permite ao cliente pedir uma nova secret. Depois da rotação, a secret anterior **continua válida por 24h em paralelo** e só então expira ([09:21] Sofia, [09:22] Sofia).
6. **TLS obrigatório.** A URL do webhook precisa ser `https`. URL `http` é recusada com erro de validação no schema Zod ([09:23] Sofia).

### Consequência lógica das decisões

- **A secret precisa ficar armazenada de forma recuperável.** O HMAC é calculado com a secret compartilhada ([09:20] Sofia), e ela fica guardada na configuração do webhook ([09:21] Sofia). Logo, o worker precisa do valor original para assinar, e a secret não pode ser guardada como hash irreversível, como acontece com `passwordHash` em `prisma/schema.prisma`.

## Questões para revisão

> Pontos que a reunião **não decidiu**. Nada aqui está aprovado. O fórum é a revisão de segurança da Sofia, com pelo menos dois dias úteis antes do deploy ([09:46] Sofia).

### QR-1: Mecanismo do grace period de 24h numa entrega outbound

**O que a reunião definiu:** na rotação, a secret antiga "fica válida por 24 horas em paralelo" ([09:21] Sofia).

**O que não foi definido:** como o worker assina durante essas 24h.

**Opções:**

- **A.** Enviar as duas assinaturas em `X-Signature`, uma com a secret nova e outra com a antiga. O cliente valida com qualquer uma.
- **B.** Continuar assinando só com a secret antiga até o fim do grace period e então passar para a nova. O cliente precisa aceitar as duas durante a janela.

### QR-2: Proteção e exposição da secret

**O que a reunião definiu:**

- a secret é gerada pela plataforma e devolvida na criação ([09:31] Marcos);
- já houve vazamento de secret em log de cliente ([09:22] Diego).

**O que não foi definido:** a proteção em repouso e onde a secret pode aparecer depois da criação.

**Propostas, pendentes de validação:**

- incluir o campo da secret no `redact` do Pino em `src/shared/logger/index.ts`, ao lado de `*.password`, `*.passwordHash` e `*.token`;
- não devolver a secret em leituras (GET), só na criação e na rotação;
- avaliar criptografia em repouso, que hoje não existe no projeto.

### QR-3: Cobertura do `X-Timestamp` pela assinatura

**Consequência lógica:** como o HMAC é "sobre o corpo do request" ([09:22] Sofia), o `X-Timestamp` ([09:44] Diego) não fica coberto.

**Opções:**

- **A.** Manter como decidido.
- **B.** Incluir o timestamp na base assinada. Isso alteraria a decisão de [09:22].

## Alternativas Consideradas

### 1. Secret global da plataforma

Descartada ([09:21] Sofia: "Senão se vaza uma, vaza tudo"). Um único vazamento comprometeria todos os clientes, e a rotação afetaria todos ao mesmo tempo.

### 2. Confiar apenas no TLS, sem assinatura

Alternativa plausível, não adotada. O TLS protege o transporte, mas não prova para o cliente que a origem é a plataforma. Qualquer um que conheça a URL do webhook poderia enviar eventos falsos. A Sofia tratou a validação de origem e integridade como requisito ([09:19]). O TLS fica como camada adicional obrigatória ([09:23]).

### 3. Rotação com corte imediato da secret antiga

Implicitamente descartada ([09:21] Sofia). Obrigaria o cliente a trocar a secret em todos os sistemas no mesmo instante, com risco de rejeitar entregas legítimas. Daí o grace period de 24h.

## Consequências

### Positivas

- **O cliente verifica origem e integridade** com uma biblioteca padrão; "todo cliente sério tem biblioteca pra isso" ([09:20] Sofia).
- **Vazamento com raio limitado.** Uma secret vazada compromete um único endpoint.
- **Rotação sem downtime,** graças ao grace period ([09:21] Sofia).

### Negativas

- **A secret precisa ser armazenada de forma recuperável,** o que eleva a sensibilidade da tabela de configuração.
- **A rotação acrescenta estado.** É preciso guardar a secret anterior e o momento em que ela expira para cumprir as 24h ([09:21] Sofia). O mecanismo de assinatura nesse período está em aberto (QR-1).
- **O `X-Timestamp` não é coberto pela assinatura** (consequência lógica). A assinatura é sobre o corpo ([09:22] Sofia) e o header serve para o cliente "detectar replay attack se quiser" ([09:44] Diego). Como o corpo inclui o `timestamp` do evento ([09:43] Diego), parte dessa informação já fica protegida, mas o timestamp do envio não (QR-3).
- **Exige revisão de segurança antes do deploy:** pelo menos dois dias úteis para HMAC e geração de secret ([09:46] Sofia).

### Trade-off

Ganhamos **autenticidade verificável e isolamento de vazamentos por cliente** ao custo de **mais estado sensível no banco e complexidade de rotação**.

## Referências

- Transcrição: [09:19]–[09:23] Sofia/Bruno/Diego, [09:31] Marcos, [09:44] Diego/Sofia, [09:46] Sofia
- Código: `src/shared/logger/index.ts` (`redactPaths`), `prisma/schema.prisma` (`passwordHash` como contraponto)
