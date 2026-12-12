### PRD: Order Management System (OMS) Sistema de Webhooks de Notificação de Pedidos

Versão: 1.0  
Data: após a reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data do calendário)  
Responsável: Marcos (PM)

Documentos relacionados: [RFC](RFC.md) (proposta técnica) · [FDD](FDD.md) (implementação) · [ADRs](adrs/README.md) (decisões) · [Tracker](TRACKER.md) (rastreabilidade) · fonte: [TRANSCRICAO.md](../TRANSCRICAO.md)

> **Convenções**
> - Tudo o que a reunião não definiu leva o rótulo ***hipótese, pendente de validação***, com a fala que originou a regra.
> - **As prioridades de problemas e de requisitos são hipótese.** A reunião não as classificou; foram atribuídas pelo responsável do PRD a partir do que os clientes pediram ([09:00] Marcos) e do plano de sprints ([09:46] Larissa).

---

### Resumo e contexto da feature

O OMS vai **notificar automaticamente os clientes B2B, por webhook HTTPS assinado, sempre que o status de um pedido mudar**.

- **Situação atual:** os clientes descobrem as mudanças fazendo polling periódico em `GET /orders`, o que deixa a integração lenta e cara ([09:00] Marcos). A plataforma não tem nenhum mecanismo de notificação externa, eventos ou filas (`package.json`, `src/`).
- **Ciclo de vida do pedido:** já existe e é controlado por uma máquina de estados (`src/modules/orders/order.status.ts`): `PENDING`, `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED` e `CANCELLED`.
- **Direção das notificações:** só de saída, da plataforma para o cliente ([09:02] Marcos, [09:03] Sofia).
- **Expectativa de "tempo real":** chegar em menos de 10 segundos ([09:02] Marcos).

---

### Contexto e problema

#### Público-alvo e cenários de uso

Público-alvo
- **Clientes B2B integradores**, começando por Atlas Comercial, MaxDistribuição e Nova Cargo, que querem receber mudanças de status sem polling ([09:00] Marcos).
- **Usuários da plataforma que representam o cliente**, que cadastram e gerenciam webhooks pela API com o JWT da plataforma ([09:32] Marcos).
- **Administradores do OMS (role ADMIN)**, que reprocessam entregas que falharam de forma definitiva ([09:36] Sofia).
- **Times de integração e suporte**, que diagnosticam entregas pelo histórico ([09:34] Marcos).

Cenários de uso chave
- **C1.** A Atlas cadastra um webhook HTTPS e assina só `SHIPPED` e `DELIVERED`. Quando um pedido seu é enviado, recebe a notificação em menos de 10s e deixa de consultar `GET /orders` ([09:02] Marcos, [09:33] Marcos).
- **C2.** O sistema do cliente fica 2 horas fora do ar numa manutenção planejada. As notificações do período chegam depois, pelas reentregas automáticas ([09:16] Diego).
- **C3.** O cliente recebe a mesma notificação duas vezes e descarta a duplicata pelo identificador do evento ([09:24]–[09:25] Diego).
- **C4.** O cliente suspeita que sua secret vazou num log. Pede uma nova pela API e tem 24h para atualizar os sistemas ([09:21]–[09:22] Sofia/Diego).
- **C5.** O cliente quer entender por que não recebeu um evento e consulta as últimas 100 entregas daquele webhook ([09:34] Marcos).
- **C6.** Um cliente ficou mais de ~15h indisponível. Quando volta, um ADMIN reprocessa os eventos da DLQ, e a ação fica auditada ([09:17]–[09:18] Diego, [09:36] Sofia).
- **C7.** O cliente precisa dos itens do pedido e usa o `order_id` da notificação para consultar `GET /orders/:id` ([09:43] Diego).

#### Onde essa feature será implantada

- **Sistema existente:** o OMS em produção (API Node.js + TypeScript, Express, MySQL via Prisma).
  - A feature entra como um novo módulo, `src/modules/webhooks`, no padrão dos demais ([09:27] Bruno).
  - Um novo processo worker é executado por `npm run worker`, separado da API e na mesma base ([09:11] Larissa/Diego).

