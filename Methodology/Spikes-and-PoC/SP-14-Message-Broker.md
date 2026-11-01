---
title: SP-14-Message-Broker
---
# Spike SP-14: Message Broker + Transactional Outbox for Async Events

## Objective
Select the reliability contract for Qatu Marketplace's asynchronous events (order placement, seller approval, buyer-seller messaging, rating received) that the checkout use case (US-10, owner: Gabriel) and the notifications use case (US-22, future) will be built on. ADR-004 already selected RabbitMQ; this spike resolves: (a) whether a transactional outbox is mandatory, (b) how to guarantee at-least-once delivery without duplicates reaching the user, (c) what happens when the broker is down, (d) how to handle poison messages, and (e) how the design maps to local dev vs production.

## Timebox
- Start: 2026-10-31 21:00
- End: 2026-10-31 22:00
- Duration: 60 minutes (Sprint 4: 2026-10-27 → 2026-11-03)

## Participants
- Gabriel Mamani (@Gadrilee) — implementer (US-10 checkout)
- Agustin Mounier (@agusmounier) — OAuth author, future notifications consumer
- Alejandro Botina (@CodeWithBotinaOficial) — backend integrator
- Leonardo Pitre (@Leotopo) — architect

## Context

Sprint 4 includes **US-10 (checkout)**. The Use Cases document (`Project/Use-Cases`, `BU-07`) already commits the backend to "publish an `OrderPlaced` event to RabbitMQ" after a checkout commits. The Data Model (`Architecture/Data-Model`) documents the `notifications` table with an explicit producer: "Inserts happen via the backend (service role) when events are consumed from RabbitMQ." The Use Cases spec additionally requires `SellerApproved`, `SellerRejected`, and `MessageSent` events.

ADR-004 (accepted 2026-10-03) and SP-04 already selected RabbitMQ. This spike does **not** reopen that decision; it defines the reliability contract and schema needed to use the established broker safely.

Three structural ambiguities remain unresolved:

1. **The publish-failure window in `BU-07` Alternative Flow 10a is ambiguous:** "the order is still created; the event is retried or logged." If the process crashes or RabbitMQ is unreachable *after* the order transaction commits, the event is lost forever — there is no persistence to retry from. The transactional outbox pattern is the only correct fix: write the event into the same database transaction as the order, then a background worker delivers it.

2. **There is no `outbox_events` table in the current Data Model.** The Data Model ends at `audit_logs` (migration 17). If we adopt the outbox, that requires a new migration (`migration 29` or later) and a corresponding update to `Architecture/Data-Model`. This is a deliberate schema addition justified by US-10.

3. **The broker's reliability contract is not yet decided.** ADR-004 selected RabbitMQ and documented general messaging patterns, but did not define transactional outbox persistence, retry boundaries, consumer idempotency, or poison-message handling. This spike resolves those open details.

### Constraints

1. **US-10 is a Must in Sprint 4.** Gabriel has ~2 days. The solution must be implementable and testable within that window.
2. **The notifications feature (US-22) is not in Sprint 4, but the broker topology must be forward-compatible.** The event contract we define now must support order, seller, messaging, and rating events.
3. **Sprint 4 does not allow 3+ days of "broker infrastructure work."** The broker has to be simple: a single exchange, a small set of queues, a worker loop.
4. **Testcontainers (US-34) provides a real RabbitMQ container** in integration tests. No mocks in CI for broker connectivity.
5. **Cloud hosting is on Render (per Stakeholders-and-Actors).** CloudAMQP is the canonical RabbitMQ-as-a-Service for Render-hosted apps.

### The transactional outbox, in one paragraph (for Gabriel)

The classic failure mode: `BEGIN → INSERT order → COMMIT → publish to RabbitMQ → DELETE cart`. If the process crashes between `COMMIT` and `publish`, the order exists but the event is lost. Alternative: publish inside the transaction. If the transaction rolls back after publish, the event is a ghost (references a non-existent order). Both are broken. The outbox pattern fixes this: instead of publishing, `INSERT` the event into an `outbox_events` table **inside the same transaction as the order**. `COMMIT` atomically persists both. A separate worker (`OutboxPublisher`) polls `outbox_events` for `pending` rows, publishes each to RabbitMQ, and marks them `published`. If the worker crashes, it retries on restart. If RabbitMQ is down, events pile up in the DB — no loss. If the same event is delivered twice, the consumer deduplicates via `event_id`.

