---
title: ADR-014-Message-Broker
---
# ADR-014: Message Broker — RabbitMQ with Transactional Outbox

## Status
Accepted

## Date
2026-10-31

## Context

US-10 (checkout) commits the backend to publishing an `OrderPlaced` event after a successful transaction. The Use Cases document (`BU-07`) currently says "the backend publishes an `OrderPlaced` event to RabbitMQ" — and its Alternative Flow 10a says "the order is still created; the event is retried or logged." That wording is aspirational: without a durable outbox, an event lost after `COMMIT` cannot be retried because there is nothing to retry from.

The same requirement applies to:
- `SellerApproved` / `SellerRejected` (`AD-02`, admin review)
- `MessageSent` (`BU-10`, buyer-seller messaging)
- `OrderStatusChanged` (implied by `SE-07`, seller updates status)
- `RatingReceived` (implied by `US-20`)

The Data Model (`Architecture/Data-Model`) already documents the `notifications` table with an explicit producer: "Inserts happen via the backend (service role) when events are consumed from RabbitMQ." But the Data Model has **no `outbox_events` table and no `event_id` column on `notifications`** — both are prerequisites for the design chosen in this ADR.

ADR-004 (accepted 2026-10-03) already selected RabbitMQ as the primary messaging and event bus. Its implementation notes establish the `qatu.events` topic exchange, consumer acknowledgments, a DLQ, and `amqplib`. Spike SP-14 does not reopen that broker choice; it resolves the missing transactional delivery and idempotency contract. This ADR extends ADR-004 with those details.

## Decision

**The team retains RabbitMQ as selected by ADR-004 and adopts the transactional outbox pattern for producers, at-least-once delivery end-to-end, and idempotent consumers. Poison messages flow to a Dead Letter Queue via a Dead Letter Exchange.**

### Concrete topology

- **Exchange:** `qatu.events` (`type: topic`, `durable: true`).
- **Routing keys:** `order.placed`, `order.status_changed`, `message.sent`, `seller.approved`, `seller.rejected`, `rating.received`.
- **Notification queue:** `qatu.notifications` (durable, bound to `qatu.events` with routing key `#`).
- **DLX:** `qatu.dlx` (`type: fanout`, `durable: true`).
- **DLQ:** `qatu.notifications.dlq` (bound to `qatu.dlx`).
- **Main queue arguments:** `x-dead-letter-exchange: qatu.dlx`, `x-dead-letter-routing-key: notifications.dlq`.
- **Messages:** `persistent: true`, `messageId: <event_id>`, `contentType: application/json`, `headers: { 'x-event-type': <type> }`.

### Producer side — transactional outbox

All producers write to `outbox_events` **inside the same database transaction** as the state change. No producer calls `channel.publish` directly.

**Checkout flow (`POST /v1/orders`):**
```
BEGIN
  INSERT INTO orders (...)
  INSERT INTO order_items (...) for each cart item
  UPDATE products SET stock = stock - qty
    WHERE id = $1 AND stock >= qty RETURNING stock   -- atomic, no FOR UPDATE
  -- if rowCount = 0 → ROLLBACK → 422 INSUFFICIENT_STOCK
  INSERT INTO payments (..., status = 'pending')
  INSERT INTO outbox_events (event_type = 'OrderPlaced',
                             aggregate_type = 'order',
                             aggregate_id = order.id,
                             routing_key = 'order.placed',
                             payload = {...order snapshot...},
                             status = 'pending')
  DELETE FROM cart_items WHERE profile_id = $buyer
COMMIT
-- return 201 with order
```

**Seller approval flow (`PATCH /v1/admin/seller-applications/:id`):**
```
BEGIN
  UPDATE seller_applications SET status = 'approved', reviewed_by = $admin, reviewed_at = now()
  INSERT INTO user_roles (profile_id = $applicant, role_id = seller)
  INSERT INTO outbox_events (event_type = 'SellerApproved', ..., routing_key = 'seller.approved')
COMMIT
```

