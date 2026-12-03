# FDD: Sistema de Webhooks de Notificação de Pedidos

Especificação de implementação. O porquê de cada decisão está nos [ADRs](adrs/); a visão de arquitetura, no
[RFC](RFC.md).

**Convenção:** `[D]` = decidido na reunião; `[P]` = proposta desta especificação para uma lacuna que a reunião não
decidiu; `[P, QA-n]` = proposta ligada à questão QA-n do [RFC](RFC.md), ainda sem resposta. Pode-se codar com a
proposta, deixando-a isolada para troca; **QA-5 é proposta como bloqueio de deploy**, pendente de aprovação. Arquivos marcados como **novo** ainda não existem.

## 1. Contexto e motivação técnica

O OMS não tem eventos, filas nem notificação externa. A mudança de status acontece em
`OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de um único `prisma.$transaction` que
valida a transição, ajusta o estoque, atualiza `orders` e grava `order_status_history`. Clientes B2B hoje consultam
`GET /api/v1/orders` repetidamente para detectar mudanças.

Um HTTP dentro dessa transação a prenderia à latência de terceiros. A solução é gravar o evento na mesma transação
(outbox) e entregar de forma assíncrona em outro processo.

## 2. Objetivos técnicos

| ID | Objetivo |
|----|----------|
| FDD-OBJ-01 | `[D]` Nenhuma mudança de status assinada é confirmada sem o evento correspondente gravado |
| FDD-OBJ-02 | `[D]` Em condições normais, o evento chega ao cliente em menos de 10 segundos |
| FDD-OBJ-03 | `[D]` Indisponibilidade ou lentidão do cliente não afeta a API de pedidos |
| FDD-OBJ-04 | `[D]` Entrega at-least-once, com identificador estável por evento |
| FDD-OBJ-05 | `[D]` O cliente consegue verificar origem e integridade de cada requisição |
| FDD-OBJ-06 | `[D]` Reusar os padrões do projeto, sem nova infraestrutura |

## 3. Escopo e exclusões

**Incluso:** outbox, worker, retry, DLQ e replay; CRUD de configuração; rotação de secret; histórico de entregas;
assinatura e headers; integração com `changeStatus`.

| ID | Exclusão | Origem |
|----|----------|--------|
| FDD-EXC-01 | Webhooks de entrada (cliente para a plataforma) | [09:02] Marcos |
| FDD-EXC-02 | Aviso por email em caso de falhas | [09:37] Larissa |
| FDD-EXC-03 | Dashboard visual | [09:40] Larissa |
| FDD-EXC-04 | Rate limiting de saída (observar antes de decidir) | [09:39] Larissa |
| FDD-EXC-05 | Arquivamento das linhas entregues da outbox | [09:08] Diego |
| FDD-EXC-06 | Múltiplos workers em paralelo | [09:13] Diego |
| FDD-EXC-07 | Exactly-once | [09:25] Diego |

## 4. Desenho dos componentes e dados

### 4.1 Módulo novo

Pasta **nova** `webhooks` em `src/modules/`, na divisão dos demais módulos ([09:27] Bruno). Os cinco primeiros
arquivos seguem essa divisão; os demais são `[P]`:

| Arquivo (novo) | Responsabilidade |
|----------------|------------------|
| `webhook.routes.ts` | Rotas de configuração, histórico e replay |
| `webhook.controller.ts` | Handlers `RequestHandler` com `try/catch` e `next(err)` |
| `webhook.service.ts` | Regras: cadastro, edição, remoção, rotação, histórico, replay |
| `webhook.repository.ts` | Acesso Prisma |
| `webhook.schemas.ts` | Schemas Zod |
| `webhook.errors.ts` | Classes de erro `WEBHOOK_*` |
| `webhook.publisher.ts` | `publishWebhookEvent(tx, order, fromStatus, toStatus)` |
| `webhook.processor.ts` | Ciclo do worker: seleção, envio, retry, DLQ ([09:28] Bruno deixou o nome entre este e `webhook.worker.ts`) |
| `webhook.signature.ts` | Geração de secret e assinatura HMAC |

Entry-point **nova** `worker.ts` na raiz de `src/`, com script `npm run worker` ([09:11] Larissa).

### 4.2 Modelo de dados (acrescentar a `prisma/schema.prisma`)

Nomes `webhook_outbox` ([09:06] Diego) e `webhook_dead_letter` ([09:18] Diego) vêm da reunião; os demais nomes e
colunas são `[P]`.

```prisma
enum WebhookOutboxStatus {
  PENDING     // aguardando o primeiro envio ou recolocado por replay
  PROCESSING  // envio em andamento
  FAILED      // falhou e aguarda reenvio em nextAttemptAt
  DELIVERED
}

model WebhookEndpoint {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  secret                  String    @db.VarChar(255)  // precisa ser recuperável para assinar
  previousSecret          String?   @db.VarChar(255)
  previousSecretExpiresAt DateTime?
  events                  Json                        // lista de OrderStatus assinados
  active                  Boolean   @default(true)
  deletedAt               DateTime?
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer Customer @relation(fields: [customerId], references: [id], onDelete: Cascade)

  @@index([customerId])
  @@map("webhook_endpoints")
}

