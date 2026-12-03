# ADR-004: Garantia at-least-once com deduplicação pelo cliente via X-Event-Id

## Status

Aceito ([09:26] Larissa).

## Contexto

Com outbox e retry, a mesma notificação pode ser enviada mais de uma vez: por exemplo, quando o cliente processa a
requisição mas a resposta não chega dentro do timeout. É preciso definir a garantia oferecida e como o cliente lida
com repetições.

## Decisão

- Garantir entrega **at-least-once**: o cliente deve estar preparado para receber o mesmo evento duas vezes.
- Cada evento recebe um **UUID gerado quando entra na outbox**, enviado no header `X-Event-Id` (e como `event_id` no
  corpo, ver [09:43] Diego). O valor não muda entre tentativas.
- A **deduplicação é responsabilidade do cliente**. O PM documentará isso com destaque no portal de desenvolvedor
  ([09:26] Marcos).

## Alternativas Consideradas

### Exactly-once
O cliente nunca veria duplicatas. **Descartada**: exigiria coordenação dos dois lados e é muito mais complexo
([09:25] Diego).

### At-most-once (um envio, sem retry)
Alternativa plausível, não debatida. Evita duplicatas, mas perde eventos quando o cliente está indisponível, o que
contraria a política do [ADR-002](ADR-002-retry-com-backoff-exponencial-e-dlq.md).

## Consequências

### Positivas
- Simples de implementar e padrão de mercado (Stripe e GitHub foram citados, [09:25] Diego).
- Retry é seguro porque o `X-Event-Id` não muda; o replay também será, se o identificador for preservado.

### Negativas e trade-offs
- Joga responsabilidade para o cliente ([09:25] Sofia): quem não deduplicar pode processar um evento duas vezes.
- (Análise) Como o replay manual não tem prazo, o cliente precisa guardar os `X-Event-Id` já processados por bem mais
  que as ~15 h da janela de retry.
- (Proposta, detalhada no [FDD](../FDD.md)) Preservar o `X-Event-Id` no replay da DLQ, para que a deduplicação continue valendo.
- (Proposta) Se vários endpoints do mesmo customer assinam a transição, cada par evento/endpoint é uma linha da outbox
  com `X-Event-Id` próprio; o `X-Webhook-Id` ([09:44] Sofia) identifica o cadastro. A reunião não decidiu isso.
