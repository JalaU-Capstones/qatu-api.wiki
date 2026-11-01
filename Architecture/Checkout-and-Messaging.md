---
title: Checkout-and-Messaging
---
# Checkout and Messaging — Transactional Outbox + RabbitMQ (Implementation Guide)

> **Status:** This page describes the flow that will ship in the backend MR (`api` — US-10 checkout + notifications consumer). The frontend checkout UI (US-10 owner: @Gadrilee) can begin **after** the backend MR is merged and `POST /v1/orders` is verified against the contract below.
>
> **Extends, does not decide:** RabbitMQ itself was selected by [ADR-004](ADR/ADR-004-Messaging-System) on 2026-10-03. This guide is the implementation companion to [ADR-014](ADR/ADR-014-Message-Broker), which adds the transactional outbox, at-least-once delivery, idempotent consumers, and DLX/DLQ on top of ADR-004. Do **not** read this page as a broker-selection argument — that decision is closed.

This is the **implementation companion** to [SP-14](../Methodology/Spikes-and-PoC/SP-14-Message-Broker) and [ADR-014](ADR/ADR-014-Message-Broker). Read the ADR first for the reasoning. This page is the "how": what to build, in which order, what to avoid, and how to test.

---

## 1. High-level flow (checkout → outbox → broker → consumer → notification)

```mermaid
sequenceDiagram
    autonumber
    actor Buyer
    participant SPA as Frontend (SPA)
    participant API as Qatu API
    participant DB as PostgreSQL
    participant Worker as OutboxPublisher
    participant MQ as RabbitMQ (qatu.events)
    participant Consumer as NotificationConsumer

    Buyer->>SPA: Confirm checkout
    SPA->>API: POST /v1/orders (cart_id implicit from session)
    API->>DB: BEGIN
    API->>DB: INSERT orders
    API->>DB: INSERT order_items (for each cart item)
    API->>DB: UPDATE products SET stock = stock - qty WHERE id = $1 AND stock >= qty RETURNING stock
    Note over API,DB: If rowCount = 0 → ROLLBACK → 422 INSUFFICIENT_STOCK
    API->>DB: INSERT payments (status = 'pending')
    API->>DB: INSERT outbox_events (event_type='OrderPlaced', routing_key='order.placed', payload=...)
    API->>DB: DELETE cart_items WHERE profile_id = $buyer
    API->>DB: COMMIT
    API-->>SPA: 201 { order, items }
    SPA-->>Buyer: Order confirmation page

    loop Every OUTBOX_POLL_INTERVAL_MS
        Worker->>DB: SELECT * FROM outbox_events WHERE status='pending' AND next_attempt_at <= now() ORDER BY created_at LIMIT 50 FOR UPDATE SKIP LOCKED
        DB-->>Worker: batch of pending events
        Worker->>MQ: publish(exchange='qatu.events', routing_key=event.routing_key, { persistent: true, messageId: event.id })
        Worker->>DB: UPDATE outbox_events SET status='published', published_at=now() WHERE id = ANY($batch)
    end

    MQ-->>Consumer: deliver qatu.notifications (routing: #, noAck: false)
    Consumer->>DB: SELECT 1 FROM notifications WHERE event_id = $1
    alt event already processed
        Consumer->>MQ: ack (idempotent skip)
    else new event
        Consumer->>DB: INSERT notifications (profile_id, type, title, body, payload, event_id)
        Consumer->>MQ: ack
    end
```

**Key invariants:**
- The **API never publishes to RabbitMQ directly**. Only the `OutboxPublisher` worker does.
- The **checkout transaction is the only durability boundary**. If RabbitMQ is down, `POST /v1/orders` still returns `201` — the event waits in `outbox_events` until the broker recovers.
- The **consumer is idempotent at the DB level** (`notifications.event_id` unique constraint). A duplicate delivery is silently absorbed.

---

## 2. Backend contract

### 2a. `POST /v1/orders` — request / response

Full spec lives in `src/presentation/docs/paths/orders.yaml`. This section is the checkout-specific behaviour.

