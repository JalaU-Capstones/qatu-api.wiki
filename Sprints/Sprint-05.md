# Sprint 05

## Status
Ready for Sprint Planning on 2026-11-03. Final backlog confirmation during the ceremony.

## Sprint Details
| Field | Value |
|-------|-------|
| Sprint Number | 5 |
| Start Date | 2026-11-03 |
| End Date | 2026-11-10 |
| Duration | 1 week |
| Scrum Master | Alejandro Botina (@CodeWithBotinaOficial) |
| Tech Lead | Alejandro Botina (@CodeWithBotinaOficial) |
| Product Owner | Juan Esteves (@juan.esteves.jalauniversity) |
| Ceremony Location | Microsoft Teams |
| Board | Qatu - Kanban (subgroup level) |

## Story Ownership

Owners are **proposed** based on carryover continuity and Sprint 4 experience. They are confirmed at the Sprint Planning ceremony.

| Story ID | Title | Estimate (SP) | Proposed Owner | Continuity From |
|----------|-------|---------------|----------------|-----------------|
| US-10 | Checkout (Frontend) | 8 | @Gadrilee | US-10 backend (Sprint 4) |
| US-03 | Social Login (Frontend) | 5 | @agusmounier | US-03 backend (Sprint 4, merged) |
| US-04 | Profile Management | 3 | @agusmounier | US-04 (in development) |
| US-12 | Seller View Orders | 5 | @Leotopo | US-11 Orders (Sprint 4, merged) |
| US-13 | Update Order Status | 3 | @Leotopo | US-12 (same Orders module) |
| US-14 | Apply as Seller | 5 | @agusmounier | Auth/Profile adjacency |
| US-15 | Approve/Reject Seller Application | 5 | @Gadrilee | Admin actions, similar to US-10 review |

**Rationale for proposed ownership:**
- **Leonardo** continues the Orders module (US-11 was merged in Sprint 4). US-12 and US-13 are the seller-side counterpart of US-11, so he already has the `OrdersApi` / `OrdersViewModel` context.
- **Agustín** closes the Auth/Profile epic (US-03, US-04, US-14 are all user-facing forms that reuse `AuthApi` and `ProfileApi`).
- **Gabriel** owns the two heaviest backend-adjacent stories (US-10 frontend integration and US-15 admin approval) because he already shipped US-10 backend and reviewed US-03 backend.

## Sprint Goal
**Close the remaining authentication and checkout carryover, and deliver the Seller Workflow (EP-05).**

By the end of Sprint 5, the team will have:
- Finalized the Checkout flow (US-10) — Frontend integration.
- Completed the Profile Management UI (US-04) — including the new OAuth account handling.
- Completed the Social Login frontend integration (US-03).
- Delivered the Seller Management suite (US-12, US-13, US-14, US-15) allowing buyers to apply and admins to approve.

## Carryover from Sprint 4

| Story ID | Title | Estimate (SP) | Reason |
|----------|-------|---------------|--------|
| US-10 | Checkout | 8 | Backend in review; Frontend pending. |
| US-03 | Social Login | 5 | Backend implemented; Frontend in planning. |
| US-04 | Profile Management | 3 | In development. |

**Total carryover:** 16 SP

## New Stories (Sprint 5 Focus)

| Story ID | Title | Estimate (SP) | Priority |
|----------|-------|---------------|----------|
| US-12 | Seller View Orders | 5 | Must |
| US-13 | Update Order Status | 3 | Must |
| US-14 | Apply as Seller | 5 | Must |
| US-15 | Approve or Reject Seller Application | 5 | Must |

**Total new work:** 18 SP

## Sprint Backlog Summary

| Category | Stories | Total SP |
|----------|---------|----------|
| Carryover | US-10, US-03, US-04 | 16 |
| Seller Workflow | US-12, US-13, US-14, US-15 | 18 |
| **Total committed** | | **34 SP** |

