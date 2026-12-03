# PRD: Webhooks de Notificação de Pedidos

Documento de produto: por que e o quê. A proposta técnica está no [RFC](RFC.md), a especificação em [FDD](FDD.md).

## Resumo e contexto da feature

O OMS passará a avisar os sistemas dos clientes B2B sempre que o status de um pedido deles mudar, por meio de
webhooks: o cliente cadastra uma URL, escolhe os status que quer ouvir e passa a receber uma notificação assinada.
Hoje a plataforma não tem nenhum mecanismo de notificação externa. Toda a configuração é feita por API.

## Problema e motivação

- Atlas Comercial, MaxDistribuição e Nova Cargo fizeram um pedido formal para serem notificados em tempo real
  ([09:00] Marcos).
- Hoje eles consultam `GET /api/v1/orders` de tempos em tempos para descobrir mudanças, o que torna a integração lenta
  e cara para eles ([09:00] Marcos).
- Há risco comercial: a Atlas sugeriu migrar para um concorrente se a entrega não vier até o fim do trimestre
  ([09:00] Marcos), e depois o prazo citado foi o fim de novembro ([09:45] Marcos).

## Público-alvo e cenários de uso

| ID | Público | Cenário |
|----|---------|---------|
| PRD-PUB-01 | Cliente B2B (sistema integrador) | Recebe a mudança de status sem precisar consultar a API periodicamente ([09:00] Marcos) |
| PRD-PUB-02 | Usuário que representa o cliente na API | Cadastra o endpoint e escolhe os status, por exemplo só `SHIPPED` e `DELIVERED` ([09:32] Marcos, [09:33] Marcos) |
| PRD-PUB-03 | Desenvolvedor do cliente | Consulta o histórico de entregas para entender o que falhou ([09:34] Marcos) e rotaciona a secret após um vazamento em log ([09:22] Diego) |
| PRD-PUB-04 | Administrador da plataforma (`ADMIN`) | Depois que o cliente se recupera de uma queda longa, reprocessa eventos que foram para a fila de falhas ([09:18] Diego, [09:36] Sofia) |

## Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta | Origem |
|----|----------|---------|------|--------|
| PRD-OBJ-01 | Notificar em "tempo real" | Tempo entre a mudança de status e o recebimento, no primeiro envio com o cliente disponível | Menos de 10 s (acompanhar no percentil 95, proposta deste PRD) | [09:02] Marcos |
| PRD-OBJ-02 | Não perder notificações | Mudanças de status assinadas sem evento registrado | 0 (100% registradas) | [09:40] Bruno |
| PRD-OBJ-03 | Atender os clientes que pediram | Dos três solicitantes, quantos integrados e recebendo eventos | 3 de 3 (meta proposta neste PRD) | [09:00] Marcos |
| PRD-OBJ-04 | Entregar no prazo estimado | Sprints até produção, com revisão de segurança | No máximo 3 sprints | [09:47] Larissa |
| PRD-OBJ-05 | Tolerar indisponibilidade do cliente | Janela coberta por reenvio automático | Quase 15 h (14h36) | [09:17] Diego |

A redução das consultas periódicas ao `GET /api/v1/orders` é o benefício esperado, mas a reunião não trouxe linha de
base; não fixamos meta.

## Escopo

### Incluso

- Webhooks de saída (da plataforma para o cliente) para mudanças de status de pedidos.
- Cadastro, edição, remoção e listagem de endpoints, com filtro por status.
- Assinatura das requisições e rotação de secret.
- Reenvio automático, fila de falhas e reprocessamento manual por administrador.
- Histórico de entregas por endpoint.

### Fora de escopo

| ID | Item | Situação | Origem |
|----|------|----------|--------|
| PRD-FORA-01 | Aviso por email quando o webhook falha repetidamente | Adiado; talvez próxima fase, após medir o impacto | [09:37] Larissa |
| PRD-FORA-02 | Dashboard visual para o cliente | Descartado nesta fase; é projeto separado do frontend | [09:40] Larissa |
| PRD-FORA-03 | Rate limiting de envio ao cliente | Em aberto: observar e decidir depois | [09:39] Larissa |
| PRD-FORA-04 | Recebimento de webhooks enviados pelo cliente | Fora: eles só querem receber | [09:02] Marcos |
| PRD-FORA-05 | Garantia de entrega exatamente uma vez | Descartada | [09:25] Diego |
| PRD-FORA-06 | Ordem global entre pedidos diferentes | Limitação conhecida; clientes não pediram | [09:13] Larissa, [09:14] Marcos |
| PRD-FORA-07 | Arquivamento de eventos antigos entregues | Fora do escopo desta feature | [09:08] Diego |
| PRD-FORA-08 | Itens do pedido na notificação | Fora; o cliente consulta o pedido se precisar | [09:43] Diego |

## Requisitos funcionais