model WebhookOutbox {
  id            String              @id @db.Char(36)   // é o event_id
  seq           BigInt              @unique @default(autoincrement()) // desempate e ordem por pedido
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36)       // sem FK: o evento é um snapshot
  payload       String              @db.MediumText     // bytes exatos que serão assinados e enviados
  status        WebhookOutboxStatus @default(PENDING)
  attemptCount  Int                 @default(0)        // envios que falharam
  nextAttemptAt DateTime            @default(now())
  lastError     String?             @db.VarChar(500)
  createdAt     DateTime            @default(now())
  deliveredAt   DateTime?

  @@index([status, nextAttemptAt])
  @@index([createdAt])
  @@index([webhookId, orderId, seq])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id             String   @id @default(uuid()) @db.Char(36)
  webhookId      String   @db.Char(36)
  eventId        String   @db.Char(36)
  success        Boolean
  payload        String   @db.MediumText
  responseStatus Int?
  responseBody   String?  @db.Text      // truncado em 2.000 caracteres [P]
  errorCode      String?  @db.VarChar(64)
  durationMs     Int
  createdAt      DateTime @default(now())

  @@index([webhookId, createdAt])
  @@index([createdAt])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id            String    @id @default(uuid()) @db.Char(36)
  eventId       String    @db.Char(36)   // não é único: um replay pode falhar de novo
  webhookId     String    @db.Char(36)
  orderId       String    @db.Char(36)
  payload       String    @db.MediumText
  failureReason String    @db.VarChar(500)
  attemptCount  Int
  failedAt      DateTime  @default(now())
  replayedAt    DateTime?
  replayedById  String?   @db.Char(36)

  @@index([webhookId])
  @@index([failedAt])
  @@map("webhook_dead_letter")
}
```

Em `Customer`, acrescentar a relação inversa `webhooks WebhookEndpoint[]`. O `onDelete: Cascade` evita que
`CustomerService.delete` (`src/modules/customers/customer.service.ts`) passe a falhar por chave estrangeira.

## 5. Fluxos detalhados

### 5.1 FDD-FLUXO-01: criação do evento na outbox

Ponto de chamada: em `changeStatus`, depois de `tx.orderStatusHistory.create` e antes de reler o pedido.

```ts
await publishWebhookEvent(tx, order, from, to); // order: registro já lido na transação
```

Dentro da função, usando **somente** o `tx` recebido ([09:41] Bruno):

1. Buscar endpoints do `order.customerId` com `active = true` e `deletedAt = null`.
2. Manter os que assinam `toStatus` `[D]` ([09:34] Bruno). Sem nenhum, retornar sem inserir.
3. Para cada endpoint restante (uma linha por endpoint `[P, QA-10]`):
   - gerar `eventId` (UUID) `[D]`;
   - montar o JSON do payload (seção 6.8) e serializar **uma vez** `[D]` snapshot;
   - se `Buffer.byteLength(body, 'utf8') > 65536`, lançar `WebhookPayloadTooLargeError` `[D]` limite, `[P, QA-9]` ponto de
     verificação;
   - `tx.webhookOutbox.create` com `status = PENDING`.
4. Qualquer erro propaga e desfaz a transação inteira, inclusive estoque e histórico `[D]` ([09:40] Bruno).
5. Retornar os `eventId` criados `[P]`; `changeStatus` os loga (`webhook_event_enqueued`) **depois** do commit.

A função não faz HTTP. `OrderService.create` **não** a chama: a integração decidida é só na mudança de status.

### 5.2 FDD-FLUXO-02: processamento pelo worker

Inicialização: criar o `PrismaClient`. Ciclo a cada 2 s `[D]`; ciclos não se sobrepõem `[P]`; se o lote vier cheio, o
próximo começa sem esperar `[P]`.

1. **Recuperar órfãs** `[P]`: no início de cada ciclo, toda linha em `PROCESSING` volta a `FAILED` com
   `nextAttemptAt = agora`. É seguro porque há uma só instância e nenhum envio em curso nesse momento; pode gerar
   duplicata, coberta pelo at-least-once.
2. Selecionar um lote pequeno (10 `[P]`) de linhas vencidas, mais antigas primeiro `[D]`, ignorando as que têm uma
   anterior não entregue do mesmo endpoint e pedido `[P, QA-7]`. `agora` vem do relógio do processo, passado como
   parâmetro do `$queryRaw`, o mesmo que calcula `nextAttemptAt`:

```sql
SELECT o.id FROM webhook_outbox o
WHERE o.status IN ('PENDING','FAILED') AND o.nextAttemptAt <= ?   -- agora
  AND NOT EXISTS (
    SELECT 1 FROM webhook_outbox p
    WHERE p.webhookId = o.webhookId AND p.orderId = o.orderId
      AND p.seq < o.seq AND p.status <> 'DELIVERED')
