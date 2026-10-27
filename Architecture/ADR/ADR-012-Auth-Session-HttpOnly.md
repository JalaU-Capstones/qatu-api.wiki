---
title: ADR-012-Auth-Session-HttpOnly
---
# ADR-012: Auth Session (HttpOnly Cookies)

## Status
Accepted

## Date
2026-10-27

## Context
ADR-011 (Session Persistence, accepted 2026-10-24) chose client-side `localStorage` persistence for the Sprint 3 MVP and explicitly deferred the migration to HttpOnly cookies to Phase 2. The ADR documented XSS exposure of the bearer token in `localStorage` as a known limitation with CSP and input sanitization as mitigations, but not elimination.

As Qatu Marketplace approaches the pre-release gate in Sprint 4, the XSS exposure of a session token that grants full API access for up to one hour is no longer acceptable. A pre-release build must demonstrate the strongest reasonable security posture. At the same time, the auth foundation (Supabase Auth, `authMiddleware`, `AuthViewModel`, `apiFetch`, `CartService`, `ProductCardView` state machine) is stable, tested (420+ tests), and has no auth-adjacent feature in flight. This is the safest window to change the session mechanism.

This ADR documents the accepted decision after Spike SP-12 evaluated five options: (1) status quo, (2) full HttpOnly migration with Supabase sessions, (3) custom JWT scheme, (4) client-side Supabase SDK, (5) hybrid. Only Option 2 satisfies the pre-release security bar without throwing away the ADR-003 investment or the backend's Onion Architecture.

## Decision
**The team migrates the Qatu Marketplace auth session from `localStorage` bearer tokens to HttpOnly cookies set by the backend, backed by Supabase Auth sessions.**

### Decision scope and implementation

- **Session storage:** `access_token` and `refresh_token` are stored in two HttpOnly cookies, both with flags `HttpOnly; Secure; SameSite=Strict; Path=/`.
- **Login and register endpoints:** `POST /v1/auth/login` and `POST /v1/auth/register` respond with `Set-Cookie` headers for both tokens. The JSON response body no longer contains `token`. It contains `{ data: { user, profile, roles }, meta }`.
- **New endpoint `GET /v1/auth/me`:** returns `{ data: { user, profile, roles }, meta }` for the authenticated user (extracted from the cookie by `authMiddleware`). Used by the frontend on boot to restore user context.
- **New endpoint `POST /v1/auth/logout`:** calls `supabase.auth.signOut()`, invalidates the session server-side, and clears both cookies with `Set-Cookie: access_token=; Max-Age=0` (etc.). Returns `204`.
- **New endpoint `POST /v1/auth/refresh`:** reads the refresh token cookie, calls `supabase.auth.refreshSession({ refresh_token })`, and sets new access + refresh cookies. Returns `200` on success, `401` on failure. Refresh tokens are rotated by Supabase on each call.
- **`authMiddleware`:** reads the token from `req.cookies.access_token` first. Falls back to `Authorization: Bearer <token>` for a transitional window (documented for removal in Sprint 5). If the access token is expired but the refresh token cookie is present, returns `401 { error: { code: 'REFRESH_REQUIRED', message: 'Access token expired' } }` to trigger the frontend's auto-refresh flow.
- **CSRF protection (double-submit cookie):** a third cookie `csrf_token` is set on login/register/refresh with flags `SameSite=Strict; Path=/` (NOT HttpOnly — the frontend must read it). It contains a random token. Every state-changing request (`POST`, `PATCH`, `DELETE`) MUST include the same value in an `X-CSRF-Token` header. Backend rejects mismatches with `403 { error: { code: 'INVALID_CSRF_TOKEN' } }`.
- **Frontend `apiFetch`:** uses `credentials: 'include'` on every request. On `401 REFRESH_REQUIRED`, calls `POST /v1/auth/refresh` once and retries the original request. On the second `401` (or if `/refresh` fails), it clears local state and redirects to `/login`.
- **Frontend `authStore`:** stops persisting `token` to `localStorage`. Retains `user`, `profile`, `roles`, `savedAt` for UI state only, under `qatu.auth.session` (the key is reused for the non-sensitive subset).
- **Frontend CSRF:** reads `csrf_token` cookie → sends as `X-CSRF-Token` header on state-changing requests.
- **CORS:** updated to `Access-Control-Allow-Credentials: true` + explicit origin list (no wildcard). Already env-driven via `ALLOWED_ORIGINS`.
- **Boot flow:** on app boot, the frontend calls `GET /v1/auth/me` asynchronously. To avoid a blank header, it uses an optimistic paint from the `sessionStorage` cache of `{ user, profile, roles }` (non-sensitive) if present. When `/me` resolves, it replaces the optimistic state with authoritative state.

