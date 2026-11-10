---
title: ADR-017-Order-Status-Transitions
---
# ADR-017: Order Status Transitions and Seller Order Visibility

## Status
Accepted

## Date
2026-11-09

## Context
US-12 (Seller View Orders) and US-13 (Update Order Status) require sellers to list orders that contain their products and to advance order status so buyers see progress. OpenAPI already documents visibility rules and a transition matrix for `PATCH /v1/orders/{orderId}/status`, and PostgreSQL RLS policies exist for seller SELECT/UPDATE on `orders` / `order_items`. However:

1. The Express/Sequelize runtime does **not** set `request.jwt.claim.sub`, so RLS is not the authorization mechanism used by the API today. Application-layer filtering is mandatory.
2. Order status is stored as a **single column on `orders`**, not per line item. Multi-seller carts therefore share one status.
3. `OrderStatusChanged` is named in ADR-014 / Checkout-and-Messaging but is not yet produced or consumed.
4. The same `GET /v1/orders` endpoint serves buyer history (`/orders`) and the seller dashboard (`/seller/orders`). Dual-role users need an unambiguous list scope.

## Decision

### 1. Application-layer authorization (RLS is defense in depth)
- List, get-by-id, and status update **must** enforce seller/buyer/admin rules in repositories and use cases (explicit SQL joins on `order_items` → `products.seller_id`).
- Existing RLS policies remain as defense in depth for any future JWT-bound DB sessions; they are not sufficient alone for the current API.

### 2. Seller list / detail visibility (US-12)
- Sellers see only orders that contain **at least one** of their products.
- Response `items[]` contains **only that seller's line items**.
- Order-level money fields (`subtotal`, `shipping_cost`, `tax`, `total`) remain the **full-order** checkout totals. Seller revenue is `sum(items[].subtotal)`.
- `buyer_id` is returned; buyer display name is fetched separately via `GET /v1/profiles/{buyer_id}` when the UI needs it.

### 3. List scope query parameter
- `GET /v1/orders` accepts optional `view=buyer|seller|admin` (default `buyer`).
- `view=seller` requires the caller to have the `seller` role (from `user_roles`); otherwise `403`.
- `view=admin` requires `admin`; returns all orders with all items.
- Buyer history keeps calling without `view` (or `view=buyer`) so dual-role sellers retain `/orders`.

### 4. Order-level status machine (US-13) — MVP
Valid transitions:

| Actor | From | To |
|-------|------|-----|
| Seller | `pending` | `confirmed` |
| Seller | `confirmed` | `shipped` |
| Seller | `shipped` | `delivered` |
| Seller | `confirmed` | `cancelled` |
| Buyer | `pending` | `cancelled` |
| Admin | any non-terminal | any status in the enum |

- Terminal states: `delivered`, `cancelled` — no further transitions.
- Invalid transition → `422 INVALID_STATUS_TRANSITION` with message suitable for AC ("Invalid status transition").
- Seller (or buyer cancel) on an order without access → `403 FORBIDDEN`.
- **Multi-seller MVP limit:** any seller who owns ≥1 line on the order may transition the **shared** order status. Per-item status is out of scope for the capstone MVP.
- `refunded` may exist in the DB check constraint historically; it is **not** part of the seller/buyer MVP transition API (OpenAPI enum remains without it).

### 5. Timestamps
On successful transition, set the matching column when entering that status: `confirmed_at`, `shipped_at`, `delivered_at`, `cancelled_at`.

### 6. Messaging
- On successful status change, enqueue transactional outbox event `OrderStatusChanged` with `routing_key: order.status_changed` in the **same transaction** as the status update (ADR-014).
- Payload (PII-free), aligned with Checkout-and-Messaging:

```json
{
  "order_id": "uuid",
  "order_number": "ORD-…",
  "from_status": "confirmed",
  "to_status": "shipped",
  "buyer_id": "uuid",
  "changed_by": "seller-uuid"
}
```

- Notification consumer creates an idempotent buyer notification (`type: order_status_changed`) using `event_id` uniqueness.

### 7. CSRF
`PATCH /v1/orders/:id/status` requires CSRF for cookie sessions (ADR-012), same as checkout.

## Consequences

### Positive
- US-12 / US-13 can ship against a single documented contract without inventing per-item status.
- Dual-role users keep buyer history and seller dashboard via `view`.
- Notification path reuses outbox + consumer from US-10.

### Negative
- Multi-seller orders can be marked `shipped`/`delivered` by one seller while another has not fulfilled — accepted MVP trade-off.
- Clients must pass `view=seller` on the seller dashboard; omitting it keeps buyer semantics.

## Alternatives Considered
- **Rely on RLS only:** Rejected — Sequelize pool does not bind JWT claims today.
- **Per-item status:** Rejected for MVP — schema and OpenAPI are order-level; would expand scope beyond Sprint 05.
- **Role-only list without `view`:** Rejected — dual-role sellers would lose buyer `/orders` or pollute the seller dashboard with purchases.
- **Separate `GET /v1/seller/orders`:** Rejected — OpenAPI already standardizes on `GET /v1/orders` with role/visibility rules; `view` keeps one resource.

## References
- [SP-17: Seller Order Visibility and Status Transitions](../../Methodology/Spikes-and-PoC/SP-17-Order-Status-and-Seller-Visibility)
- [US-12 / US-13](../../Artifacts/User-Stories)
- [ADR-012: Auth Session (HttpOnly Cookies)](ADR-012-Auth-Session-HttpOnly)
- [ADR-014: Message Broker](ADR-014-Message-Broker)
- [Checkout-and-Messaging](../Checkout-and-Messaging)
- [SP-14: Message Broker](../../Methodology/Spikes-and-PoC/SP-14-Message-Broker)
- OpenAPI: `api/src/presentation/docs/paths/orders.yaml`
