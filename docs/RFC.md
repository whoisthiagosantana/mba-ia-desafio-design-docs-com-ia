# RFC: Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
|-------|-------|
| Autoria | Larissa (Tech Lead), que assumiu abrir o documento de design ([09:50] Larissa) |
| Status | Em revisão |
| Data | 2026-12-03 (data da redação; a transcrição não registra a data da reunião) |
| Revisores | Marcos (Product Manager), Bruno (Engenharia, Pedidos), Diego (Engenharia, Plataforma), Sofia (Segurança) |
| Fontes | `TRANSCRICAO.md` e o código base |

## Resumo executivo (TL;DR)

Propomos webhooks **outbound** para avisar clientes B2B quando o status de um pedido muda. O evento é gravado em uma
**outbox no MySQL**, na mesma transação da mudança de status; um **worker em processo separado**, em polling de 2 s,
entrega por HTTPS com assinatura **HMAC-SHA256** e secret por endpoint. A garantia é **at-least-once**, com
deduplicação pelo cliente via `X-Event-Id`. Falhas são reenviadas com backoff e, esgotadas as tentativas, vão para uma
**DLQ** com replay manual. Estimativa: três sprints, incluindo a revisão de segurança. **Propomos um bloqueio de
deploy**, a aprovar pelos revisores: o sistema não vincula usuários a customers (QA-5).

## Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo pediram notificação em tempo real de mudanças de status. Hoje consultam
`GET /api/v1/orders` repetidamente, o que torna a integração lenta e cara; a Atlas sinalizou que pode migrar para um
concorrente ([09:00] Marcos). "Tempo real", para eles, é abaixo de 10 segundos ([09:02] Marcos).

A aplicação não tem eventos, filas nem notificação externa. A mudança de status é uma transação única no
`OrderService` (`src/modules/orders/order.service.ts`), regida pela máquina de estados de
`src/modules/orders/order.status.ts`. O desafio é notificar sem acoplar essa transação à disponibilidade de sistemas
de terceiros e sem perder eventos.

## Proposta técnica

```text
 API (processo atual)                            Worker (processo novo, instância única)
 changeStatus ─ transação MySQL ─> webhook_outbox <─ lê a cada 2 s ─┐
   (pedido, histórico, estoque)                                     ├─> POST https assinado ─> cliente
                                   registro de entregas <───────────┤
                                   webhook_dead_letter  <───────────┘ (tentativas esgotadas)
 API: configuração e histórico (autenticada) · replay da DLQ (ADMIN)
```

1. **RFC-PROP-01** **Captura.** `changeStatus` publica o evento usando a transação em curso. Só há evento se algum endpoint do customer
   assina o novo status; o payload é gravado já renderizado.
2. **RFC-PROP-02** **Entrega.** Um worker lê os pendentes por ordem de criação e faz o POST, com timeout de 10 s. A ordem vale **apenas
   por pedido e enquanto houver um único worker; não há ordem global** ([09:13] Larissa). Reenvios ameaçam até essa
   ordem (QA-7).
3. **RFC-PROP-03** **Falhas.** Backoff crescente de 1 minuto a 12 horas; depois, DLQ com replay manual.
4. **RFC-PROP-04** **Confiança.** URL `https`, assinatura do corpo, secret por endpoint com rotação e sobreposição de 24 h, teto de
   64 KB por payload.
5. **RFC-PROP-05** **Uso por API.** Configuração dos endpoints, rotação de secret e histórico de entregas, sem interface gráfica.
6. **RFC-PROP-06** **Encaixe no código.** Módulo `webhooks` em `src/modules/`, reaproveitando erros, logger, validação e autenticação.

Fora desta fase: webhooks de entrada, aviso por email, dashboard visual e arquivamento da outbox. Contratos, modelo de
dados e fluxos estão no [FDD](FDD.md).

## Alternativas consideradas