**Message flow (`POST /v1/conversations/:id/messages`):**
```
BEGIN
  INSERT INTO messages (...)
  UPDATE conversations SET last_message_at = now()
  INSERT INTO outbox_events (event_type = 'MessageSent', ..., routing_key = 'message.sent')
COMMIT
```

### Outbox worker (`OutboxPublisher`)

- **Polling loop:** every `OUTBOX_POLL_INTERVAL_MS` (2000 dev / 5000 prod).
- **Query:** `SELECT * FROM outbox_events WHERE status = 'pending' AND next_attempt_at <= now() ORDER BY created_at LIMIT 50 FOR UPDATE SKIP LOCKED`.
- **Publish:** `channel.publish('qatu.events', routing_key, Buffer, { persistent: true, messageId: event_id })`.
- **On success:** `UPDATE outbox_events SET status = 'published', published_at = now() WHERE id = ANY($1)`.
- **On failure:** `UPDATE outbox_events SET attempts = attempts + 1, last_error = $1, next_attempt_at = now() + (2^attempts * interval '1 second') WHERE id = ANY($1)`. After `OUTBOX_MAX_ATTEMPTS` (3), set `status = 'failed'`. Failed rows are visible for manual inspection.
- **`FOR UPDATE SKIP LOCKED`** ensures multi-worker safety.
- **Deployment:** In the MVP, the worker runs as a `setInterval` loop inside the API process (`src/infrastructure/messaging/OutboxPublisher.js`), started from `server.js` when `RABBITMQ_ENABLED=true`. In Phase 3, it moves to a standalone process.

### Consumer side — `NotificationConsumer`

- `channel.prefetch(10)`.
- `channel.consume('qatu.notifications', handler, { noAck: false })`.
- Handler:
  1. Parse JSON. On failure: `channel.nack(msg, false, false)` (→ DLQ).
  2. `SELECT 1 FROM notifications WHERE event_id = $1`. If exists → `channel.ack(msg)`.
  3. `INSERT INTO notifications (profile_id, type, title, body, action_url, payload, event_id) VALUES (...)`.
  4. `channel.ack(msg)` on success.
  5. On DB error: if `x-death[0].count < 3` → `channel.nack(msg, false, true)` (requeue); else → `channel.nack(msg, false, false)` (→ DLQ).
- `autoAck: false` is mandatory. `autoAck: true` loses messages if the process crashes mid-processing.

### Schema additions (required — new migrations)

**Migration 29 — `outbox_events`:**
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
create index idx_outbox_pending on public.outbox_events (next_attempt_at) where status = 'pending';
create index idx_outbox_aggregate on public.outbox_events (aggregate_type, aggregate_id);
alter table public.outbox_events enable row level security;
-- No user-facing RLS policies. Only the backend (service role) touches this table.
```

**Migration 30 — `notifications.event_id`:**
```sql
alter table public.notifications add column event_id uuid;
create unique index idx_notifications_event_id on public.notifications (event_id) where event_id is not null;
-- The consumer sets event_id = outbox_events.id when inserting a notification.
-- The unique constraint rejects duplicate deliveries.
```

### Configuration

| Var | Dev | Prod |
|---|---|---|
| `RABBITMQ_URL` | `amqp://guest:guest@localhost:5672` | `amqps://<user>:<pass>@<host>/qatu-prod` (TLS) |
| `RABBITMQ_VHOST` | `qatu-dev` | `qatu-prod` |
| `RABBITMQ_EXCHANGE` | `qatu.events` | `qatu.events` |
| `RABBITMQ_NOTIFICATIONS_QUEUE` | `qatu.notifications` | `qatu.notifications` |
| `RABBITMQ_DLX` | `qatu.dlx` | `qatu.dlx` |
| `RABBITMQ_DLQ` | `qatu.notifications.dlq` | `qatu.notifications.dlq` |
| `RABBITMQ_ENABLED` | `true` | `true` |
| `OUTBOX_POLL_INTERVAL_MS` | `2000` | `5000` |
| `OUTBOX_MAX_ATTEMPTS` | `3` | `3` |

### Security requirements

