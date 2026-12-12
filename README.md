# Da Reunião ao Documento: Design Docs do Sistema de Webhooks

Pacote de design docs do **Sistema de Webhooks de Notificação de Pedidos**, produzido com IA a partir da transcrição de uma reunião técnica ([TRANSCRICAO.md](TRANSCRICAO.md)) e do código de um Order Management System (OMS).

O enunciado original está no [repositório base do desafio](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

Uma empresa que opera um OMS decidiu, numa reunião de cerca de 55 minutos, como construir notificações por webhook para clientes B2B. Nada foi registrado além da transcrição. A tarefa foi transformar essa conversa em documentação acionável: PRD, RFC, FDD, ADRs e um tracker de rastreabilidade, sem alterar nenhum arquivo da aplicação.

A parte difícil não foi gerar texto, e sim **controlar o que a IA escreve**. A reunião tem decisões fechadas, ideias descartadas, pontos adiados e lacunas que ninguém percebeu. Todo requisito, decisão ou restrição precisava apontar para uma fala (`[hh:mm] Nome`) ou para um arquivo real do código. O que a reunião não decidiu precisava aparecer como questão em aberto, e não como fato.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
|---|---|
| **Claude Code** (extensão do VS Code, modelo Claude Opus 5.5) | Ferramenta principal: leu o código e a transcrição, gerou os documentos, fez revisões críticas e escreveu os scripts de verificação |
| **Prompt de FDD do curso** ([Prompt para geração de um FDD](https://devfullcycle.notion.site/Prompt-para-gera-o-de-um-FDD-29f1423c03888050adf3f00cf08646f2)) | Esqueleto de seções do FDD: contratos, invariantes, dashboards, riscos com plano de contingência |
| **Prompt de entrevista de PRD do curso** ([Prompt de Entrevista para Gerar PRD](https://devfullcycle.notion.site/Prompt-de-Entrevista-para-Gerar-PRD-para-desenvolvimento-de-Feature-2971423c038880f9bd94f3b46de9dd56)) | Esqueleto do PRD: requisitos com fluxo, exceções, erros e prioridade; requisitos não funcionais por categoria; arquitetura |
| **Scripts Python gerados com a IA** | Verificação automática: citações contra a transcrição, caminhos contra o repositório, links, e geração do tracker com validação |

## Workflow adotado

Meu papel foi o de maestro: definir a ordem, tomar as decisões que a reunião deixou ambíguas, apontar os erros e mandar corrigir.

1. **Contextualização, sem gerar documentos.** A IA leu o enunciado, a transcrição e o código. Ela devolveu um mapa das decisões com timestamps, do que fica fora de escopo, dos pontos de integração e das armadilhas, como a ambiguidade de "5 tentativas" e o `customer_id` que não vem do JWT.
2. **Decisões minhas antes de escrever.** Escolhi a leitura "1 envio + 5 retries", a quantidade de ADRs (7) e, mais tarde, o `customer_id` no path da URL.
3. **ADRs primeiro**, como esqueleto das decisões.
4. **RFC** em cima dos ADRs, só no nível de arquitetura.
5. **FDD**, com uma conferência prévia do código que a integração toca.
6. **PRD** por último entre os grandes documentos, como consolidação.
7. **Tracker** gerado por script, que se recusa a gravar o arquivo se uma linha citar uma fala ou um arquivo inexistente.
8. **Alinhamento com o curso:** reestruturação do FDD e do PRD nos esqueletos dos prompts do professor.
9. **README** no fim, a partir de um log do processo mantido durante todo o trabalho.

A cada documento, o ciclo foi o mesmo: gerar, rodar a verificação automática, ler criticamente, corrigir e registrar no log.

## Prompts customizados

### 1. Contextualização antes de gerar

Enviado junto com o enunciado completo. O objetivo era entender o problema antes de produzir qualquer documento.

```text
Preciso fazer esse desafio e quero que vc entenda o que precisa ser feito
```

### 2. Correção de invenção (o prompt que mais mudou o resultado)

Escrito depois de perceber que os ADRs e o RFC apresentavam como decididas coisas que ninguém decidiu na reunião.

```text
Antes de seguir para o FDD, quero corrigir um risco de "invenção" nos documentos já
produzidos. O enunciado proíbe requisitos, decisões ou restrições sem origem
identificável. Aplique o seguinte:

1. Classifique cada "detalhamento derivado" dos ADRs e do RFC em duas categorias:
   a) Consequência lógica de uma decisão tomada na reunião (ex.: retry quebra a
      ordenação por pedido; a secret não pode ser hash; o X-Timestamp não é coberto
      pelo HMAC). Mantenha essas como estão, sempre citando a fala que originou a decisão.
   b) Escolha de desenho que a reunião NÃO fez (ex.: assinatura dupla no grace period
      de 24h; limite de 64KB aplicado no worker com envio direto para a DLQ; uma linha
      de outbox por webhook inscrito com o mesmo event_id). Rebaixe essas de "Decisão"
      para "Questão para revisão": escreva "a reunião definiu X [timestamp]; o mecanismo
      não foi definido; opções: A ou B". Nada da categoria (b) pode aparecer como decidido.

2. Atualize a seção "Questões em aberto" do RFC: deixe explícito quais itens vieram da
   reunião e quais são questões derivadas da formalização, incluindo as escolhas de
   desenho rebaixadas no passo 1.

3. use path (ou body), marcado como proposta validada pelo responsável do projeto

4. No FDD (e depois no TRACKER), todo detalhe que a reunião não definiu deve ter o
   rótulo "proposta, pendente de validação" e ser rastreado à fala que originou a regra.
   No TRACKER, use Tipo = "Questão em aberto" ou "Premissa derivada", nunca "Decisão".

5. Rode de novo o script de verificação (check_docs.py) nos arquivos alterados e mostre
   a lista de mudanças por arquivo.

6. Registre no log do processo (fora do repo) como iteração: "a IA tomou decisões de
   desenho que a reunião não tomou; corrigi rebaixando-as para questões em aberto e
   rotulando propostas como pendentes".
```

### 3. Prompts do curso, adaptados ao contexto

Os prompts de FDD e de PRD do curso conduzem uma **entrevista**, uma pergunta por vez. Aqui, a transcrição já trazia as respostas, então usei a parte de saída deles ("Esqueleto de FDD" e "Esqueleto de PRD") como régua de formato. Trecho do prompt de FDD:

```text
O FDD final deve ser renderizado exatamente no formato definido em
"Esqueleto de FDD (modelo de saída)", em português.
[...]
- Não invente detalhes técnicos sem rotular como hipótese.
- Não use travessões "—".
[...]
- Para cada contrato público, forneça exemplos mínimos e semântica de campos/headers.
- Em "Observabilidade", especifique métricas, logs e tracing que validam o
  comportamento da feature.
```

Trecho do prompt de PRD:

```text
O PRD final deve ser renderizado exatamente no formato definido em
"Esqueleto de PRD (modelo de saída)", em português.
[...]
- Se algo estiver em dúvida, marque como hipótese.
[...]
- Requisitos funcionais com fluxo principal, variações, erros previstos e prioridade.
- Riscos com probabilidade, impacto, mitigação e plano de contingência.
```

Adaptações feitas para o desafio:

- "hipótese" virou "proposta, pendente de validação" no FDD, sempre com a fala de origem;
- o FDD ganhou a seção 11 (Integração com o sistema existente), obrigatória no desafio, e a 12 (Pendências);
- no PRD, os títulos combinam os nomes do curso e os do desafio, como "Objetivos e métricas de sucesso".

## Iterações e ajustes

Foram **12 iterações registradas** depois da contextualização. As que mais mudaram o resultado:

1. **A IA tomou decisões que a reunião não tomou.**
   - *O que estava errado:* os ADRs traziam como decisão a assinatura dupla no grace period, o limite de 64KB checado no worker e uma linha de outbox por webhook. Nada disso foi dito na reunião.
   - *Correção:* com o prompt 2, cada item virou consequência lógica, com fala de origem, ou "Questão para revisão", com opções A e B. A varredura achou mais dois casos além dos que eu tinha listado.

2. **O FDD passava na verificação automática, mas tinha falhas de desenho.** Pedi uma revisão crítica ("revise o fdd"), que encontrou 13 problemas. Os principais:
   - **bloqueio em fila:** worker único mais timeout de 10s fazem um cliente lento atrasar todos, e a meta de menos de 10s só vale com o worker livre;
   - **contradição com uma decisão:** o FDD gravava o `requestId` na outbox, mas a função `publishWebhookEvent(tx, order, from, to)`, decidida às [09:41], não recebe esse dado;
   - **SSRF:** o worker faria POST para qualquer URL cadastrada, inclusive endereços internos, sem nenhum registro desse risco.

3. **Citações que existiam, mas não sustentavam o item.** O script confirma que a fala existe, não que ela prova o que está escrito.
   - Duas linhas do tracker apontavam a fala errada. Uma citava a pergunta do Diego em vez da decisão do Bruno, ambas às [09:34].
   - Uma citação do PRD apontava para o minuto errado; o script pegou.
   - Na revisão final, quatro afirmações iam além da fala citada, como atribuir ao Diego uma decisão sobre cache que ele não tomou.

4. **O código contradizia o que parecia óbvio.**
   - O `NotFoundError` do projeto fixa o código `NOT_FOUND`, então `WEBHOOK_NOT_FOUND` precisa estender `AppError`.
   - O middleware `validate()` transforma todo erro de Zod em `VALIDATION_ERROR`. Isso cria uma tensão entre a fala da Sofia ([09:23], HTTPS validado no Zod) e a do Bruno ([09:28], código `WEBHOOK_INVALID_URL`). As duas opções foram documentadas, sem escolher uma às escondidas.

5. **Formato do curso.** Comparados com os prompts do professor, o FDD não tinha invariantes nem plano de contingência, e o PRD não tinha fluxo, erros e prioridade por requisito. Os dois foram reestruturados. O que o template pedia e a reunião não deu, como as prioridades dos requisitos, ficou marcado como hipótese. A meta de disponibilidade sugerida pelo template foi retirada, porque nenhuma fala da reunião a sustentava.

**Lição principal:** a verificação automática pega alucinação de fonte; só a leitura crítica pega alucinação de lógica. Foram necessárias as duas.

## Como navegar a entrega

Ordem sugerida de leitura:

| # | Documento | O que responde |
|---|---|---|
| 1 | [docs/PRD.md](docs/PRD.md) | Por que e o quê: problema, escopo, requisitos, métricas |
| 2 | [docs/RFC.md](docs/RFC.md) | Como pretendemos resolver e o que ainda está em aberto |
| 3 | [docs/adrs/](docs/adrs/README.md) | Por que cada decisão foi tomada (7 ADRs, com índice) |
| 4 | [docs/FDD.md](docs/FDD.md) | Como construir: fluxos, contratos, erros, integração com o código |
| 5 | [docs/TRACKER.md](docs/TRACKER.md) | De onde veio cada item (transcrição ou código) |

ADRs:

- [ADR-001](docs/adrs/ADR-001-outbox-no-mysql.md): Outbox no MySQL
- [ADR-002](docs/adrs/ADR-002-worker-separado-em-polling.md): worker separado em polling
- [ADR-003](docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md): retry com backoff e DLQ
- [ADR-004](docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md): HMAC-SHA256 com secret por endpoint
- [ADR-005](docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md): at-least-once com `X-Event-Id`
- [ADR-006](docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md): reuso dos padrões do projeto
- [ADR-007](docs/adrs/ADR-007-payload-snapshot-na-insercao.md): payload como snapshot na inserção

Extras, no formato dos prompts do curso: [docs/PRD.json](docs/PRD.json) e [docs/FDD.json](docs/FDD.json).

**Como ler os rótulos.** "Decidido [hh:mm] Nome" foi fechado na reunião. "Proposta" ou "hipótese, pendente de validação" é um detalhe necessário para codar que a reunião não definiu. Todos esses pontos estão reunidos no [RFC §5](docs/RFC.md) e na seção 12 do [FDD](docs/FDD.md).

O código da aplicação (`src/`, `prisma/`, `tests/`) e a [TRANSCRICAO.md](TRANSCRICAO.md) não foram alterados.