ORDER BY o.createdAt, o.seq
LIMIT 10;
```

3. Para cada linha, **uma por vez** `[P]` (ver FDD-RISK-03):
   - marcar `PROCESSING`;
   - carregar o endpoint `[P, QA-11]`: removido (`deletedAt` ou inexistente) → apagar a linha e logar
     `webhook_event_discarded`; inativo → DLQ com `WEBHOOK_INACTIVE`; secret vazia → DLQ com
     `WEBHOOK_SECRET_REQUIRED`;
   - validar o destino (FDD-FLUXO-06); destino proibido → DLQ com `WEBHOOK_INVALID_URL` `[P]`;
   - assinar o `payload` gravado e montar os headers (6.8);
   - fazer o POST com `https.request` do Node, `signal: AbortSignal.timeout(10_000)` `[D]` para o timeout; ele não
     segue redirecionamentos `[P]`;
   - **em uma transação**, gravar a linha em `WebhookDelivery` e o novo estado do evento;
   - resposta 2xx → `DELIVERED`, `deliveredAt`; qualquer outra coisa → FDD-FLUXO-03 `[P, QA-14]` critério de sucesso.
4. **Exceção inesperada em um evento** `[P]`: o `catch` conta como tentativa falha e segue o FDD-FLUXO-03 (inclusive a
   DLQ no limite), para que um evento defeituoso não trave a fila. `lastError` e `failureReason` são truncados em 500
   caracteres. Se nem essa escrita funcionar, o passo 1 do ciclo seguinte recupera a linha.

O endpoint só é reavaliado quando a linha vence e não está bloqueada: um evento em espera longa pode sobreviver a uma
desativação seguida de reativação. Um envio já em curso termina mesmo após `DELETE`.

### 5.3 FDD-FLUXO-03: retry

`attemptCount` conta envios que falharam. Após incrementá-lo:

| attemptCount | Falhou o | Próxima ação |
|--------------|----------|--------------|
| 1 | envio original | reenvio 1 em 1 min |
| 2 | reenvio 1 | reenvio 2 em 5 min |
| 3 | reenvio 2 | reenvio 3 em 30 min |
| 4 | reenvio 3 | reenvio 4 em 2 h |
| 5 | reenvio 4 | reenvio 5 em 12 h |
| 6 | reenvio 5 | DLQ (FDD-FLUXO-04) |

Intervalos `[D]` ([09:17] Larissa); a contagem "original + 5" `[P, QA-6]` é a interpretação do
[ADR-002](adrs/ADR-002-retry-com-backoff-exponencial-e-dlq.md). Enquanto houver reenvio, a linha fica `FAILED` com
`nextAttemptAt` e `lastError`. `X-Event-Id` e corpo não mudam; `X-Timestamp` e, após rotação, `X-Signature` são
recalculados a cada envio.

### 5.4 FDD-FLUXO-04: DLQ e replay

**Entrada na DLQ**, em uma transação: inserir em `webhook_dead_letter` (payload, motivo, tentativas) e apagar a linha
da outbox `[P]` (mover, não marcar). Isso libera os eventos posteriores do mesmo pedido.

A reunião não pediu um endpoint de listagem da DLQ: o `:id` do replay é obtido no log `webhook_dead_lettered`
(`deadLetterId`) ou direto no banco. Uma listagem fica para decisão futura.

**Replay** ([09:18] Diego), em uma transação:

1. Buscar o registro por `:id` (id do registro na DLQ); ausente → `WEBHOOK_DEAD_LETTER_NOT_FOUND`.
2. Endpoint removido ou inativo → `WEBHOOK_INACTIVE`.
3. `updateMany` com condição `replayedAt = null`, gravando `replayedAt` e `replayedById`; zero linhas →
   `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`.
4. Inserir na outbox com `id = eventId` original `[P, QA-13]` (mantém o `X-Event-Id` para a deduplicação), `seq` novo,
   `PENDING`, `attemptCount = 0`.
5. Após o commit, logar `webhook_dead_letter_replayed` com o `userId` `[D]` ([09:36] Sofia).

Um replay pode chegar depois de eventos mais novos do mesmo pedido; o cliente deve usar o `timestamp` do corpo.

### 5.5 FDD-FLUXO-05: rotação de secret

Em uma transação: ler a secret atual e gravar com `updateMany({ where: { id, secret: lida } })`: `previousSecret =
lida`, `previousSecretExpiresAt = agora + 24 h` `[D]`, `secret = nova`. A nova secret é gerada com
`crypto.randomBytes(32).toString('hex')` `[P]`. É recusada com `WEBHOOK_ROTATION_CONFLICT` `[P, QA-8]`: uma rotação
enquanto a sobreposição anterior ainda vale (para não encurtar as 24 h decididas) ou uma rotação concorrente (zero
linhas afetadas). A revogação imediata de uma secret vazada fica em aberto (QA-8). Expirado o prazo, o worker ignora
`previousSecret`.

### 5.6 FDD-FLUXO-06: validação do destino (SSRF) `[P]`

A reunião exigiu apenas `https` ([09:23] Sofia). Esta proposta, a validar na revisão de segurança, acrescenta:

- recusar URL com usuário ou senha embutidos;
- recusar IPs de loopback, privados, link-local e não roteáveis (IPv4: `0.0.0.0/8`, `10.0.0.0/8`, `127.0.0.0/8`,
  `169.254.0.0/16`, `172.16.0.0/12`, `192.168.0.0/16`; IPv6: `::`, `::1`, `fc00::/7`, `fe80::/10` e IPv4 mapeado);
- no envio, aplicar a checagem na função `lookup` passada a `https.request`, sobre o IP que será de fato conectado
  (checar o DNS antes e conectar depois não resiste a troca de DNS); URL com IP literal é checada diretamente. A
  rejeição no `lookup` é identificada como `WEBHOOK_INVALID_URL` e vai direto à DLQ, sem virar erro de rede;
- ler a resposta por stream e parar em 2.000 caracteres.

## 6. Contratos públicos

Base `/api/v1`. Todas as rotas exigem `Authorization: Bearer <JWT>`. Falhas de forma (tipo, campo ausente, `:id` que
não é UUID, validado com `validate({ params })`) são `400 VALIDATION_ERROR`; token ausente ou inválido,
`401 UNAUTHORIZED`. JSON malformado hoje resulta em `500`, porque `src/middlewares/error.middleware.ts` não trata o
erro do `express.json()`; a feature não muda isso.

Erros seguem o formato atual; `details` só aparece quando existe:

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Validation failed",
             "details": [{ "path": "events", "message": "Array must contain at least 1 element(s)" }] } }
```