| ID | Alternativa | Trade-off que levou ao descarte | Origem | Decisão |
|----|-------------|---------------------------------|--------|---------|
| RFC-ALT-01 | Disparo síncrono no `changeStatus` | Seria imediato, mas um cliente lento travaria mudanças de status e um cliente fora do ar forçaria desfazer o pedido | [09:04] Bruno, [09:06] Diego | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| RFC-ALT-02 | Redis Streams ou similar | Evitaria uma outbox própria, mas exige infraestrutura nova para um time pequeno | [09:07] Larissa, [09:07] Diego | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| RFC-ALT-03 | Trigger no banco para acordar o worker | Seria mais reativo, mas o MySQL não avisa processo externo | [09:09] Bruno, [09:09] Diego | [ADR-005](adrs/ADR-005-worker-separado-em-polling.md) |
| RFC-ALT-04 | Retry indefinido | Nunca desiste, mas deixa eventos pendurados para sempre | [09:15] Diego | [ADR-002](adrs/ADR-002-retry-com-backoff-exponencial-e-dlq.md) |
| RFC-ALT-05 | Apenas 3 tentativas | Falha mais cedo, mas não cobre indisponibilidades de horas | [09:16] Bruno, [09:16] Diego | [ADR-002](adrs/ADR-002-retry-com-backoff-exponencial-e-dlq.md) |
| RFC-ALT-06 | Exactly-once | Sem duplicatas, ao custo de coordenação dos dois lados | [09:25] Diego | [ADR-004](adrs/ADR-004-entrega-at-least-once-com-x-event-id.md) |
| RFC-ALT-07 | Renderizar o payload só no envio | Dados atuais, mas o evento deixa de refletir o momento da mudança | [09:52] Larissa | [ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md) |

## Questões em aberto

### Levantadas na reunião e adiadas ou não fechadas

| ID | Questão | Situação | Origem |
|----|---------|----------|--------|
| RFC-QA-1 | Rate limiting de saída (ex.: 50 mudanças em um minuto) | Observar e implementar se virar problema | [09:38] Diego, [09:39] Larissa |
| RFC-QA-2 | Aviso por email quando o webhook falha repetidamente | Adiado: talvez na próxima fase, após medir o impacto | [09:37] Marcos, [09:37] Larissa |
| RFC-QA-3 | Como escalar para vários workers sem perder a ordem | Adiado; partição por `order_id` ou lock pessimista foram citados | [09:13] Diego |
| RFC-QA-4 | Endurecer a autorização da configuração | Na v1 vale qualquer role autenticada; endurecer depois (ver a proposta em QA-5) | [09:37] Sofia |

### Lacunas encontradas na redação (decisão pedida aos revisores)

| ID | Lacuna | Proposta para discussão | Quem decide |
|----|--------|-------------------------|-------------|
| RFC-QA-5 | **Proposta de bloqueio.** Não há vínculo entre usuário e customer; o `customer_id` vem no body ou no path ([09:32] Larissa), e o registro público aceita `role: ADMIN` (`src/modules/auth/auth.schemas.ts`) | Antes do deploy, em qualquer caso tirar `role` do registro público; além disso, vincular usuário a customer, ou restringir configuração, rotação e histórico a `ADMIN` (revisaria [09:37] Sofia) | Sofia, Larissa, Marcos |
| RFC-QA-6 | As 5 tentativas incluem o envio original? [09:17] Diego (cinco intervalos, ~15 h) aponta que não; "total 5 tentativas" ([09:48] Larissa) aponta que sim, e então o intervalo de 12 h nunca é usado | 1 envio + 5 reenvios | Diego, Larissa |
| RFC-QA-7 | Um reenvio permite que um evento posterior ultrapasse o anterior do mesmo pedido | Segurar os posteriores daquele pedido e endpoint; custo: atraso de até ~15 h, e o replay ainda reordena | Diego, Marcos |
| RFC-QA-8 | Como assinar durante as 24 h de sobreposição, e como revogar de imediato uma secret vazada | Enviar assinaturas das duas secrets e recusar nova rotação durante a sobreposição; custo: uma secret vazada não pode ser trocada de novo nesse intervalo. Revogação imediata fica a decidir | Sofia |
| RFC-QA-9 | Onde aplicar o teto de 64 KB: na inserção (desfaz a mudança de status) ou no envio (vai para a DLQ) | Na inserção, pois o payload sem itens fica muito abaixo do teto | Bruno, Sofia |
| RFC-QA-10 | Uma linha de outbox por endpoint, cada uma com seu `X-Event-Id`? | Sim | Diego, Bruno |
| RFC-QA-11 | O que fazer com eventos já enfileirados de um endpoint desativado ou removido | Desativado: enviar à DLQ; removido: descartar | Marcos, Bruno |
| RFC-QA-12 | `customer_id` no body ou no path | Body na criação, query na listagem | Bruno |
| RFC-QA-13 | No replay, o evento mantém o `X-Event-Id` e zera as tentativas? | Sim para ambos | Diego |
| RFC-QA-14 | Que resposta do cliente confirma a entrega? Só o timeout foi discutido ([09:42] Diego) | Somente 2xx; o resto é reenviado | Diego, Bruno |

