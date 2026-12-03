# ADR-007: Payload renderizado e filtro de eventos aplicados na inserção da outbox

## Status

Aceito ([09:34] Bruno e [09:34] Diego para o filtro; [09:52] Bruno para o snapshot).

## Contexto

Cada endpoint escolhe quais status quer ouvir ([09:33] Marcos). O pedido pode mudar de novo entre a criação do evento
e o envio, que pode ocorrer horas depois por causa do backoff.

## Decisão

- **Filtrar na inserção**: `publishWebhookEvent` só grava na outbox se algum webhook do customer quiser o novo status.
- **Guardar o payload já renderizado** (snapshot) no momento da mudança de status; o worker envia o que está gravado.
- O payload é enxuto: `event_id`, `event_type`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`,
  `customer_id` e dados básicos como `total_cents`. **Sem os itens**; o cliente consulta `GET /api/v1/orders/:id`
  ([09:43] Diego).

## Alternativas Consideradas

### Guardar só o `order_id` e renderizar no envio
Linhas menores e dados sempre atuais. **Descartada**: o evento deixaria de refletir o estado do momento da mudança
([09:52] Larissa).

### Filtrar no momento do envio
Permitiria que mudanças de filtro valessem para eventos já gravados. **Descartada**: filtrar na inserção economiza
linhas ([09:34] Bruno).

## Consequências

### Positivas
- O evento é fiel ao instante da transição, mesmo se enviado 15 horas depois.
- A assinatura HMAC é calculada sobre um corpo estável entre tentativas.
- A outbox só guarda o que alguém quer receber.
- O envio não depende de o pedido ainda existir (`src/modules/orders/order.service.ts` permite apagar pedidos
  cancelados).

### Negativas e trade-offs
- Alterar o filtro ou cadastrar um webhook não é retroativo: transições anteriores não geram eventos.
- A transação de status ganha uma consulta aos webhooks do customer.
- O payload ocupa espaço na outbox, na DLQ e no histórico.
- Mudanças de formato convivem com eventos antigos ainda pendentes no formato anterior.
