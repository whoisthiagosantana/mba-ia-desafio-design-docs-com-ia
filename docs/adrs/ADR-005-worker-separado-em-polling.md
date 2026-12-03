# ADR-005: Worker em processo separado, em polling de 2 segundos, com instância única

## Status

Aceito ([09:10] Larissa para o polling; [09:11] Diego para o processo separado; [09:13] Larissa para a limitação de
ordenação).

## Contexto

Alguém precisa ler a outbox ([ADR-001](ADR-001-outbox-no-mysql.md)) e fazer as chamadas HTTP. Para os clientes,
abaixo de 10 segundos já é tempo real ([09:02] Marcos). A aplicação hoje tem um único processo, iniciado por
`src/server.ts`.

## Decisão

- O worker roda como **processo separado** da API: nova entry-point `worker.ts` na raiz de `src/` (arquivo a criar,
  nos moldes de `src/server.ts`) e script `npm run worker` em `package.json` ([09:11] Larissa).
- Ele consulta a outbox por **polling a cada 2 segundos**, pegando os eventos pendentes mais antigos.
- Usa o **mesmo banco e a mesma `DATABASE_URL`**, com instância própria de `PrismaClient`, pois o client é por
  processo ([09:30] Bruno).
- Na primeira versão há **um único worker**. A ordem é implícita por `order_id` (processamento por `created_at`);
  **não há garantia de ordenação global**. A reunião condicionou a ordem ao worker único e não analisou o efeito dos
  reenvios ([ADR-002](ADR-002-retry-com-backoff-exponencial-e-dlq.md)).

## Alternativas Consideradas

### Trigger no banco para acordar o worker
Reduziria a latência. **Descartada**: o MySQL não tem um mecanismo como o `NOTIFY/LISTEN` do Postgres; a trigger só
executa SQL e avisar um processo externo exigiria improviso ([09:09] Diego).

### Worker dentro do processo da API
Um deploy a menos. **Descartada**: o reinício da API derrubaria o worker ([09:11] Diego).

### Vários workers em paralelo
Mais vazão. **Adiada**: perderia a ordenação; se for necessário, particionar por `order_id` ou usar lock pessimista
([09:13] Diego).

## Consequências

### Positivas
- Ciclos de vida independentes: reiniciar a API não interrompe entregas.
- Solução simples, que atende a meta de 10 segundos em condições normais.
- Mesma stack, mesmo repositório.

### Negativas e trade-offs
- O polling acrescenta até 2 s de espera a cada evento, aceitos ([09:10] Larissa), e consulta o banco mesmo sem
  trabalho.
- (Análise) Worker parado interrompe todas as entregas sem afetar o `GET /health` de `src/app.ts`, que é só da API;
  a parada precisa ser detectada pela ausência de sinal periódico do próprio worker, e a fila atrasada, pela idade do
  evento vencido mais antigo.
- (Análise) Queda no meio de um envio deixa o evento em "processando"; é preciso que o worker o recupere.
- (Análise) O `shutdown` de `src/server.ts`, usado como molde, chama `process.exit(0)`; o worker precisa antes esperar
  o envio em andamento.
- (Análise) Sem retomada ordenada por pedido, um reenvio pode entregar `SHIPPED` antes de `PROCESSING`.
- Um único worker limita a vazão: um endpoint lento (até 10 s por chamada) atrasa os demais e pode estourar a meta de
  10 s. A reunião não tratou desse caso.
- Escalar exigirá revisitar este ADR.
