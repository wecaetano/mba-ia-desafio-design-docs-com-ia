# Tracker de Rastreabilidade

Este tracker liga cada item registrado nos documentos da feature **Sistema de Webhooks de Notificação de Pedidos** à sua origem: uma fala da reunião ([TRANSCRICAO.md](../TRANSCRICAO.md)) ou um arquivo do código. Serve para conferir que nenhum requisito, decisão ou restrição foi inventado.

## Como ler

- **Fonte = TRANSCRICAO.** A Localização é `[hh:mm] Nome`, com a fala principal que originou o item.
- **Fonte = CODIGO.** A Localização é o caminho de um arquivo que existe no repositório.
- **Decisão** é usada só para o que foi fechado na reunião.
- **Premissa derivada** é uma consequência lógica de uma decisão, ou um detalhe proposto pela documentação ("proposta, pendente de validação"). A fala indicada é a que originou a regra detalhada.
- **Questão em aberto** é um ponto que a reunião não decidiu ou adiou, ou um mecanismo que não foi definido.
- Nenhum item de Tipo **Decisão** vem de proposta; o script de geração recusa esse caso.

## Resumo

| Indicador | Valor |
|---|---|
| Linhas | 491 |
| Fonte = TRANSCRICAO, com `[hh:mm] Nome` validado contra a transcrição | 417 (84.9%) |
| Fonte = CODIGO, com caminho existente no repositório | 74 (15.1%) |
| Itens sem origem identificável | 0 |

