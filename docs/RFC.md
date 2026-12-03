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
**DLQ** com replay manual. Tudo segue os padrões já usados no projeto. Estimativa: três sprints, incluindo a revisão
de segurança.

## Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo pediram notificação em tempo real de mudanças de status. Hoje consultam
`GET /api/v1/orders` repetidamente, o que torna a integração lenta e cara; a Atlas sinalizou que pode migrar para um
concorrente ([09:00] Marcos). "Tempo real", para eles, é abaixo de 10 segundos ([09:02] Marcos).

A aplicação não tem eventos, filas nem notificação externa. A mudança de status é uma transação única no
`OrderService` (`src/modules/orders/order.service.ts`), regida pela máquina de estados de
`src/modules/orders/order.status.ts`. O desafio é notificar sem acoplar a saúde dessa transação à disponibilidade de
sistemas de terceiros e sem perder eventos.

## Proposta técnica

```text
 API (processo atual)                          Worker (processo novo)
 changeStatus ── transação MySQL ──┐          ┌── polling 2 s ──> POST https do cliente
   orders, order_status_history,   │          │      assinado com HMAC-SHA256
   estoque, webhook_outbox  <──────┴──────────┘      falhou: backoff
                                                     esgotou: webhook_dead_letter
 API de configuração, histórico e replay (ADMIN) <─────────┘
```

1. **Captura.** `changeStatus` chama uma função de publicação que usa a transação em curso. Só há evento se algum
   endpoint do customer assina o novo status; o payload é gravado já renderizado.
2. **Entrega.** Um único worker lê os pendentes em ordem de criação e faz o POST, com timeout de 10 s.
3. **Falhas.** Backoff de 1 min, 5 min, 30 min, 2 h e 12 h; depois, DLQ com replay manual restrito a `ADMIN`.
4. **Confiança.** URL `https`, assinatura do corpo, secret própria de cada endpoint, rotação com 24 h de sobreposição,
   payload limitado a 64 KB.
5. **Autoatendimento por API.** Cadastro, edição, remoção, listagem, rotação de secret e histórico de entregas.
6. **Encaixe no código.** Módulo `webhooks` em `src/modules/`, reaproveitando erros, logger, validação e
   autenticação existentes.

Fora desta fase: webhooks de entrada, aviso por email, dashboard visual e arquivamento da outbox. Contratos, modelo de
dados e fluxos estão no [FDD](FDD.md).

## Alternativas consideradas

| Alternativa | Atrativo | Por que foi descartada (trade-off) | Origem |
|-------------|----------|------------------------------------|--------|
| Disparo síncrono no `changeStatus` | Entrega imediata, sem peças novas | Cliente lento trava mudanças de status; cliente fora do ar forçaria rollback do pedido | [09:04] Bruno, [09:06] Diego |
| Redis Streams ou fila externa | Mecanismo próprio de consumo | Infraestrutura nova para um time pequeno; overengineering | [09:07] Larissa, [09:07] Diego |
| Trigger no banco para acordar o worker | Reação mais rápida que polling | MySQL não avisa processo externo; exigiria improviso | [09:09] Diego |
| Retry indefinido ou apenas 3 tentativas | Nunca desistir, ou desistir cedo | O primeiro deixa eventos pendurados; o segundo não cobre quedas de horas | [09:15] Diego, [09:16] Diego |
| Exactly-once | Cliente nunca vê duplicata | Exige coordenação dos dois lados | [09:25] Diego |
| Secret global | Gestão mais simples | Um vazamento compromete todos os clientes | [09:21] Sofia |

## Questões em aberto

### Levantadas na reunião e adiadas ou não decididas