```json
{ "error": { "code": "WEBHOOK_NOT_FOUND", "message": "Webhook not found" } }
```

As respostas de endpoint usam sempre os mesmos campos (`id`, `customerId`, `url`, `events`, `active`, `createdAt`,
`updatedAt`), com `select` explícito que exclui as secrets.

O CRUD de configuração aceita qualquer role autenticada `[D]` ([09:37] Sofia); histórico e rotação seguem a mesma
regra `[P]`. Hoje não há vínculo usuário-customer: ver o risco FDD-RISK-01.

### 6.1 FDD-CONTRATO-01: `POST /api/v1/webhooks`

Cadastra um endpoint. A secret é gerada pela plataforma e devolvida **só aqui e na rotação** `[P]` quanto ao "só".

```json
{
  "customerId": "7b0c2f0e-1d7a-4c0a-9a43-2c7f4e9a1b10",
  "url": "https://hooks.atlas.example/pedidos",
  "events": ["SHIPPED", "DELIVERED"]
}
```

`201 Created`

```json
{
  "id": "3e5f9a52-8f3b-4a3e-b0a1-0d6c6f1c2a77",
  "customerId": "7b0c2f0e-1d7a-4c0a-9a43-2c7f4e9a1b10",
  "url": "https://hooks.atlas.example/pedidos",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "9f2c4e1a7b8d4c0f9e3a6b5d2c1f0a8e7d6c5b4a39281706f5e4d3c2b1a09f8e",
  "createdAt": "2026-12-03T12:00:00.000Z",
  "updatedAt": "2026-12-03T12:00:00.000Z"
}
```

`events` `[P]` aceita `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED` e `CANCELLED`, com ao menos um item e duplicatas
removidas. `PENDING` fica de
fora porque nenhuma transição de `src/modules/orders/order.status.ts` leva a ele.
Status: `201`, `400` (`VALIDATION_ERROR`, `WEBHOOK_INVALID_URL`), `401`, `404` (`WEBHOOK_CUSTOMER_NOT_FOUND`).

### 6.2 FDD-CONTRATO-02: `GET /api/v1/webhooks?customerId={uuid}&page=1&pageSize=20`

`customerId` na query `[P, QA-12]`; paginação `[P]`, como nas demais listagens. Lista os endpoints de um customer, no formato `paginated()` de `src/shared/http/response.ts`. Nunca devolve secret.

`200 OK`