**Capacity reality check:** 34 SP is above the historical velocity (13-16 SP). The team must prioritize the Seller Workflow (US-12 to US-15) as it represents the new feature value for the sprint. US-10 and US-04 are mandatory, while US-03 can be deferred if capacity is insufficient.

## Sub-tasks per Story

Sub-tasks are **implementation-level deliverables**, not velocity items. They help the implementer track progress without inflating the story point estimates.

### US-10 — Checkout (Frontend) [8 SP]

Blocked by: US-10 backend MR (in review).

- **T-20**: Create `CheckoutView` and `CheckoutViewModel` (MVVM). Route `/checkout`.
- **T-21**: Shipping address form (validates against `shipping_address` schema).
- **T-22**: `OrdersApi.createOrder(shippingAddress)` — POST /v1/orders.
- **T-23**: Confirmation page at `/orders/:id` reusing `OrderDetailComponent` from US-11.
- **T-24**: Handle 422 `INSUFFICIENT_STOCK` with a friendly message and inline cart refresh.
- **T-25**: Handle 401 `REFRESH_REQUIRED` via existing `apiFetch` retry.
- **T-26**: Unit tests + visual matrix coverage for `/checkout` and `/orders/:id`.

### US-03 — Social Login (Frontend) [5 SP]

Blocked by: none (backend merged).

- **T-27**: Install `@supabase/supabase-js` in `client/`.
- **T-28**: Create `src/models/api/supabaseClient.js` (persistSession:false, PKCE, detectSessionInUrl:true).
- **T-29**: Add `handleGoogleClick()` to `AuthView` for both `/login` and `/register` (the button exists).
- **T-30**: Create `OAuthCallbackView` at `/auth/callback` (exchanges tokens, sets session, redirects).
- **T-31**: Add `AuthApi.exchangeOAuthTokens()`.
- **T-32**: Unit tests + visual matrix coverage for `/auth/callback` (loading, error, success).

### US-04 — Profile Management [3 SP]

Blocked by: `PATCH /v1/auth/password` backend implementation (new endpoint from Prompt 31).

- **T-33**: Create `ProfileView` and `ProfileViewModel`. Route `/profile`.
- **T-34**: Editable fields: `full_name`, `bio`, `locale`. `PATCH /v1/profiles/me`.
- **T-35**: Avatar upload widget calling `POST /v1/profiles/me/avatar` (multipart).
- **T-36**: Password change form calling `PATCH /v1/auth/password`.
- **T-37**: Handle 422 from password complexity (the corrected example from Prompt 32).
- **T-38**: Unit tests + visual matrix coverage.

### US-12 — Seller View Orders [5 SP]

Blocked by: none (endpoints merged).

- **T-39**: Create `SellerOrdersView` and `SellerOrdersViewModel`. Route `/seller/orders`.
- **T-40**: Reuse `OrdersApi.listOrders()`; compute **seller revenue** from `items[].subtotal` (not from `total` — see contract notes in `orders.yaml`).
- **T-41**: Header link "Mis ventas" for users with `seller` role (guard via `authStore`).
- **T-42**: Status filter (reuse `ORDER_STATUSES` from US-11).
- **T-43**: Empty state ("Aún no tienes ventas").
- **T-44**: Unit tests + visual matrix coverage.

### US-13 — Update Order Status [3 SP]

Blocked by: US-12 (needs the seller orders list to act on).

- **T-45**: Add `OrdersApi.updateOrderStatus(orderId, status)`.
- **T-46**: Status dropdown in `SellerOrdersView` filtered by valid transitions (only `confirmed` from `pending`, only `shipped` from `confirmed`, etc.).
- **T-47**: Terminal states (`delivered`, `cancelled`) disable the dropdown.
- **T-48**: Handle `403 FORBIDDEN` and `422 INVALID_STATUS_TRANSITION` with a toast/notice.
- **T-49**: Unit tests.

### US-14 — Apply as Seller [5 SP]

Blocked by: none (endpoints merged).