## Impacto e riscos

**Sistema existente:** chamada nova dentro de `changeStatus`; tabelas novas em `prisma/schema.prisma`; módulo
registrado em `src/app.ts` e `src/routes/index.ts`; script novo em `package.json` e um segundo processo para implantar; se QA-5 for aprovada, muda também
`src/modules/auth/auth.schemas.ts`.
Os payloads dos endpoints atuais não mudam, mas `PATCH /api/v1/orders/:id/status` passa a poder falhar por causa da
publicação do evento.

| ID | Risco | Severidade | Mitigação proposta |
|----|-------|------------|--------------------|
| RFC-RISK-01 | Usuário autenticado (o registro é público) cadastra a própria URL para o `customer_id` de outro e recebe os eventos dele | Alta | QA-5 resolvida antes do deploy |
| RFC-RISK-02 | URL fornecida pelo usuário faz o worker alcançar endereços internos, e o histórico devolve a resposta (análise) | Alta | Bloquear destinos privados, não seguir redirecionamentos, truncar a resposta guardada; validar com Sofia |
| RFC-RISK-03 | Vazamento de secret; ela precisa ficar recuperável no banco e, após rotação, vale mais 24 h | Alta | Redigir `secret` nos logs (`src/shared/logger/index.ts` não cobre), proteção em repouso, revogação imediata (QA-8) |
| RFC-RISK-04 | Defeito ou demora na publicação derruba a mudança de status, por desenho ([09:40] Bruno); a transação interativa do Prisma tem tempo limite | Média | Publicação com uma leitura e inserções; testes do `changeStatus` com e sem assinantes |
| RFC-RISK-05 | Endpoint lento consome o worker único e fura os 10 s | Média | Medir latência por endpoint; revisar QA-3 se ocorrer |
| RFC-RISK-06 | Worker parado ou evento preso em "processando" após queda | Média | Recuperar linhas órfãs a cada ciclo do worker; alertar pela ausência do sinal periódico do worker e pela idade do pendente vencido mais antigo |
| RFC-RISK-07 | `X-Timestamp` não é assinado: o cliente não consegue confiar nele contra replay | Baixa | Documentar; Sofia decide se entra na assinatura |
| RFC-RISK-08 | Cliente não deduplica | Média | Destaque no portal de desenvolvedor ([09:26] Marcos) |
| RFC-RISK-09 | Prazo: a Atlas pediu fim de novembro ([09:45] Marcos), antes "fim do trimestre" ([09:00] Marcos). Sem a data da reunião não se pode comparar com a estimativa; se for novembro de 2026, já passou na data deste RFC | Alta | Marcos confirmar a data com o cliente ([09:47] Marcos); agendar os dois dias úteis de revisão de segurança ([09:46] Sofia) |

## Decisões relacionadas

- [ADR-001: Outbox no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Retry com backoff exponencial e DLQ](adrs/ADR-002-retry-com-backoff-exponencial-e-dlq.md)
- [ADR-003: HMAC-SHA256 com secret por endpoint](adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-004: At-least-once com X-Event-Id](adrs/ADR-004-entrega-at-least-once-com-x-event-id.md)
- [ADR-005: Worker separado em polling](adrs/ADR-005-worker-separado-em-polling.md)
- [ADR-006: Reuso dos padrões do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007: Snapshot do payload e filtro na inserção](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md)

## O que pedimos aos revisores

Decidir QA-5 a QA-14. Bruno e Diego na sessão de revisão do design ([09:50] Larissa); Sofia, em QA-5, QA-8 e QA-9, antes
ou durante a revisão de segurança; Marcos, em QA-5, QA-7, QA-11 e no prazo.