| Documento | Linhas |
|---|---|
| `docs/PRD.md` | 132 |
| `docs/RFC.md` | 44 |
| `docs/FDD.md` | 221 |
| `docs/adrs/ADR-001-outbox-no-mysql.md` | 11 |
| `docs/adrs/ADR-002-worker-separado-em-polling.md` | 12 |
| `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | 14 |
| `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | 18 |
| `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | 8 |
| `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | 19 |
| `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | 12 |

| Tipo | Linhas |
|---|---|
| Premissa derivada | 106 |
| Decisão | 76 |
| Questão em aberto | 41 |
| Requisito Não Funcional | 28 |
| Risco | 28 |
| Contexto | 26 |
| Critério de aceite | 24 |
| Integração | 23 |
| Alternativa descartada | 22 |
| Requisito Funcional | 18 |
| Contrato | 17 |
| Restrição | 16 |
| Trade-off | 14 |
| Dependência | 13 |
| Fora de escopo | 13 |
| Cenário de uso | 7 |
| Estratégia de teste | 5 |
| Erro | 5 |
| Público-alvo | 4 |
| Métrica | 4 |
| Metadado | 1 |

## Tabela

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-CTX-01 | `docs/PRD.md` | Contexto | Clientes fazem polling em GET /orders; integração lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | `docs/PRD.md` | Contexto | Aplicação não tem notificação externa, eventos nem filas | CODIGO | `package.json` |
| PRD-CTX-03 | `docs/PRD.md` | Contexto | Ciclo de vida do pedido controlado por máquina de estados (6 status) | CODIGO | `src/modules/orders/order.status.ts` |
| PRD-CTX-04 | `docs/PRD.md` | Restrição | Webhooks somente outbound | TRANSCRICAO | [09:02] Marcos |
| PRD-CTX-05 | `docs/PRD.md` | Requisito Não Funcional | "Tempo real" = abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-PUB-01 | `docs/PRD.md` | Público-alvo | Clientes B2B integradores (Atlas, MaxDistribuição, Nova Cargo) | TRANSCRICAO | [09:00] Marcos |
| PRD-PUB-02 | `docs/PRD.md` | Público-alvo | Usuários que representam o cliente, autenticados com JWT | TRANSCRICAO | [09:32] Marcos |
| PRD-PUB-03 | `docs/PRD.md` | Público-alvo | Administradores (ADMIN) reprocessam a DLQ | TRANSCRICAO | [09:36] Sofia |
| PRD-PUB-04 | `docs/PRD.md` | Público-alvo | Integração/suporte diagnosticam pelo histórico | TRANSCRICAO | [09:34] Marcos |
| PRD-CEN-01 | `docs/PRD.md` | Cenário de uso | C1: assina só SHIPPED/DELIVERED e recebe em < 10s | TRANSCRICAO | [09:33] Marcos |
| PRD-CEN-02 | `docs/PRD.md` | Cenário de uso | C2: manutenção de 2h coberta pelas reentregas | TRANSCRICAO | [09:16] Diego |
| PRD-CEN-03 | `docs/PRD.md` | Cenário de uso | C3: descarta duplicata pelo event_id | TRANSCRICAO | [09:25] Diego |
| PRD-CEN-04 | `docs/PRD.md` | Cenário de uso | C4: rotaciona secret após suspeita de vazamento | TRANSCRICAO | [09:21] Sofia |
| PRD-CEN-05 | `docs/PRD.md` | Cenário de uso | C5: consulta as últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-CEN-06 | `docs/PRD.md` | Cenário de uso | C6: ADMIN reprocessa DLQ após indisponibilidade longa | TRANSCRICAO | [09:18] Diego |
| PRD-CEN-07 | `docs/PRD.md` | Cenário de uso | C7: itens via GET /orders/:id | TRANSCRICAO | [09:43] Diego |
| PRD-IMPL-01 | `docs/PRD.md` | Contexto | Implantação no sistema existente: novo módulo src/modules/webhooks | TRANSCRICAO | [09:27] Bruno |
| PRD-IMPL-02 | `docs/PRD.md` | Contexto | Novo processo worker (npm run worker) na mesma base | TRANSCRICAO | [09:11] Larissa |
| PRD-PROB-01 | `docs/PRD.md` | Risco | P1: Atlas pode migrar para concorrente (prioridade: hipótese) | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-02 | `docs/PRD.md` | Contexto | P2: integração lenta e cara por polling (prioridade: hipótese) | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-03 | `docs/PRD.md` | Contexto | P3: clientes atualizam manualmente (prioridade: hipótese) | TRANSCRICAO | [09:02] Marcos |
| PRD-PRIO-01 | `docs/PRD.md` | Premissa derivada | Prioridades de problemas e requisitos atribuídas como hipótese | TRANSCRICAO | [09:46] Larissa |
| PRD-OBJ-01 | `docs/PRD.md` | Métrica | O1: latência < 10s até a primeira tentativa | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | `docs/PRD.md` | Premissa derivada | O2: 3 de 3 clientes integrados (meta hipótese) | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-03 | `docs/PRD.md` | Métrica | O3: 3 sprints incluindo revisão de segurança | TRANSCRICAO | [09:46] Larissa |
| PRD-OBJ-04 | `docs/PRD.md` | Métrica | O4: janela de reentrega de ~15h | TRANSCRICAO | [09:17] Diego |
| PRD-OBJ-05 | `docs/PRD.md` | Métrica | O5: zero mudanças commitadas sem evento | TRANSCRICAO | [09:06] Diego |
| PRD-OBJ-06 | `docs/PRD.md` | Premissa derivada | O6: queda do polling; linha de base a definir | TRANSCRICAO | [09:00] Marcos |
| PRD-ESC-01 | `docs/PRD.md` | Dependência | Documentação no portal do desenvolvedor no escopo | TRANSCRICAO | [09:40] Marcos |
| PRD-OUT-01 | `docs/PRD.md` | Fora de escopo | Email ao cliente após falhas repetidas: próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-OUT-02 | `docs/PRD.md` | Fora de escopo | Dashboard visual: projeto do time de frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-OUT-03 | `docs/PRD.md` | Fora de escopo | Rate limiting: observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| PRD-OUT-04 | `docs/PRD.md` | Fora de escopo | Webhooks inbound fora de escopo | TRANSCRICAO | [09:02] Marcos |
| PRD-OUT-05 | `docs/PRD.md` | Fora de escopo | Ordenação global e múltiplos workers adiados | TRANSCRICAO | [09:13] Diego |
| PRD-OUT-06 | `docs/PRD.md` | Fora de escopo | Exactly-once descartado | TRANSCRICAO | [09:25] Diego |
| PRD-OUT-07 | `docs/PRD.md` | Fora de escopo | Itens do pedido no payload descartados | TRANSCRICAO | [09:43] Diego |
| PRD-OUT-08 | `docs/PRD.md` | Fora de escopo | Arquivamento (~30 dias) fora da feature | TRANSCRICAO | [09:08] Diego |
| PRD-OUT-09 | `docs/PRD.md` | Fora de escopo | Endurecer autorização do CRUD adiado | TRANSCRICAO | [09:37] Sofia |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Cadastrar webhook (URL + status); secret gerada e devolvida | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-01a | `docs/PRD.md` | Premissa derivada | Customer no path, não no JWT (validada pelo responsável do projeto) | TRANSCRICAO | [09:32] Larissa |
| PRD-FR-01b | `docs/PRD.md` | Requisito Funcional | Erro: URL não-HTTPS recusada | TRANSCRICAO | [09:23] Sofia |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Listar webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Editar webhook (URL, status, ativo) | TRANSCRICAO | [09:21] Bruno |
| PRD-FR-03a | `docs/PRD.md` | Requisito Funcional | Edição vale para eventos futuros (filtro na inserção) | TRANSCRICAO | [09:34] Bruno |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04a | `docs/PRD.md` | Premissa derivada | Remoção preserva histórico e DLQ (hipótese) | TRANSCRICAO | [09:18] Diego |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Notificar mudança de status para webhooks inscritos | TRANSCRICAO | [09:40] Bruno |
| PRD-FR-05a | `docs/PRD.md` | Requisito Funcional | Sem inscrito, nada é gerado | TRANSCRICAO | [09:34] Bruno |
| PRD-FR-05b | `docs/PRD.md` | Questão em aberto | Criação do pedido não discutida; não notifica | TRANSCRICAO | [09:40] Bruno |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Conteúdo enxuto: event_id, tipo, data, pedido, status, customer, total | TRANSCRICAO | [09:43] Diego |
| PRD-FR-06a | `docs/PRD.md` | Requisito Funcional | Conteúdo é snapshot do momento da mudança | TRANSCRICAO | [09:52] Larissa |
| PRD-FR-06b | `docs/PRD.md` | Requisito Funcional | Erro: conteúdo > 64KB não enviado | TRANSCRICAO | [09:24] Diego |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Assinatura HMAC-SHA256 em X-Signature | TRANSCRICAO | [09:20] Sofia |
| PRD-FR-07a | `docs/PRD.md` | Requisito Funcional | Headers X-Event-Id, X-Webhook-Id, X-Timestamp | TRANSCRICAO | [09:44] Sofia |
| PRD-FR-07b | `docs/PRD.md` | Questão em aberto | Mecanismo de verificação nas 24h da rotação (hipótese) | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | 5 reentregas: 1m, 5m, 30m, 2h, 12h | TRANSCRICAO | [09:17] Diego |
| PRD-FR-08a | `docs/PRD.md` | Premissa derivada | Sucesso = resposta 2xx (hipótese) | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | DLQ com conteúdo, motivo e momento | TRANSCRICAO | [09:18] Diego |
| PRD-FR-09a | `docs/PRD.md` | Requisito Funcional | Reprocessamento só por ADMIN, com registro de quem executou | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Histórico das últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Rotação de secret com 24h de validade da anterior | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-11a | `docs/PRD.md` | Premissa derivada | Nova rotação dentro das 24h permitida (hipótese) | TRANSCRICAO | [09:22] Diego |
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | Performance: < 10s; ciclo de 2s | TRANSCRICAO | [09:10] Larissa |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Performance: timeout de 10s | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Performance: notificação ≤ 64KB | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | Performance: nunca enviar durante a mudança de status | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | Disponibilidade: processo independente da API | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-06 | `docs/PRD.md` | Requisito Não Funcional | Disponibilidade: eventos aguardam sem perda se o envio parar | TRANSCRICAO | [09:06] Diego |
| PRD-NFR-07 | `docs/PRD.md` | Premissa derivada | Disponibilidade: 99,9% ao mês (hipótese, default do curso) | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-08 | `docs/PRD.md` | Requisito Não Funcional | Segurança: TLS obrigatório | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-09 | `docs/PRD.md` | Requisito Não Funcional | Segurança: secret única por webhook | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-10 | `docs/PRD.md` | Requisito Não Funcional | Autorização: CRUD autenticado; replay ADMIN | TRANSCRICAO | [09:37] Sofia |
| PRD-NFR-11 | `docs/PRD.md` | Requisito Não Funcional | Observabilidade: logs com o Pino existente | TRANSCRICAO | [09:29] Bruno |
| PRD-NFR-12 | `docs/PRD.md` | Requisito Não Funcional | Confiabilidade: atomicidade status e evento | TRANSCRICAO | [09:40] Bruno |
| PRD-NFR-13 | `docs/PRD.md` | Requisito Não Funcional | Confiabilidade: at-least-once com X-Event-Id | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-14 | `docs/PRD.md` | Requisito Não Funcional | Confiabilidade: ordem só por pedido | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-15 | `docs/PRD.md` | Requisito Não Funcional | Compatibilidade: REST JSON sob /api/v1, sem quebrar contratos | CODIGO | `src/app.ts` |
| PRD-NFR-16 | `docs/PRD.md` | Requisito Não Funcional | Compatibilidade: sem infraestrutura nova | TRANSCRICAO | [09:30] Larissa |
| PRD-NFR-17 | `docs/PRD.md` | Requisito Não Funcional | Compliance: auditoria do reprocessamento | TRANSCRICAO | [09:36] Sofia |
| PRD-NFR-18 | `docs/PRD.md` | Fora de escopo | Acessibilidade: não se aplica (sem frontend; dashboard fora) | TRANSCRICAO | [09:40] Larissa |
| PRD-ARQ-01 | `docs/PRD.md` | Decisão | Abordagem: monólito modular + Outbox no MySQL, assíncrono | TRANSCRICAO | [09:08] Larissa |
| PRD-ARQ-02 | `docs/PRD.md` | Decisão | Sem fila externa (Redis) | TRANSCRICAO | [09:07] Diego |
| PRD-ARQ-03 | `docs/PRD.md` | Decisão | Componente: módulo src/modules/webhooks | TRANSCRICAO | [09:27] Bruno |
| PRD-ARQ-04 | `docs/PRD.md` | Decisão | Componente: função publishWebhookEvent | TRANSCRICAO | [09:41] Bruno |
| PRD-ARQ-05 | `docs/PRD.md` | Decisão | Componente: worker com PrismaClient próprio | TRANSCRICAO | [09:30] Bruno |
| PRD-ARQ-06 | `docs/PRD.md` | Decisão | Componente: tabelas webhook_outbox e webhook_dead_letter | TRANSCRICAO | [09:18] Diego |
| PRD-ARQ-07 | `docs/PRD.md` | Integração | Integração com OrderService.changeStatus | CODIGO | `src/modules/orders/order.service.ts` |
| PRD-ARQ-08 | `docs/PRD.md` | Integração | Integração com authenticate/requireRole | CODIGO | `src/middlewares/auth.middleware.ts` |
| PRD-DEC-01 | `docs/PRD.md` | Trade-off | Outbox: sem perda × falha bloqueia status e tabela cresce | TRANSCRICAO | [09:07] Diego |
| PRD-DEC-02 | `docs/PRD.md` | Trade-off | Processo separado com 2s: simplicidade × espera e sem escala | TRANSCRICAO | [09:09] Diego |
| PRD-DEC-03 | `docs/PRD.md` | Trade-off | 5 reentregas e DLQ: cobre manutenções × atraso de ~15h | TRANSCRICAO | [09:17] Larissa |
| PRD-DEC-04 | `docs/PRD.md` | Trade-off | HMAC por webhook: autenticidade × estado sensível | TRANSCRICAO | [09:22] Sofia |
| PRD-DEC-05 | `docs/PRD.md` | Trade-off | At-least-once: simplicidade × cliente deduplica | TRANSCRICAO | [09:25] Sofia |
| PRD-DEC-06 | `docs/PRD.md` | Trade-off | Reuso de padrões: manutenção barata × herda limitações | TRANSCRICAO | [09:30] Larissa |
| PRD-DEC-07 | `docs/PRD.md` | Trade-off | Snapshot sem itens: fidelidade × chamada extra | TRANSCRICAO | [09:52] Larissa |
| PRD-DEP-01 | `docs/PRD.md` | Dependência | Organizacional: revisão de segurança (≥ 2 dias úteis) | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | `docs/PRD.md` | Dependência | Organizacional: revisão do design antes de codar | TRANSCRICAO | [09:50] Larissa |
| PRD-DEP-03 | `docs/PRD.md` | Dependência | Organizacional: portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-04 | `docs/PRD.md` | Dependência | Organizacional: confirmação de prazo com os clientes | TRANSCRICAO | [09:47] Marcos |
| PRD-DEP-05 | `docs/PRD.md` | Dependência | Externa: clientes com HTTPS, validação de assinatura e dedup | TRANSCRICAO | [09:25] Sofia |
| PRD-DEP-06 | `docs/PRD.md` | Dependência | Técnica: transação de changeStatus existente | CODIGO | `src/modules/orders/order.service.ts` |
| PRD-RISK-01 | `docs/PRD.md` | Risco | Perda da Atlas por atraso | TRANSCRICAO | [09:00] Marcos |
| PRD-RISK-02 | `docs/PRD.md` | Risco | Prazo citado como "fim do trimestre" e "fim de novembro" | TRANSCRICAO | [09:45] Marcos |
| PRD-RISK-03 | `docs/PRD.md` | Risco | Cliente processa a mesma notificação duas vezes | TRANSCRICAO | [09:25] Sofia |
| PRD-RISK-04 | `docs/PRD.md` | Risco | Vazamento de secret pelo cliente | TRANSCRICAO | [09:22] Diego |
| PRD-RISK-05 | `docs/PRD.md` | Risco | Atraso > 10s com envio parado ou ocupado | TRANSCRICAO | [09:42] Diego |
| PRD-RISK-06 | `docs/PRD.md` | Risco | Excesso de chamadas sem rate limiting | TRANSCRICAO | [09:38] Diego |
| PRD-RISK-07 | `docs/PRD.md` | Risco | Sem vínculo usuário–customer | CODIGO | `prisma/schema.prisma` |
| PRD-RISK-08 | `docs/PRD.md` | Risco | Prazo apertado para a revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| PRD-CONT-01 | `docs/PRD.md` | Premissa derivada | Contingência: PM renegocia data com a Atlas (hipótese) | TRANSCRICAO | [09:47] Marcos |
| PRD-CONT-02 | `docs/PRD.md` | Premissa derivada | Contingência: priorizar FR-05 a FR-08 se a data for a mais cedo (hipótese) | TRANSCRICAO | [09:46] Larissa |
| PRD-CONT-03 | `docs/PRD.md` | Premissa derivada | Contingência: suporte usa histórico para mostrar duplicatas (hipótese) | TRANSCRICAO | [09:34] Marcos |
| PRD-CONT-04 | `docs/PRD.md` | Premissa derivada | Contingência: nova rotação ou desativar webhook (hipótese) | TRANSCRICAO | [09:21] Sofia |
| PRD-CONT-05 | `docs/PRD.md` | Premissa derivada | Contingência: reiniciar envio e ajustar lote/timeout (hipótese) | TRANSCRICAO | [09:42] Diego |
| PRD-CONT-06 | `docs/PRD.md` | Premissa derivada | Contingência: adiar deploy até a revisão (hipótese) | TRANSCRICAO | [09:49] Sofia |
| PRD-CA-01 | `docs/PRD.md` | Critério de aceite | Notificação assinada em < 10s para status assinado | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-02 | `docs/PRD.md` | Critério de aceite | Status não assinado não gera notificação | TRANSCRICAO | [09:34] Bruno |
| PRD-CA-03 | `docs/PRD.md` | Critério de aceite | URL http:// recusada | TRANSCRICAO | [09:23] Sofia |
| PRD-CA-04 | `docs/PRD.md` | Critério de aceite | Reentregas 1m/5m/30m/2h/12h e depois DLQ | TRANSCRICAO | [09:17] Larissa |
| PRD-CA-05 | `docs/PRD.md` | Critério de aceite | Reprocessamento por ADMIN com registro; outros negados | TRANSCRICAO | [09:36] Larissa |
| PRD-CA-06 | `docs/PRD.md` | Critério de aceite | Secret antiga e nova válidas por 24h | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-07 | `docs/PRD.md` | Critério de aceite | Histórico com até 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-08 | `docs/PRD.md` | Critério de aceite | Falha no status não gera notificação e vice-versa | TRANSCRICAO | [09:40] Bruno |
| PRD-CA-09 | `docs/PRD.md` | Critério de aceite | Duplicatas trazem o mesmo X-Event-Id | TRANSCRICAO | [09:25] Diego |
| PRD-CA-10 | `docs/PRD.md` | Critério de aceite | Reinício da API não interrompe entregas | TRANSCRICAO | [09:11] Diego |
| PRD-TEST-01 | `docs/PRD.md` | Estratégia de teste | Testes unitários com Vitest | CODIGO | `vitest.config.ts` |
| PRD-TEST-02 | `docs/PRD.md` | Estratégia de teste | Testes de integração da API (Vitest + Supertest) | CODIGO | `tests/orders.test.ts` |
| PRD-TEST-03 | `docs/PRD.md` | Estratégia de teste | Testes de atomicidade com banco real | CODIGO | `tests/setup.ts` |
| PRD-TEST-04 | `docs/PRD.md` | Premissa derivada | Testes ponta a ponta do worker com servidor falso (hipótese) | TRANSCRICAO | [09:42] Diego |
| PRD-TEST-05 | `docs/PRD.md` | Estratégia de teste | Teste de segurança: revisão da Sofia | TRANSCRICAO | [09:46] Sofia |
| PRD-TEST-06 | `docs/PRD.md` | Estratégia de teste | Validação: revisão do design com Larissa, Bruno e Diego | TRANSCRICAO | [09:50] Larissa |
| PRD-TEST-07 | `docs/PRD.md` | Premissa derivada | Validação: homologação com os três clientes (hipótese) | TRANSCRICAO | [09:00] Marcos |
| RFC-META-01 | `docs/RFC.md` | Metadado | Autora Larissa; revisores Marcos, Bruno, Diego e Sofia | TRANSCRICAO | [09:50] Larissa |
| RFC-CTX-01 | `docs/RFC.md` | Contexto | Transação de mudança de status já é pesada | TRANSCRICAO | [09:04] Bruno |
| RFC-CTX-02 | `docs/RFC.md` | Contexto | changeStatus atualiza orders, history e estoque numa transação | CODIGO | `src/modules/orders/order.service.ts` |
| RFC-CTX-03 | `docs/RFC.md` | Restrição | Não travar status por clientes externos, não perder nem inventar eventos | TRANSCRICAO | [09:06] Diego |
| RFC-COMP-01 | `docs/RFC.md` | Decisão | Configuração de webhooks: URL HTTPS, status, secret, estado ativo | TRANSCRICAO | [09:21] Bruno |
| RFC-COMP-02 | `docs/RFC.md` | Decisão | Publicação transacional via publishWebhookEvent | TRANSCRICAO | [09:41] Bruno |
| RFC-COMP-03 | `docs/RFC.md` | Decisão | Worker em processo separado com PrismaClient próprio | TRANSCRICAO | [09:11] Larissa |
| RFC-COMP-04 | `docs/RFC.md` | Decisão | HMAC-SHA256 em X-Signature com rotação de 24h | TRANSCRICAO | [09:22] Sofia |
| RFC-COMP-05 | `docs/RFC.md` | Decisão | Timeout 10s, 5 retries, DLQ e replay ADMIN auditado | TRANSCRICAO | [09:18] Diego |
| RFC-COMP-06 | `docs/RFC.md` | Decisão | Módulo src/modules/webhooks reusando padrões | TRANSCRICAO | [09:27] Bruno |
| RFC-GAR-01 | `docs/RFC.md` | Decisão | Garantia de entrega at-least-once | TRANSCRICAO | [09:26] Larissa |
| RFC-GAR-02 | `docs/RFC.md` | Requisito Não Funcional | Latência < 10s com o worker livre (até 2s de polling) | TRANSCRICAO | [09:10] Larissa |
| RFC-GAR-03 | `docs/RFC.md` | Restrição | Ordenação só por order_id e com worker único | TRANSCRICAO | [09:13] Larissa |
| RFC-GAR-04 | `docs/RFC.md` | Decisão | Atomicidade: evento existe sse o status commitar | TRANSCRICAO | [09:06] Diego |
| RFC-GAR-05 | `docs/RFC.md` | Requisito Não Funcional | Payload ≤ 64KB, erro sem truncar | TRANSCRICAO | [09:24] Larissa |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa descartada | HTTP síncrono no changeStatus: acopla cliente à transação | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa descartada | Redis Streams/Cluster: infraestrutura nova, overengineering | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa descartada | Trigger MySQL: não notifica processo externo | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa descartada | Worker na API: restart derruba entrega | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | `docs/RFC.md` | Alternativa descartada | Retry indefinido ou 3 tentativas | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-06 | `docs/RFC.md` | Alternativa descartada | Exactly-once: coordenação dos dois lados | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-07 | `docs/RFC.md` | Alternativa descartada | Secret global: vazamento compromete todos | TRANSCRICAO | [09:21] Sofia |
| RFC-Q-01 | `docs/RFC.md` | Questão em aberto | Rate limiting de envio por cliente | TRANSCRICAO | [09:39] Larissa |
| RFC-Q-02 | `docs/RFC.md` | Questão em aberto | Escalar para múltiplos workers (partição ou lock) | TRANSCRICAO | [09:13] Diego |
| RFC-Q-03 | `docs/RFC.md` | Questão em aberto | customer_id no body ou no path; path proposto e validado pelo responsável do projeto | TRANSCRICAO | [09:32] Larissa |
| RFC-Q-04 | `docs/RFC.md` | Questão em aberto | Endurecer autorização do CRUD | TRANSCRICAO | [09:37] Sofia |
| RFC-Q-05 | `docs/RFC.md` | Questão em aberto | Email quando o webhook falha repetidamente | TRANSCRICAO | [09:37] Larissa |
| RFC-Q-06 | `docs/RFC.md` | Questão em aberto | Arquivamento de eventos entregues | TRANSCRICAO | [09:08] Diego |
| RFC-D-01 | `docs/RFC.md` | Questão em aberto | Leitura de "5 tentativas" (1 + 5 validada pelo responsável do projeto) | TRANSCRICAO | [09:48] Larissa |
| RFC-D-02 | `docs/RFC.md` | Questão em aberto | Mecanismo de assinatura no grace period | TRANSCRICAO | [09:21] Sofia |
| RFC-D-03 | `docs/RFC.md` | Questão em aberto | X-Timestamp fora do HMAC | TRANSCRICAO | [09:44] Diego |
| RFC-D-04 | `docs/RFC.md` | Questão em aberto | Proteção e exposição da secret | TRANSCRICAO | [09:22] Diego |
| RFC-D-05 | `docs/RFC.md` | Questão em aberto | Onde aplicar o limite de 64KB | TRANSCRICAO | [09:24] Diego |
| RFC-D-06 | `docs/RFC.md` | Questão em aberto | Granularidade da outbox e X-Event-Id com vários webhooks | TRANSCRICAO | [09:44] Sofia |
| RFC-D-07 | `docs/RFC.md` | Questão em aberto | Linha da outbox ao ir para DLQ e semântica do replay | TRANSCRICAO | [09:18] Diego |
| RFC-D-08 | `docs/RFC.md` | Questão em aberto | Lista fechada de "campos básicos" do payload | TRANSCRICAO | [09:43] Diego |
| RFC-IMP-01 | `docs/RFC.md` | Restrição | Falha na outbox passa a bloquear a mudança de status | TRANSCRICAO | [09:40] Bruno |
| RFC-RISK-01 | `docs/RFC.md` | Risco | Worker parado acumula eventos | TRANSCRICAO | [09:11] Diego |
| RFC-RISK-02 | `docs/RFC.md` | Risco | Bloqueio em fila por clientes lentos (consequência lógica) | TRANSCRICAO | [09:42] Diego |
| RFC-RISK-03 | `docs/RFC.md` | Risco | Cliente não deduplica | TRANSCRICAO | [09:25] Sofia |
| RFC-RISK-04 | `docs/RFC.md` | Risco | Vazamento de secret | TRANSCRICAO | [09:22] Diego |
| RFC-RISK-05 | `docs/RFC.md` | Risco | SSRF em URLs cadastradas (consequência lógica) | TRANSCRICAO | [09:19] Sofia |
| RFC-RISK-06 | `docs/RFC.md` | Risco | Entrega fora de ordem após retry | TRANSCRICAO | [09:12] Diego |
| RFC-RISK-07 | `docs/RFC.md` | Risco | Prazo de 3 sprints + revisão de segurança | TRANSCRICAO | [09:46] Larissa |
| ADR-001 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Padrão Outbox numa tabela webhook_outbox no MySQL existente | TRANSCRICAO | [09:06] Diego |
| ADR-001-DEC-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Inserção na mesma transação; falha faz rollback do status | TRANSCRICAO | [09:40] Bruno |
| ADR-001-DEC-03 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Função publishWebhookEvent(tx, order, from, to), sem injetar repository | TRANSCRICAO | [09:41] Diego |
| ADR-001-DEC-04 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Filtro na inserção pelos webhooks interessados | TRANSCRICAO | [09:34] Bruno |
| ADR-001-DEC-05 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Status pendente/processando/falhou/entregue; índices em status e created_at | TRANSCRICAO | [09:08] Diego |
| ADR-001-DEC-06 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | IDs UUID | TRANSCRICAO | [09:51] Larissa |
| ADR-001-COD-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | changeStatus roda num prisma.$transaction | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-001-ALT-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa descartada | Disparo HTTP síncrono | TRANSCRICAO | [09:06] Diego |
| ADR-001-ALT-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa descartada | Fila externa Redis | TRANSCRICAO | [09:07] Larissa |
| ADR-001-TO-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Trade-off | Consistência e zero infra nova × polling e crescimento da tabela | TRANSCRICAO | [09:07] Diego |
| ADR-001-QR-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Questão em aberto | Uma linha por webhook inscrito ou uma por evento | TRANSCRICAO | [09:44] Sofia |
| ADR-002 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Worker em polling a cada 2 segundos | TRANSCRICAO | [09:09] Diego |
| ADR-002-DEC-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Worker em processo separado da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-DEC-03 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Entry-point src/worker.ts e script npm run worker | TRANSCRICAO | [09:11] Larissa |
| ADR-002-DEC-04 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Lógica em src/modules/webhooks/webhook.worker.ts | TRANSCRICAO | [09:28] Bruno |
| ADR-002-DEC-05 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | PrismaClient próprio com a mesma DATABASE_URL | TRANSCRICAO | [09:30] Bruno |
| ADR-002-DEC-06 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Restrição | Worker único; ordenação só por order_id | TRANSCRICAO | [09:12] Diego |
| ADR-002-COD-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Contexto | Bootstrap e graceful shutdown como modelo do worker | CODIGO | `src/server.ts` |
| ADR-002-COD-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Contexto | createPrismaClient() para instância por processo | CODIGO | `src/config/database.ts` |
| ADR-002-ALT-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa descartada | Trigger de banco para acordar o worker | TRANSCRICAO | [09:09] Bruno |
| ADR-002-ALT-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa descartada | Worker no processo da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-ALT-03 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Fora de escopo | Múltiplos workers em paralelo (adiado) | TRANSCRICAO | [09:13] Diego |
| ADR-002-TO-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Trade-off | Latência mínima de 2s aceita em troca de simplicidade | TRANSCRICAO | [09:10] Larissa |
| ADR-003 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Decisão | 5 retries com backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| ADR-003-PD-01 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Premissa derivada | Leitura "1 envio + 5 retries" (validada pelo responsável do projeto) | TRANSCRICAO | [09:48] Larissa |
| ADR-003-DEC-02 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Decisão | DLQ em tabela webhook_dead_letter com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| ADR-003-DEC-03 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Decisão | Replay manual via POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:18] Diego |
| ADR-003-DEC-04 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Decisão | Replay exige role ADMIN (requireRole) | TRANSCRICAO | [09:36] Larissa |
| ADR-003-DEC-05 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Decisão | Replay registra quem executou | TRANSCRICAO | [09:36] Sofia |
| ADR-003-COD-01 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Contexto | requireRole existente para restringir o replay | CODIGO | `src/middlewares/auth.middleware.ts` |
| ADR-003-ALT-01 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Alternativa descartada | Retry indefinido com backoff | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-02 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Alternativa descartada | Apenas 3 tentativas | TRANSCRICAO | [09:16] Bruno |
| ADR-003-ALT-03 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Alternativa descartada | DLQ como status failed na outbox | TRANSCRICAO | [09:17] Larissa |
| ADR-003-PD-02 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Premissa derivada | Retry quebra a ordenação por pedido (consequência lógica) | TRANSCRICAO | [09:15] Diego |
| ADR-003-TO-01 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Trade-off | Atraso de até ~15h aceito como limite claro | TRANSCRICAO | [09:17] Marcos |
| ADR-003-QR-01 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Questão em aberto | Destino da linha da outbox ao ir para a DLQ | TRANSCRICAO | [09:08] Diego |
| ADR-003-QR-02 | `docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md` | Questão em aberto | Replay reativa a linha ou cria nova | TRANSCRICAO | [09:18] Diego |
| ADR-004 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Decisão | HMAC-SHA256 sobre o corpo, em X-Signature | TRANSCRICAO | [09:22] Sofia |
| ADR-004-DEC-02 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Secret única por endpoint | TRANSCRICAO | [09:21] Sofia |
| ADR-004-DEC-03 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Configuração guarda url, secret, customer_id e estado ativo | TRANSCRICAO | [09:21] Bruno |
| ADR-004-DEC-04 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Secret gerada pela plataforma e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| ADR-004-DEC-05 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Rotação via API com anterior válida por 24h | TRANSCRICAO | [09:21] Sofia |
| ADR-004-DEC-06 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Decisão | URL https obrigatória via schema Zod | TRANSCRICAO | [09:23] Sofia |
| ADR-004-PD-01 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Premissa derivada | Secret armazenada de forma recuperável, não como hash | TRANSCRICAO | [09:20] Sofia |
| ADR-004-COD-01 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Contexto | passwordHash como contraponto de armazenamento irreversível | CODIGO | `prisma/schema.prisma` |
| ADR-004-PD-02 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Premissa derivada | X-Timestamp não coberto pela assinatura | TRANSCRICAO | [09:44] Diego |
| ADR-004-ALT-01 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Alternativa descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| ADR-004-ALT-02 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Premissa derivada | Somente TLS, sem assinatura (alternativa plausível) | TRANSCRICAO | [09:19] Sofia |
| ADR-004-ALT-03 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Premissa derivada | Rotação com corte imediato (alternativa plausível) | TRANSCRICAO | [09:21] Sofia |
| ADR-004-TO-01 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Trade-off | Autenticidade e isolamento × estado sensível e complexidade | TRANSCRICAO | [09:22] Diego |
| ADR-004-QR-01 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Questão em aberto | Mecanismo de assinatura no grace period | TRANSCRICAO | [09:21] Sofia |
| ADR-004-QR-02 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Questão em aberto | Proteção em repouso e exposição da secret | TRANSCRICAO | [09:22] Diego |
| ADR-004-COD-02 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Questão em aberto | redactPaths do Pino como local proposto para mascarar a secret | CODIGO | `src/shared/logger/index.ts` |
| ADR-004-QR-03 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Questão em aberto | Incluir ou não o X-Timestamp na assinatura | TRANSCRICAO | [09:44] Diego |
| ADR-004-DEP-01 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Dependência | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| ADR-005 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | Garantia at-least-once | TRANSCRICAO | [09:24] Diego |
| ADR-005-DEC-02 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | X-Event-Id = UUID gerado na entrada da outbox | TRANSCRICAO | [09:25] Diego |
| ADR-005-PD-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Premissa derivada | X-Event-Id estável em retries e replay | TRANSCRICAO | [09:25] Diego |
| ADR-005-DEC-03 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | Garantia documentada no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| ADR-005-ALT-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| ADR-005-ALT-02 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Premissa derivada | At-most-once (alternativa plausível) | TRANSCRICAO | [09:14] Larissa |
| ADR-005-TO-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Trade-off | Duplicatas e dedup no cliente × nunca perder evento | TRANSCRICAO | [09:25] Sofia |
| ADR-005-QR-01 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Questão em aberto | Mesmo X-Event-Id para vários webhooks do customer | TRANSCRICAO | [09:44] Sofia |
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Reuso máximo dos padrões existentes | TRANSCRICAO | [09:30] Larissa |
| ADR-006-DEC-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Módulo src/modules/webhooks com controller/service/repository/routes/schemas | TRANSCRICAO | [09:27] Bruno |
| ADR-006-DEC-03 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Erros estendem AppError com códigos específicos | TRANSCRICAO | [09:28] Bruno |
| ADR-006-DEC-04 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Prefixo WEBHOOK_ em todos os códigos do módulo | TRANSCRICAO | [09:29] Larissa |
| ADR-006-DEC-05 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Logger Pino existente, nada novo | TRANSCRICAO | [09:29] Bruno |
| ADR-006-DEC-06 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Error middleware trata os erros sem alteração | TRANSCRICAO | [09:29] Bruno |
| ADR-006-DEC-07 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | CRUD para qualquer role autenticada por enquanto | TRANSCRICAO | [09:37] Sofia |
| ADR-006-COD-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Classe AppError com statusCode e errorCode | CODIGO | `src/shared/errors/app-error.ts` |
| ADR-006-COD-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | InsufficientStockError e InvalidStatusTransitionError como modelo | CODIGO | `src/shared/errors/http-errors.ts` |
| ADR-006-COD-03 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Envelope de erro centralizado | CODIGO | `src/middlewares/error.middleware.ts` |
| ADR-006-COD-04 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | validate() com schemas Zod | CODIGO | `src/middlewares/validate.middleware.ts` |
| ADR-006-COD-05 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Composição manual de dependências em buildControllers | CODIGO | `src/app.ts` |
| ADR-006-COD-06 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Registro de rotas em buildApiRouter | CODIGO | `src/routes/index.ts` |
| ADR-006-COD-07 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Paginação padronizada por paginated() | CODIGO | `src/shared/http/response.ts` |
| ADR-006-ALT-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa descartada | Injetar repository completo no OrderService | TRANSCRICAO | [09:41] Diego |
| ADR-006-ALT-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa descartada | Ferramentas próprias para o módulo (logger, erros) | TRANSCRICAO | [09:29] Bruno |
| ADR-006-ALT-03 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa descartada | Compartilhar PrismaClient entre API e worker | TRANSCRICAO | [09:30] Bruno |
| ADR-006-PD-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Premissa derivada | Herda falta de vínculo User–Customer no modelo | CODIGO | `prisma/schema.prisma` |
| ADR-006-TO-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Trade-off | Consistência e manutenção barata × otimização isolada | TRANSCRICAO | [09:07] Diego |
| ADR-007 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Decisão | Payload renderizado como snapshot na inserção | TRANSCRICAO | [09:52] Larissa |
| ADR-007-DEC-02 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Decisão | Campos event_id, event_type, timestamp, order, status, customer, total_cents | TRANSCRICAO | [09:43] Diego |
| ADR-007-DEC-03 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Decisão | Sem items no payload | TRANSCRICAO | [09:43] Diego |
| ADR-007-DEC-04 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Requisito Não Funcional | Limite de 64KB com erro | TRANSCRICAO | [09:24] Larissa |
| ADR-007-PD-01 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Premissa derivada | Campos em snake_case conforme listados | TRANSCRICAO | [09:43] Diego |
| ADR-007-COD-01 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Contexto | Campos mapeados do model Order | CODIGO | `prisma/schema.prisma` |
| ADR-007-ALT-01 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Alternativa descartada | Guardar só order_id e renderizar no envio | TRANSCRICAO | [09:51] Bruno |
| ADR-007-ALT-02 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Alternativa descartada | Incluir itens do pedido | TRANSCRICAO | [09:43] Diego |
| ADR-007-ALT-03 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Alternativa descartada | Truncar payloads grandes | TRANSCRICAO | [09:23] Sofia |
| ADR-007-TO-01 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Trade-off | Fidelidade ao momento × espaço e dado "velho" | TRANSCRICAO | [09:52] Diego |
| ADR-007-QR-01 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Questão em aberto | Onde aplicar o limite de 64KB | TRANSCRICAO | [09:24] Diego |
| ADR-007-QR-02 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Questão em aberto | Lista fechada de campos básicos | TRANSCRICAO | [09:43] Diego |
| FDD-OT-01 | `docs/FDD.md` | Requisito Não Funcional | Latência < 10s com worker livre | TRANSCRICAO | [09:02] Marcos |
| FDD-OT-02 | `docs/FDD.md` | Requisito Não Funcional | Atomicidade 100% entre status e evento | TRANSCRICAO | [09:06] Diego |
| FDD-OT-03 | `docs/FDD.md` | Requisito Não Funcional | 1 envio + 5 retries e DLQ | TRANSCRICAO | [09:17] Larissa |
| FDD-OT-04 | `docs/FDD.md` | Requisito Não Funcional | Timeout de 10s | TRANSCRICAO | [09:42] Diego |
| FDD-OT-05 | `docs/FDD.md` | Requisito Não Funcional | Payload ≤ 64KB | TRANSCRICAO | [09:24] Diego |
| FDD-OT-06 | `docs/FDD.md` | Requisito Não Funcional | 100% das entregas assinadas | TRANSCRICAO | [09:22] Sofia |
| FDD-OT-07 | `docs/FDD.md` | Requisito Não Funcional | Worker isolado da API | TRANSCRICAO | [09:11] Diego |
| FDD-OT-08 | `docs/FDD.md` | Restrição | Nenhuma dependência nova | TRANSCRICAO | [09:29] Bruno |
| FDD-ESC-01 | `docs/FDD.md` | Questão em aberto | Criação de pedido (OrderService.create) não discutida; não publica evento | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-DADOS-01 | `docs/FDD.md` | Decisão | Tabela de configuração com url, secret, customer_id, ativo, status | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-02 | `docs/FDD.md` | Decisão | webhook_outbox com status, índices e payload snapshot | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-03 | `docs/FDD.md` | Decisão | webhook_dead_letter com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-04 | `docs/FDD.md` | Decisão | Histórico de entregas com resultado, payload, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-05 | `docs/FDD.md` | Premissa derivada | Colunas previous_secret e previous_secret_expires_at | TRANSCRICAO | [09:21] Sofia |
| FDD-DADOS-06 | `docs/FDD.md` | Premissa derivada | Esquema Prisma no padrão UUID Char(36) do projeto | CODIGO | `prisma/schema.prisma` |
| FDD-FLUXO-01 | `docs/FDD.md` | Decisão | publishWebhookEvent após orderStatusHistory.create, dentro do tx | TRANSCRICAO | [09:41] Bruno |
| FDD-FLUXO-02 | `docs/FDD.md` | Decisão | Filtro por customer, ativo e to_status | TRANSCRICAO | [09:34] Bruno |
| FDD-FLUXO-03 | `docs/FDD.md` | Premissa derivada | Teste de events (JSON) feito em memória | TRANSCRICAO | [09:34] Bruno |
| FDD-FLUXO-04 | `docs/FDD.md` | Decisão | Payload snapshot na inserção | TRANSCRICAO | [09:52] Diego |
| FDD-FLUXO-05 | `docs/FDD.md` | Premissa derivada | Campo timestamp = instante da publicação | TRANSCRICAO | [09:43] Diego |
| FDD-FLUXO-06 | `docs/FDD.md` | Premissa derivada | event_id via biblioteca uuid já instalada | CODIGO | `package.json` |
| FDD-FLUXO-07 | `docs/FDD.md` | Questão em aberto | Uma linha por webhook inscrito com mesmo event_id (D6) | TRANSCRICAO | [09:44] Sofia |
| FDD-FLUXO-08 | `docs/FDD.md` | Questão em aberto | Correlação por requestId exigiria mudar a assinatura decidida (FDD-5) | TRANSCRICAO | [09:41] Bruno |
| FDD-FLUXO-09 | `docs/FDD.md` | Decisão | Erro na inserção propaga e desfaz a mudança de status | TRANSCRICAO | [09:40] Bruno |
| FDD-WORKER-01 | `docs/FDD.md` | Decisão | Executado por npm run worker | TRANSCRICAO | [09:11] Larissa |
| FDD-WORKER-02 | `docs/FDD.md` | Integração | PrismaClient próprio via createPrismaClient() | CODIGO | `src/config/database.ts` |
| FDD-WORKER-03 | `docs/FDD.md` | Decisão | Pendentes mais antigos primeiro, em batch pequeno | TRANSCRICAO | [09:08] Diego |
| FDD-WORKER-04 | `docs/FDD.md` | Premissa derivada | Batch de 10, configurável | TRANSCRICAO | [09:08] Diego |
| FDD-WORKER-05 | `docs/FDD.md` | Premissa derivada | Reivindicação atômica do lote (UPDATE ... WHERE status=PENDING) | TRANSCRICAO | [09:13] Diego |
| FDD-WORKER-06 | `docs/FDD.md` | Premissa derivada | Processamento sequencial do lote | TRANSCRICAO | [09:12] Diego |
| FDD-WORKER-07 | `docs/FDD.md` | Premissa derivada | Bloqueio em fila: lote lento pode levar até batch × 10s | TRANSCRICAO | [09:42] Diego |
| FDD-WORKER-08 | `docs/FDD.md` | Premissa derivada | Só PENDING com next_attempt_at <= now() | TRANSCRICAO | [09:15] Diego |
| FDD-WORKER-09 | `docs/FDD.md` | Premissa derivada | Sucesso = 2xx; 3xx não seguido | TRANSCRICAO | [09:34] Marcos |
| FDD-WORKER-10 | `docs/FDD.md` | Premissa derivada | Na partida, PROCESSING volta para PENDING | TRANSCRICAO | [09:24] Diego |
| FDD-WORKER-11 | `docs/FDD.md` | Premissa derivada | Graceful shutdown no modelo do server.ts | CODIGO | `src/server.ts` |
| FDD-WORKER-12 | `docs/FDD.md` | Decisão | Cada tentativa registrada no histórico | TRANSCRICAO | [09:34] Marcos |
| FDD-RETRY-01 | `docs/FDD.md` | Decisão | Calendário 1m/5m/30m/2h/12h (~14h36) | TRANSCRICAO | [09:17] Diego |
| FDD-RETRY-02 | `docs/FDD.md` | Premissa derivada | Backoff fixo, sem jitter | TRANSCRICAO | [09:17] Larissa |
| FDD-RETRY-03 | `docs/FDD.md` | Premissa derivada | Evento em retry não bloqueia posteriores (fora de ordem) | TRANSCRICAO | [09:12] Diego |
| FDD-DLQ-01 | `docs/FDD.md` | Decisão | Inserção na DLQ com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-DLQ-02 | `docs/FDD.md` | Questão em aberto | Linha da outbox fica FAILED (D7, opção A) | TRANSCRICAO | [09:08] Diego |
| FDD-DLQ-03 | `docs/FDD.md` | Premissa derivada | Falhas permanentes direto para a DLQ (64KB, sem secret, inativo) | TRANSCRICAO | [09:23] Sofia |
| FDD-REPLAY-01 | `docs/FDD.md` | Decisão | authenticate + requireRole(ADMIN) | TRANSCRICAO | [09:36] Sofia |
| FDD-REPLAY-02 | `docs/FDD.md` | Premissa derivada | Erros de DLQ inexistente ou já reprocessada | TRANSCRICAO | [09:18] Diego |
| FDD-REPLAY-03 | `docs/FDD.md` | Questão em aberto | Reativar linha original com mesmo event_id (D7) | TRANSCRICAO | [09:18] Diego |
| FDD-REPLAY-04 | `docs/FDD.md` | Decisão | Log de auditoria com userId | TRANSCRICAO | [09:36] Sofia |
| FDD-REPLAY-05 | `docs/FDD.md` | Premissa derivada | Nova falha gera novo registro na DLQ | TRANSCRICAO | [09:18] Diego |
| FDD-ROT-01 | `docs/FDD.md` | Premissa derivada | Secret nova com crypto.randomBytes(32) | TRANSCRICAO | [09:31] Marcos |
| FDD-ROT-02 | `docs/FDD.md` | Decisão | Secret anterior válida por 24h | TRANSCRICAO | [09:21] Sofia |
| FDD-ROT-03 | `docs/FDD.md` | Premissa derivada | Rotação permitida dentro do grace period | TRANSCRICAO | [09:22] Diego |
| FDD-ROT-04 | `docs/FDD.md` | Questão em aberto | Duas assinaturas em X-Signature no grace period (D2) | TRANSCRICAO | [09:21] Sofia |
| FDD-ROT-05 | `docs/FDD.md` | Decisão | Após 24h, a antiga deixa de valer | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-01 | `docs/FDD.md` | Contrato | Base /api/v1 | CODIGO | `src/app.ts` |
| FDD-CONTRATO-02 | `docs/FDD.md` | Contrato | Authorization Bearer via authenticate | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-CONTRATO-03 | `docs/FDD.md` | Contrato | Envelope { error: { code, message, details } } | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-CONTRATO-04 | `docs/FDD.md` | Premissa derivada | customer_id no path (proposta validada pelo responsável do projeto) | TRANSCRICAO | [09:32] Larissa |
| FDD-CONTRATO-05 | `docs/FDD.md` | Contrato | E1 POST /customers/:customerId/webhooks | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-06 | `docs/FDD.md` | Contrato | E2 GET /customers/:customerId/webhooks | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-07 | `docs/FDD.md` | Contrato | E3 PATCH /webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-08 | `docs/FDD.md` | Contrato | E4 DELETE /webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-09 | `docs/FDD.md` | Contrato | E5 GET /webhooks/:id/deliveries (últimas 100) | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-10 | `docs/FDD.md` | Contrato | E6 POST /webhooks/:id/rotate-secret (path proposto) | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-11 | `docs/FDD.md` | Contrato | E7 POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-12 | `docs/FDD.md` | Premissa derivada | Remoção lógica do webhook (deleted_at) | TRANSCRICAO | [09:18] Diego |
| FDD-CONTRATO-13 | `docs/FDD.md` | Premissa derivada | PENDING recusado em events (nenhuma transição termina em PENDING) | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-CONTRATO-14 | `docs/FDD.md` | Premissa derivada | Secret só na criação e na rotação | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-15 | `docs/FDD.md` | Premissa derivada | responseBody truncado em 4KB | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-16 | `docs/FDD.md` | Premissa derivada | Replay responde 202 Accepted | TRANSCRICAO | [09:18] Diego |
| FDD-CONTRATO-17 | `docs/FDD.md` | Questão em aberto | Como o ADMIN descobre o id da DLQ (FDD-3) | TRANSCRICAO | [09:18] Diego |
| FDD-CONTRATO-18 | `docs/FDD.md` | Premissa derivada | Listagem usa paginated() | CODIGO | `src/shared/http/response.ts` |
| FDD-CONTRATO-19 | `docs/FDD.md` | Premissa derivada | Campo secretRotationInProgress na listagem | TRANSCRICAO | [09:21] Sofia |
| FDD-ENTREGA-01 | `docs/FDD.md` | Contrato | Content-Type application/json | TRANSCRICAO | [09:44] Diego |
| FDD-ENTREGA-02 | `docs/FDD.md` | Contrato | X-Event-Id igual em todas as tentativas | TRANSCRICAO | [09:25] Diego |
| FDD-ENTREGA-03 | `docs/FDD.md` | Contrato | X-Webhook-Id com o id do cadastro | TRANSCRICAO | [09:44] Sofia |
| FDD-ENTREGA-04 | `docs/FDD.md` | Contrato | X-Timestamp com o momento do envio | TRANSCRICAO | [09:44] Diego |
| FDD-ENTREGA-05 | `docs/FDD.md` | Contrato | X-Signature = HMAC-SHA256 do corpo bruto | TRANSCRICAO | [09:20] Sofia |
| FDD-ENTREGA-06 | `docs/FDD.md` | Premissa derivada | Formato sha256=<hex> | TRANSCRICAO | [09:20] Sofia |
| FDD-ENTREGA-07 | `docs/FDD.md` | Contrato | Campos do corpo, sem items | TRANSCRICAO | [09:43] Diego |
| FDD-ENTREGA-08 | `docs/FDD.md` | Premissa derivada | Mapeamento dos campos a partir do model Order | CODIGO | `prisma/schema.prisma` |
| FDD-ENTREGA-09 | `docs/FDD.md` | Requisito Não Funcional | Corpo ≤ 65.536 bytes | TRANSCRICAO | [09:24] Diego |
| FDD-ENTREGA-10 | `docs/FDD.md` | Premissa derivada | Qualquer 2xx = entregue | TRANSCRICAO | [09:34] Marcos |
| FDD-ENTREGA-11 | `docs/FDD.md` | Premissa derivada | Exemplo de verificação HMAC para o portal do desenvolvedor | TRANSCRICAO | [09:20] Sofia |
| FDD-ENTREGA-12 | `docs/FDD.md` | Premissa derivada | Versionamento do contrato pelo event_type | TRANSCRICAO | [09:43] Diego |
| FDD-ERRO-01 | `docs/FDD.md` | Erro | WEBHOOK_NOT_FOUND (404) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | `docs/FDD.md` | Erro | WEBHOOK_INVALID_URL (400) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-03 | `docs/FDD.md` | Premissa derivada | WEBHOOK_CUSTOMER_NOT_FOUND (404) | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-04 | `docs/FDD.md` | Premissa derivada | WEBHOOK_INVALID_EVENTS (400) | TRANSCRICAO | [09:33] Marcos |
| FDD-ERRO-05 | `docs/FDD.md` | Premissa derivada | WEBHOOK_DEAD_LETTER_NOT_FOUND (404) | TRANSCRICAO | [09:18] Diego |
| FDD-ERRO-06 | `docs/FDD.md` | Premissa derivada | WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED (409) | TRANSCRICAO | [09:18] Diego |
| FDD-ERRO-07 | `docs/FDD.md` | Erro | FORBIDDEN reutilizado no replay sem ADMIN | TRANSCRICAO | [09:36] Sofia |
| FDD-ERRO-08 | `docs/FDD.md` | Erro | UNAUTHORIZED reutilizado | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-ERRO-09 | `docs/FDD.md` | Restrição | NotFoundError/ValidationError fixam o código: 404s estendem AppError | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-ERRO-10 | `docs/FDD.md` | Questão em aberto | validate() converte ZodError em VALIDATION_ERROR (tensão [09:23] × [09:28]) | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-ERRO-11 | `docs/FDD.md` | Premissa derivada | WEBHOOK_DELIVERY_TIMEOUT | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-12 | `docs/FDD.md` | Premissa derivada | WEBHOOK_DELIVERY_HTTP_ERROR | TRANSCRICAO | [09:15] Diego |
| FDD-ERRO-13 | `docs/FDD.md` | Premissa derivada | WEBHOOK_DELIVERY_NETWORK_ERROR | TRANSCRICAO | [09:14] Larissa |
| FDD-ERRO-14 | `docs/FDD.md` | Premissa derivada | WEBHOOK_RETRIES_EXHAUSTED | TRANSCRICAO | [09:17] Diego |
| FDD-ERRO-15 | `docs/FDD.md` | Premissa derivada | WEBHOOK_PAYLOAD_TOO_LARGE | TRANSCRICAO | [09:24] Diego |
| FDD-ERRO-16 | `docs/FDD.md` | Premissa derivada | WEBHOOK_SECRET_REQUIRED como salvaguarda no worker | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-17 | `docs/FDD.md` | Premissa derivada | WEBHOOK_INACTIVE | TRANSCRICAO | [09:21] Bruno |
| FDD-ERRO-18 | `docs/FDD.md` | Erro | Falha na outbox vira 500 pelo middleware atual | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-RES-01 | `docs/FDD.md` | Premissa derivada | Timeout via fetch nativo e AbortSignal.timeout | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | `docs/FDD.md` | Decisão | 5 retries com backoff fixo | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-03 | `docs/FDD.md` | Decisão | Fallback: DLQ e replay manual | TRANSCRICAO | [09:18] Diego |
| FDD-RES-04 | `docs/FDD.md` | Fora de escopo | Fallback por email fora desta fase | TRANSCRICAO | [09:37] Larissa |
| FDD-RES-05 | `docs/FDD.md` | Decisão | Idempotência pelo X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| FDD-RES-06 | `docs/FDD.md` | Premissa derivada | Recuperação de crash do worker | TRANSCRICAO | [09:24] Diego |
| FDD-RES-07 | `docs/FDD.md` | Premissa derivada | Banco indisponível: tenta no próximo tick | TRANSCRICAO | [09:09] Diego |
| FDD-RES-08 | `docs/FDD.md` | Decisão | Cliente lento não afeta a API | TRANSCRICAO | [09:04] Bruno |
| FDD-RES-09 | `docs/FDD.md` | Restrição | Escala limitada a um worker | TRANSCRICAO | [09:13] Diego |
| FDD-OBS-01 | `docs/FDD.md` | Decisão | Logs com o Pino existente | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | `docs/FDD.md` | Premissa derivada | Eventos de log de entrega (succeeded/failed/dlq) | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-03 | `docs/FDD.md` | Decisão | Log de auditoria do replay | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-04 | `docs/FDD.md` | Premissa derivada | Log emitido pelo worker, não dentro da transação | TRANSCRICAO | [09:41] Bruno |
| FDD-OBS-05 | `docs/FDD.md` | Premissa derivada | Mascarar *.secret em redactPaths | CODIGO | `src/shared/logger/index.ts` |
| FDD-OBS-06 | `docs/FDD.md` | Premissa derivada | Métrica de backlog de pendentes | TRANSCRICAO | [09:07] Bruno |
| FDD-OBS-07 | `docs/FDD.md` | Premissa derivada | Métrica de idade do pendente mais antigo | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-08 | `docs/FDD.md` | Premissa derivada | Métrica de taxa de sucesso | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-09 | `docs/FDD.md` | Premissa derivada | Métrica de duração das entregas | TRANSCRICAO | [09:42] Diego |
| FDD-OBS-10 | `docs/FDD.md` | Premissa derivada | Métrica de tamanho da DLQ | TRANSCRICAO | [09:18] Diego |
| FDD-OBS-11 | `docs/FDD.md` | Premissa derivada | Métrica de eventos por cliente por minuto | TRANSCRICAO | [09:39] Diego |
| FDD-OBS-12 | `docs/FDD.md` | Premissa derivada | Tracing sem OpenTelemetry (sem dependência nova) | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-13 | `docs/FDD.md` | Premissa derivada | Correlação a partir do log http_request com requestId | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-INT-01 | `docs/FDD.md` | Integração | changeStatus chama publishWebhookEvent(tx, ...) após o history | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | `docs/FDD.md` | Integração | Base das classes de erro do módulo | CODIGO | `src/shared/errors/app-error.ts` |
| FDD-INT-03 | `docs/FDD.md` | Integração | 409s estendem ConflictError(message, code) | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-INT-04 | `docs/FDD.md` | Integração | Error middleware sem alteração | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-INT-05 | `docs/FDD.md` | Integração | authenticate nos routers e requireRole no replay | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-06 | `docs/FDD.md` | Integração | validate() com webhook.schemas.ts | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-07 | `docs/FDD.md` | Integração | Três routers novos e tipo Controllers | CODIGO | `src/routes/index.ts` |
| FDD-INT-08 | `docs/FDD.md` | Integração | Rotas de customers não colidem com /:customerId/webhooks | CODIGO | `src/modules/customers/customer.routes.ts` |
| FDD-INT-09 | `docs/FDD.md` | Integração | Instanciar repository, service e controller em buildControllers | CODIGO | `src/app.ts` |
| FDD-INT-10 | `docs/FDD.md` | Integração | server.ts como modelo do src/worker.ts | CODIGO | `src/server.ts` |
| FDD-INT-11 | `docs/FDD.md` | Integração | createPrismaClient() no worker | CODIGO | `src/config/database.ts` |
| FDD-INT-12 | `docs/FDD.md` | Premissa derivada | Variáveis WEBHOOK_* opcionais no envSchema | CODIGO | `src/config/env.ts` |
| FDD-INT-13 | `docs/FDD.md` | Integração | Reuso do logger e redact | CODIGO | `src/shared/logger/index.ts` |
| FDD-INT-14 | `docs/FDD.md` | Integração | request-logger sem alteração | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-INT-15 | `docs/FDD.md` | Integração | OrderStatus define valores aceitos em events | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-INT-16 | `docs/FDD.md` | Integração | paginated() na listagem | CODIGO | `src/shared/http/response.ts` |
| FDD-INT-17 | `docs/FDD.md` | Integração | Modelos novos e relação em Customer; migration aditiva | CODIGO | `prisma/schema.prisma` |
| FDD-INT-18 | `docs/FDD.md` | Integração | Scripts worker e worker:dev | CODIGO | `package.json` |
| FDD-INT-19 | `docs/FDD.md` | Integração | tsconfig.build compila src/ (dist/worker.js) | CODIGO | `tsconfig.build.json` |
| FDD-INT-20 | `docs/FDD.md` | Integração | Limpeza das tabelas novas antes de customer.deleteMany() | CODIGO | `tests/setup.ts` |
| FDD-INT-21 | `docs/FDD.md` | Integração | Factory createTestWebhook | CODIGO | `tests/helpers/factories.ts` |
| FDD-DEP-01 | `docs/FDD.md` | Dependência | Revisão de segurança da Sofia | TRANSCRICAO | [09:46] Sofia |
| FDD-DEP-02 | `docs/FDD.md` | Dependência | Portal do desenvolvedor (Marcos) | TRANSCRICAO | [09:40] Marcos |
| FDD-DEP-03 | `docs/FDD.md` | Dependência | Node ≥ 20 com fetch e crypto nativos | CODIGO | `package.json` |
| FDD-DEP-04 | `docs/FDD.md` | Dependência | MySQL 8.0 | CODIGO | `docker-compose.yml` |
| FDD-COMPAT-01 | `docs/FDD.md` | Restrição | Nova falha da outbox impede mudança de status (intencional) | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-01 | `docs/FDD.md` | Critério de aceite | Atomicidade testada (commit, rollback, falha simulada) | TRANSCRICAO | [09:06] Diego |
| FDD-CA-02 | `docs/FDD.md` | Critério de aceite | Sem inscrito, nenhuma linha | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-03 | `docs/FDD.md` | Critério de aceite | Snapshot imune a alterações posteriores | TRANSCRICAO | [09:52] Larissa |
| FDD-CA-04 | `docs/FDD.md` | Critério de aceite | Headers e assinatura conferem | TRANSCRICAO | [09:44] Diego |
| FDD-CA-05 | `docs/FDD.md` | Critério de aceite | Histórico com no máximo 100 registros | TRANSCRICAO | [09:34] Marcos |
| FDD-CA-06 | `docs/FDD.md` | Critério de aceite | Primeiro envio ≤ 2s + rede com worker ocioso | TRANSCRICAO | [09:10] Larissa |
| FDD-CA-07 | `docs/FDD.md` | Critério de aceite | Timeout gera WEBHOOK_DELIVERY_TIMEOUT e retry | TRANSCRICAO | [09:42] Diego |
| FDD-CA-08 | `docs/FDD.md` | Critério de aceite | Calendário de retry e DLQ | TRANSCRICAO | [09:17] Diego |
| FDD-CA-09 | `docs/FDD.md` | Critério de aceite | Replay ADMIN com auditoria; OPERATOR 403 | TRANSCRICAO | [09:36] Sofia |
| FDD-CA-10 | `docs/FDD.md` | Critério de aceite | Reinício da API não interrompe o worker | TRANSCRICAO | [09:11] Diego |
| FDD-CA-11 | `docs/FDD.md` | Critério de aceite | Payload > 64KB não enviado | TRANSCRICAO | [09:24] Diego |
| FDD-CA-12 | `docs/FDD.md` | Critério de aceite | Rotação com 24h de validade dupla | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-13 | `docs/FDD.md` | Critério de aceite | http:// recusado; secret fora de logs | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-14 | `docs/FDD.md` | Premissa derivada | Logs por tentativa e métricas de backlog consultáveis (proposta) | TRANSCRICAO | [09:34] Marcos |
| FDD-CA-15 | `docs/FDD.md` | Critério de aceite | Regressão dos testes de pedidos | CODIGO | `tests/orders.test.ts` |
| FDD-RISK-01 | `docs/FDD.md` | Risco | Worker para e backlog estoura 10s | TRANSCRICAO | [09:11] Diego |
| FDD-RISK-02 | `docs/FDD.md` | Risco | Cliente não deduplica | TRANSCRICAO | [09:25] Sofia |
| FDD-RISK-03 | `docs/FDD.md` | Risco | Vazamento de secret | TRANSCRICAO | [09:22] Diego |
| FDD-RISK-04 | `docs/FDD.md` | Risco | changeStatus mais lento ou falhando por causa da outbox | TRANSCRICAO | [09:04] Bruno |
| FDD-RISK-05 | `docs/FDD.md` | Risco | Outbox cresce sem arquivamento | TRANSCRICAO | [09:08] Diego |
| FDD-RISK-06 | `docs/FDD.md` | Risco | Entrega fora de ordem após retry | TRANSCRICAO | [09:12] Diego |
| FDD-RISK-07 | `docs/FDD.md` | Risco | Sobrecarga do cliente sem rate limiting | TRANSCRICAO | [09:38] Diego |
| FDD-RISK-08 | `docs/FDD.md` | Risco | Sem vínculo User–Customer | TRANSCRICAO | [09:37] Sofia |
| FDD-RISK-09 | `docs/FDD.md` | Risco | Prazo não comporta revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| FDD-RISK-10 | `docs/FDD.md` | Risco | Bloqueio em fila por clientes lentos | TRANSCRICAO | [09:42] Diego |
| FDD-RISK-11 | `docs/FDD.md` | Risco | Duas instâncias do worker simultâneas | TRANSCRICAO | [09:13] Diego |
| FDD-RISK-12 | `docs/FDD.md` | Risco | SSRF em URLs cadastradas | TRANSCRICAO | [09:19] Sofia |
| FDD-PEND-01 | `docs/FDD.md` | Questão em aberto | FDD-1: erro de URL com detalhe ou código no topo | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-PEND-02 | `docs/FDD.md` | Questão em aberto | FDD-2: remoção lógica ou física | TRANSCRICAO | [09:33] Bruno |
| FDD-PEND-03 | `docs/FDD.md` | Questão em aberto | FDD-3: descoberta do id da DLQ | TRANSCRICAO | [09:35] Diego |
| FDD-PEND-04 | `docs/FDD.md` | Questão em aberto | FDD-4: publicar na criação do pedido | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-PEND-05 | `docs/FDD.md` | Questão em aberto | FDD-5: requestId × assinatura decidida | TRANSCRICAO | [09:41] Bruno |
| FDD-PEND-06 | `docs/FDD.md` | Questão em aberto | FDD-6: tratamento do bloqueio em fila | TRANSCRICAO | [09:42] Diego |
| FDD-PEND-07 | `docs/FDD.md` | Questão em aberto | FDD-7: SSRF | TRANSCRICAO | [09:46] Sofia |
| FDD-ATOR-01 | `docs/FDD.md` | Contexto | Ator: usuário autenticado que representa o cliente | TRANSCRICAO | [09:32] Marcos |
| FDD-ATOR-02 | `docs/FDD.md` | Contexto | Ator: ADMIN que reprocessa a DLQ | TRANSCRICAO | [09:36] Sofia |
| FDD-ATOR-03 | `docs/FDD.md` | Contexto | Ator: endpoint HTTPS do cliente | TRANSCRICAO | [09:23] Sofia |
| FDD-CTX-01 | `docs/FDD.md` | Contexto | Sem HLD formal; encaixe descrito pela arquitetura atual (/api/v1, módulos) | CODIGO | `src/app.ts` |
| FDD-SUP-01 | `docs/FDD.md` | Premissa derivada | Suposição: payload nunca perto de 64KB | TRANSCRICAO | [09:24] Diego |
| FDD-SUP-02 | `docs/FDD.md` | Premissa derivada | Suposição: um único worker em execução | TRANSCRICAO | [09:12] Diego |
| FDD-SUP-03 | `docs/FDD.md` | Premissa derivada | Suposição: clientes aceitam at-least-once e deduplicam | TRANSCRICAO | [09:26] Marcos |
| FDD-SUP-04 | `docs/FDD.md` | Premissa derivada | Suposição: poucos webhooks por customer (filtro em memória) | TRANSCRICAO | [09:34] Bruno |
| FDD-RESTR-01 | `docs/FDD.md` | Restrição | Sem infraestrutura nem biblioteca nova | TRANSCRICAO | [09:07] Diego |
| FDD-RESTR-02 | `docs/FDD.md` | Restrição | Transação de changeStatus já é pesada | TRANSCRICAO | [09:04] Bruno |
| FDD-RESTR-03 | `docs/FDD.md` | Restrição | error.middleware não deve mudar | TRANSCRICAO | [09:29] Bruno |
| FDD-RESTR-04 | `docs/FDD.md` | Restrição | Assinatura publishWebhookEvent decidida | TRANSCRICAO | [09:41] Bruno |
| FDD-RESTR-05 | `docs/FDD.md` | Restrição | IDs UUID | TRANSCRICAO | [09:51] Larissa |
| FDD-RESTR-06 | `docs/FDD.md` | Restrição | URL somente HTTPS | TRANSCRICAO | [09:23] Sofia |
| FDD-FLUXO-10 | `docs/FDD.md` | Premissa derivada | Diagrama de estados da outbox (D7 opção A) | TRANSCRICAO | [09:08] Diego |
| FDD-CTR-01 | `docs/FDD.md` | Contrato | Contrato 1: função publishWebhookEvent(tx, order, from, to) | TRANSCRICAO | [09:41] Bruno |
| FDD-CTR-02 | `docs/FDD.md` | Premissa derivada | Tipos TypeScript Prisma.TransactionClient, Order e OrderStatus | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-CTR-03 | `docs/FDD.md` | Restrição | Corpo das requisições até 1MB (express.json) | CODIGO | `src/app.ts` |
| FDD-CTR-04 | `docs/FDD.md` | Fora de escopo | Nenhum endpoint com rate limiting nesta fase | TRANSCRICAO | [09:39] Larissa |
| FDD-RES-10 | `docs/FDD.md` | Premissa derivada | Circuit breaker não adotado (não discutido; backoff espaça tentativas) | TRANSCRICAO | [09:15] Diego |
| FDD-RES-11 | `docs/FDD.md` | Premissa derivada | Fallback do cliente: conferir estado via GET /orders/:id | TRANSCRICAO | [09:43] Diego |
| FDD-INV-01 | `docs/FDD.md` | Decisão | Invariante: outbox existe sse o status commitou | TRANSCRICAO | [09:06] Diego |
| FDD-INV-02 | `docs/FDD.md` | Premissa derivada | Invariante: event_id estável entre tentativas | TRANSCRICAO | [09:25] Diego |
| FDD-INV-03 | `docs/FDD.md` | Decisão | Invariante: nenhuma entrega sem X-Signature | TRANSCRICAO | [09:22] Sofia |
| FDD-INV-04 | `docs/FDD.md` | Decisão | Invariante: nenhuma entrega acima de 64KB | TRANSCRICAO | [09:24] Larissa |
| FDD-INV-05 | `docs/FDD.md` | Decisão | Invariante: payload imutável após inserção | TRANSCRICAO | [09:52] Larissa |
| FDD-INV-06 | `docs/FDD.md` | Premissa derivada | Invariante: todo evento termina em DELIVERED ou DLQ | TRANSCRICAO | [09:15] Diego |
| FDD-INV-07 | `docs/FDD.md` | Premissa derivada | Invariante: secret nunca em logs ou leituras (proposta) | TRANSCRICAO | [09:22] Diego |
| FDD-OBS-14 | `docs/FDD.md` | Premissa derivada | Painel mínimo e alertas (idade > 10s, DLQ, worker sem tick) | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-15 | `docs/FDD.md` | Premissa derivada | Métricas sem rótulo por eventId/orderId (cardinalidade) | TRANSCRICAO | [09:39] Diego |
| FDD-OBS-16 | `docs/FDD.md` | Premissa derivada | Amostragem de 100% dos logs de entrega | TRANSCRICAO | [09:34] Marcos |
| FDD-DEP-05 | `docs/FDD.md` | Dependência | Prisma 5.22.0, Express 4.21.1, Zod 3.23.8, Pino 9.5.0, uuid 11.0.3 | CODIGO | `package.json` |
| FDD-COMPAT-02 | `docs/FDD.md` | Premissa derivada | Rollback da feature: parar worker e remover a chamada | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-CONT-01 | `docs/FDD.md` | Premissa derivada | Contingência R1: reiniciar worker; eventos seguem PENDING | TRANSCRICAO | [09:06] Diego |
| FDD-CONT-02 | `docs/FDD.md` | Premissa derivada | Contingência R3: nova rotação ou desativar webhook | TRANSCRICAO | [09:21] Sofia |
| FDD-CONT-03 | `docs/FDD.md` | Premissa derivada | Contingência R9: PM renegocia data com a Atlas | TRANSCRICAO | [09:47] Marcos |
| FDD-CONT-04 | `docs/FDD.md` | Premissa derivada | Contingência R10: reduzir batch/timeout por configuração | TRANSCRICAO | [09:42] Diego |
| FDD-CONT-05 | `docs/FDD.md` | Premissa derivada | Contingência R12: desativar webhook suspeito | TRANSCRICAO | [09:19] Sofia |

## Método de verificação

A tabela é gerada por um script que valida cada linha antes de escrever o arquivo:

1. todo `[hh:mm] Nome` precisa existir em `TRANSCRICAO.md` com aquele falante naquele minuto;
2. todo caminho com Fonte = CODIGO precisa existir no repositório;
3. nenhuma linha de Tipo "Decisão" pode descrever uma proposta;
4. os IDs são únicos.

Qualquer violação interrompe a geração.