**Request body** (buyer must be authenticated with a non-empty cart):
```json
{
  "shipping_address": {
    "street": "123 Main St",
    "city": "Buenos Aires",
    "state": "CABA",
    "postal_code": "C1001",
    "country": "AR"
  }
}
```

**Success — 201:**
```json
{
  "data": {
    "id": "9d1e2f3a-4b5c-6d7e-8f9a-0b1c2d3e4f5a",
    "order_number": "ORD-00100042",
    "status": "pending",
    "subtotal": 199.99,
    "shipping_cost": 15.00,
    "tax": 0.00,
    "total": 214.99,
    "currency": "USD",
    "items": [
      {
        "id": "order-item-uuid",
        "product_id": "7e2b9a6c-1f2d-4b6e-8c3a-9d5f1e2a4b7c",
        "product_name": "Ergonomic Office Chair",
        "quantity": 1,
        "unit_price": 199.99,
        "subtotal": 199.99
      }
    ],
    "created_at": "2026-10-31T20:00:00.000Z"
  },
  "meta": { "timestamp": "2026-10-31T20:00:00.000Z" }
}
```

**Error responses:**
| Code | `error.code` | When |
|---|---|---|
| `400` | `VALIDATION_ERROR` | Malformed body, missing required fields |
| `401` | `UNAUTHORIZED` | No valid session |
| `422` | `INSUFFICIENT_STOCK` | `UPDATE ... WHERE stock >= qty` returns 0 rows |
| `422` | `EMPTY_CART` | Buyer's cart is empty |
| `500` | `INTERNAL_SERVER_ERROR` | Unexpected |

**Critical: the response does NOT include the outbox event.** The client doesn't need to know about it. The notification arrives asynchronously via the `notifications` table and `/v1/notifications`.

### 2b. Event payloads (`outbox_events.payload`)

Each event has a JSON payload that maps 1:1 to a consumer's needs. Payloads are **minimal** — no PII beyond what the notification requires.

**`OrderPlaced`** (`routing_key: order.placed`):
```json
{
  "order_id": "9d1e2f3a-...",
  "order_number": "ORD-00100042",
  "buyer_id": "a0eebc99-...",
  "total": 214.99,
  "currency": "USD",
  "item_count": 1,
  "seller_ids": ["c3d4e5f6-..."]
}
```

**`SellerApproved`** (`routing_key: seller.approved`):
```json
{
  "application_id": "uuid",
  "applicant_id": "uuid",
  "reviewed_by": "admin-uuid"
}
```

**`SellerRejected`** (`routing_key: seller.rejected`):
```json
{
  "application_id": "uuid",
  "applicant_id": "uuid",
  "reviewed_by": "admin-uuid",
  "reason": "free-text up to 500 chars"
}
```

**`MessageSent`** (`routing_key: message.sent`):
```json
{
  "conversation_id": "uuid",
  "message_id": "uuid",
  "sender_id": "uuid",
  "recipient_id": "uuid",
  "product_id": "uuid|null",
  "preview": "first 80 chars of the message"
}
```

**`OrderStatusChanged`** (`routing_key: order.status_changed`):
```json
{
  "order_id": "uuid",
  "from_status": "confirmed",
  "to_status": "shipped",
  "buyer_id": "uuid",
  "changed_by": "seller-uuid"
}
```

**`RatingReceived`** (`routing_key: rating.received`):
```json
{
  "rating_id": "uuid",
  "product_id": "uuid|null",
  "seller_id": "uuid|null",
  "buyer_id": "uuid",
  "rating": 5
}
```

**Rules for payloads:**
- Never include emails, addresses, passwords, or full names.
- Always include the `event_id` implicitly (it's the outbox row's `id`, passed as `messageId` on publish).
- Bump the routing key (`order.placed.v2`) when the shape changes. Consumers can bind to both during migration.

---

## 3. Schema — the two migrations

### 3a. Migration 29 — `outbox_events`

