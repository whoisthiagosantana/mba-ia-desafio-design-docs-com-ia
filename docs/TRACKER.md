# Tracker de Rastreabilidade

Liga cada item dos documentos à origem. `TRANSCRICAO` aponta a fala em `TRANSCRICAO.md`; `CODIGO`, um arquivo do
repositório. O tipo `Proposta` marca o que esta redação propõe e a reunião não decidiu: a origem é o código que
apoia o ponto ou, na falta dele, a fala que o motiva, com a ressalva escrita na coluna de conteúdo. Em questões em
aberto e riscos, a origem é o que torna o ponto visível, não uma decisão sobre ele.

Convenções de ID sem rótulo literal no documento: `ADR-NNN` é a decisão; `-ALT-nn`, a n-ésima alternativa;
`-CON-nn`, a n-ésima consequência negativa; `FDD-ERR-nn`, a n-ésima linha da matriz de erros (seção 7);
`FDD-COMP-01` é a seção 4.1 e `FDD-DADOS-nn`, o n-ésimo modelo da seção 4.2.

**Totais:** 290 linhas; 229 com fonte TRANSCRICAO (79.0%) e 61 com fonte
CODIGO (21.0%). Há 37 linhas do tipo Proposta; **sem contá-las como transcrição**,
209 das 290 linhas têm fonte TRANSCRICAO (72.1%).

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|----|-----------|------|-------------------|-------|-------------|
| PRD-CTX-01 | docs/PRD.md | Contexto | Três clientes B2B pediram notificação em tempo real | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | docs/PRD.md | Contexto | Consultas periódicas tornam a integração lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-03 | docs/PRD.md | Contexto | Risco de a Atlas migrar; prazo citado | TRANSCRICAO | [09:00] Marcos |
| PRD-PUB-01 | docs/PRD.md | Contexto | Sistema integrador do cliente B2B | TRANSCRICAO | [09:00] Marcos |
| PRD-PUB-02 | docs/PRD.md | Contexto | Usuário que representa o cliente na API | TRANSCRICAO | [09:32] Marcos |
| PRD-PUB-03 | docs/PRD.md | Contexto | Desenvolvedor do cliente: histórico e nova secret | TRANSCRICAO | [09:34] Marcos |
| PRD-PUB-04 | docs/PRD.md | Contexto | Administrador que reprocessa falhas | TRANSCRICAO | [09:36] Sofia |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Menos de 10 s (p95 proposto) | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | 100% das mudanças assinadas registradas | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-03 | docs/PRD.md | Proposta | Meta de três clientes integrados (a fala só relata o pedido; não decide meta) | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-04 | docs/PRD.md | Objetivo | No máximo três sprints | TRANSCRICAO | [09:47] Larissa |
| PRD-OBJ-05 | docs/PRD.md | Objetivo | Janela de reenvio de quase 15 h | TRANSCRICAO | [09:17] Diego |
| PRD-INC-01 | docs/PRD.md | Requisito Funcional | Webhooks de saída para mudança de status | TRANSCRICAO | [09:02] Marcos |
| PRD-INC-02 | docs/PRD.md | Requisito Funcional | Cadastro, edição, remoção e listagem com filtro | TRANSCRICAO | [09:33] Bruno |
| PRD-INC-03 | docs/PRD.md | Requisito Funcional | Assinatura e rotação de secret | TRANSCRICAO | [09:22] Sofia |
| PRD-INC-04 | docs/PRD.md | Requisito Funcional | Reenvio, fila de falhas e reprocessamento | TRANSCRICAO | [09:18] Diego |
| PRD-INC-05 | docs/PRD.md | Requisito Funcional | Histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-FORA-01 | docs/PRD.md | Fora de escopo | Email de aviso (adiado) | TRANSCRICAO | [09:37] Larissa |
| PRD-FORA-02 | docs/PRD.md | Fora de escopo | Dashboard visual | TRANSCRICAO | [09:40] Larissa |
| PRD-FORA-03 | docs/PRD.md | Fora de escopo | Rate limiting (em aberto) | TRANSCRICAO | [09:39] Larissa |
| PRD-FORA-04 | docs/PRD.md | Fora de escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| PRD-FORA-05 | docs/PRD.md | Fora de escopo | Exatamente uma vez | TRANSCRICAO | [09:25] Diego |
| PRD-FORA-06 | docs/PRD.md | Fora de escopo | Ordem global | TRANSCRICAO | [09:13] Larissa |
| PRD-FORA-07 | docs/PRD.md | Fora de escopo | Arquivamento de entregues | TRANSCRICAO | [09:08] Diego |
| PRD-FORA-08 | docs/PRD.md | Fora de escopo | Itens do pedido na notificação | TRANSCRICAO | [09:43] Diego |
| PRD-FORA-09 | docs/PRD.md | Fora de escopo | Autorização mais rígida (adiada) | TRANSCRICAO | [09:37] Sofia |
| PRD-FORA-10 | docs/PRD.md | Fora de escopo | Vários processadores | TRANSCRICAO | [09:13] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Notificar mudança de status | TRANSCRICAO | [09:00] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Cadastrar endpoint com secret gerada | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Editar endpoint | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Remover endpoint | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Listar endpoints de um customer | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Filtro por status | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Conteúdo da notificação como snapshot | TRANSCRICAO | [09:43] Diego |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Identificadores, assinatura e momento na requisição | TRANSCRICAO | [09:44] Diego |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Verificação de origem e integridade | TRANSCRICAO | [09:19] Sofia |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Rotação de secret com 24 h | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Reenvio em 5 tentativas com intervalos definidos | TRANSCRICAO | [09:17] Larissa |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Preservar notificações esgotadas com motivo | TRANSCRICAO | [09:18] Diego |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Reprocessamento por ADMIN com registro | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-14 | docs/PRD.md | Requisito Funcional | Últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-15 | docs/PRD.md | Requisito Funcional | Identificador estável para deduplicação | TRANSCRICAO | [09:25] Diego |
| PRD-FR-16 | docs/PRD.md | Requisito Funcional | Estado ativo ou inativo do endpoint | TRANSCRICAO | [09:21] Bruno |
| PRD-RNF-01 | docs/PRD.md | Requisito Não Funcional | Menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| PRD-RNF-02 | docs/PRD.md | Requisito Não Funcional | Mudança de status independe do cliente | TRANSCRICAO | [09:04] Bruno |
| PRD-RNF-03 | docs/PRD.md | Requisito Não Funcional | Atomicidade entre status e evento | TRANSCRICAO | [09:40] Bruno |
| PRD-RNF-04 | docs/PRD.md | Requisito Não Funcional | Pelo menos uma vez | TRANSCRICAO | [09:24] Diego |
| PRD-RNF-05 | docs/PRD.md | Requisito Não Funcional | Timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| PRD-RNF-06 | docs/PRD.md | Requisito Não Funcional | Somente https | TRANSCRICAO | [09:23] Sofia |
| PRD-RNF-07 | docs/PRD.md | Requisito Não Funcional | Máximo de 64 KB | TRANSCRICAO | [09:24] Larissa |
| PRD-RNF-08 | docs/PRD.md | Requisito Não Funcional | Secret exclusiva por endpoint | TRANSCRICAO | [09:21] Sofia |
| PRD-RNF-09 | docs/PRD.md | Requisito Não Funcional | Autenticado; replay só ADMIN | TRANSCRICAO | [09:36] Larissa |
| PRD-RNF-10 | docs/PRD.md | Restrição | Ordem só por pedido com processador único | TRANSCRICAO | [09:13] Larissa |
| PRD-RNF-11 | docs/PRD.md | Requisito Não Funcional | Processo independente da API | TRANSCRICAO | [09:11] Diego |
| PRD-RNF-12 | docs/PRD.md | Restrição | Sem infraestrutura nova | TRANSCRICAO | [09:07] Diego |
| PRD-DEC-01 | docs/PRD.md | Trade-off | Assíncrono a partir do banco | TRANSCRICAO | [09:06] Diego |
| PRD-DEC-02 | docs/PRD.md | Trade-off | Processador separado a cada 2 s | TRANSCRICAO | [09:10] Larissa |
| PRD-DEC-03 | docs/PRD.md | Trade-off | Reenvios e fila de falhas | TRANSCRICAO | [09:17] Larissa |
| PRD-DEC-04 | docs/PRD.md | Trade-off | Assinatura com secret por endpoint | TRANSCRICAO | [09:22] Sofia |
| PRD-DEC-05 | docs/PRD.md | Trade-off | Pelo menos uma vez | TRANSCRICAO | [09:25] Diego |
| PRD-DEC-06 | docs/PRD.md | Trade-off | Reuso dos padrões | TRANSCRICAO | [09:30] Larissa |
| PRD-DEC-07 | docs/PRD.md | Trade-off | Retrato do pedido no momento da mudança | TRANSCRICAO | [09:52] Larissa |
| PRD-DEP-01 | docs/PRD.md | Dependência | Revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Portal do desenvolvedor | TRANSCRICAO | [09:40] Marcos |
| PRD-DEP-03 | docs/PRD.md | Dependência | Confirmação de prazo com clientes | TRANSCRICAO | [09:47] Marcos |
| PRD-DEP-04 | docs/PRD.md | Dependência | Alteração no módulo de pedidos | TRANSCRICAO | [09:40] Bruno |
| PRD-DEP-05 | docs/PRD.md | Dependência | Cliente com https, verificação e deduplicação | TRANSCRICAO | [09:20] Sofia |
| PRD-RISK-01 | docs/PRD.md | Risco | Perder a Atlas por atraso | TRANSCRICAO | [09:00] Marcos |
| PRD-RISK-02 | docs/PRD.md | Risco | Acesso entre customers ou auto-registro ADMIN | CODIGO | `src/modules/auth/auth.schemas.ts` |
| PRD-RISK-03 | docs/PRD.md | Risco | Vazamento de secret | TRANSCRICAO | [09:22] Diego |
| PRD-RISK-04 | docs/PRD.md | Risco | Notificação duplicada | TRANSCRICAO | [09:24] Diego |
| PRD-RISK-05 | docs/PRD.md | Risco | Volume alto sem rate limiting | TRANSCRICAO | [09:38] Diego |
| PRD-RISK-06 | docs/PRD.md | Risco | Cliente lento atrasa os demais | TRANSCRICAO | [09:42] Diego |
| PRD-RISK-07 | docs/PRD.md | Risco | Queda maior que a janela de reenvio | TRANSCRICAO | [09:17] Marcos |
| PRD-RISK-08 | docs/PRD.md | Risco | Regressão ou falha no registro bloqueando status | TRANSCRICAO | [09:40] Bruno |
| PRD-RISK-09 | docs/PRD.md | Proposta | Sugerir o tema de rede interna à revisão (a fala só prevê a revisão; não decide restrição) | TRANSCRICAO | [09:46] Sofia |
| PRD-RISK-10 | docs/PRD.md | Risco | Reenvio entregar status fora de ordem | TRANSCRICAO | [09:12] Diego |
| PRD-RISK-11 | docs/PRD.md | Risco | Envio parado sem alerta; o health check atual cobre só a API | CODIGO | `src/app.ts` |
| PRD-AC-01 | docs/PRD.md | Critério de aceite | Cadastro https com status e secret | TRANSCRICAO | [09:31] Marcos |
| PRD-AC-02 | docs/PRD.md | Critério de aceite | Notificação assinada dentro da meta | TRANSCRICAO | [09:02] Marcos |
| PRD-AC-03 | docs/PRD.md | Critério de aceite | Status não assinado não notifica | TRANSCRICAO | [09:34] Bruno |
| PRD-AC-04 | docs/PRD.md | Critério de aceite | http é recusado | TRANSCRICAO | [09:23] Sofia |
| PRD-AC-05 | docs/PRD.md | Critério de aceite | Reenvios e disponibilidade para reprocesso | TRANSCRICAO | [09:17] Larissa |
| PRD-AC-06 | docs/PRD.md | Critério de aceite | Replay por ADMIN com registro | TRANSCRICAO | [09:36] Sofia |
| PRD-AC-07 | docs/PRD.md | Critério de aceite | Secret anterior funciona por 24 h | TRANSCRICAO | [09:21] Sofia |
| PRD-AC-08 | docs/PRD.md | Critério de aceite | Últimas 100 entregas com detalhes | TRANSCRICAO | [09:34] Marcos |
| PRD-AC-09 | docs/PRD.md | Critério de aceite | Revisão de segurança concluída | TRANSCRICAO | [09:49] Sofia |
| PRD-AC-10 | docs/PRD.md | Critério de aceite | Sem registro do evento, status não muda | TRANSCRICAO | [09:40] Bruno |
| PRD-AC-11 | docs/PRD.md | Critério de aceite | Editar, remover, listar, ativar e desativar | TRANSCRICAO | [09:33] Bruno |
| PRD-AC-12 | docs/PRD.md | Critério de aceite | Limites de tempo e tamanho respeitados e identificador estável | TRANSCRICAO | [09:42] Diego |
| PRD-TEST-01 | docs/PRD.md | Teste | Integração com pedidos, incluindo rollback | CODIGO | `tests/orders.test.ts` |
| PRD-TEST-02 | docs/PRD.md | Proposta | Reenvio e fila de falhas com simulação, apoiados nos auxiliares de teste | CODIGO | `tests/helpers/factories.ts` |
| PRD-TEST-03 | docs/PRD.md | Teste | Ponta a ponta com medição de tempo | TRANSCRICAO | [09:46] Larissa |
| PRD-TEST-04 | docs/PRD.md | Teste | Revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| PRD-TEST-05 | docs/PRD.md | Teste | Suíte existente como regressão | CODIGO | `tests/setup.ts` |
| PRD-TEST-06 | docs/PRD.md | Proposta | Validação gradual com um cliente (a fala só relata o pedido; não decide a validação) | TRANSCRICAO | [09:00] Marcos |
| RFC-PROP-01 | docs/RFC.md | Decisão | Captura do evento na transação | TRANSCRICAO | [09:40] Bruno |
| RFC-PROP-02 | docs/RFC.md | Decisão | Worker único em ordem de criação, timeout de 10 s | TRANSCRICAO | [09:13] Larissa |
| RFC-PROP-03 | docs/RFC.md | Decisão | Backoff crescente e DLQ com replay manual | TRANSCRICAO | [09:18] Diego |
| RFC-PROP-04 | docs/RFC.md | Decisão | https, assinatura, secret por endpoint e teto de 64 KB | TRANSCRICAO | [09:22] Sofia |
| RFC-PROP-05 | docs/RFC.md | Requisito Funcional | Configuração, rotação e histórico por API, sem painel | TRANSCRICAO | [09:40] Larissa |
| RFC-PROP-06 | docs/RFC.md | Decisão | Módulo webhooks reaproveitando os padrões | TRANSCRICAO | [09:27] Bruno |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Disparo síncrono | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Redis Streams ou similar | TRANSCRICAO | [09:07] Larissa |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Trigger no banco | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Retry indefinido | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa descartada | Apenas 3 tentativas | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-07 | docs/RFC.md | Alternativa descartada | Renderizar payload só no envio | TRANSCRICAO | [09:52] Larissa |
| RFC-QA-1 | docs/RFC.md | Questão em aberto | Rate limiting de saída | TRANSCRICAO | [09:39] Larissa |
| RFC-QA-2 | docs/RFC.md | Questão em aberto | Aviso por email (adiado) | TRANSCRICAO | [09:37] Larissa |
| RFC-QA-3 | docs/RFC.md | Questão em aberto | Escalar workers sem perder a ordem | TRANSCRICAO | [09:13] Diego |
| RFC-QA-4 | docs/RFC.md | Questão em aberto | Endurecer autorização da configuração | TRANSCRICAO | [09:37] Sofia |
| RFC-QA-5 | docs/RFC.md | Questão em aberto | Sem vínculo usuário-customer e registro público aceita ADMIN | CODIGO | `src/modules/auth/auth.schemas.ts` |
| RFC-QA-6 | docs/RFC.md | Questão em aberto | 5 tentativas incluem o envio original? | TRANSCRICAO | [09:48] Larissa |
| RFC-QA-7 | docs/RFC.md | Questão em aberto | Efeito do reenvio sobre a ordem (lacuna; a fala descreve a ordem com worker único) | TRANSCRICAO | [09:12] Diego |
| RFC-QA-8 | docs/RFC.md | Questão em aberto | Assinatura, nova rotação e revogação (lacuna; a fala só decide as 24 h) | TRANSCRICAO | [09:21] Sofia |
| RFC-RISK-01 | docs/RFC.md | Risco | Usuário recebe eventos de customer alheio | CODIGO | `src/modules/auth/auth.schemas.ts` |
| RFC-RISK-02 | docs/RFC.md | Proposta | Sugestão sobre SSRF à revisão de segurança (a fala só prevê a revisão; não decide restrição de destino) | TRANSCRICAO | [09:46] Sofia |
| RFC-RISK-03 | docs/RFC.md | Risco | Vazamento de secret | TRANSCRICAO | [09:22] Diego |
| RFC-RISK-04 | docs/RFC.md | Risco | Publicação derruba ou alonga a mudança de status | TRANSCRICAO | [09:40] Bruno |
| RFC-RISK-05 | docs/RFC.md | Risco | Endpoint lento fura a meta de 10 s | TRANSCRICAO | [09:42] Diego |
| RFC-RISK-06 | docs/RFC.md | Risco | Worker parado não aparece no health check; evento interrompido | CODIGO | `src/app.ts` |
| RFC-RISK-07 | docs/RFC.md | Risco | X-Timestamp não assinado | TRANSCRICAO | [09:44] Diego |
| RFC-RISK-08 | docs/RFC.md | Risco | Cliente não deduplica | TRANSCRICAO | [09:26] Marcos |
| RFC-RISK-09 | docs/RFC.md | Risco | Prazo pedido pela Atlas | TRANSCRICAO | [09:45] Marcos |
| FDD-OBJ-01 | docs/FDD.md | Objetivo | Nenhuma mudança assinada sem evento gravado | TRANSCRICAO | [09:40] Bruno |
| FDD-OBJ-02 | docs/FDD.md | Objetivo | Entrega em menos de 10 s em condições normais | TRANSCRICAO | [09:02] Marcos |
| FDD-OBJ-03 | docs/FDD.md | Objetivo | Cliente indisponível não afeta a API de pedidos | TRANSCRICAO | [09:04] Bruno |
| FDD-OBJ-04 | docs/FDD.md | Objetivo | At-least-once com identificador estável | TRANSCRICAO | [09:24] Diego |
| FDD-OBJ-05 | docs/FDD.md | Objetivo | Origem e integridade verificáveis | TRANSCRICAO | [09:19] Sofia |
| FDD-OBJ-06 | docs/FDD.md | Objetivo | Reuso dos padrões, sem infraestrutura nova | TRANSCRICAO | [09:30] Larissa |
| FDD-EXC-01 | docs/FDD.md | Fora de escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| FDD-EXC-02 | docs/FDD.md | Fora de escopo | Aviso por email | TRANSCRICAO | [09:37] Larissa |
| FDD-EXC-03 | docs/FDD.md | Fora de escopo | Dashboard visual | TRANSCRICAO | [09:40] Larissa |
| FDD-EXC-04 | docs/FDD.md | Fora de escopo | Rate limiting de saída | TRANSCRICAO | [09:39] Larissa |
| FDD-EXC-05 | docs/FDD.md | Fora de escopo | Arquivamento da outbox | TRANSCRICAO | [09:08] Diego |
| FDD-EXC-06 | docs/FDD.md | Fora de escopo | Múltiplos workers | TRANSCRICAO | [09:13] Diego |
| FDD-EXC-07 | docs/FDD.md | Fora de escopo | Exactly-once | TRANSCRICAO | [09:25] Diego |
| FDD-COMP-01 | docs/FDD.md | Decisão | Módulo novo webhooks e entry-point do worker | TRANSCRICAO | [09:28] Bruno |
| FDD-DADOS-01 | docs/FDD.md | Modelo de dados | webhook_endpoints: url, secret, customer, status e ativo | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-02 | docs/FDD.md | Modelo de dados | webhook_outbox com status e índices | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-03 | docs/FDD.md | Proposta | Tabela webhook_deliveries para o histórico, acrescentada ao schema | CODIGO | `prisma/schema.prisma` |
| FDD-DADOS-04 | docs/FDD.md | Modelo de dados | webhook_dead_letter com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | Criação do evento na outbox via publishWebhookEvent(tx) | TRANSCRICAO | [09:41] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Processamento pelo worker em polling | TRANSCRICAO | [09:09] Diego |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Retry com backoff | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | DLQ e replay manual | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-05 | docs/FDD.md | Fluxo | Rotação de secret com 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-PROP-01 | docs/FDD.md | Proposta | Teto de 64 KB verificado na inserção, dentro da transação do changeStatus | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-PROP-02 | docs/FDD.md | Proposta | Uma linha de outbox por endpoint (a fala cria o X-Webhook-Id; não decide a granularidade) | TRANSCRICAO | [09:44] Sofia |
| FDD-PROP-03 | docs/FDD.md | Proposta | Pendentes de endpoint desativado ou removido (a fala só lista o CRUD; não decide isso) | TRANSCRICAO | [09:33] Bruno |
| FDD-PROP-04 | docs/FDD.md | Proposta | customer_id no body na criação e na query na listagem, como em pedidos | CODIGO | `src/modules/orders/order.schemas.ts` |
| FDD-PROP-05 | docs/FDD.md | Proposta | Replay mantém X-Event-Id e zera tentativas (a fala só recoloca como pendente; não decide isso) | TRANSCRICAO | [09:18] Diego |
| FDD-PROP-06 | docs/FDD.md | Proposta | Somente 2xx confirma (a fala só trata o timeout; não decide o critério de sucesso) | TRANSCRICAO | [09:42] Diego |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | POST /api/v1/webhooks | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | GET /api/v1/webhooks por customer | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | PATCH /api/v1/webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | DELETE /api/v1/webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | POST rotate-secret (caminho proposto) | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | GET /api/v1/webhooks/:id/deliveries, últimas 100 | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | POST replay de DLQ, role ADMIN | TRANSCRICAO | [09:36] Sofia |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Requisição ao cliente: headers | TRANSCRICAO | [09:44] Diego |
| FDD-ERR-01 | docs/FDD.md | Código de erro | WEBHOOK_NOT_FOUND | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | docs/FDD.md | Código de erro | WEBHOOK_CUSTOMER_NOT_FOUND | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-ERR-03 | docs/FDD.md | Código de erro | WEBHOOK_INVALID_URL | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-04 | docs/FDD.md | Proposta | Nome WEBHOOK_PAYLOAD_TOO_LARGE, sobre a subclasse HTTP existente | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-ERR-05 | docs/FDD.md | Código de erro | WEBHOOK_SECRET_REQUIRED | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-06 | docs/FDD.md | Proposta | Nome WEBHOOK_INACTIVE, sobre a subclasse HTTP existente | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-ERR-07 | docs/FDD.md | Proposta | Nome WEBHOOK_DEAD_LETTER_NOT_FOUND, sobre AppError | CODIGO | `src/shared/errors/app-error.ts` |
| FDD-ERR-08 | docs/FDD.md | Proposta | Nome WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED, sobre a subclasse HTTP existente | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-ERR-09 | docs/FDD.md | Proposta | Nome WEBHOOK_DELIVERY_TIMEOUT, erro interno no padrão AppError | CODIGO | `src/shared/errors/app-error.ts` |
| FDD-ERR-10 | docs/FDD.md | Proposta | Nome WEBHOOK_DELIVERY_FAILED, erro interno no padrão AppError | CODIGO | `src/shared/errors/app-error.ts` |
| FDD-ERR-11 | docs/FDD.md | Proposta | Nome WEBHOOK_DELIVERY_NETWORK_ERROR, erro interno no padrão AppError | CODIGO | `src/shared/errors/app-error.ts` |
| FDD-RES-01 | docs/FDD.md | Requisito Não Funcional | Timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Decisão | Backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-03 | docs/FDD.md | Decisão | DLQ separada com replay manual | TRANSCRICAO | [09:18] Diego |
| FDD-RES-04 | docs/FDD.md | Proposta | Sem canal alternativo; o cliente consulta o pedido pela rota existente | CODIGO | `src/modules/orders/order.routes.ts` |
| FDD-RES-05 | docs/FDD.md | Proposta | Recuperação de linhas órfãs (a fala cita o status processando; não decide a recuperação) | TRANSCRICAO | [09:08] Diego |
| FDD-RES-06 | docs/FDD.md | Proposta | Shutdown aguardando o item em curso | CODIGO | `src/server.ts` |
| FDD-RES-07 | docs/FDD.md | Proposta | Erro não encerra o loop nem trava a fila (a fala trata de retry; não decide isso) | TRANSCRICAO | [09:15] Diego |
| FDD-RES-08 | docs/FDD.md | Decisão | Eventos persistem na outbox com worker parado | TRANSCRICAO | [09:06] Diego |
| FDD-OBS-01 | docs/FDD.md | Proposta | Logs Pino com campos de correlação e redação ampliada | CODIGO | `src/shared/logger/index.ts` |
| FDD-OBS-02 | docs/FDD.md | Proposta | Métricas emitidas como log, sem biblioteca nova | CODIGO | `package.json` |
| FDD-OBS-03 | docs/FDD.md | Proposta | Trilha por requestId, orderId e eventId | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-DEP-01 | docs/FDD.md | Dependência | MySQL existente | CODIGO | `docker-compose.yml` |
| FDD-DEP-02 | docs/FDD.md | Dependência | Node 20+ e bibliotecas já instaladas | CODIGO | `package.json` |
| FDD-DEP-03 | docs/FDD.md | Proposta | Migração aditiva e ordem de implantação | CODIGO | `prisma/schema.prisma` |
| FDD-DEP-04 | docs/FDD.md | Restrição | Worker precisa das variáveis validadas, inclusive JWT_SECRET | CODIGO | `src/config/env.ts` |
| FDD-DEP-05 | docs/FDD.md | Restrição | Compatibilidade dos endpoints atuais | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-DEP-06 | docs/FDD.md | Dependência | Revisão de segurança de 2 dias úteis | TRANSCRICAO | [09:46] Sofia |
| FDD-DEP-07 | docs/FDD.md | Dependência | Documentação no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| FDD-INT-01 | docs/FDD.md | Integração | changeStatus chama publishWebhookEvent na transação | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | docs/FDD.md | Integração | Máquina de estados define status assináveis | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-INT-03 | docs/FDD.md | Integração | AppError como base dos erros WEBHOOK_ | CODIGO | `src/shared/errors/app-error.ts` |
| FDD-INT-04 | docs/FDD.md | Integração | Subclasses HTTP com código | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-INT-05 | docs/FDD.md | Integração | Middleware de erro sem alteração | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-INT-06 | docs/FDD.md | Integração | authenticate e requireRole | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-07 | docs/FDD.md | Integração | validate() e regra de https no service | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-08 | docs/FDD.md | Integração | Instanciação em buildControllers | CODIGO | `src/app.ts` |
| FDD-INT-09 | docs/FDD.md | Integração | Montagem das rotas | CODIGO | `src/routes/index.ts` |
| FDD-INT-10 | docs/FDD.md | Integração | Molde da entry-point do worker | CODIGO | `src/server.ts` |
| FDD-INT-11 | docs/FDD.md | Integração | PrismaClient próprio no worker | CODIGO | `src/config/database.ts` |
| FDD-INT-12 | docs/FDD.md | Integração | Mesmo logger com redação ampliada | CODIGO | `src/shared/logger/index.ts` |
| FDD-INT-13 | docs/FDD.md | Integração | Modelos novos e relação em Customer | CODIGO | `prisma/schema.prisma` |
| FDD-INT-14 | docs/FDD.md | Integração | Script do worker | CODIGO | `package.json` |
| FDD-INT-15 | docs/FDD.md | Integração | Limpeza das tabelas novas nos testes | CODIGO | `tests/setup.ts` |
| FDD-INT-16 | docs/FDD.md | Integração | Fábrica de endpoint de teste | CODIGO | `tests/helpers/factories.ts` |
| FDD-AC-01 | docs/FDD.md | Proposta | Uma linha por endpoint interessado (a fala só decide não inserir sem interessado; não decide a granularidade) | TRANSCRICAO | [09:34] Bruno |
| FDD-AC-02 | docs/FDD.md | Critério de aceite | Falha na outbox desfaz status, histórico e estoque | TRANSCRICAO | [09:40] Bruno |
| FDD-AC-03 | docs/FDD.md | Critério de aceite | Entrega em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-AC-04 | docs/FDD.md | Critério de aceite | Assinatura válida só com a secret do endpoint | TRANSCRICAO | [09:21] Sofia |
| FDD-AC-05 | docs/FDD.md | Critério de aceite | Timeout agenda reenvio | TRANSCRICAO | [09:42] Diego |
| FDD-AC-06 | docs/FDD.md | Proposta | Cinco reenvios e depois DLQ (a fala dá os intervalos e cerca de 15 h; não decide a contagem) | TRANSCRICAO | [09:17] Diego |
| FDD-AC-07 | docs/FDD.md | Critério de aceite | Replay só ADMIN, com auditoria | TRANSCRICAO | [09:36] Sofia |
| FDD-AC-08 | docs/FDD.md | Critério de aceite | URL http é recusada | TRANSCRICAO | [09:23] Sofia |
| FDD-AC-09 | docs/FDD.md | Critério de aceite | Duas secrets válidas por 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-AC-10 | docs/FDD.md | Critério de aceite | Histórico com no máximo 100 itens | TRANSCRICAO | [09:34] Marcos |
| FDD-AC-11 | docs/FDD.md | Critério de aceite | Nenhum log contém secret | CODIGO | `src/shared/logger/index.ts` |
| FDD-AC-12 | docs/FDD.md | Critério de aceite | API e worker reiniciam de forma independente | TRANSCRICAO | [09:11] Diego |
| FDD-AC-13 | docs/FDD.md | Proposta | Tratamento de endpoint desativado ou removido (a fala só lista o CRUD; não decide isso) | TRANSCRICAO | [09:33] Bruno |
| FDD-AC-14 | docs/FDD.md | Proposta | Testes dos erros defensivos de tamanho e secret (a fala dá o limite; não decide o teste) | TRANSCRICAO | [09:24] Larissa |
| FDD-RISK-01 | docs/FDD.md | Risco | Acesso entre customers e auto-registro ADMIN | CODIGO | `src/modules/auth/auth.schemas.ts` |
| FDD-RISK-02 | docs/FDD.md | Proposta | Sugestão sobre SSRF à revisão de segurança (a fala só prevê a revisão; não decide restrição de destino) | TRANSCRICAO | [09:46] Sofia |
| FDD-RISK-03 | docs/FDD.md | Risco | Endpoint lento no worker sequencial | TRANSCRICAO | [09:42] Diego |
| FDD-RISK-04 | docs/FDD.md | Risco | Transação mais longa no changeStatus | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-RISK-05 | docs/FDD.md | Risco | Secret recuperável no banco | TRANSCRICAO | [09:46] Sofia |
| FDD-RISK-06 | docs/FDD.md | Risco | Crescimento sem arquivamento | TRANSCRICAO | [09:08] Diego |
| FDD-RISK-07 | docs/FDD.md | Risco | Duas instâncias do worker por engano | TRANSCRICAO | [09:12] Diego |
| FDD-RISK-08 | docs/FDD.md | Risco | O reenvio pode reordenar; ordem aceita como limitação conhecida | TRANSCRICAO | [09:13] Larissa |
| FDD-RISK-09 | docs/FDD.md | Risco | Concorrência preexistente no changeStatus | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Outbox no MySQL, gravada na mesma transação da mudança de status | TRANSCRICAO | [09:08] Larissa |
| ADR-001-ALT-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Disparo síncrono dentro do changeStatus | TRANSCRICAO | [09:04] Bruno |
| ADR-001-ALT-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Redis Streams ou fila externa | TRANSCRICAO | [09:07] Larissa |
| ADR-001-CON-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Defeito na publicação pode impedir a mudança de status | TRANSCRICAO | [09:40] Bruno |
| ADR-001-CON-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Entrega deixa de ser imediata e depende do worker | TRANSCRICAO | [09:06] Diego |
| ADR-001-CON-03 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Tabela cresce; arquivamento fora do escopo | TRANSCRICAO | [09:08] Diego |
| ADR-001-CON-04 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | MySQL transacional recebe consulta do worker a cada 2 s | TRANSCRICAO | [09:09] Diego |
| ADR-002 | docs/adrs/ADR-002-retry-com-backoff-exponencial-e-dlq.md | Decisão | 5 tentativas com backoff 1m/5m/30m/2h/12h, depois DLQ | TRANSCRICAO | [09:17] Larissa |
| ADR-002-ALT-01 | docs/adrs/ADR-002-retry-com-backoff-exponencial-e-dlq.md | Alternativa descartada | Retry indefinido | TRANSCRICAO | [09:15] Diego |
| ADR-002-ALT-02 | docs/adrs/ADR-002-retry-com-backoff-exponencial-e-dlq.md | Alternativa descartada | Apenas 3 tentativas | TRANSCRICAO | [09:16] Bruno |
| ADR-002-ALT-03 | docs/adrs/ADR-002-retry-com-backoff-exponencial-e-dlq.md | Alternativa descartada | Marcar failed na própria outbox | TRANSCRICAO | [09:18] Diego |
| ADR-002-CON-01 | docs/adrs/ADR-002-retry-com-backoff-exponencial-e-dlq.md | Trade-off | Queda acima de cerca de 15 h exige replay manual | TRANSCRICAO | [09:17] Marcos |
| ADR-002-CON-02 | docs/adrs/ADR-002-retry-com-backoff-exponencial-e-dlq.md | Trade-off | Sem aviso por email ao cliente | TRANSCRICAO | [09:37] Larissa |
| ADR-002-CON-03 | docs/adrs/ADR-002-retry-com-backoff-exponencial-e-dlq.md | Risco | Reenvio pode quebrar a ordem por pedido | TRANSCRICAO | [09:12] Diego |
| ADR-002-CON-04 | docs/adrs/ADR-002-retry-com-backoff-exponencial-e-dlq.md | Trade-off | Duas tabelas a manter consistentes | TRANSCRICAO | [09:18] Diego |
| ADR-003 | docs/adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 do corpo, secret por endpoint, rotação com 24 h | TRANSCRICAO | [09:22] Sofia |
| ADR-003-ALT-01 | docs/adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md | Alternativa descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| ADR-003-ALT-02 | docs/adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md | Proposta | Alternativa Somente TLS, plausível e não debatida (a fala só expõe o requisito; não decide sobre TLS) | TRANSCRICAO | [09:19] Sofia |
| ADR-003-CON-01 | docs/adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Secret precisa ser recuperável, diferente do hash de senha | CODIGO | `src/modules/users/user.service.ts` |
| ADR-003-CON-02 | docs/adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md | Risco | Redação do logger não cobre secrets de webhook | CODIGO | `src/shared/logger/index.ts` |
| ADR-003-CON-03 | docs/adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md | Questão em aberto | Assinatura durante o grace period não definida | TRANSCRICAO | [09:21] Sofia |
| ADR-003-CON-04 | docs/adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Secret vazada ainda vale 24 h após a rotação | TRANSCRICAO | [09:21] Sofia |
| ADR-003-CON-05 | docs/adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md | Trade-off | X-Timestamp fica fora da assinatura do corpo | TRANSCRICAO | [09:44] Diego |
| ADR-004 | docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md | Decisão | At-least-once com X-Event-Id para deduplicação no cliente | TRANSCRICAO | [09:26] Larissa |
| ADR-004-ALT-01 | docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| ADR-004-ALT-02 | docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md | Proposta | Alternativa At-most-once, plausível e não debatida (a fala trata do retry; não decide isso) | TRANSCRICAO | [09:15] Diego |
| ADR-004-CON-01 | docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md | Trade-off | Responsabilidade de deduplicar fica com o cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-004-CON-02 | docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md | Trade-off | Cliente precisa guardar IDs além da janela de retry | TRANSCRICAO | [09:18] Diego |
| ADR-004-CON-03 | docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md | Proposta | Replay preserva o X-Event-Id (a fala só recoloca como pendente; não decide o identificador) | TRANSCRICAO | [09:18] Diego |
| ADR-004-CON-04 | docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md | Proposta | Um X-Event-Id por par evento e endpoint (a fala cria o X-Webhook-Id; não decide isso) | TRANSCRICAO | [09:44] Sofia |
| ADR-005 | docs/adrs/ADR-005-worker-separado-em-polling.md | Decisão | Worker em processo separado, polling de 2 s, instância única | TRANSCRICAO | [09:10] Larissa |
| ADR-005-ALT-01 | docs/adrs/ADR-005-worker-separado-em-polling.md | Alternativa descartada | Trigger no banco para acordar o worker | TRANSCRICAO | [09:09] Bruno |
| ADR-005-ALT-02 | docs/adrs/ADR-005-worker-separado-em-polling.md | Alternativa descartada | Worker dentro do processo da API | TRANSCRICAO | [09:11] Diego |
| ADR-005-ALT-03 | docs/adrs/ADR-005-worker-separado-em-polling.md | Alternativa descartada | Vários workers em paralelo (adiado) | TRANSCRICAO | [09:13] Diego |
| ADR-005-CON-01 | docs/adrs/ADR-005-worker-separado-em-polling.md | Trade-off | Polling acrescenta até 2 s e consulta sem trabalho | TRANSCRICAO | [09:10] Larissa |
| ADR-005-CON-02 | docs/adrs/ADR-005-worker-separado-em-polling.md | Risco | Worker parado não aparece no health check da API | CODIGO | `src/app.ts` |
| ADR-005-CON-03 | docs/adrs/ADR-005-worker-separado-em-polling.md | Risco | Evento órfão em processando após queda | TRANSCRICAO | [09:08] Diego |
| ADR-005-CON-04 | docs/adrs/ADR-005-worker-separado-em-polling.md | Risco | Shutdown do molde não espera trabalho em andamento | CODIGO | `src/server.ts` |
| ADR-005-CON-05 | docs/adrs/ADR-005-worker-separado-em-polling.md | Risco | Reenvio pode entregar status fora de ordem | TRANSCRICAO | [09:12] Larissa |
| ADR-005-CON-06 | docs/adrs/ADR-005-worker-separado-em-polling.md | Risco | Endpoint lento atrasa os demais no worker único | TRANSCRICAO | [09:42] Diego |
| ADR-005-CON-07 | docs/adrs/ADR-005-worker-separado-em-polling.md | Trade-off | Escalar exigirá revisitar a decisão | TRANSCRICAO | [09:13] Bruno |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reuso máximo de módulos, AppError, Pino, error middleware e Zod | TRANSCRICAO | [09:30] Larissa |
| ADR-006-ALT-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Alternativa descartada | Injetar repository de webhooks no OrderService | TRANSCRICAO | [09:41] Diego |
| ADR-006-ALT-02 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Alternativa descartada | Serviço separado com stack própria (plausível, não debatida) | CODIGO | `src/app.ts` |
| ADR-006-CON-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Trade-off | OrderService passa a depender de função do módulo de webhooks | TRANSCRICAO | [09:41] Bruno |
| ADR-006-CON-02 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Trade-off | Função com tx é menos substituível em testes | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-006-CON-03 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Classes de erro existentes fixam o próprio código | CODIGO | `src/shared/errors/http-errors.ts` |
| ADR-006-CON-04 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | validate() converte falha Zod em VALIDATION_ERROR | CODIGO | `src/middlewares/validate.middleware.ts` |
| ADR-006-CON-05 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Logger fixa o nome do serviço; worker precisa se diferenciar | CODIGO | `src/shared/logger/index.ts` |
| ADR-006-CON-06 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Projeto não tem biblioteca de métricas nem tracing | CODIGO | `package.json` |
| ADR-007 | docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md | Decisão | Payload snapshot e filtro de status aplicados na inserção | TRANSCRICAO | [09:52] Bruno |
| ADR-007-ALT-01 | docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md | Alternativa descartada | Guardar só order_id e renderizar no envio | TRANSCRICAO | [09:51] Bruno |
| ADR-007-ALT-02 | docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md | Alternativa descartada | Filtrar no momento do envio | TRANSCRICAO | [09:34] Diego |
| ADR-007-CON-01 | docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md | Trade-off | Mudança de filtro ou cadastro não é retroativa | TRANSCRICAO | [09:34] Bruno |
| ADR-007-CON-02 | docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md | Trade-off | Transação de status ganha consulta aos webhooks | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-007-CON-03 | docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md | Questão em aberto | Eventos já enfileirados de endpoint desativado ou removido | TRANSCRICAO | [09:33] Bruno |
| ADR-007-CON-04 | docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md | Restrição | Nenhuma transição leva a PENDING, logo assiná-lo não gera evento | CODIGO | `src/modules/orders/order.status.ts` |
| ADR-007-CON-05 | docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md | Proposta | Uma linha de outbox por endpoint (a fala cria o X-Webhook-Id; não decide a granularidade) | TRANSCRICAO | [09:44] Sofia |
| ADR-007-CON-06 | docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md | Trade-off | Snapshot pode chegar desatualizado | TRANSCRICAO | [09:52] Larissa |
