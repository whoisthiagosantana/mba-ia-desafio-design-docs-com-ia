# ADR-006: Reuso dos padrões existentes do projeto no módulo de webhooks

## Status

Aceito ([09:30] Larissa).

## Contexto

O código base já tem convenções claras. Os módulos de domínio em `src/modules/` seguem a divisão controller, service,
repository, routes e schemas (ver, por exemplo, `src/modules/orders/order.service.ts` e
`src/modules/orders/order.routes.ts`; a exceção é `auth`, sem repository próprio). A feature precisa de um módulo novo
e de um processo novo.

## Decisão

Reusar ao máximo o que existe:

| Padrão | Onde está | Uso no webhooks |
|--------|-----------|-----------------|
| Estrutura de módulo | `src/modules/orders/` | Pasta nova `webhooks` em `src/modules/` com a mesma divisão ([09:27] Bruno) |
| Hierarquia de erros | `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts` | Classes próprias derivadas de `AppError`, códigos com prefixo `WEBHOOK_` ([09:29] Larissa) |
| Middleware de erro | `src/middlewares/error.middleware.ts` | Já trata `AppError`, Zod e, do Prisma, `P2002` e `P2025`; não precisa mudar ([09:29] Bruno) |
| Logger Pino | `src/shared/logger/index.ts` | Mesmo logger na API e no worker; nenhuma biblioteca de log nova |
| Validação Zod | `src/middlewares/validate.middleware.ts` | Schemas do módulo, inclusive a regra de `https` ([09:23] Sofia); ver o trade-off sobre o código de erro |
| Autenticação e papéis | `src/middlewares/auth.middleware.ts` | `authenticate` em todas as rotas, `requireRole('ADMIN')` no replay ([09:36] Larissa) |
| Prisma | `src/config/database.ts` | Instância própria no processo do worker ([09:30] Bruno) |
| IDs | `prisma/schema.prisma` | UUID `Char(36)` ([09:51] Larissa) |

A integração com pedidos é feita por uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o
client da transação em curso e é chamada pelo `OrderService` ([09:41] Bruno, [09:41] Diego). A lógica de
processamento do worker fica dentro do módulo, em `webhook.worker.ts` ou `webhook.processor.ts` ([09:28] Bruno; o
nome não foi fechado).

## Alternativas Consideradas

### Injetar um repository de webhooks no `OrderService`
Seguiria a injeção por construtor usada em `src/app.ts`. **Descartada**: a função recebendo `tx` resolve sem injetar o
repository inteiro ([09:41] Diego).

### Serviço separado, com stack própria
Alternativa plausível, não debatida. Isolaria a feature, mas (análise) duplicaria autenticação, erros e logging e
dificultaria atender à exigência de gravar o evento na mesma transação ([09:40] Bruno).

## Consequências

### Positivas
- Respostas de erro no mesmo formato do restante da API.
- Nenhuma dependência nova é exigida pelas decisões.

### Negativas e trade-offs
- `OrderService` passa a depender, em tempo de compilação, de uma função do módulo de webhooks.
- A função com `tx` é menos substituível em testes do que uma dependência injetada.
- `NotFoundError`, `ValidationError`, `UnauthorizedError` e `ForbiddenError` fixam o próprio código. O prefixo
  `WEBHOOK_` vale para erros de domínio do módulo, que estendem `AppError` ou as classes que aceitam código.
- `src/middlewares/validate.middleware.ts` converte todo `ZodError` em `VALIDATION_ERROR`. Para que uma URL `http`
  responda `WEBHOOK_INVALID_URL` ([09:28] Bruno), a regra do schema Zod precisa ser aplicada no service (proposta).
- O logger fixa `service: 'order-management-api'` em `src/shared/logger/index.ts`; os logs do worker precisam de um
  campo que os diferencie.
- Herdam-se também os limites atuais: não há biblioteca de métricas nem de tracing no projeto.