```sql
create table public.outbox_events (
  id uuid primary key default gen_random_uuid(),
  event_type text not null,
  aggregate_type text not null,
  aggregate_id uuid not null,
  routing_key text not null,
  payload jsonb not null,
  status text not null default 'pending'
    check (status in ('pending', 'published', 'failed')),
  attempts integer not null default 0,
  last_error text,
  next_attempt_at timestamptz not null default now(),
  created_at timestamptz not null default now(),
  published_at timestamptz
);
create index idx_outbox_pending
  on public.outbox_events (next_attempt_at)
  where status = 'pending';
create index idx_outbox_aggregate
  on public.outbox_events (aggregate_type, aggregate_id);
alter table public.outbox_events enable row level security;
-- No user-facing RLS policies. Only the backend (service role) touches this table.
```

### 3b. Migration 30 — `notifications.event_id`

```sql
alter table public.notifications add column event_id uuid;
create unique index idx_notifications_event_id
  on public.notifications (event_id)
  where event_id is not null;
-- The consumer sets event_id = outbox_events.id when inserting a notification.
-- The unique constraint rejects duplicate deliveries.
```

**Why both are required:** Migration 29 gives the producer its durability boundary. Migration 30 gives the consumer its idempotency boundary. Without 29, events are lost on crash. Without 30, a retry creates duplicate notifications. Both are non-negotiable.

**Data Model update:** `Architecture/Data-Model` must be updated to include `outbox_events` and `notifications.event_id`. That update is part of the backend MR, not this wiki PR.

---

## 4. Local dev setup

### 4a. RabbitMQ container (docker-compose, already in `api/`)

```yaml
# excerpt from api/docker-compose.yml
services:
  rabbitmq:
    image: rabbitmq:3-management-alpine
    container_name: qatu-rabbitmq
    ports:
      - "5672:5672"     # AMQP
      - "15672:15672"   # Management UI
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
volumes:
  rabbitmq-data:
```

Start it:
```bash
cd api
docker compose up -d rabbitmq
# Management UI: http://localhost:15672 (guest / guest)
```

Create the dev vhost **once per developer machine**:
```bash
docker exec -it qatu-rabbitmq rabbitmqctl add_vhost qatu-dev
docker exec -it qatu-rabbitmq rabbitmqctl set_permissions -p qatu-dev guest ".*" ".*" ".*"
```

### 4b. Backend `.env` (copy into your local `.env`, never commit)

```env
RABBITMQ_ENABLED=true
RABBITMQ_URL=amqp://guest:guest@localhost:5672
RABBITMQ_VHOST=qatu-dev
RABBITMQ_EXCHANGE=qatu.events
RABBITMQ_NOTIFICATIONS_QUEUE=qatu.notifications
RABBITMQ_DLX=qatu.dlx
RABBITMQ_DLQ=qatu.notifications.dlq
OUTBOX_POLL_INTERVAL_MS=2000
OUTBOX_MAX_ATTEMPTS=3
```

`guest:guest` is the default RabbitMQ local credential. It is **never** used in production. The `.env` file is gitignored (`.env.example` lists the keys with placeholder values).

### 4c. Smoke test the topology

```bash
# After the API starts, the topology is created automatically by the worker/consumer startup.
# Verify in the Management UI:
#   Exchanges → qatu.events (type: topic, durable)
#   Exchanges → qatu.dlx (type: fanout, durable)
#   Queues   → qatu.notifications (with DLX args)
#   Queues   → qatu.notifications.dlq
```

If the topology is missing, check the API logs for `RabbitMQ connection failed` — the worker retries with exponential backoff and does not crash the API.

---

## 5. Implementation steps (for Gabriel — US-10 checkout)

### 5a. `CreateOrderUseCase` — the transaction