#### Problema e motivação

Problemas priorizados
- **P1. Risco comercial.** A Atlas sinalizou que pode migrar para um concorrente se a entrega não acontecer até o fim do trimestre ([09:00] Marcos). Impacto: perda de cliente. Prioridade: alta.
- **P2. Integração lenta e cara para os clientes.** Hoje eles fazem polling em `GET /orders` ([09:00] Marcos). Impacto: custo e atraso na integração do cliente. Prioridade: alta.
- **P3. Experiência fora do esperado.** Os clientes precisam ficar atualizando manualmente para saber se algo mudou ([09:02] Marcos). Impacto: experiência ruim. Prioridade: média.

---

### Objetivos e métricas de sucesso

| Objetivo | Métrica | Meta |
| --- | --- | --- |
| O1. Notificar em "tempo real" | Tempo entre a mudança de status e a primeira tentativa de entrega | Menos de 10 segundos; o polling contribui com até 2s ([09:02] Marcos, [09:10] Larissa) |
| O2. Atender os clientes que pediram a feature | Clientes solicitantes com webhook ativo e recebendo eventos | 3 de 3: Atlas, MaxDistribuição e Nova Cargo (meta: hipótese, pendente de validação; [09:00] Marcos) |
| O3. Entregar no prazo combinado | Sprints até a liberação, incluindo a revisão de segurança | 3 sprints, com pelo menos 2 dias úteis de revisão da Sofia ([09:46] Larissa/Sofia) |
| O4. Resistir a indisponibilidades do cliente | Janela coberta pelas reentregas automáticas | ~15 horas: 5 retries em 1m/5m/30m/2h/12h ([09:17] Diego) |
| O5. Não perder notificações | Mudanças de status commitadas, com webhook inscrito, que não geraram evento | 0 ([09:06] Diego, [09:40] Bruno) |
| O6. Acabar com o polling dos clientes | Chamadas a `GET /orders` dos clientes integrados | Queda em relação à linha de base. Linha de base e percentual: hipótese, pendente de validação; a reunião não quantificou ([09:00] Marcos) |

---

### Escopo

Incluso
- Cadastro, listagem, edição e remoção de webhooks por customer, pela API ([09:31]–[09:33] Marcos/Bruno).
- Escolha, por webhook, dos status de pedido que geram notificação ([09:33] Marcos).
- Notificação automática a cada mudança de status de pedido ([09:00] Marcos, [09:40] Bruno).
- Assinatura das notificações e rotação de secret ([09:19]–[09:22] Sofia).
- Reentrega automática e fila de falhas definitivas (DLQ) com reprocessamento por ADMIN ([09:15]–[09:18] Diego, [09:36] Sofia).
- Histórico de entregas por webhook ([09:34] Marcos).
- Documentação de integração no portal do desenvolvedor ([09:26] Marcos, [09:40] Marcos).

Fora de escopo
- **Email ao cliente quando o webhook falha repetidamente.** Adiado para a próxima fase, depois de medir o impacto ([09:37] Larissa, [09:38] Marcos).
- **Dashboard visual para o cliente.** Descartado nesta fase; é projeto separado do time de frontend ([09:39] Marcos, [09:40] Larissa).
- **Rate limiting de envio por cliente.** Adiado: "observar e decidir depois" ([09:38] Diego, [09:39] Larissa).
- **Webhooks inbound** (o cliente envia para a plataforma). Os clientes só querem receber ([09:02] Marcos).
- **Ordenação global e múltiplos workers em paralelo.** Adiados; limitação conhecida ([09:13] Diego/Larissa, [09:14] Marcos).
- **Garantia exactly-once.** Descartada; a garantia é at-least-once ([09:25] Diego).
- **Itens do pedido na notificação.** Descartados; o cliente consulta `GET /orders/:id` ([09:43] Diego).
- **Arquivamento de eventos antigos (~30 dias).** Fora desta feature ([09:08] Diego).
- **Restringir quem gerencia webhooks além de "usuário autenticado".** Adiado ([09:37] Sofia).