- **T-50**: Create `SellerApplicationView` and `SellerApplicationViewModel`. Route `/seller/apply`.
- **T-51**: Form: `business_name`, `business_description`. `POST /v1/seller-applications`.
- **T-52**: Show current status via `GET /v1/seller-applications/me`. Handle 404 (never applied) vs 200 (pending/approved/rejected).
- **T-53**: Handle 409 (duplicate pending application).
- **T-54**: Handle 422 (validation from Prompt 34).
- **T-55**: Unit tests + visual matrix coverage.

### US-15 — Approve/Reject Seller Application [5 SP]

Blocked by: US-14 (needs applications to review).

- **T-56**: Create `AdminSellerApplicationsView` and `AdminSellerApplicationsViewModel`. Route `/admin/seller-applications`.
- **T-57**: Admin role guard (redirect non-admins to `/`).
- **T-58**: List of pending applications via `GET /v1/admin/seller-applications?status=pending`.
- **T-59**: Approve/Reject buttons calling `PATCH /v1/admin/seller-applications/:id`.
- **T-60**: Rejection modal with required `rejection_reason`.
- **T-61**: Handle 422 `ALREADY_REVIEWED` (concurrent admin action).
- **T-62**: Unit tests + visual matrix coverage.

## Definition of Ready — Sprint 5

| Story | DoR Met? | Notes |
|-------|----------|-------|
| US-10 | Yes (conditional) | Backend must be merged before frontend work begins. Tracked as Sprint 5 blocker. |
| US-03 | Yes | Backend merged. Contract in `OAuth-Flow.md` + `auth.yaml`. |
| US-04 | Yes (conditional) | `PATCH /v1/auth/password` and `POST /v1/profiles/me/avatar` must be implemented in `api/` before US-04 frontend work begins. |
| US-12 | Yes | `GET /v1/orders` merged. Contract notes in `orders.yaml` clarify seller semantics. |
| US-13 | Yes | `PATCH /v1/orders/:id/status` merged. Valid transitions documented. |
| US-14 | Yes | `POST /v1/seller-applications` and `GET /v1/seller-applications/me` merged. |
| US-15 | Yes | `GET /v1/admin/seller-applications` and `PATCH /v1/admin/seller-applications/:id` merged. |

**Two conditional DoRs:**
- **US-10**: If the backend MR is not merged by Day 2 of Sprint 5, US-10 frontend slips. Gabriel must flag this at the Daily.
- **US-04**: The password and avatar endpoints are **contract-only** as of 2026-11-02. Their backend implementations are part of the `api/` Sprint 5 work. If they slip, the password change form and avatar upload form must be dropped from US-04 (the profile edit — name, bio, locale — can ship independently via `PATCH /v1/profiles/me`).

## Technical Notes & Dependencies
- **OAuth / Account Management:** The decision in ADR-015 means US-04 (Profile) will only handle profile fields, not account linking. No extra UI is needed.
- **US-04 (Profile):** Includes editing `full_name`, `bio`, `locale`, and `avatar_path` via `PATCH /v1/profiles/me`. It ALSO requires a new endpoint `PATCH /v1/auth/password` (see ADR-015 addendum) to handle password changes securely without exposing JWTs to the frontend.
- **US-10 (Checkout):** Requires backend to be merged. Frontend needs to integrate the `/v1/orders` endpoint and the `?include=product` cart flow.
- **US-14 / US-15:** Requires a new `Admin` view. The team should leverage the `.q-btn` and `.q-glass-panel` design system.

## Ceremonies
### Sprint Planning - 2026-11-03
- 85 minutes total.
- Review Sprint 4, Retrospective, Plan Sprint 5.

### Sprint Review - 2026-11-10
- Demo of Seller Workflow + Checkout.

### Sprint Retrospective - 2026-11-10
- Padlet board review.

## References
- [Sprint 04](Sprints/Sprint-04)
- [Product Backlog](Artifacts/Product-Backlog)
- [ADR-015: Account Management](Architecture/ADR/ADR-015-Account-Management)