```js
// src/application/use-cases/CreateOrderUseCase.js (sketch)
async execute({ buyerId, shippingAddress }) {
  return await this.sequelize.transaction(async (t) => {
    // 1. Read cart (locked to prevent double-checkout races with the same buyer)
    const cartItems = await this.cartRepo.findByBuyerForUpdate(buyerId, t);
    if (cartItems.length === 0) throw new EmptyCartError();

    // 2. Atomic stock decrement per item. NO FOR UPDATE — this is the concurrency-safe
    //    pattern documented in SP-14 §Investigation (Failure modes matrix).
    for (const item of cartItems) {
      const [updated] = await this.productRepo.decrementStockIfAvailable(
        item.product_id, item.quantity, t
      );
      // rowCount = 0 means stock < requested → 422, transaction rolls back
      if (!updated) throw new InsufficientStockError(item.product_id, item.quantity);
    }

    // 3. Persist the order + items
    const order = await this.orderRepo.create({ buyerId, shippingAddress, items: cartItems }, t);
    await this.orderItemRepo.bulkCreate(order.id, cartItems, t);

    // 4. Payment record (status = 'pending' — the payment endpoint drives it to 'completed')
    await this.paymentRepo.createPending({ orderId: order.id, amount: order.total }, t);

    // 5. Outbox event — INSIDE the same transaction
    await this.outboxRepo.enqueue({
      eventType: 'OrderPlaced',
      aggregateType: 'order',
      aggregateId: order.id,
      routingKey: 'order.placed',
      payload: {
        order_id: order.id,
        order_number: order.orderNumber,
        buyer_id: buyerId,
        total: order.total,
        currency: order.currency,
        item_count: cartItems.length,
        seller_ids: [...new Set(cartItems.map(i => i.seller_id))],
      },
    }, t);

    // 6. Clear the cart (same transaction — if the order fails, the cart survives)
    await this.cartRepo.clearForBuyer(buyerId, t);

    return order;
  });
}
```

**The atomic stock decrement — why `UPDATE ... RETURNING` and not `SELECT ... FOR UPDATE`:**

```sql
UPDATE products
SET stock = stock - $quantity
WHERE id = $productId AND stock >= $quantity
RETURNING stock;
```

- One round-trip instead of two.
- Atomic: two concurrent checkouts cannot both see `stock = 1` and both decrement to `-1`.
- If `rowCount = 0`, the product either doesn't exist or has insufficient stock. Both are 422.
- This is the pattern that makes US-10's "Concurrent checkout" acceptance criterion pass: **only one of two concurrent buyers succeeds**.

### 5b. `OutboxPublisher` — the worker

```js
// src/infrastructure/messaging/OutboxPublisher.js (sketch)
async pollOnce() {
  const batch = await this.outboxRepo.claimPendingBatch(50);
  if (batch.length === 0) return;

  for (const event of batch) {
    try {
      this.channel.publish(
        process.env.RABBITMQ_EXCHANGE,
        event.routing_key,
        Buffer.from(JSON.stringify(event.payload)),
        {
          persistent: true,
          messageId: event.id,
          contentType: 'application/json',
          headers: { 'x-event-type': event.event_type },
        },
      );
      await this.outboxRepo.markPublished(event.id);
    } catch (err) {
      await this.outboxRepo.scheduleRetry(event.id, err.message);
      // After OUTBOX_MAX_ATTEMPTS → status = 'failed'; visible in admin tooling
    }
  }
}
```

The `claimPendingBatch` implementation:
```sql
SELECT * FROM outbox_events
WHERE status = 'pending' AND next_attempt_at <= now()
ORDER BY created_at
LIMIT $1
FOR UPDATE SKIP LOCKED;
```

**`FOR UPDATE SKIP LOCKED` is mandatory.** Without it, two workers claim the same batch → duplicate publishes. With it, each worker grabs a disjoint slice.

### 5c. `NotificationConsumer` — the consumer