## Options Considered

### Option 1 — RabbitMQ with a transactional outbox (selected; extends ADR-004)

- **Dev:** `docker-compose` (already in `api/docker-compose.yml`), management UI at `localhost:15672`.
- **Prod:** CloudAMQP (Little Lemur free tier — 1M msg/month, TLS, HA).
- **Client library:** `amqplib` (the de facto Node client, maintained, with `@types/amqplib`).
- **Pros:** Small ops surface. Management UI for debugging. Exchange/queue/DLX primitives built-in. Testcontainers support. Free tier is production-adequate for a capstone.
- **Cons:** No first-class "replay" story (DLQ requires manual intervention or a tool). No strong ordering guarantee across partitions. Message duplication is possible (at-least-once).
- **MVP feasibility:** HIGH. ~2 days for the checkout path + worker + integration tests.

### Option 2 — Kafka (rejected for MVP)

- **Pros:** Excellent replay via log retention, partitioning for scale, mature ecosystem.
- **Cons:** Massive ops overhead for a capstone. Needs Zookeeper (or KRaft), a cluster setup, schema registry, and a substantial mental model shift. Testcontainers exists but is heavier. Overkill for 4 event types at Qatu's scale.
- **MVP feasibility:** LOW. Not possible in 2 days with quality.

### Option 3 — Redis Pub/Sub (rejected)

- **Pros:** Trivial setup (`redis:7-alpine` container).
- **Cons:** Pub/Sub is fire-and-forget — messages lost if no subscriber is connected. Redis Streams (a stronger primitive) supports durability and consumer groups, but lacks a management UI, has weaker tooling, and is a non-standard choice for "message broker" in a team that has no Redis experience. Rejected.
- **MVP feasibility:** MEDIUM. Technically possible but the team would be inventing patterns RabbitMQ gives for free.

### Option 4 — No broker, in-process EventEmitter (rejected)

- **Pros:** Zero infrastructure.
- **Cons:** Events lost on restart. Notifications would be sent synchronously (slow request, poor UX). Cannot decouple producers from consumers. Does not support the future fan-out (order events → notification + audit + email + ...).
- **MVP feasibility:** HIGH but wrong. Explicitly rejected.

## Investigation

### The outbox worker — design

- **Polling loop:** every 2s (dev) / 5s (prod), query `outbox_events WHERE status = 'pending' AND next_attempt_at <= now() ORDER BY created_at LIMIT 50 FOR UPDATE SKIP LOCKED`.
- **`FOR UPDATE SKIP LOCKED`** is critical: it allows multiple worker instances to run concurrently without contention, each grabbing a disjoint batch.
- **Publish:** `channel.publish(exchange, routingKey, Buffer.from(JSON.stringify(payload)), { persistent: true, messageId: event_id })`.
- **On success:** `UPDATE outbox_events SET status = 'published', published_at = now() WHERE id = ANY($1)`.
- **On failure:** `UPDATE outbox_events SET attempts = attempts + 1, last_error = $1, next_attempt_at = now() + interval '2 seconds' * (2 ^ attempts)` (exponential backoff, capped at 3 retries → then `status = 'failed'`).
- **Idempotency:** the `event_id` is a `uuid` generated at order-creation time. The worker's publish is idempotent on the producer side; the consumer must deduplicate on `event_id`.

### Exchange topology

- **Exchange:** `qatu.events` (type: `topic`, `durable: true`).
- **Routing keys:** `order.placed`, `order.status_changed`, `message.sent`, `seller.approved`, `seller.rejected`, `rating.received`.
- **Queue:** `qatu.notifications` (bind to `qatu.events` with routing key `#` — a single queue for now; the notification consumer writes into `notifications`).
- **DLX:** `qatu.dlx` (type: `fanout`, `durable: true`).
- **DLQ:** `qatu.notifications.dlq` (bound to `qatu.dlx`).
- **The main queue** has `x-dead-letter-exchange: qatu.dlx` and `x-dead-letter-routing-key: notifications.dlq`.
- **Message:** `persistent: true`, `messageId: <event_id>`, `contentType: application/json`, `headers: { 'x-event-type': <type> }`.

### Consumer design — `NotificationConsumer`