---

### Requisitos funcionais

#### FR-01 Cadastrar webhook
O usuário autenticado cadastra, para um customer, um endpoint HTTPS e os status de pedido que quer receber. A plataforma gera a secret e a devolve na criação ([09:31] Marcos).

**Fluxo principal**
- O usuário envia a URL e a lista de status para o customer indicado no path da requisição. Customer no path, não no JWT: hipótese validada pelo responsável do projeto ([09:32] Larissa).
- A plataforma valida que a URL é HTTPS e que os status são válidos.
- A plataforma gera uma secret exclusiva para esse endpoint ([09:21] Sofia).
- O webhook é salvo como ativo e a resposta traz o cadastro com a secret.

**Fluxos alternativos e exceções**
- Um customer pode ter vários webhooks, cada um com sua secret ([09:21] Sofia, [09:44] Sofia).
- A secret só aparece na criação e na rotação. Hipótese, pendente de validação ([09:22] Diego).

**Erros previstos**
- URL que não seja HTTPS é recusada com erro de validação ([09:23] Sofia).
- Lista de status vazia ou com valor inválido é recusada (hipótese, pendente de validação).
- Customer inexistente gera erro (hipótese, pendente de validação).
- Sem autenticação, o acesso é negado.

**Prioridade:** alta

---

#### FR-02 Listar webhooks de um customer
O usuário autenticado consulta os webhooks cadastrados para um customer ([09:33] Bruno).

**Fluxo principal**
- O usuário pede a lista de webhooks do customer.
- A plataforma devolve os cadastros, sem a secret (hipótese, pendente de validação).

**Fluxos alternativos e exceções**
- Customer sem webhooks recebe uma lista vazia.

**Erros previstos**
- Customer inexistente gera erro (hipótese, pendente de validação).
- Sem autenticação, o acesso é negado.

**Prioridade:** média

---

#### FR-03 Editar webhook
O usuário autenticado altera a URL, os status de interesse ou o estado ativo de um webhook ([09:33] Bruno, [09:21] Bruno).

**Fluxo principal**
- O usuário envia os campos a alterar.
- A plataforma valida e salva.
- A alteração vale para as próximas mudanças de status, porque o filtro é aplicado no registro do evento ([09:34] Bruno).

**Fluxos alternativos e exceções**
- Ao desativar o webhook, os eventos pendentes dele não são entregues e ficam registrados como falha (hipótese, pendente de validação).

**Erros previstos**
- Webhook inexistente gera erro.
- URL que não seja HTTPS é recusada ([09:23] Sofia).

**Prioridade:** média

---

#### FR-04 Remover webhook
O usuário autenticado remove um webhook ([09:33] Bruno).

**Fluxo principal**
- O usuário pede a remoção.
- O webhook deixa de receber notificações.

**Fluxos alternativos e exceções**
- A remoção preserva o histórico de entregas e a DLQ como evidência. Hipótese, pendente de validação ([09:18] Diego).

**Erros previstos**
- Webhook inexistente ou já removido gera erro.

**Prioridade:** média

---

#### FR-05 Notificar mudança de status com filtro
Toda mudança de status de um pedido gera uma notificação para os webhooks ativos do customer daquele pedido que assinam o novo status ([09:00] Marcos, [09:33] Marcos, [09:40] Bruno).

**Fluxo principal**
- Um operador muda o status de um pedido (fluxo atual de `changeStatus`).
- Na mesma operação, a plataforma registra o evento para cada webhook ativo do customer inscrito no novo status ([09:06] Diego, [09:34] Bruno).
- Um processo separado envia a notificação em até cerca de 2s ([09:09] Diego, [09:11] Diego).

**Fluxos alternativos e exceções**
- Se nenhum webhook do customer assina o status, nada é gerado ([09:34] Bruno).
- A criação do pedido (status inicial) não foi discutida e não gera notificação nesta especificação ([09:40] Bruno).

**Erros previstos**
- Se o evento não puder ser registrado, a mudança de status é desfeita ([09:40] Bruno).

**Prioridade:** alta