## Consequences

### Positive
- **XSS cannot exfiltrate the session token** (HttpOnly + Secure + SameSite=Strict).
- **CSRF is mitigated** by the double-submit cookie pattern (no cross-origin script can read the `csrf_token` cookie for another origin, and forged requests without the matching header are rejected).
- **Supabase Auth remains the identity provider** — ADR-003 preserved, no rewrite of the login flow.
- **Logout is real** — server-side invalidation via `supabase.auth.signOut()`, not just client-side state clearing.
- **Refresh tokens rotate** on each use, and the access token TTL (1h) is no longer a hard user-facing limit thanks to `/refresh`.
- **Backward compatible migration** — the Bearer fallback in `authMiddleware` lets the frontend migrate without breaking authenticated calls during the transition window.

### Negative / Known limitations
- **Boot requires an async `/me` call (~150ms)** before the header reflects authoritative user state. Mitigated with an optimistic paint from `sessionStorage` (non-sensitive cache).
- **Cross-origin deployment requires exact origin matching.** `Access-Control-Allow-Origin` cannot be `*` when credentials are included. Already handled via `ALLOWED_ORIGINS`.
- **Testing requires a real browser.** HttpOnly cookies cannot be set or read by jsdom, so auth E2E must use Puppeteer (already in devDependencies).
- **The `refresh_token` cookie has a ~30 day TTL.** A stolen refresh token is a risk. Mitigate with Supabase's automatic rotation + optional device revocation via the Supabase dashboard (Phase 3 evolution path).
- **The Bearer fallback is transitional.** Must be removed in Sprint 5 to fully close the migration.

### Neutral
- The frontend `authStore` API remains largely stable. `getToken()` is removed or returns `null`; consumers were already routed through `apiFetch`, so internal callers do not break.

## Alternatives Considered

### Option 1 — Status quo (localStorage + CSP)
Cheapest to keep, but XSS exposure of the session token remains. CSP reduces the attack surface but does not eliminate it. Unacceptable for a pre-release build.

### Option 3 — Custom JWT scheme (independent of Supabase)
Throws away the ADR-003 investment (Supabase Auth). Requires custom login/signup/password reset/OAuth — weeks of work. Rejected.

### Option 4 — Client-side Supabase SDK
Bypasses the backend's Onion Architecture for auth. RLS models depend on the backend mediating every request. Frontend bundle +150KB for zero gain over Option 2. Rejected.

### Option 5 — Hybrid (HttpOnly for access + readable cookie for CSRF + localStorage for UI)
Option 2 already implements CSRF via the double-submit pattern without an extra cookie layer. Hybrid adds complexity for no meaningful security gain. Rejected.

## Evolution Path (Phase 3)
Once the HttpOnly migration is stable in production:
- Add device fingerprinting on login to detect session hijacking.
- Add per-device session revocation UI in the profile page.
- Consider shortening access-token TTLs further with a strict refresh-only flow.
- Remove the Bearer fallback in `authMiddleware` (Sprint 5).

## References
- [Spike SP-12: Auth Session Strategy](../../Methodology/Spikes-and-PoC/SP-12-Auth-Session-HttpOnly)
- [ADR-003: Authentication Provider](ADR-003-Authentication-Provider)
- [ADR-011: Session Persistence](ADR-011-Session-Persistence) — this ADR supersedes ADR-011's MVP decision
- [US-35: Auth Session Refactor](../../Artifacts/User-Stories)
- OWASP CSRF Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- OWASP XSS Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
- OWASP HTML5 Local Storage Security: https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Cheat_Sheet.html