| Requirement | Why |
|---|---|
| **Vhosts isolated per environment** | A dev message must never reach prod consumers (and vice versa). |
| **TLS in prod (`amqps://`)** | Credentials and payloads transit the network. |
| **No `RABBITMQ_URL` in the repo** | Use `.env` (gitignored) and Render env vars. |
| **Worker process does NOT accept external connections** | It's an outbound publisher/consumer only; no HTTP server. |
| **Message payloads do NOT include PII beyond what the notification needs** | Only `profile_id`, order ID, product name — no emails, addresses, or passwords. |
| **Failed events (status = `failed`) are visible via admin tooling** | Operators can see poison events without reading logs. |

### Anti-patterns (forbidden)

1. ❌ **Publishing from the API process after commit.** Loses events on crash.
2. ❌ **Publishing inside the transaction before commit.** Ghost events on rollback.
3. ❌ **`autoAck: true` on the consumer.** Loses messages on consumer crash.
4. ❌ **No DLX/DLQ.** Poison messages block the queue forever.
5. ❌ **Non-persistent messages (`persistent: false`).** Lost on broker restart.
6. ❌ **`SELECT * FROM outbox_events WHERE status = 'pending'` without `FOR UPDATE SKIP LOCKED`.** Two workers process the same event → duplicate notifications.
7. ❌ **Trusting the consumer to be idempotent by luck.** Must dedupe via `notifications.event_id` unique constraint.
8. ❌ **Infinite retry.** Exponential backoff, max 3 attempts, then DLQ.
9. ❌ **Sharing a vhost across environments.** Dev/prod messages mix.
10. ❌ **Committing the CloudAMQP URL.** Same rule as any secret.

## Consequences

### Positive

- **No lost events.** The outbox guarantees durability across process crashes and broker outages.
- **No ghost events.** Events are only visible to the broker after the producer's transaction commits.
- **At-least-once delivery with idempotent consumers** is the correct semantic for `notifications`, `audit_logs`, and future analytics. Duplicate deliveries are silently absorbed.
- **`POST /v1/orders` never fails because RabbitMQ is down.** Checkout is decoupled from the broker's availability. The event waits in `outbox_events` until the broker recovers.
- **DLQ isolates poison messages.** A malformed JSON body no longer stalls the notification pipeline.
- **Forward-compatible topology.** The `topic` exchange supports future consumers (email, audit, analytics) via additional queues bound to the same exchange. No producer changes required.
- **Testable with Testcontainers.** Real RabbitMQ in CI — no mocks for the broker.
- **CloudAMQP Little Lemur is production-ready** at capstone scale (1M msg/month, TLS, HA).

### Negative / Known limitations

- **Two new migrations** (29: `outbox_events`, 30: `notifications.event_id`). Requires updating `Architecture/Data-Model`.
- **A new worker** (`OutboxPublisher`) runs in-process during the MVP. In Phase 3 it should be a standalone process to isolate crashes and scale independently.
- **Consumer idempotency requires a schema-level deduplication** (`notifications.event_id`). Slightly more code than a naive `channel.consume` handler.
- **The outbox poll introduces a 2–5s latency** between checkout and notification delivery. Acceptable for the MVP; not for a realtime chat product.
- **`amqplib` has no auto-reconnect.** The connection wrapper must retry with backoff. Documented in the flow guide.
- **`outbox_events` grows unbounded** without archival. In the MVP, rows accumulate; a future migration should archive `published` rows older than N days (or use a partitioned table). Not blocking for the capstone.
- **No ordering guarantee across routing keys.** Events for the same aggregate (`order.id`) are ordered *if* they share a routing key and a single worker. In practice, the MVP's events are commutative (order placement vs. status change are separated in time).

### Neutral

- ADR-002 (PostgreSQL) gains a new table, consistent with its existing role as the durability layer.
- ADR-004 (RabbitMQ) is extended with the transactional reliability contract; its broker selection remains unchanged.
- ADR-005 (Backend Architecture) gains an `infrastructure/messaging/` module. No change to the Onion layers.
- US-34 (Testcontainers) gains a `RabbitMQContainer` — already planned in the story's AC.
- The `notifications` table's documented producer ("backend service role from RabbitMQ") is now backed by an actual consumer, not just a comment.