---

#### FR-06 Conteúdo da notificação
A notificação traz um conteúdo enxuto que reflete o pedido no momento da mudança ([09:43] Diego, [09:52] Larissa).

**Fluxo principal**
- No momento da mudança, a plataforma monta o conteúdo: identificador e tipo do evento (`order.status_changed`), data e hora, identificador e número do pedido, status anterior e novo, customer e valor total ([09:43] Diego).
- Esse conteúdo é guardado e enviado sem alteração em todas as tentativas ([09:52] Larissa).

**Fluxos alternativos e exceções**
- Quem precisar dos itens consulta `GET /orders/:id` com o `order_id` recebido ([09:43] Diego).

**Erros previstos**
- Conteúdo acima de 64KB não é enviado e gera erro, sem truncar ([09:23] Sofia, [09:24] Diego).

**Prioridade:** alta

---

#### FR-07 Assinar e identificar cada notificação
Toda notificação é assinada e identificada, para o cliente validar a origem, a integridade e as duplicatas ([09:19]–[09:22] Sofia, [09:25] Diego).

**Fluxo principal**
- A plataforma assina o corpo com HMAC-SHA256 e a secret do webhook, no header `X-Signature` ([09:20] Sofia).
- Ela inclui `X-Event-Id` (único por evento), `X-Webhook-Id` (o cadastro que gerou o envio) e `X-Timestamp` (momento do envio) ([09:25] Diego, [09:44] Diego/Sofia).
- O cliente valida a assinatura e deduplica pelo `X-Event-Id` ([09:25] Diego).

**Fluxos alternativos e exceções**
- Durante as 24h seguintes a uma rotação, a notificação deve ser verificável com a secret antiga e com a nova ([09:21] Sofia). O mecanismo é hipótese, pendente de validação.

**Erros previstos**
- Uma notificação sem secret disponível não é enviada (hipótese, pendente de validação).

**Prioridade:** alta

---

#### FR-08 Reentregar automaticamente
Se a entrega falhar, a plataforma tenta de novo, 5 vezes, depois de 1 min, 5 min, 30 min, 2 h e 12 h ([09:17] Diego/Larissa).

**Fluxo principal**
- A tentativa falha (o cliente não respondeu em 10s ou estava indisponível) ([09:42] Diego).
- A plataforma agenda a próxima tentativa no intervalo seguinte.
- Quando o cliente volta, a notificação é entregue.

**Fluxos alternativos e exceções**
- Se os 5 retries falharem, o evento vai para a DLQ (FR-09).

**Erros previstos**
- Timeout de 10s, erro de rede e resposta sem sucesso contam como falha. O critério "sucesso = resposta 2xx" é hipótese, pendente de validação ([09:34] Marcos).

**Prioridade:** alta

---

#### FR-09 Fila de falhas definitivas (DLQ) e reprocessamento
Os eventos que esgotam as tentativas vão para uma DLQ, e um ADMIN pode reprocessá-los ([09:18] Diego, [09:36] Sofia).

**Fluxo principal**
- O evento esgotado é guardado na DLQ com conteúdo, motivo e momento da falha ([09:18] Diego).
- Um ADMIN pede o reprocessamento do evento ([09:18] Diego).
- O evento volta a ser entregue, e o log registra quem reprocessou ([09:36] Sofia).

**Fluxos alternativos e exceções**
- Falhas que não mudam com novas tentativas, como um conteúdo grande demais, vão direto para a DLQ (hipótese, pendente de validação).

**Erros previstos**
- Usuário sem role ADMIN recebe acesso negado ([09:36] Sofia).
- Registro inexistente ou já reprocessado gera erro (hipótese, pendente de validação).

**Prioridade:** média

---

#### FR-10 Consultar histórico de entregas
O usuário consulta as últimas 100 entregas de um webhook, com sucesso ou falha, conteúdo, resposta e tempo de resposta ([09:34] Marcos).

**Fluxo principal**
- O usuário pede o histórico do webhook.
- A plataforma devolve até 100 tentativas, das mais recentes para as mais antigas.