```js
// src/infrastructure/messaging/NotificationConsumer.js (sketch)
async start() {
  await this.channel.prefetch(10);
  await this.channel.consume(
    process.env.RABBITMQ_NOTIFICATIONS_QUEUE,
    (msg) => this.handle(msg),
    { noAck: false },  // MANDATORY: manual ack
  );
}

async handle(msg) {
  let payload;
  try {
    payload = JSON.parse(msg.content.toString());
  } catch {
    // Poison message → DLQ, no requeue
    this.channel.nack(msg, false, false);
    return;
  }

  const eventId = msg.properties.messageId;

  // Idempotency: DB-level unique constraint on notifications.event_id
  const already = await this.notificationRepo.existsByEventId(eventId);
  if (already) {
    this.channel.ack(msg);
    return;
  }

  try {
    await this.notificationRepo.createFromEvent(payload, eventId);
    this.channel.ack(msg);
  } catch (err) {
    const deathCount = (msg.properties.headers?.['x-death']?.[0]?.count) || 0;
    if (deathCount < 3) {
      this.channel.nack(msg, false, true);   // requeue once (bounded)
    } else {
      this.channel.nack(msg, false, false);  // → DLQ after 3 attempts
    }
  }
}
```

### 5d. Wiring in `server.js`

```js
// src/server.js (excerpt)
if (process.env.RABBITMQ_ENABLED === 'true') {
  const connection = await connectWithRetry(process.env.RABBITMQ_URL);
  const publisherChannel = await connection.createChannel();
  const consumerChannel = await connection.createChannel();
  await assertTopology(publisherChannel);  // exchanges, queues, DLX args
  await assertTopology(consumerChannel);

  const outboxPublisher = new OutboxPublisher(publisherChannel);
  outboxPublisher.start(Number(process.env.OUTBOX_POLL_INTERVAL_MS));

  const notificationConsumer = new NotificationConsumer(consumerChannel);
  await notificationConsumer.start();

  app.locals.messaging = { outboxPublisher, notificationConsumer };
}
```

**MVP compromise:** both the worker and the consumer run inside the API process (as `setInterval` / `channel.consume`). In Phase 3 they move to a standalone process (per ADR-014 §Evolution Path). This is documented so future readers know it is a deliberate, bounded compromise, not an oversight.

### 5e. What the frontend needs

The checkout endpoint's response shape is **identical** to what `POST /v1/orders` would return without the outbox. The frontend does not need to know that an event was enqueued. The notification arrives later via `/v1/notifications` (polling or on next page load — no SSE/WebSocket in the MVP).

---

## 6. Integration tests (Testcontainers, US-34)

### 6a. `RabbitMQContainer` setup

```js
// src/infrastructure/messaging/__tests__/setup.js (sketch)
import { RabbitMQContainer } from '@testcontainers/rabbitmq';

let container;
let connection;

beforeAll(async () => {
  container = await new RabbitMQContainer('rabbitmq:3-management-alpine').start();
  connection = await amqp.connect(container.getAmqpUrl());
  process.env.RABBITMQ_URL = container.getAmqpUrl();
  process.env.RABBITMQ_VHOST = '/';
}, 60_000);

afterAll(async () => {
  await connection?.close();
  await container?.stop();
});
```

### 6b. Three tests that must pass

1. **Happy path:** `CreateOrderUseCase` → `OutboxPublisher` publishes → `NotificationConsumer` inserts a `notifications` row. Assert the notification exists with the right `event_id`.
2. **Idempotency:** publish the same message twice (same `messageId`). Assert exactly **one** `notifications` row.
3. **Poison message:** publish a message with `content = 'not-json'`. Assert it lands in `qatu.notifications.dlq` and the consumer continues processing the next message.

### 6c. No mocks

Per ADR-014, the integration tests hit **real RabbitMQ** via Testcontainers. Unit tests for `CreateOrderUseCase` can mock the repositories, but the outbox→broker→consumer chain is tested end-to-end.

---

## 7. Production setup

### 7a. CloudAMQP (Little Lemur free tier)

1. Sign up at https://www.cloudamqp.com.
2. Create an instance (`Little Lemur` free tier — 1M msg/month, TLS, HA).
3. Create vhost `qatu-prod`.
4. Set permissions for the app user: `.* .* .*`.
5. Copy the AMQP URL from the CloudAMQP console — it looks like `amqps://<user>:<pass>@<host>/qatu-prod`.

### 7b. Render env vars

Add to the `api` service on Render:

```env
RABBITMQ_ENABLED=true
RABBITMQ_URL=amqps://<user>:<pass>@<host>/qatu-prod      # from CloudAMQP console
RABBITMQ_VHOST=qatu-prod
RABBITMQ_EXCHANGE=qatu.events
RABBITMQ_NOTIFICATIONS_QUEUE=qatu.notifications
RABBITMQ_DLX=qatu.dlx
RABBITMQ_DLQ=qatu.notifications.dlq
OUTBOX_POLL_INTERVAL_MS=5000
OUTBOX_MAX_ATTEMPTS=3
```

**Never** commit the CloudAMQP URL to the repo. Same rule as any secret (per `Security.md` §Secrets Management).

### 7c. TLS is mandatory in prod

CloudAMQP requires `amqps://` (TLS). The `amqp://` scheme is dev-only. `amqplib` handles TLS transparently when the URL uses `amqps://`. No extra config needed.

### 7d. Topology assertion on startup

The worker's `assertTopology` creates exchanges, queues, and DLX args **idempotently**. If they already exist with the right config, it's a no-op. If the config drifts (wrong type, wrong args), the assertion fails loudly at startup — do not let a mismatched topology run silently.

---

## 8. Security checklist (reviewer's lens)

Before approving the US-10 MR, verify:

- [ ] `RABBITMQ_URL` is read from `process.env` and never hardcoded.
- [ ] `.env.example` lists every RabbitMQ var with a placeholder (never a real credential).
- [ ] Production uses `amqps://` (TLS). Dev uses `amqp://localhost` only.
- [ ] Dev and prod vhosts are different (`qatu-dev` vs `qatu-prod`).
- [ ] `outbox_events` has RLS enabled with **no user-facing policies** (service role only).
- [ ] Message payloads do **not** contain emails, addresses, passwords, or full names (only IDs and PII-free summaries).
- [ ] `autoAck: false` on the consumer; `persistent: true` on messages.
- [ ] `notifications.event_id` has a UNIQUE partial index (idempotency enforced at DB level).
- [ ] `x-death` retry cap is enforced (max 3 requeues → DLQ).
- [ ] The worker has exponential-backoff reconnect (1s → 2s → 4s → 8s, cap 30s). `amqplib` does **not** auto-reconnect.
- [ ] No RabbitMQ credentials appear in any log line.

---

## 9. Anti-patterns (do NOT do this)

| ❌ Anti-pattern | Why it's wrong | ✅ Correct approach |
|---|---|---|
| `channel.publish` from the API process after `COMMIT` | Event lost on crash between commit and publish | Write to `outbox_events` inside the transaction; worker publishes |
| `channel.publish` **inside** the transaction before `COMMIT` | Ghost event if the transaction rolls back | Same as above — publish after commit, via the outbox |
| `autoAck: true` on the consumer | Messages lost if the consumer crashes mid-processing | `noAck: false` + explicit `channel.ack(msg)` |
| No DLX/DLQ | Poison message blocks the queue forever | `qatu.dlx` + `qatu.notifications.dlq` + `x-dead-letter-exchange` arg |
| `persistent: false` on messages | Lost on broker restart | `persistent: true` + durable exchange/queue |
| Outbox poll without `FOR UPDATE SKIP LOCKED` | Two workers process the same event → duplicates | Always include `FOR UPDATE SKIP LOCKED` |
| In-memory deduplication (Set of event IDs) | Lost on worker restart; not safe across replicas | DB-level unique on `notifications.event_id` |
| Infinite retry / no max attempts | Poison event stalls the queue | Exponential backoff, max 3 attempts → DLQ |
| Same vhost for dev and prod | Messages cross environments | `qatu-dev` vs `qatu-prod` |
| Committing the CloudAMQP URL | Same as any secret leak | `.env` + Render env vars |
| `SELECT ... FOR UPDATE` on `products` for stock | Lock contention, deadlocks under load | `UPDATE ... WHERE stock >= qty RETURNING` (atomic, single round-trip) |
| Logging full message payloads | PII in logs | Log only `event_id`, `event_type`, `routing_key` |