| ID | Questão | Situação | Origem |
|----|---------|----------|--------|
| QA-1 | Rate limiting de saída por cliente (ex.: 50 mudanças em um minuto) | Observar em produção e decidir depois | [09:38] Diego, [09:39] Larissa |
| QA-2 | Aviso por email quando o webhook falha repetidamente | Talvez na próxima fase, depois de medir o impacto | [09:37] Marcos, [09:37] Larissa |
| QA-3 | Escalar para vários workers sem perder a ordem (partição por `order_id` ou lock pessimista) | Problema futuro | [09:13] Diego |
| QA-4 | Restringir quem pode gerir configurações de webhook | Hoje qualquer usuário autenticado; endurecer mais para frente | [09:37] Sofia |
| QA-5 | Arquivamento das linhas entregues (cerca de 30 dias) | Fora do escopo; sem responsável | [09:08] Diego |

### Lacunas encontradas ao redigir (pedimos decisão dos revisores)

| ID | Lacuna | Proposta para discussão | Quem decide |
|----|--------|-------------------------|-------------|
| QA-6 | "5 tentativas" inclui o envio original? | Não: 1 envio + 5 reenvios ([09:17] Diego) | Diego, Larissa |
| QA-7 | Reenvio permite que um evento posterior ultrapasse o anterior do mesmo pedido | Segurar os posteriores daquele pedido e endpoint até o anterior ser entregue ou ir à DLQ | Diego, Marcos |
| QA-8 | Qual secret assina durante as 24 h de sobreposição | Enviar as duas assinaturas em `X-Signature` | Sofia |
| QA-9 | Um endpoint lento pode atrasar todos e furar os 10 s | Manter envio sequencial na v1 e medir | Diego, Bruno |
| QA-10 | Payload acima de 64 KB detectado dentro da transação desfaz a mudança de status | Aceitar, pois o payload sem itens fica muito abaixo do teto | Bruno, Sofia |
| QA-11 | Não há vínculo entre usuário e customer, e o registro público aceita `role: ADMIN` (`src/modules/auth/auth.schemas.ts`) | Revisar antes do deploy; é anterior a esta feature, mas enfraquece o controle do replay | Sofia, Larissa |

## Impacto e riscos

**Impacto no sistema existente:** uma chamada nova dentro de `changeStatus`, tabelas novas em `prisma/schema.prisma`,
rotas novas em `src/routes/index.ts` e um segundo processo para implantar. O contrato dos endpoints atuais não muda.

| Risco | Efeito | Mitigação |
|-------|--------|-----------|
| Defeito na publicação do evento | Mudanças de status passam a falhar, por desenho transacional ([09:40] Bruno) | Função pequena, testes de integração do `changeStatus` com e sem assinantes |
| Worker parado | Eventos acumulam; nada é perdido, mas nada chega | Alerta pela idade do pendente mais antigo |
| Vazamento de secret | Terceiros forjam notificações a um endpoint | Secret por endpoint, rotação, redação em logs, revisão de segurança |
| Cliente não deduplica | Processamento duplicado do lado dele | Destaque no portal de desenvolvedor ([09:26] Marcos) |
| Prazo | A Atlas quer a entrega até o fim de novembro ([09:45] Marcos); a estimativa é de três sprints ([09:47] Larissa) sem folga aparente | Confirmar datas com o cliente e agendar cedo os dois dias de revisão de segurança ([09:46] Sofia) |

## Decisões relacionadas

- [ADR-001: Outbox no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Retry com backoff exponencial e DLQ](adrs/ADR-002-retry-com-backoff-exponencial-e-dlq.md)
- [ADR-003: HMAC-SHA256 com secret por endpoint](adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-004: At-least-once com X-Event-Id](adrs/ADR-004-entrega-at-least-once-com-x-event-id.md)
- [ADR-005: Worker separado em polling](adrs/ADR-005-worker-separado-em-polling.md)
- [ADR-006: Reuso dos padrões do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007: Snapshot do payload e filtro na inserção](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md)

## O que pedimos aos revisores

Confirmar ou rejeitar as propostas de QA-6 a QA-11 antes do início da implementação. Larissa marcará a sessão de
revisão com Bruno e Diego ([09:50] Larissa).