**Fluxos alternativos e exceções**
- Um webhook sem entregas recebe uma lista vazia.

**Erros previstos**
- Webhook inexistente gera erro.

**Prioridade:** média

---

#### FR-11 Rotacionar secret
O usuário pede uma nova secret para um webhook. A anterior continua válida por 24 horas e depois expira ([09:21] Sofia).

**Fluxo principal**
- O usuário pede a rotação.
- A plataforma gera a nova secret e a devolve uma única vez.
- Por 24h, as duas secrets validam as notificações; depois, só a nova ([09:21] Sofia).

**Fluxos alternativos e exceções**
- Uma nova rotação dentro das 24h é permitida, e a secret mais antiga expira na hora. Hipótese, pendente de validação ([09:22] Diego).

**Erros previstos**
- Webhook inexistente gera erro.

**Prioridade:** média

---

### Requisitos não funcionais

Performance
- Primeira tentativa de entrega em menos de 10s depois da mudança de status; o ciclo de leitura é de 2s ([09:02] Marcos, [09:09] Diego, [09:10] Larissa).
- Timeout de 10s por tentativa de entrega ([09:42] Diego).
- Notificação de no máximo 64KB ([09:24] Diego/Larissa).
- A notificação nunca é enviada durante a mudança de status. Um cliente lento não afeta a operação de pedidos ([09:04] Bruno).

Disponibilidade
- O envio roda num processo independente da API. Reiniciar a API não interrompe as entregas ([09:11] Diego).
- Se o processo de envio parar, os eventos aguardam registrados e saem na volta, sem perda ([09:06] Diego).
- Meta numérica de uptime: não definida na reunião. Hipótese, pendente de validação: 99,9 por cento ao mês, o default do método do curso para sistemas voltados a cliente externo.

Segurança e autorização
- TLS obrigatório: URLs só HTTPS ([09:23] Sofia).
- Secret única por webhook, nunca global, com rotação ([09:21] Sofia).
- Gerenciar webhooks exige usuário autenticado (qualquer role); reprocessar a DLQ exige ADMIN ([09:36]–[09:37] Sofia/Larissa).
- Revisão de segurança do HMAC e da geração de secret antes do deploy ([09:46] Sofia).

Observabilidade
- Logs estruturados com o Pino já existente ([09:29] Bruno).
- Histórico por entrega com sucesso ou falha, conteúdo, resposta e tempo ([09:34] Marcos).
- Métricas de backlog, idade do evento mais antigo e taxa de sucesso. Hipótese, pendente de validação ([FDD §7](FDD.md)).

Confiabilidade e integridade de dados
- Mudança de status e registro da notificação são atômicos ([09:06] Diego, [09:40] Bruno).
- Entrega at-least-once com `X-Event-Id` para deduplicação ([09:24]–[09:26] Diego/Larissa).
- Ordem garantida apenas por pedido, com um único processo de envio e sem reentrega pendente; não há ordem global ([09:12]–[09:14] Diego/Larissa/Marcos).

Compatibilidade e portabilidade
- API REST JSON sob `/api/v1`, como a atual (`src/app.ts`). Nenhum endpoint existente muda de contrato.
- Sem infraestrutura nova; reuso de MySQL, Prisma, Pino, `AppError` e Zod ([09:07] Diego, [09:30] Larissa).

Compliance
- Trilha de auditoria de todo reprocessamento da DLQ, com o usuário que o executou ([09:36] Sofia).
- Nenhum outro requisito de compliance foi levantado na reunião.

Acessibilidade no frontend consumidor
- Não se aplica. A feature não tem frontend, e o dashboard visual está fora de escopo ([09:40] Larissa).

---

### Arquitetura e abordagem

Abordagem
- Extensão do sistema existente (monólito modular) com **comunicação assíncrona pelo padrão Outbox no MySQL** ([09:06] Diego, [09:08] Larissa). Não há fila externa como Redis Streams ([09:07] Larissa/Diego). Cache não foi discutido e não faz parte do desenho.
- O evento é registrado na mesma transação da mudança de status. Um worker separado faz polling a cada 2s e entrega por HTTPS ([09:09]–[09:11] Diego).