| ID | Requisito | Origem |
|----|-----------|--------|
| PRD-FR-01 | Notificar o endpoint do cliente quando o status de um pedido dele mudar | [09:00] Marcos |
| PRD-FR-02 | Cadastrar endpoint informando URL, customer e status desejados; a secret é gerada pela plataforma e devolvida na criação | [09:31] Marcos, [09:32] Larissa |
| PRD-FR-03 | Editar um endpoint cadastrado | [09:33] Bruno |
| PRD-FR-04 | Remover um endpoint cadastrado | [09:33] Bruno |
| PRD-FR-05 | Listar os endpoints de um customer | [09:33] Bruno |
| PRD-FR-06 | Cada endpoint escolhe os status que quer receber; sem interessado, nenhum evento é gerado | [09:33] Marcos, [09:34] Bruno |
| PRD-FR-07 | A notificação informa evento, tipo, momento, pedido (id e número), status anterior e novo, customer e valor total, retratando o momento da mudança | [09:43] Diego, [09:52] Larissa |
| PRD-FR-08 | Cada requisição leva identificador do evento, assinatura, momento do envio e identificador do endpoint | [09:44] Diego, [09:44] Sofia |
| PRD-FR-09 | O cliente consegue verificar que a notificação veio da plataforma e não foi adulterada | [09:19] Sofia |
| PRD-FR-10 | Rotacionar a secret pela API, com a anterior válida por 24 h | [09:21] Sofia |
| PRD-FR-11 | Reenviar automaticamente em caso de falha, com intervalos crescentes e até 5 tentativas | [09:17] Larissa |
| PRD-FR-12 | Separar e preservar as notificações que esgotaram as tentativas, com o motivo | [09:18] Diego |
| PRD-FR-13 | Permitir que um `ADMIN` reprocesse uma notificação falha, registrando quem fez | [09:18] Diego, [09:36] Sofia |
| PRD-FR-14 | Consultar as últimas 100 entregas de um endpoint, com resultado, conteúdo enviado, resposta e tempo | [09:34] Marcos |
| PRD-FR-15 | Permitir que o cliente reconheça notificações repetidas por um identificador único e estável do evento | [09:25] Diego |

## Requisitos não funcionais

| ID | Requisito | Origem |
|----|-----------|--------|
| PRD-RNF-01 | Entrega em menos de 10 s em condições normais | [09:02] Marcos |
| PRD-RNF-02 | A notificação não pode atrasar nem condicionar a mudança de status à disponibilidade do cliente | [09:04] Bruno |
| PRD-RNF-03 | Se o status mudou, o evento foi registrado; se o registro falhar, o status não muda | [09:40] Bruno |
| PRD-RNF-04 | Entrega pelo menos uma vez | [09:24] Diego |
| PRD-RNF-05 | Resposta do cliente em até 10 s, senão a tentativa falha | [09:42] Diego |
| PRD-RNF-06 | Somente URLs `https` | [09:23] Sofia |
| PRD-RNF-07 | Conteúdo de no máximo 64 KB; acima disso é erro, sem truncar | [09:23] Sofia, [09:24] Larissa |
| PRD-RNF-08 | Secret exclusiva por endpoint | [09:21] Sofia |
| PRD-RNF-09 | Acesso autenticado; reprocessamento restrito a `ADMIN` | [09:36] Larissa, [09:37] Sofia |
| PRD-RNF-10 | Ordem preservada apenas entre eventos do mesmo pedido, na operação com um único processador | [09:13] Larissa |
| PRD-RNF-11 | O envio funciona em processo independente da API | [09:11] Diego |
| PRD-RNF-12 | Sem infraestrutura nova; reusar banco e padrões do projeto | [09:07] Diego, [09:30] Larissa |

## Decisões e trade-offs principais

| ID | Decisão | O que ganhamos | O que aceitamos | Detalhe |
|----|---------|----------------|-----------------|---------|
| PRD-DEC-01 | Notificação assíncrona a partir de registro no próprio banco | Pedidos não dependem do cliente | A entrega não é instantânea | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| PRD-DEC-02 | Processador separado consultando a cada 2 s | Simplicidade e independência da API | Até 2 s de espera e vazão de um único processo | [ADR-005](adrs/ADR-005-worker-separado-em-polling.md) |
| PRD-DEC-03 | Até 5 tentativas e depois fila de falhas | Atravessa quedas de horas | Depois disso, ação manual | [ADR-002](adrs/ADR-002-retry-com-backoff-exponencial-e-dlq.md) |
| PRD-DEC-04 | Assinatura com secret por endpoint | Cliente confia na origem; vazamento isolado | Cliente precisa verificar a assinatura e migrar na rotação | [ADR-003](adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md) |
| PRD-DEC-05 | Entrega pelo menos uma vez | Simplicidade, padrão de mercado | Cliente precisa deduplicar | [ADR-004](adrs/ADR-004-entrega-at-least-once-com-x-event-id.md) |
| PRD-DEC-06 | Reuso dos padrões do projeto | Consistência da API | Feature acoplada à aplicação atual | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |
| PRD-DEC-07 | Retrato do pedido gravado no momento da mudança | Notificação fiel ao fato | Pode chegar desatualizada | [ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md) |

## Dependências