- `channel.prefetch(10)` — bounded concurrency.
- `channel.consume(queue, handler, { noAck: false })` — manual ack.
- Handler steps:
  1. Parse JSON. On parse failure: `channel.nack(msg, false, false)` (reject, do not requeue → DLQ).
  2. **Idempotency check:** `SELECT 1 FROM notifications WHERE event_id = $1` (new column, see schema below). If exists → `channel.ack(msg)` (already processed).
  3. `INSERT INTO notifications (...) VALUES (...)` — inside a `try/finally` around the consumer handler.
  4. On success: `channel.ack(msg)`.
  5. On DB error: `channel.nack(msg, false, true)` (requeue once) if `msg.fields.deliveryTag` and `x-death` count < 3; else `channel.nack(msg, false, false)` (DLQ).
- **Retry cap:** RabbitMQ tracks `x-death` header. On 3rd requeue the message goes to DLQ via the queue's DLX.
- **`autoAck: false` is mandatory.** `autoAck: true` loses messages if the consumer crashes mid-processing.

### Schema additions required

```sql
-- migration 29: outbox_events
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

-- migration 30: notifications.event_id (new column for idempotency)
alter table public.notifications
  add column event_id uuid;
create unique index idx_notifications_event_id
  on public.notifications (event_id)
  where event_id is not null;
```

`notifications.event_id` is set by the consumer to the outbox `event_id`. It makes the consumer idempotent at the DB level — a duplicate delivery is rejected by the unique constraint.

### Local dev setup

- `docker-compose.yml` (already present in `api/`):
  - `rabbitmq:3-management-alpine`
  - Ports: `5672` (AMQP), `15672` (management UI — `guest` / `guest`).
  - Volume: `rabbitmq-data` for persistence.
- Backend env:
  ```env
  RABBITMQ_URL=amqp://guest:guest@localhost:5672
  RABBITMQ_VHOST=qatu-dev
  RABBITMQ_EXCHANGE=qatu.events
  RABBITMQ_NOTIFICATIONS_QUEUE=qatu.notifications
  RABBITMQ_DLX=qatu.dlx
  RABBITMQ_DLQ=qatu.notifications.dlq
  OUTBOX_POLL_INTERVAL_MS=2000
  OUTBOX_MAX_ATTEMPTS=3
  ```
- Vhost creation: `docker exec -it <container> rabbitmqctl add_vhost qatu-dev` (one-time per dev machine; document in the flow guide).

### Production setup

- CloudAMQP Little Lemur (free tier):
  - URL: `amqps://<user>:<pass>@<host>/<vhost>` (TLS mandatory).
  - Vhost: `qatu-prod` (isolated from dev).
  - Limits: 1M msg/month — sufficient for the capstone demo.
- Render env: set `RABBITMQ_URL` from the CloudAMQP console (never in the repo).
- **Heartbeat + reconnect:** `amqplib` connections have no auto-reconnect. The worker wraps the connection in a retry loop with exponential backoff (1s → 2s → 4s → 8s, cap 30s). The API process does NOT publish directly; only the worker publishes.

### Integration tests (Testcontainers, US-34)

- `RabbitMQContainer` from `@testcontainers/rabbitmq`:
  - Start once per test suite.
  - Run migrations including `outbox_events` and `notifications.event_id`.
  - Publish to `qatu.events`, consume from `qatu.notifications` and assert the notification row is created.
  - Publish a deliberately malformed JSON, assert the DLQ receives it.
  - Publish the same `event_id` twice, assert only one `notifications` row.

### What about `SellerApproved` and `MessageSent`?

The outbox pattern applies uniformly. In `AD-02` (seller approval), the backend must write `outbox_events` inside the same transaction that updates `seller_applications.status` and inserts `user_roles`. Same for `MessageSent` in `BU-10` (message insert + outbox insert in one transaction). The ADR covers all producers, not just checkout.

### Failure modes matrix

| Failure | Without outbox | With outbox |
|---|---|---|
| Process crashes after `COMMIT`, before publish | Event lost forever | Outbox row survives; worker retries on restart |
| RabbitMQ unreachable during checkout | `POST /v1/orders` returns 500, cart not cleared | `POST /v1/orders` returns 201; event waits in DB until broker recovers |
| Duplicate delivery by broker | Duplicate notification | `notifications.event_id` unique constraint rejects second insert |
| Poison message (bad JSON) | Consumer crashes / stalls | `nack(requeue: false)` → DLQ; consumer continues |
| Worker crashes mid-publish | `UPDATE ... status = 'published'` never runs; message redelivered | On restart, row is still `pending`; worker retries; `event_id` uniqueness prevents duplicates |