Componentes
- **Módulo `src/modules/webhooks`** (novo): configuração, histórico, rotação e replay, no padrão controller/service/repository/routes/schemas ([09:27] Bruno).
- **Função `publishWebhookEvent(tx, order, fromStatus, toStatus)`**, chamada dentro de `changeStatus` ([09:41] Bruno).
- **Worker** (`src/worker.ts`, novo), executado por `npm run worker`, com PrismaClient próprio ([09:11] Larissa, [09:30] Bruno).
- **Tabelas `webhook_outbox` e `webhook_dead_letter`**, mais a configuração e o histórico, no MySQL existente ([09:06] Diego, [09:18] Diego).

Integrações
- **Fluxo de pedidos:** `OrderService.changeStatus` em `src/modules/orders/order.service.ts` ([09:40] Bruno).
- **Endpoints HTTPS dos clientes B2B**, que recebem as notificações ([09:23] Sofia).
- **Padrões existentes:** autenticação e `requireRole` (`src/middlewares/auth.middleware.ts`), erros `AppError` e logger Pino ([09:29]–[09:30] Bruno/Larissa).

### Decisões e trade-offs principais

#### Decisão: registrar o evento na mesma transação da mudança de status (Outbox no MySQL)
- **Justificativa:** o envio síncrono travaria pedidos por causa de clientes lentos, e uma fila externa seria infraestrutura nova para um time pequeno ([09:04] Bruno, [09:07] Diego). Ver [ADR-001](adrs/ADR-001-outbox-no-mysql.md).
- **Trade-off:** uma falha ao registrar bloqueia a mudança de status, e a tabela cresce enquanto não houver arquivamento.

#### Decisão: envio por processo separado com polling de 2s
- **Justificativa:** o MySQL não notifica processos externos, e um restart da API não pode derrubar a entrega ([09:09] Diego, [09:11] Diego). Ver [ADR-002](adrs/ADR-002-worker-separado-em-polling.md).
- **Trade-off:** até 2s de espera e um único processo de envio, sem escala horizontal.

#### Decisão: 5 reentregas em ~15h e depois DLQ com replay por ADMIN
- **Justificativa:** cobre manutenções longas sem deixar eventos pendurados para sempre ([09:15]–[09:17] Diego). Ver [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md).
- **Trade-off:** atraso de até ~15h antes da DLQ, reprocessamento manual e possível perda de ordem durante reentregas.

#### Decisão: HMAC-SHA256 com secret por webhook e rotação de 24h
- **Justificativa:** o cliente precisa validar origem e integridade, e um vazamento não pode afetar todos ([09:19]–[09:22] Sofia). Ver [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md).
- **Trade-off:** mais estado sensível guardado de forma recuperável e mais lógica de rotação.

#### Decisão: entrega at-least-once com `X-Event-Id`
- **Justificativa:** é o padrão de mercado, e exactly-once exigiria coordenação dos dois lados ([09:25] Diego). Ver [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md).
- **Trade-off:** o cliente precisa deduplicar ([09:25] Sofia).

#### Decisão: reuso máximo dos padrões do projeto
- **Justificativa:** manutenção barata e revisão simples para um time pequeno ([09:30] Larissa). Ver [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md).
- **Trade-off:** herda limitações atuais, como a falta de vínculo entre usuário e customer em `prisma/schema.prisma`.

#### Decisão: conteúdo como foto do momento da mudança, sem itens
- **Justificativa:** o evento deve refletir o estado de quando o status mudou, e o payload deve ser enxuto ([09:43] Diego, [09:52] Larissa). Ver [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md).
- **Trade-off:** o cliente faz uma chamada extra para obter os itens.

