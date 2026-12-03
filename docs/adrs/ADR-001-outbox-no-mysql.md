# ADR-001: Padrão Outbox no MySQL para capturar eventos de status

## Status

Aceito, decidido na reunião técnica ([09:08] Larissa).

## Contexto

Clientes B2B querem ser avisados quando o status de um pedido muda. A mudança de status acontece em uma única
transação em `src/modules/orders/order.service.ts` (método `changeStatus`), que atualiza `orders`, insere em
`order_status_history` e, em algumas transições, ajusta o estoque.

Chamar o endpoint do cliente dentro dessa transação não é viável: um cliente lento seguraria a mudança de status e um
cliente fora do ar obrigaria a escolher entre desfazer o pedido ou perder a notificação. Também não pode existir
status alterado sem evento registrado ([09:40] Bruno).

## Decisão

Usar o padrão **transactional outbox** sobre o MySQL já existente:

- dentro da **mesma transação** que muda o status, inserir o evento em uma tabela nova `webhook_outbox`;
- se a transação fizer commit, o evento existe; se fizer rollback, o evento some junto;
- se a inserção na outbox falhar, a mudança de status inteira falha;
- um worker separado (ver [ADR-005](ADR-005-worker-separado-em-polling.md)) lê a tabela e faz o HTTP.

A tabela tem índices em status do evento (pendente, processando, falhou, entregue) e em `created_at`; o worker lê
pendentes em lotes pequenos ([09:08] Diego). Como a falha permanente vai para outra tabela
([ADR-002](ADR-002-retry-com-backoff-exponencial-e-dlq.md)), propomos que "falhou" signifique, na outbox, "aguardando
reenvio". A chave primária é UUID, como nas entidades de domínio de `prisma/schema.prisma` ([09:51] Larissa).

## Alternativas Consideradas

### Disparo síncrono dentro do `changeStatus`
Entrega imediata e sem tabela nova. **Descartada**: a transação já é pesada, a latência de um cliente passaria a
travar outras mudanças de status e não há resposta aceitável para cliente indisponível ([09:04] Bruno,
[09:06] Diego).

### Redis Streams ou fila externa
Separaria a entrega do banco transacional. **Descartada**: exige subir e operar infraestrutura nova, considerada
overengineering para um time pequeno ([09:07] Larissa, [09:07] Diego). Além disso (análise desta redação), publicar
em um sistema externo reintroduz o problema de escrita dupla que a outbox elimina.

## Consequências

### Positivas
- Atomicidade entre mudança de status e registro do evento.
- Indisponibilidade do cliente não afeta a API de pedidos.
- Nenhuma infraestrutura nova: mesmo MySQL, mesmo Prisma.

### Negativas e trade-offs
- A transação de `changeStatus` ganha escritas a mais, e um defeito no código de webhooks passa a poder impedir a
  mudança de status. O time prefere isso a perder eventos.
- A entrega deixa de ser imediata: depende do worker.
- A tabela cresce. O arquivamento das linhas entregues (cerca de 30 dias) ficou **fora do escopo** desta feature
  ([09:08] Diego) e precisará de dono.
- O MySQL transacional dos pedidos passa a receber uma consulta do worker a cada 2 segundos, mesmo sem eventos.