```json
{
  "data": [
    {
      "id": "3e5f9a52-8f3b-4a3e-b0a1-0d6c6f1c2a77",
      "customerId": "7b0c2f0e-1d7a-4c0a-9a43-2c7f4e9a1b10",
      "url": "https://hooks.atlas.example/pedidos",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-12-03T12:00:00.000Z",
      "updatedAt": "2026-12-03T12:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

Status: `200`, `400`, `401`, `404` (`WEBHOOK_CUSTOMER_NOT_FOUND`).

### 6.3 FDD-CONTRATO-03: `PATCH /api/v1/webhooks/:id`

Altera `url`, `events` ou `active`. Não é retroativo: vale para as próximas transições.

```json
{ "events": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```

`200 OK`

```json
{
  "id": "3e5f9a52-8f3b-4a3e-b0a1-0d6c6f1c2a77",
  "customerId": "7b0c2f0e-1d7a-4c0a-9a43-2c7f4e9a1b10",
  "url": "https://hooks.atlas.example/pedidos",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-12-03T12:00:00.000Z",
  "updatedAt": "2026-12-03T12:10:00.000Z"
}
```

A `url` nova vale também para eventos ainda pendentes `[P]`; corpo vazio é `VALIDATION_ERROR` `[P]`. Status: `200`, `400` (`VALIDATION_ERROR`, `WEBHOOK_INVALID_URL`), `401`,
`404` (`WEBHOOK_NOT_FOUND`).

### 6.4 FDD-CONTRATO-04: `DELETE /api/v1/webhooks/:id`

Remoção lógica (`deletedAt`) `[P]`: o histórico permanece no banco, mas deixa de ser exposto pela API. Pendentes são
descartados pelo worker `[P, QA-11]`.
Request sem corpo; resposta `204 No Content`, sem corpo. Status: `204`, `400`, `401`, `404` (`WEBHOOK_NOT_FOUND`).

### 6.5 FDD-CONTRATO-05: `POST /api/v1/webhooks/:id/rotate-secret`

O caminho é `[P]`; a capacidade é `[D]` ([09:21] Sofia). Request sem corpo.

`200 OK`

```json
{
  "id": "3e5f9a52-8f3b-4a3e-b0a1-0d6c6f1c2a77",
  "secret": "1a2b3c4d5e6f70819283a4b5c6d7e8f90a1b2c3d4e5f60718293a4b5c6d7e8f9",
  "previousSecretExpiresAt": "2026-12-04T12:15:00.000Z"
}
```

Status: `200`, `400`, `401`, `404` (`WEBHOOK_NOT_FOUND`), `409` (`WEBHOOK_ROTATION_CONFLICT`, ver FDD-FLUXO-05).

### 6.6 FDD-CONTRATO-06: `GET /api/v1/webhooks/:id/deliveries`

Histórico das últimas 100 entregas `[D]` ([09:34] Marcos). Cada tentativa conta como um item `[P]`; mais recentes primeiro `[P]`.

`200 OK`

```json
{
  "data": [
    {
      "id": "c1a9e0d4-5b2f-4f7a-8c3d-6e1b2a9f0d55",
      "eventId": "b7e2c9a1-4d3f-4b8e-9a6c-1f0e2d3c4b5a",
      "success": false,
      "responseStatus": 503,
      "responseBody": "Service Unavailable",
      "errorCode": "WEBHOOK_DELIVERY_FAILED",
      "durationMs": 412,
      "payload": {
        "event_id": "b7e2c9a1-4d3f-4b8e-9a6c-1f0e2d3c4b5a",
        "event_type": "order.status_changed",
        "timestamp": "2026-12-03T12:20:00.000Z",
        "order_id": "5d4c3b2a-1908-4f6e-8d7c-6b5a49382716",
        "order_number": "ORD-000042",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "customer_id": "7b0c2f0e-1d7a-4c0a-9a43-2c7f4e9a1b10",
        "total_cents": 15990
      },
      "createdAt": "2026-12-03T12:20:02.000Z"
    }
  ]
}
```

Status: `200`, `400`, `401`, `404` (`WEBHOOK_NOT_FOUND`).

### 6.7 FDD-CONTRATO-07: `POST /api/v1/admin/webhooks/dead-letter/:id/replay`

Exige `requireRole('ADMIN')` `[D]`. Request sem corpo.

`202 Accepted` `[P]`

```json
{
  "deadLetterId": "e4d3c2b1-a098-4765-8432-10fedcba9876",
  "eventId": "b7e2c9a1-4d3f-4b8e-9a6c-1f0e2d3c4b5a",
  "status": "PENDING",
  "replayedAt": "2026-12-03T13:00:00.000Z"
}
```

Status: `202`, `400`, `401`, `403` (`FORBIDDEN`), `404` (`WEBHOOK_DEAD_LETTER_NOT_FOUND`), `409` (`WEBHOOK_INACTIVE`,
`WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`).

### 6.8 FDD-CONTRATO-08: requisição enviada ao cliente

`POST {url do endpoint}`

| Header | Valor | Origem |
|--------|-------|--------|
| `Content-Type` | `application/json` | [09:44] Diego |
| `X-Event-Id` | UUID do evento, igual em todos os reenvios | [09:25] Diego |
| `X-Signature` | HMAC-SHA256 do corpo `[D]`; formato `sha256=<hex>` `[P]` e, na sobreposição, `sha256=<nova>,sha256=<anterior>` `[P, QA-8]` | [09:20] Sofia |
| `X-Timestamp` | Instante deste envio `[D]`, em ISO 8601 `[P]`; fica fora da assinatura, que cobre só o corpo | [09:44] Diego |
| `X-Webhook-Id` | Id do endpoint cadastrado | [09:44] Sofia |

Corpo (sem itens do pedido, [09:43] Diego):

```json
{
  "event_id": "b7e2c9a1-4d3f-4b8e-9a6c-1f0e2d3c4b5a",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-03T12:20:00.000Z",
  "order_id": "5d4c3b2a-1908-4f6e-8d7c-6b5a49382716",
  "order_number": "ORD-000042",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "7b0c2f0e-1d7a-4c0a-9a43-2c7f4e9a1b10",
  "total_cents": 15990
}
```

`timestamp` é o momento da mudança de status `[P]`. Semântica da resposta: `2xx` em até 10 s confirma a entrega `[P]`; o corpo da
resposta é ignorado, exceto para o histórico. O cliente deve verificar a assinatura sobre os bytes recebidos e
deduplicar por `X-Event-Id`.

## 7. Matriz de erros

Classes em `webhook.errors.ts` (novo), estendendo `AppError` ou as subclasses que aceitam código.

| Código | HTTP | Onde ocorre | Condição | Tratamento |
|--------|------|-------------|----------|------------|
| `WEBHOOK_NOT_FOUND` | 404 | API | Endpoint inexistente ou removido | Corrigir o id |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | Cadastro e listagem | `customerId` inexistente | Corrigir o id |
| `WEBHOOK_INVALID_URL` | 400 | Cadastro, edição e worker | URL malformada, sem `https` ou com destino proibido `[P]` | API: informar URL pública `https`. Worker: DLQ |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | `PATCH /api/v1/orders/:id/status` | Payload acima de 64 KB | Rollback; investigar o dado que inflou o evento |
| `WEBHOOK_SECRET_REQUIRED` | — | Worker | Endpoint sem secret para assinar | DLQ; rotacionar a secret e fazer replay |
| `WEBHOOK_INACTIVE` | 409 | Replay e worker | Replay: endpoint desativado ou removido; worker: só desativado | Desativado: reativar e fazer replay. Removido: sem replay |
| `WEBHOOK_ROTATION_CONFLICT` | 409 | Rotação | Sobreposição anterior ainda vigente, ou rotação concorrente | Aguardar o fim da sobreposição, ou repetir |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Replay | Registro de DLQ inexistente | Corrigir o id |
| `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | Replay | Registro já reprocessado | Nenhum; consultar o histórico |
| `WEBHOOK_DELIVERY_TIMEOUT` | — | Worker | Sem resposta em 10 s | Retry |
| `WEBHOOK_DELIVERY_FAILED` | — | Worker | Resposta fora de 2xx, inclusive 3xx | Retry |
| `WEBHOOK_DELIVERY_NETWORK_ERROR` | — | Worker | DNS, conexão recusada ou erro de TLS | Retry |

"—" indica erro interno, gravado no histórico, em `lastError` ou na DLQ, sem resposta HTTP nossa.
`WEBHOOK_SECRET_REQUIRED` e `WEBHOOK_PAYLOAD_TOO_LARGE` são defensivos: a API não produz secret vazia e o payload
atual fica muito abaixo de 64 KB; cobri-los com teste unitário.

## 8. Estratégias de resiliência

| ID | Estratégia |
|----|------------|
| FDD-RES-01 | `[D]` Timeout de 10 s por chamada ([09:42] Diego) |
| FDD-RES-02 | `[D]` Backoff 1m/5m/30m/2h/12h ([09:17] Larissa) |
| FDD-RES-03 | `[D]` DLQ em tabela separada com replay manual ([09:18] Diego) |
| FDD-RES-04 | `[P]` Fallback: não há canal alternativo de notificação (email ficou fora, [09:37] Larissa); o cliente ainda pode consultar `GET /api/v1/orders/:id` |
| FDD-RES-05 | `[P]` Recuperação de linhas órfãs em `PROCESSING` a cada ciclo |
| FDD-RES-06 | `[P]` Em `SIGINT`/`SIGTERM`, não iniciar novo item, cancelar a espera de 2 s, aguardar o item em curso por inteiro (HTTP e escrita), com prazo total de 15 s, chamar `$disconnect` e sair; o prazo de parada da implantação deve ser maior que 15 s |
| FDD-RES-07 | `[P]` Erro de banco no ciclo é logado e não encerra o loop; exceção em um evento conta como tentativa (FDD-FLUXO-02, passo 4) |
| FDD-RES-08 | `[D]` Worker parado não perde eventos: eles ficam gravados na outbox até a volta ([09:06] Diego) |

## 9. Observabilidade

O projeto tem apenas logs Pino; não há biblioteca de métricas nem de tracing, e nada novo é introduzido na v1. Tudo
nesta seção é `[P]`.

### Logs (FDD-OBS-01)

Logger de `src/shared/logger/index.ts`; no worker, `logger.child({ component: 'webhook-worker' })`. Nomes de evento em
snake_case, como `http_request`. Campos comuns: `eventId`, `webhookId`, `orderId`, `attempt`.

| Evento | Nível | Campos extras |
|--------|-------|---------------|
| `webhook_event_enqueued` | info | `requestId` não disponível no service; usa `orderId` e `eventId` |
| `webhook_worker_started` | info | `pollIntervalMs` |
| `webhook_event_discarded` | warn | `reason` |
| `webhook_delivery_succeeded` | info | `responseStatus`, `durationMs`, `latencyMs` |
| `webhook_delivery_failed` | warn | `errorCode`, `responseStatus`, `nextAttemptAt` |
| `webhook_dead_lettered` | error | `deadLetterId`, `failureReason` |
| `webhook_dead_letter_replayed` | info | `deadLetterId`, `userId` |
| `webhook_secret_rotated` | info | `userId` |

Ampliar `redactPaths` com `secret`, `previousSecret`, `*.secret`, `*.previousSecret`, `*.*.secret` e
`*.*.previousSecret`. A redação não alcança texto dentro de mensagem ou stack, e um erro de validação do Prisma pode
imprimir os argumentos da chamada: o módulo e o worker devem logar de erros do Prisma apenas nome e código, e capturá-los
antes que cheguem ao log genérico do middleware. Nunca logar payload ou resposta.

### Métricas (FDD-OBS-02)

Emitidas como log `webhook_metrics` a cada 60 s pelo worker, calculadas por consulta ao banco:

| Métrica | Definição | Alerta sugerido |
|---------|-----------|-----------------|
| `webhook_outbox_oldest_due_age_seconds` | Idade da linha vencida e **não bloqueada** mais antiga, contada de `nextAttemptAt` | acima de 10 s sustentado |
| `webhook_outbox_blocked_total` | Linhas esperando uma anterior do mesmo pedido | tendência de alta |
| `webhook_outbox_pending_total` | Linhas não entregues | tendência de alta |
| `webhook_delivery_latency_seconds` | `deliveredAt - createdAt` em entregas no primeiro envio (p95; inclui espera por bloqueio) | acima de 10 s |
| `webhook_delivery_attempts_total` | Tentativas por resultado e `errorCode` | salto de falhas |
| `webhook_dead_letter_total` | Entradas na DLQ no período | qualquer entrada |

A ausência do próprio log `webhook_metrics` indica worker parado; o `GET /health` de `src/app.ts` não o cobre.

### Tracing (FDD-OBS-03)

Sem tracing distribuído na v1. A trilha de um evento é reconstruída assim: o log `http_request` da mudança de status
(com `requestId`, de `src/middlewares/request-logger.middleware.ts`) traz o id do pedido no `path`;
`webhook_event_enqueued` liga `orderId` a `eventId`; e o `eventId` segue pelos logs do worker, histórico, DLQ e
`X-Event-Id` visto pelo cliente. Com várias transições seguidas, a ligação com a requisição é por horário.

## 10. Dependências e compatibilidade

| ID | Item |
|----|------|
| FDD-DEP-01 | MySQL existente (`docker-compose.yml` usa 8.0); nenhuma infraestrutura nova |
| FDD-DEP-02 | Node 20 ou superior (`package.json`): `https`, `AbortSignal.timeout` e `crypto` nativos; `uuid`, `zod`, `pino` e Prisma já instalados |
| FDD-DEP-03 | Migração apenas aditiva; implantar nesta ordem: migração, worker, API. Eventos só surgem depois que há endpoint cadastrado |
| FDD-DEP-04 | `src/config/env.ts` valida todas as variáveis: o worker precisa de `DATABASE_URL` e também de `JWT_SECRET` |
| FDD-DEP-05 | Compatibilidade: os payloads de sucesso dos endpoints atuais não mudam; `PATCH /api/v1/orders/:id/status` ganha os erros possíveis da publicação |
| FDD-DEP-06 | Revisão de segurança de ao menos dois dias úteis antes do deploy ([09:46] Sofia) |
| FDD-DEP-07 | Portal do desenvolvedor documentando deduplicação e integração ([09:26] Marcos, [09:40] Marcos) |

## 11. Integração com o sistema existente

| ID | Arquivo | Como o módulo de webhooks se integra |
|----|---------|--------------------------------------|
| FDD-INT-01 | `src/modules/orders/order.service.ts` | `changeStatus` chama `publishWebhookEvent(tx, order, from, to)` dentro do `$transaction`, após o histórico. O construtor não muda ([09:41] Diego). `create` e `delete` não mudam |
| FDD-INT-02 | `src/modules/orders/order.status.ts` | `canTransition` continua sendo o guardião: transição inválida falha antes de publicar. Os status assináveis são os alcançáveis pela tabela de transições |
| FDD-INT-03 | `src/shared/errors/app-error.ts` | Base das classes `WEBHOOK_*`. `WebhookNotFoundError` estende `AppError` direto, pois `NotFoundError` fixa `NOT_FOUND` |
| FDD-INT-04 | `src/shared/errors/http-errors.ts` | `BadRequestError`, `ConflictError` e `UnprocessableEntityError` aceitam código e servem de base, como `InsufficientStockError` |
| FDD-INT-05 | `src/middlewares/error.middleware.ts` | Sem alteração: já serializa qualquer `AppError` ([09:29] Bruno) |
| FDD-INT-06 | `src/middlewares/auth.middleware.ts` | `router.use(authenticate)` em todas as rotas; `requireRole('ADMIN')` no replay; `req.user.id` alimenta `replayedById` |
| FDD-INT-07 | `src/middlewares/validate.middleware.ts` | `validate({ body, params, query })` com os schemas novos. Como ele converte falha Zod em `VALIDATION_ERROR`, a rota valida `url` só como `z.string().max(2048)`; o service aplica o schema Zod de URL e `https` com `safeParse` e lança `BadRequestError` com código `WEBHOOK_INVALID_URL` `[P]` |
| FDD-INT-08 | `src/app.ts` | `buildControllers` instancia repository, service e controller de webhooks com o mesmo `prisma` |
| FDD-INT-09 | `src/routes/index.ts` | Acrescenta `webhooks` ao tipo `Controllers` e monta `/webhooks` e `/admin/webhooks` |
| FDD-INT-10 | `src/server.ts` | Molde da entry-point do worker (bootstrap, sinais, `logger.fatal`), com o shutdown esperando o envio em curso |
| FDD-INT-11 | `src/config/database.ts` | O worker usa `createPrismaClient()` em processo próprio ([09:30] Bruno) |
| FDD-INT-12 | `src/shared/logger/index.ts` | Mesmo logger; ampliar `redactPaths` |
| FDD-INT-13 | `prisma/schema.prisma` | Modelos da seção 4.2 e relação em `Customer` |
| FDD-INT-14 | `package.json` | Script `worker` executando o build da nova entry-point, nos moldes de `start`, e variante de desenvolvimento com `tsx watch` |
| FDD-INT-15 | `tests/setup.ts` | Limpar as quatro tabelas novas no `beforeEach`, antes de `customer` |
| FDD-INT-16 | `tests/helpers/factories.ts` | Fábrica de endpoint de teste; testes seguem Vitest e Supertest como em `tests/orders.test.ts` |
| FDD-INT-17 | `src/modules/auth/auth.schemas.ts` | `[P, QA-5]` Se aprovado, `registerSchema` deixa de aceitar `role` |

## 12. Critérios de aceite técnicos

| ID | Critério |
|----|----------|
| FDD-AC-01 | `[P, QA-10]` Mudança de status com assinante cria uma linha de outbox por endpoint interessado; sem assinante, nenhuma |
| FDD-AC-02 | Falha forçada na inserção da outbox mantém status, histórico e estoque inalterados |
| FDD-AC-03 | Com worker ativo e receptor saudável, a entrega ocorre em menos de 10 s |
| FDD-AC-04 | O receptor valida `X-Signature` com a secret do endpoint; secret de outro endpoint não valida |
| FDD-AC-05 | Receptor que não responde em 10 s gera `WEBHOOK_DELIVERY_TIMEOUT` e reenvio agendado |
| FDD-AC-06 | `[P, QA-6]` Com relógio controlado, os cinco reenvios seguem 1m/5m/30m/2h/12h e a falha seguinte move o evento à DLQ |
| FDD-AC-07 | Replay por `ADMIN` reentrega com o mesmo `X-Event-Id` `[P, QA-13]` e registra o usuário; `OPERATOR` recebe `403` |
| FDD-AC-08 | Cadastro com URL `http` retorna `400 WEBHOOK_INVALID_URL` |
| FDD-AC-09 | `[P, QA-8]` Após rotação, ambas as secrets validam por 24 h; depois, só a nova |
| FDD-AC-10 | `[P, QA-7]` Duas transições do mesmo pedido chegam na ordem, mesmo se a primeira precisar de reenvio |
| FDD-AC-11 | `GET .../deliveries` devolve no máximo 100 itens com resultado, payload, resposta e duração |
| FDD-AC-12 | Nenhum log contém secret, inclusive quando se força um erro do Prisma nas operações de webhook |
| FDD-AC-13 | Reiniciar a API não interrompe o worker; reiniciar o worker não perde eventos |
| FDD-AC-14 | `[P, QA-11]` Evento de endpoint desativado vai à DLQ; de endpoint removido é descartado com log |
| FDD-AC-15 | `[P, QA-9]` Teste unitário: payload acima de 64 KB lança `WEBHOOK_PAYLOAD_TOO_LARGE`; secret vazia leva à DLQ |
| FDD-AC-16 | `[P]` URL que resolve para endereço privado é recusada no cadastro e no envio |

Para testar o processador, o cliente HTTP e o relógio são injetados `[P]`, o que dispensa um receptor `https` real.

## 13. Riscos e mitigação

| ID | Risco | Prob. | Impacto | Mitigação |
|----|-------|-------|---------|-----------|
| FDD-RISK-01 | Sem vínculo usuário-customer, um autenticado gere webhooks e lê entregas de qualquer customer; e o registro público aceita `role: ADMIN` (`src/modules/auth/auth.schemas.ts`), o que anula o controle do replay | Média | Alto | Proposta de pré-requisito de deploy (QA-5): tirar `role` do registro público e, além disso, vincular usuário a customer ou restringir configuração, rotação e histórico a `ADMIN` (muda os status `403` dos contratos) |
| FDD-RISK-02 | SSRF pela URL cadastrada | Média | Alto | FDD-FLUXO-06, validado na revisão de segurança |
| FDD-RISK-03 | Endpoint lento atrasa os demais no worker sequencial | Média | Médio | Timeout de 10 s, métrica de latência, revisar concorrência entre pedidos distintos |
| FDD-RISK-04 | Publicação alonga a transação além do limite padrão do Prisma | Baixa | Alto | Uma leitura e poucas inserções; teste com vários endpoints |
| FDD-RISK-05 | Secret recuperável no banco | Baixa | Alto | Revisão de Sofia decide proteção em repouso; redação em logs |
| FDD-RISK-06 | Crescimento da outbox e do histórico sem arquivamento | Alta | Médio | Índices; definir dono do arquivamento |
| FDD-RISK-07 | Duas instâncias do worker por engano no deploy quebram a ordem e duplicam envios | Baixa | Médio | Garantir réplica única na implantação |
| FDD-RISK-08 | Evento bloqueado atrás de um reenvio longo do mesmo pedido | Média | Médio | Custo proposto em favor da ordem (QA-7); a DLQ libera a fila |
| FDD-RISK-09 | `changeStatus` lê o pedido sem lock e atualiza sem condicionar ao status lido: duas requisições simultâneas podem passar por `canTransition` e gerar dois eventos com o mesmo `from_status` (defeito preexistente que o webhook torna visível) | Baixa | Médio | Avaliar `updateMany` condicionado a `status: from`, com erro de conflito, junto da integração |

A probabilidade e o impacto são estimativas desta redação.
