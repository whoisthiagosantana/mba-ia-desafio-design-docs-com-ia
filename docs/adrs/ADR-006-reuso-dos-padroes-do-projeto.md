# ADR-006: Reuso dos padrões existentes do projeto no módulo de webhooks

## Status

Aceito ([09:30] Larissa).

## Contexto

O código base já tem convenções claras. Cada domínio vive em um módulo de `src/modules/` com controller, service,
repository, routes e schemas (por exemplo `src/modules/orders/order.service.ts` e
`src/modules/orders/order.routes.ts`). A feature precisa de um módulo novo e de um processo novo.

## Decisão

Reusar ao máximo o que existe:

| Padrão | Onde está | Uso no webhooks |
|--------|-----------|-----------------|
| Estrutura de módulo | `src/modules/orders/` | Pasta nova `webhooks` em `src/modules/` com a mesma divisão ([09:27] Bruno) |
| Hierarquia de erros | `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts` | Classes próprias derivadas de `AppError`, códigos com prefixo `WEBHOOK_` ([09:29] Larissa) |
| Middleware de erro | `src/middlewares/error.middleware.ts` | Já trata `AppError`, Zod e Prisma; não precisa mudar ([09:29] Bruno) |
| Logger Pino | `src/shared/logger/index.ts` | Mesmo logger na API e no worker; nenhuma biblioteca de log nova |
| Validação Zod | `src/middlewares/validate.middleware.ts` | Schemas do módulo, inclusive a regra de `https` ([09:23] Sofia) |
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
Alternativa plausível, não debatida. Isolaria a feature, mas duplicaria autenticação, erros e logging e dificultaria
a escrita na mesma transação ([09:40] Bruno).

## Consequências

### Positivas
- Curva de aprendizado quase nula para o time; revisão mais rápida.
- Respostas de erro no mesmo formato do restante da API.
- Nenhuma dependência nova é exigida pelas decisões.

### Negativas e trade-offs
- `OrderService` passa a depender, em tempo de compilação, de uma função do módulo de webhooks.
- A função com `tx` é menos substituível em testes do que uma dependência injetada.
- `NotFoundError` fixa o código `NOT_FOUND`; erros `WEBHOOK_*` de recurso inexistente precisam estender `AppError`
  diretamente.
- Herdam-se também os limites atuais: não há biblioteca de métricas nem de tracing no projeto.