## Findings

1. **RabbitMQ remains the correct choice for this MVP.** ADR-004 selected it; Kafka and Redis remain rejected: Kafka is ops overkill, Redis Pub/Sub is fire-and-forget, Redis Streams loses RabbitMQ's DLQ/management UI convenience.
2. **Transactional outbox is mandatory, not optional.** Without it, `BU-07` Alternative Flow 10a is unenforceable. The current wording ("the event is retried or logged") is aspirational, not a design.
3. **`FOR UPDATE SKIP LOCKED` on the outbox poll** is required for concurrency-safe multi-worker deployment. Without it, two workers process the same event.
4. **Consumer idempotency at the DB level** (`notifications.event_id` unique) is simpler and more robust than in-memory deduplication. It survives worker restarts and horizontal scaling.
5. **`autoAck: false` + manual ack + DLX** is the only combination that preserves messages through consumer crashes. `autoAck: true` silently loses work.
6. **The producer is the outbox worker, not the API process.** The API only writes to `outbox_events`. The worker publishes. This decouples the request/response cycle from broker availability — checkout never fails because RabbitMQ is down.
7. **The notification consumer is the first consumer, not the only one.** The topology (topic exchange, `qatu.events`) is forward-compatible with future consumers (audit, email, analytics) via additional queues bound to the same exchange.
8. **The `notifications` schema requires a small migration (`event_id` column)** for consumer idempotency. This is a schema gap in the current Data Model that must be filled.
9. **`SellerApproved` / `SellerRejected` / `MessageSent` use the same pattern.** The outbox pattern is not checkout-specific; every producer writes to `outbox_events` inside its own transaction.
10. **CloudAMQP Little Lemur is production-adequate** for the capstone scale (1M msg/month, TLS, HA). The free tier is not a demo-only constraint.

## Recommendation

**Keep RabbitMQ as selected by ADR-004 and adopt a transactional outbox + at-least-once delivery + idempotent consumers + DLX/DLQ.** The implementation must add `outbox_events` (migration 29) and `notifications.event_id` (migration 30). The `OutboxPublisher` worker runs as a separate Node process (or a `setInterval` inside the API process for the MVP — see ADR-014 for the reasoning). The `NotificationConsumer` runs alongside the API process in the MVP and moves to a standalone worker in Phase 3.

## Decision
**Accepted.** See ADR-014 for the formal reliability decision, schema additions, and migration plan. RabbitMQ itself remains governed by ADR-004.

## Date
2026-10-31

## References
- [ADR-014: Message Broker (RabbitMQ + Transactional Outbox)](../ADR/ADR-014-Message-Broker)
- [ADR-004: Messaging System](../ADR/ADR-004-Messaging-System) — original RabbitMQ selection
- [ADR-002: Database](../ADR/ADR-002-Database)
- [ADR-005: Backend Architecture](../ADR/ADR-005-Backend-Architecture)
- [ADR-012: Auth Session (HttpOnly Cookies)](../ADR/ADR-012-Auth-Session-HttpOnly)
- [SP-04: Messaging System](SP-04-Messaging-System) — original broker evaluation
- [SP-12: Auth Session Strategy](SP-12-Auth-Session-HttpOnly)
- [SP-13: OAuth Social Login](SP-13-OAuth-Social-Login)
- [US-10: Checkout](../../Artifacts/User-Stories)
- [US-22: Reply to Buyer Messages](../../Artifacts/User-Stories)
- [US-34: Integration Tests with Testcontainers](../../Artifacts/User-Stories)
- [Data Model](../../Architecture/Data-Model) — needs `outbox_events` + `notifications.event_id` additions
- Transactional Outbox pattern: https://microservices.io/patterns/data/transactional-outbox.html
- RabbitMQ DLX: https://www.rabbitmq.com/dlx.html
- CloudAMQP Little Lemur: https://www.cloudamqp.com/plans.html
- amqplib: https://amqp-node.github.io/amqplib/
- Testcontainers RabbitMQ: https://node.testcontainers.org/modules/rabbitmq/
