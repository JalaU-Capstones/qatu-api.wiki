---
title: SP-17-Order-Status-and-Seller-Visibility
---
# Spike SP-17: Seller Order Visibility and Status Transitions

## Objective
Resolve the implementation ambiguities for **US-12 (Seller View Orders)** and **US-13 (Update Order Status)** before coding: how sellers see only their lines, how order-level status transitions work (including multi-seller carts), how dual-role users keep both `/orders` and `/seller/orders`, and how `OrderStatusChanged` connects to buyer notifications without reopening the broker decision.

## Timebox
- Date: 2026-11-09
- Duration: ~45 minutes (design spike; no PoC code required)
- Sprint: 05 (owners: @Gadrilee — US-12 / US-13)

## Participants
- Gabriel Mamani (@Gadrilee) — implementer (US-12, US-13)
- Team reference: ADR-014 / SP-14 authors for outbox reuse

## Context

OpenAPI already documents `GET /v1/orders` seller visibility and `PATCH /v1/orders/{orderId}/status` with a transition matrix. PostgreSQL RLS policies for seller SELECT/UPDATE exist on `orders` / `order_items`. ADR-014 already names `OrderStatusChanged` (`order.status_changed`).

Despite that contract surface, Sprint 05 DoR claimed endpoints were “merged” while the Express application layer still only listed **buyer** orders (`findByBuyerId`) and had **no** PATCH status use case. Sequelize does not set `request.jwt.claim.sub`, so RLS is not the runtime authz mechanism today.

Open questions for US-12 / US-13:

1. **Who filters seller rows?** RLS policies vs explicit repository joins.
2. **Shared status on multi-seller orders?** Schema is order-level, not per item.
3. **Same `GET /v1/orders` for buyer history and seller dashboard** — how do dual-role users avoid breaking `/orders`?
4. **Notification path** — new broker work vs reuse transactional outbox + consumer from US-10.

### Constraints
1. Must stay aligned with existing OpenAPI enums and transition table.
2. Must not reopen ADR-004 / ADR-014 (RabbitMQ + outbox).
3. CSRF on mutating cookie sessions remains mandatory (ADR-012).
4. Capstone MVP: no per-item fulfillment workflow.

## Options Considered

### A. Visibility / authorization

| Option | Approach | Pros | Cons |
|--------|----------|------|------|
| A1 | Rely on RLS only | Matches migration policies | Sequelize pool has no JWT claims → policies do not apply in API today |
| A2 | Application-layer joins on `order_items` → `products.seller_id` (+ keep RLS as defense in depth) | Works with current runtime; testable in unit/integration | Must keep app filters in sync with policy intent |
| A3 | New `GET /v1/seller/orders` resource | Clear client semantics | Diverges from published OpenAPI; more surface area |

### B. List scope for dual-role users

| Option | Approach | Pros | Cons |
|--------|----------|------|------|
| B1 | If user has `seller`, always return seller list | Simple | Breaks buyer `/orders` for sellers |
| B2 | Union of buyer + seller visible orders | Matches OR’d RLS | Pollutes seller dashboard with purchases |
| B3 | Optional `view=buyer\|seller\|admin` (default `buyer`) | Keeps both UIs; one resource | Clients must pass `view=seller` on SC-11 |

### C. Status model

| Option | Approach | Pros | Cons |
|--------|----------|------|------|
| C1 | Order-level status; any seller with ≥1 line may transition | Matches schema + OpenAPI; small MVP | One seller can mark whole order shipped while another has not fulfilled |
| C2 | Per-item status | Accurate multi-seller fulfillment | New schema, OpenAPI rewrite, out of Sprint 05 scope |

### D. Messaging on status change

| Option | Approach | Pros | Cons |
|--------|----------|------|------|
| D1 | Reuse outbox + `order.status_changed` + extend notification consumer | ADR-014 already specified; same as checkout | Consumer must learn a second routing key |
| D2 | Sync insert into `notifications` inside PATCH | Simpler path | Bypasses broker contract; weaker consistency story |

## Investigation
- Confirmed app gap: `ListOrdersUseCase` → `findByBuyerId` only; no `UpdateOrderStatusUseCase`; `CreateNotificationFromEventUseCase` handled only `order.placed`.
- Confirmed RLS seller policies in migration `20261010000010-create-order-items.js` (SELECT/UPDATE) without JWT binding in `sequelize.js`.
- Confirmed payload shape for `OrderStatusChanged` in [Checkout-and-Messaging](../../Architecture/Checkout-and-Messaging).
- Figma SC-11 (`/seller/orders`) needs buyer label, products×qty, status control — revenue from `items[].subtotal`, not order `total`.

## Findings
- Authorization must be enforced in the repository/use case; RLS alone is insufficient for Express.
- `view=seller` is the smallest change that preserves buyer history for dual-role users without a second resource.
- Order-level status is an accepted MVP limit; document it so the team does not invent per-item status mid-sprint.
- Notifications should follow the outbox path already proven in US-10.

## Recommendation
Adopt **A2 + B3 + C1 + D1**:
1. Explicit seller filters in the API.
2. `GET /v1/orders?view=seller` for SC-11; default `view=buyer`.
3. Shared order status with the OpenAPI seller/buyer/admin transition matrix; terminal `delivered` / `cancelled`.
4. Enqueue `OrderStatusChanged` in the same transaction as the status update; consumer creates buyer `order_status_changed` notification.

## Decision
**Accepted.** See [ADR-017](../../Architecture/ADR/ADR-017-Order-Status-Transitions).

## Date
2026-11-09

## References
- [ADR-017: Order Status Transitions and Seller Order Visibility](../../Architecture/ADR/ADR-017-Order-Status-Transitions)
- [ADR-014: Message Broker](../../Architecture/ADR/ADR-014-Message-Broker)
- [SP-14: Message Broker](SP-14-Message-Broker)
- [US-12 / US-13](../../Artifacts/User-Stories)
- [Checkout-and-Messaging](../../Architecture/Checkout-and-Messaging)
- OpenAPI: `api/src/presentation/docs/paths/orders.yaml`
- Figma Q-atu SC-11: https://www.figma.com/design/CdDUOKZHnmoPbvgxMolUNE/Q-atu