| ID | Dependência | Origem |
|----|-------------|--------|
| PRD-DEP-01 | Revisão de segurança de pelo menos 2 dias úteis, dentro das três sprints e antes do deploy | [09:46] Sofia, [09:47] Larissa |
| PRD-DEP-02 | Documentação no portal do desenvolvedor: integração por API e deduplicação | [09:26] Marcos, [09:40] Marcos |
| PRD-DEP-03 | Confirmação do prazo com os clientes (Marcos) | [09:47] Marcos |
| PRD-DEP-04 | Alteração na mudança de status do módulo de pedidos | [09:40] Bruno |
| PRD-DEP-05 | Cliente expõe endpoint `https`, verifica a assinatura e deduplica | [09:20] Sofia, [09:23] Sofia, [09:25] Diego |
| PRD-DEP-06 | Decisão sobre o vínculo entre usuários e customers antes do deploy (RFC, QA-5), a partir do que o código permite hoje | `src/modules/auth/auth.schemas.ts` |

Planejamento estimado ([09:46] Larissa): modelagem de outbox e DLQ, 1 sprint; worker e retry, 1; configuração e
histórico, meia; integração com pedidos e testes ponta a ponta, meia; assinatura, schemas e validações, "mais um
pouco". O total declarado é de três sprints com a revisão de segurança, ou seja, praticamente sem folga.

## Riscos e mitigação

Probabilidade e impacto são avaliação desta redação.

| ID | Risco | Probabilidade | Impacto | Mitigação |
|----|-------|---------------|---------|-----------|
| PRD-RISK-01 | Perder a Atlas por atraso | Média | Alto | Confirmar já a data exata (a transcrição não data a reunião) e priorizar o caminho crítico: registro, envio e configuração |
| PRD-RISK-02 | Um usuário configurar webhook ou ver entregas de outro customer, ou se registrar como `ADMIN` | Média | Alto | Resolver antes do deploy (RFC, QA-5) |
| PRD-RISK-03 | Vazamento de secret, como já ocorreu em log de um cliente ([09:22] Diego) | Média | Alto | Secret por endpoint, rotação, ocultação nos logs, revisão de segurança |
| PRD-RISK-04 | Cliente processar a mesma notificação duas vezes | Média | Médio | Identificador estável do evento e destaque no portal |
| PRD-RISK-05 | Volume alto de mudanças sobrecarregar o cliente (sem rate limiting) | Baixa | Médio | Observar o volume por cliente e decidir ([09:39] Diego) |
| PRD-RISK-06 | Um cliente lento atrasar as notificações dos demais | Média | Médio | Limite de 10 s por chamada; medir latência e rever o desenho se necessário |
| PRD-RISK-07 | Queda do cliente maior que a janela de reenvio | Baixa | Médio | Fila de falhas com reprocessamento manual |
| PRD-RISK-08 | Mudança no fluxo de pedidos introduzir regressão | Baixa | Alto | Testes de integração do fluxo de status, existentes e novos |

## Critérios de aceitação

| ID | Critério (visão de produto) |
|----|-----------------------------|
| PRD-AC-01 | Um cliente cadastra um endpoint `https`, escolhe status e recebe a secret |
| PRD-AC-02 | Ao mudar um pedido para um status assinado, o cliente recebe a notificação assinada em menos de 10 s |
| PRD-AC-03 | Mudança para status não assinado não gera notificação |
| PRD-AC-04 | Cadastro com `http` é recusado |
| PRD-AC-05 | Com o cliente fora do ar, há reenvios nos intervalos definidos e, ao esgotar, o evento fica disponível para reprocessamento |
| PRD-AC-06 | Um `ADMIN` reprocessa e o cliente recebe o mesmo identificador de evento; quem não é `ADMIN` é recusado |
| PRD-AC-07 | Após rotacionar, a integração com a secret anterior continua funcionando por 24 h |
| PRD-AC-08 | O cliente consulta o histórico das últimas 100 entregas |
| PRD-AC-09 | A revisão de segurança foi concluída antes do deploy |

## Estratégia de testes e validação

| ID | Frente | Como validar |
|----|--------|--------------|
| PRD-TEST-01 | Integração com pedidos | Testes de integração com Vitest e Supertest, no padrão de `tests/orders.test.ts`, incluindo rollback quando o registro do evento falha |
| PRD-TEST-02 | Processamento | Testes de reenvio, fila de falhas e reprocessamento com relógio e cliente HTTP simulados |
| PRD-TEST-03 | Ponta a ponta | Mudança de status até o recebimento em um receptor de teste, medindo o tempo ([09:46] Larissa previu testes ponta a ponta) |
| PRD-TEST-04 | Segurança | Revisão de Sofia sobre HMAC e geração de secret ([09:46] Sofia) |
| PRD-TEST-05 | Regressão | Suíte existente em `tests/` continua passando |
| PRD-TEST-06 | Validação com clientes (proposta) | Habilitar um dos três solicitantes primeiro e conferir recebimento, assinatura e deduplicação antes dos demais |

O detalhamento dos critérios técnicos está no [FDD](FDD.md).