## Alternatives Considered

### Option 2 — Kafka (rejected)

Excellent replay and partitioning. Ops overhead disproportionate to Qatu's scale (4 event types, 1 producer, 1 consumer). Requires Zookeeper or KRaft, schema registry, and a substantial mental model shift. Not implementable in Sprint 4's 2-day window with quality. Would be reconsidered if the project grew to 10+ event types and multi-region consumers.

### Option 3 — Redis Pub/Sub (rejected)

Pub/Sub is fire-and-forget: messages are lost if no subscriber is connected. Redis Streams (a stronger primitive) supports durability and consumer groups, but lacks a management UI and the team has no Redis operational experience. Non-standard choice for "message broker" in a capstone context.

### Option 4 — No broker, in-process `EventEmitter` (rejected)

Zero infrastructure, but events are lost on restart, notifications become synchronous (slow checkout), and future fan-out (email, audit, analytics) has no foundation. Explicitly rejected.

### Option 5 — Publish directly from the API (no outbox) (rejected)

The naive approach. Loses events on crash-after-commit. Ghost events on crash-before-commit. This is the exact failure mode the outbox fixes.

## Evolution Path (Phase 3)

When the team needs to scale beyond the MVP:

1. **Standalone worker process.** Move `OutboxPublisher` and `NotificationConsumer` out of the API process. Share the `RABBITMQ_URL` via a shared `.env`. Deploy as a second Render service.
2. **Multi-consumer fan-out.** Add `qatu.audit`, `qatu.email`, `qatu.analytics` queues bound to `qatu.events`. No producer changes.
3. **Outbox archival.** Add a nightly job that archives `outbox_events WHERE status = 'published' AND published_at < now() - interval '30 days'` to a partitioned archive table, or drops them if an audit trail exists elsewhere.
4. **Outbox replay tooling.** A small admin endpoint (`POST /v1/admin/outbox/:id/replay`) that resets a `failed` row to `pending` for a specific event.
5. **Consumer deduplication generalisation.** A `processed_events` table for consumers that don't have a natural idempotency key (e.g., a future `EmailConsumer` dedupes on `(consumer_name, event_id)`).
6. **Schema evolution strategy.** Version routing keys (`order.placed.v2`) when payload shape changes. Consumers can bind to both keys during migration.
7. **Dead letter replay.** A `POST /v1/admin/dlq/replay` endpoint that re-queues DLQ messages after fixing the poison cause.

This is documented so future maintainers know the compromise exists (single in-process worker, no outbox archival) and the path forward.

## References
- [Checkout and Messaging Flow Guide](../Checkout-and-Messaging) — step-by-step implementation guide (Prompt 4)
- [Spike SP-14: Message Broker](../../Methodology/Spikes-and-PoC/SP-14-Message-Broker)
- [ADR-004: Messaging System](ADR-004-Messaging-System) — original RabbitMQ selection
- [ADR-002: Database](ADR-002-Database)
- [ADR-005: Backend Architecture](ADR-005-Backend-Architecture)
- [ADR-012: Auth Session (HttpOnly Cookies)](ADR-012-Auth-Session-HttpOnly)
- [Data Model](../Data-Model) — needs `outbox_events` + `notifications.event_id`
- [US-10: Checkout](../../Artifacts/User-Stories)
- [US-22: Reply to Buyer Messages](../../Artifacts/User-Stories)
- [US-34: Integration Tests with Testcontainers](../../Artifacts/User-Stories)
- Transactional Outbox pattern: https://microservices.io/patterns/data/transactional-outbox.html
- RabbitMQ DLX: https://www.rabbitmq.com/dlx.html
- CloudAMQP Little Lemur: https://www.cloudamqp.com/plans.html
- amqplib: https://amqp-node.github.io/amqplib/
- Testcontainers RabbitMQ: https://node.testcontainers.org/modules/rabbitmq/