As questões ainda em aberto, levantadas na reunião ou derivadas dela, estão no [RFC §5](RFC.md#5-questões-em-aberto).

---

### Dependências

#### Organizacional: revisão de segurança
A Sofia precisa revisar o código de HMAC e de geração de secret, com pelo menos 2 dias úteis antes do deploy ([09:46] Sofia, [09:49] Sofia).

#### Organizacional: revisão do documento de design
A Larissa marca uma sessão com o Bruno e o Diego para revisar o design antes de começar a codar ([09:50] Larissa).

#### Organizacional: portal do desenvolvedor
O Marcos documenta no portal o at-least-once com deduplicação por `X-Event-Id` ([09:26] Marcos) e como integrar via API ([09:40] Marcos). Incluir a verificação do HMAC é hipótese, pendente de validação.

#### Organizacional: confirmação de prazo com os clientes
O Marcos confirma o prazo com a Atlas e atualiza os clientes ([09:47] Marcos, [09:49] Marcos).

#### Externa: preparação dos clientes
Os clientes B2B precisam ter um endpoint HTTPS, validar a assinatura e deduplicar por `X-Event-Id` ([09:23] Sofia, [09:25] Sofia).

#### Técnica: fluxo de mudança de status existente
A feature depende da transação de `changeStatus` em `src/modules/orders/order.service.ts`, que recebe a chamada de publicação ([09:40] Bruno).

---

### Riscos e mitigação

#### Perda de cliente (Atlas) por atraso na entrega
- **Probabilidade:** media
- **Impacto:** alto. A Atlas pode migrar para o concorrente ([09:00] Marcos).
- **Mitigação:**
  - plano de 3 sprints com marcos: outbox e DLQ, depois worker e retry, depois CRUD, integração e testes ([09:46] Larissa);
  - prazo confirmado pelo PM com os clientes ([09:47] Marcos).
- **Plano de contingência:** o PM renegocia a data com a Atlas, apresentando o plano de sprints. Hipótese, pendente de validação.

#### Desalinhamento de prazo ("fim do trimestre" e "fim de novembro")
- **Probabilidade:** media
- **Impacto:** medio. Plano de sprints apoiado numa data errada ([09:00] Marcos, [09:45] Marcos).
- **Mitigação:**
  - confirmar a data exata com a Atlas antes de fechar o plano. Hipótese, pendente de validação.
- **Plano de contingência:** se a data for a mais cedo, priorizar o núcleo (FR-05 a FR-08) e entregar CRUD de apoio e histórico em seguida. Hipótese, pendente de validação.

#### Cliente processa a mesma notificação duas vezes
- **Probabilidade:** media
- **Impacto:** medio. Ação duplicada no sistema do cliente ([09:25] Sofia).
- **Mitigação:**
  - `X-Event-Id` em toda notificação ([09:25] Diego);
  - documentação destacada no portal ([09:26] Marcos).
- **Plano de contingência:** o suporte usa o histórico de entregas (FR-10) para mostrar ao cliente os envios repetidos e o identificador comum. Hipótese, pendente de validação.

#### Vazamento de secret pelo cliente
- **Probabilidade:** baixa
- **Impacto:** alto. Um terceiro pode forjar notificações para aquele endpoint ([09:22] Diego).
- **Mitigação:**
  - secret por webhook ([09:21] Sofia);
  - rotação com 24h ([09:21] Sofia);
  - revisão de segurança ([09:46] Sofia).
- **Plano de contingência:** rotacionar de novo ou desativar o webhook até o cliente se recuperar. Hipótese, pendente de validação.

#### Atraso acima de 10s com o envio parado ou ocupado por clientes lentos
- **Probabilidade:** media
- **Impacto:** alto. A meta O1 é violada para todos os clientes ([09:02] Marcos, [09:42] Diego).
- **Mitigação:**
  - processo de envio dedicado ([09:11] Diego);
  - monitorar a idade do evento pendente mais antigo. Hipótese, pendente de validação ([FDD §10](FDD.md), R1 e R10).
- **Plano de contingência:** reiniciar o processo de envio e ajustar por configuração o tamanho do lote e o timeout. Os eventos aguardam sem perda. Hipótese, pendente de validação.

#### Excesso de chamadas a um cliente em picos de mudança de status
- **Probabilidade:** baixa
- **Impacto:** medio. Sobrecarga do endpoint do cliente ([09:38] Diego).
- **Mitigação:**
  - medir eventos por cliente por minuto para embasar a decisão adiada ([09:39] Larissa).
- **Plano de contingência:** desativar temporariamente o webhook a pedido do cliente e priorizar a decisão de rate limiting. Hipótese, pendente de validação.

#### Qualquer usuário autenticado gerencia webhooks de qualquer customer
- **Probabilidade:** media
- **Impacto:** medio. Não há vínculo entre usuário e customer em `prisma/schema.prisma`. Aceito "por enquanto" ([09:37] Sofia).
- **Mitigação:**
  - auditoria pelo log de requisições, que já registra o usuário (`src/middlewares/request-logger.middleware.ts`).
- **Plano de contingência:** endurecer a autorização assim que existir o vínculo entre usuário e customer ([09:37] Sofia).

#### Prazo apertado para a revisão de segurança
- **Probabilidade:** media
- **Impacto:** alto. Deploy sem revisão ou atraso na entrega ([09:46] Sofia).
- **Mitigação:**
  - reservar 2 dias úteis da Sofia no fim da terceira sprint ([09:47] Larissa).
- **Plano de contingência:** adiar o deploy até a revisão terminar e comunicar o novo prazo ao cliente ([09:49] Sofia). Hipótese, pendente de validação.

---

### Critérios de aceitação
Checklist objetivo que define se a feature está pronta.

- **CA-01.** Um pedido que passa para um status assinado gera, em menos de 10s, uma notificação assinada no endpoint HTTPS do webhook (FR-05, FR-07).
- **CA-02.** Um pedido que passa para um status não assinado não gera notificação (FR-05).
- **CA-03.** O cadastro de URL `http://` é recusado com erro de validação (FR-01).
- **CA-04.** Com o endpoint fora do ar, há novas tentativas em 1m, 5m, 30m, 2h e 12h. Esgotadas, o evento aparece na DLQ com motivo e horário (FR-08, FR-09).
- **CA-05.** O reprocessamento por ADMIN volta a entregar o evento e registra quem o executou. Um usuário que não é ADMIN recebe acesso negado (FR-09).
- **CA-06.** Depois de uma rotação, as notificações das 24h seguintes são verificáveis com a secret antiga e com a nova; depois, só com a nova (FR-11).
- **CA-07.** O histórico mostra até 100 entregas, com sucesso ou falha, conteúdo, resposta e tempo (FR-10).
- **CA-08.** Uma mudança de status que falha (por exemplo, por estoque insuficiente) não gera notificação. Se a notificação não puder ser registrada, a mudança de status não acontece.
- **CA-09.** A mesma notificação entregue mais de uma vez traz o mesmo `X-Event-Id` (FR-07).
- **CA-10.** Reiniciar a API não interrompe as entregas.

---

### Estratégia de testes e validação

Tipos de teste obrigatórios
- **Testes unitários** para montagem do conteúdo, assinatura HMAC, calendário de reentregas, limite de 64KB e filtro de status, com o Vitest já configurado (`vitest.config.ts`).
- **Testes de integração da API**: CRUD, rotação, histórico, replay (ADMIN e OPERATOR) e recusa de `http://`, no padrão Vitest + Supertest de `tests/orders.test.ts`.
- **Testes de integração com pedidos**: atomicidade entre mudança de status e registro (CA-08) e regressão dos testes atuais, com banco real como em `tests/setup.ts`.
- **Testes ponta a ponta do worker**: servidor HTTP falso que responde 2xx, 5xx ou demora mais de 10s. Hipótese, pendente de validação ([09:42] Diego).
- **Teste de segurança**: revisão de código da Sofia para HMAC, geração e armazenamento da secret e rotação ([09:46] Sofia).

Estratégia de validação
- Sessão de revisão do design com Larissa, Bruno e Diego antes de codar ([09:50] Larissa).
- Revisão de segurança antes do deploy ([09:46] Sofia).
- Homologação com Atlas, MaxDistribuição e Nova Cargo para verificar a meta O2. Hipótese, pendente de validação ([09:00] Marcos).
