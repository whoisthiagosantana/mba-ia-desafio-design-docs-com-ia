# ADR-002: Retry com backoff exponencial e Dead Letter Queue em tabela separada

## Status

Aceito ([09:17] Larissa para o retry; [09:18] Diego para a DLQ, confirmado no resumo de [09:48] Larissa).
Pendente de confirmação: se as 5 tentativas incluem o envio original (ver Decisão).

## Contexto

O endpoint do cliente pode estar fora do ar, inclusive por manutenções planejadas de duas horas ([09:16] Diego). É
preciso insistir o bastante para atravessar essas janelas sem deixar eventos pendurados para sempre. Cada chamada
tem timeout de 10 segundos; estourou, é falha ([09:42] Diego).

## Decisão

- Backoff exponencial com **5 tentativas**, nos intervalos **1 min, 5 min, 30 min, 2 h e 12 h**.
- Esgotadas as tentativas, o evento é considerado falha permanente e vai para a tabela **`webhook_dead_letter`**,
  separada da outbox, com payload, motivo da falha e timestamp.
- O reprocessamento é **manual**, por `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (prefixo `/api/v1` de
  `src/app.ts`), que recoloca o evento na outbox como pendente ([09:18] Diego). Exige role `ADMIN` e registra quem
  executou ([09:36] Sofia, [09:36] Larissa).

**Interpretação adotada, a confirmar:** as 5 tentativas são 5 **reenvios** depois do envio original (até 6 chamadas
HTTP). Só essa leitura usa os cinco intervalos e fecha as "quase 15 horas entre primeira falha e última tentativa"
(14h36) de [09:17] Diego. O resumo de [09:48] Larissa fala em "total 5 tentativas"; se o total incluir o envio
original, o intervalo de 12 h nunca será usado.

## Alternativas Consideradas

### Retry indefinido com backoff
Nunca desiste de um cliente. **Descartada**: eventos ficariam pendurados para sempre quando o cliente some
([09:15] Diego).

### 3 tentativas
Falha rápida e menos linhas pendentes. **Descartada**: não cobriria uma indisponibilidade de uma manhã ou uma
manutenção de duas horas ([09:16] Diego).

### Marcar como "failed" na própria outbox
Uma tabela a menos. **Descartada** em favor da tabela separada, que mantém a leitura da outbox limpa e serve de
evidência para debug e reprocessamento ([09:17] Larissa, [09:18] Diego).

## Consequências

### Positivas
- Na interpretação adotada, cobre indisponibilidades de até 14h36 sem intervenção humana (na outra, só 2h36).
- Falhas permanentes ficam isoladas, auditáveis e reprocessáveis.

### Negativas e trade-offs
- Um cliente fora por mais de ~15 h só recebe o evento se alguém fizer replay manual ([09:17] Marcos aceitou).
- Sem aviso automático: email ao cliente ficou fora desta fase ([09:37] Larissa).
- (Análise) Um evento em espera de reenvio pode ser ultrapassado por um evento posterior do mesmo pedido, o que afeta a
  ordem prevista no [ADR-005](ADR-005-worker-separado-em-polling.md). Questão em aberto; a reunião não a discutiu.
- Duas tabelas a manter consistentes (mover para a DLQ e fazer replay precisam ser transacionais).