---

## 10. Failure modes matrix (from SP-14 §Investigation)

| Failure | Without outbox | With outbox (this design) |
|---|---|---|
| Process crashes after `COMMIT`, before publish | Event lost forever | Outbox row survives; worker retries on restart |
| RabbitMQ unreachable during checkout | `POST /v1/orders` returns 500, cart not cleared | `POST /v1/orders` returns 201; event waits in `outbox_events` |
| Duplicate delivery by broker | Duplicate notification | `notifications.event_id` UNIQUE rejects second insert |
| Poison message (bad JSON) | Consumer crashes / stalls | `nack(requeue: false)` → DLQ; consumer continues |
| Worker crashes mid-publish | `UPDATE ... status='published'` never runs; message redelivered | On restart, row is still `pending`; retries; `event_id` prevents dupes |
| Two concurrent buyers, last unit in stock | Both see `stock = 1`, both decrement → `-1` | `UPDATE ... WHERE stock >= qty RETURNING` — one succeeds, one gets 422 |

---

## 11. Debugging

| Symptom | Likely cause | Fix |
|---|---|---|
| `POST /v1/orders` returns 500 with "RabbitMQ connection refused" | The API is trying to publish directly (anti-pattern) | Check that the API only writes to `outbox_events`; only the worker publishes |
| Order created but notification never arrives | Worker not running, or `RABBITMQ_ENABLED=false` | Check `api` logs for `OutboxPublisher started`; check `outbox_events` for `status='pending'` |
| `outbox_events` fills up with `status='pending'` | Worker can't reach RabbitMQ, or `assertTopology` failed at startup | Check worker logs; verify RabbitMQ is reachable from the API container |
| Notifications duplicated | Missing `notifications.event_id` UNIQUE constraint | Verify migration 30 ran; `\d notifications` should show the index |
| Poison message stalls the queue | No DLX/DLQ, or `nack(requeue: true)` in a loop | Verify `x-dead-letter-exchange` arg on the main queue; check `qatu.notifications.dlq` depth |
| Concurrent checkout both succeed | `SELECT ... FOR UPDATE` (not `UPDATE ... RETURNING`) | Verify the SQL pattern is the atomic one from §5a |
| Consumer fails on first bad message and stops | `autoAck: true` or no try/catch around the handler | Check `noAck: false`; wrap the handler in try/catch |
| RabbitMQ connection drops every minute | Heartbeat too short, or proxy killing idle connections | Increase heartbeat to 60s (`amqp://...?heartbeat=60`); check CloudAMQP dashboard |

---

## 12. References

- [ADR-014: Message Broker (RabbitMQ + Transactional Outbox)](ADR/ADR-014-Message-Broker) — the reliability contract
- [ADR-004: Messaging System](ADR/ADR-004-Messaging-System) — the original RabbitMQ selection
- [SP-14: Message Broker](../Methodology/Spikes-and-PoC/SP-14-Message-Broker) — the analysis
- [SP-12: Auth Session (HttpOnly Cookies)](../Methodology/Spikes-and-PoC/SP-12-Auth-Session-HttpOnly) — pattern reference for the guide's structure
- [Data Model](Data-Model) — needs `outbox_events` + `notifications.event_id` (migrations 29-30)
- [US-10: Checkout](../Artifacts/User-Stories)
- [US-22: Reply to Buyer Messages](../Artifacts/User-Stories)
- [US-34: Integration Tests with Testcontainers](../Artifacts/User-Stories)
- Transactional Outbox pattern: https://microservices.io/patterns/data/transactional-outbox.html
- RabbitMQ DLX: https://www.rabbitmq.com/dlx.html
- RabbitMQ reliability guide: https://www.rabbitmq.com/reliability.html
- amqplib: https://amqp-node.github.io/amqplib/
- Testcontainers RabbitMQ: https://node.testcontainers.org/modules/rabbitmq/
- CloudAMQP Little Lemur: https://www.cloudamqp.com/plans.html
