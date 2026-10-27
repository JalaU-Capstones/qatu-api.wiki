---
title: SP-12-Auth-Session-HttpOnly
---
# Spike SP-12: Auth Session Strategy (HttpOnly Cookies)

## Objective
Determine the correct strategy for migrating the Qatu Marketplace auth session from `localStorage`-based JWT bearer tokens to HttpOnly cookie-based sessions, while preserving Supabase Auth as the identity provider and maintaining the platform's overall security posture.

## Timebox
- Start: 2026-10-27 19:00
- End: 2026-10-27 20:00
- Duration: 60 minutes (Sprint 4 planning: 2026-10-27 → 2026-11-03)

## Participants
- Gabriel Mamani (@Gadrilee)
- Agustin Mounier (@agusmounier)
- Alejandro Botina (@CodeWithBotinaOficial)
- Leonardo Pitre (@Leotopo)

## Context
ADR-011 (Session Persistence, accepted 2026-10-24) chose client-side `localStorage` persistence for the Sprint 3 MVP, explicitly deferring the security hardening to Phase 2. The ADR documented "XSS exposure of the session token" as a known limitation with the mitigation being CSP + input sanitization, not elimination.

As the team approaches the pre-release gate in Sprint 4, the XSS exposure of a bearer token in `localStorage` is no longer acceptable. This spike answers: how do we migrate to HttpOnly cookies without breaking the existing Supabase-backed auth flow?

### Current state (2026-10-27)

- **Backend:** Express with `authMiddleware.js` verifying JWTs via `supabase.auth.getUser(token)`. Tokens arrive as `Authorization: Bearer <token>`.
- **Backend endpoints:** `POST /v1/auth/register`, `POST /v1/auth/login`. Responses return `{ data: { user, profile, roles, token }, meta }`.
- **Backend missing:** `GET /v1/auth/me`, `POST /v1/auth/logout`, `POST /v1/auth/refresh`. All three are documented in OpenAPI but not implemented in Express routes.
- **Frontend:** `authStore` persists `{ token, user, profile, roles, savedAt }` to `localStorage` under `qatu.cart` ... actually `qatu.auth.session`. `apiFetch` attaches `Authorization: Bearer <token>` on every authenticated request.
- **Frontend consumer:** `CartService`, `ProductCardView`, `AuthViewModel` all consume the token through `apiFetch` (transparently).
- **Supabase Auth:** emits HS256 access tokens with 1h TTL and long-lived refresh tokens (~30 days), rotated automatically by Supabase on each refresh.

## Options Considered

1. **Status quo:** keep `localStorage` bearer tokens, add CSP + input sanitization.
2. **Full migration:** HttpOnly cookies set by backend + `/logout` + `/me` + `/refresh` + CSRF.
3. **Custom JWT scheme:** independent of Supabase, HttpOnly cookies with self-managed refresh tokens.
4. **Client-side Supabase SDK:** auth state managed by the browser SDK (its own storage mechanism).
5. **Hybrid:** HttpOnly cookie for the access token + a readable cookie for CSRF + localStorage for non-sensitive UI state (user/profile/roles).

## Investigation

### Option 1 — Status quo
- **Cost:** ~0 engineering.
- **Risk:** XSS via any future dependency (npm compromise, third-party script, eval) can exfiltrate the token and impersonate the user for up to 1h (or until logout). CSP reduces but does not eliminate the attack surface.
- **Verdict:** Unacceptable for pre-release.

### Option 2 — Full migration to HttpOnly cookies
- **Cost:** ~5 SP across both repos.
- **Backend work:**
  - Set `Set-Cookie` on `/login` and `/register` with `HttpOnly; Secure; SameSite=Strict; Path=/` for both access and refresh tokens.
  - `authMiddleware` reads `req.cookies.access_token` first, falls back to Bearer for the migration window.
  - Add `GET /v1/auth/me` → `{ data: { user, profile, roles } }` (no token in body).
  - Add `POST /v1/auth/logout` → `supabase.auth.signOut()` + clear cookies.
  - Add `POST /v1/auth/refresh` → `supabase.auth.refreshSession({ refresh_token })` + set new cookies.
  - Detect expired access + valid refresh in `authMiddleware` → return `401 { code: 'REFRESH_REQUIRED' }` so the frontend can auto-retry.
  - CORS: `Access-Control-Allow-Credentials: true` + explicit origin (already env-driven).
  - CSRF: double-submit cookie pattern (`csrf_token` readable cookie + `X-CSRF-Token` header on state-changing methods).
- **Frontend work:**
  - Remove `token` from `authStore` persistence. Keep `user`, `profile`, `roles` for UI.
  - `apiFetch`: `credentials: 'include'`, no `Authorization` header.
  - Detect `401 REFRESH_REQUIRED` → call `/refresh` once → retry → on failure, redirect to `/login`.
  - Boot: call `/me` to restore user context (async, ~150ms, acceptable with optimistic paint from `sessionStorage` cache).
  - CSRF: read `csrf_token` cookie → send as `X-CSRF-Token` on `POST`/`PATCH`/`DELETE`.
- **Risk:** Moderate — the flow changes in both repos; requires careful Puppeteer E2E coverage.
- **Verdict:** Recommended.

### Option 3 — Custom JWT scheme
- Throws away Supabase Auth investment (ADR-003).
- Requires custom login/signup/password reset/OAuth — weeks of work.
- **Verdict:** Rejected.

### Option 4 — Client-side Supabase SDK
- Bypasses the backend's Onion Architecture for auth.
- RLS models depend on the backend mediating every request.
- Frontend bundle +150KB for zero gain over Option 2.
- **Verdict:** Rejected.

### Option 5 — Hybrid
- Adds a third cookie to manage without meaningful security gain over Option 2 (which also has CSRF through the double-submit pattern).
- **Verdict:** Rejected — Option 2 already covers the same threat model with less complexity.

## Findings

1. Option 2 (full HttpOnly migration) is achievable within 5 SP across both repos in Sprint 4.
2. Supabase Auth natively supports the refresh flow via `supabase.auth.refreshSession()` — no custom refresh-token logic needed.
3. The migration can be rolled out safely with a bearer-token fallback in `authMiddleware` for a transitional window (removed in Sprint 5).
4. HttpOnly cookies + CSRF double-submit cookie is the industry-standard pattern for SPAs with a backend API (used by Stripe, Linear, GitHub, etc.).
5. Testing requires a real browser (jsdom cannot set or read HttpOnly cookies). Puppeteer is already in the frontend devDependencies and used for the visual matrix.
6. Downside: full-page-reload boot requires an async `/me` call. Can be mitigated with a `sessionStorage` cache for optimistic paint (cache is non-sensitive — user, profile, roles).

## Recommendation
Adopt **Option 2 (full HttpOnly migration)**. Ship as US-35 in Sprint 4 before any cart/order feature work begins, since those features depend on the final auth flow.

## Decision
**Accepted.** See ADR-012 for the formal decision.

## Date
2026-10-27

## References
- [ADR-012: Auth Session (HttpOnly Cookies)](../ADR/ADR-012-Auth-Session-HttpOnly)
- [ADR-003: Authentication Provider](../ADR/ADR-003-Authentication-Provider)
- [ADR-011: Session Persistence](../ADR/ADR-011-Session-Persistence)
- [SP-11: Session Persistence](SP-11-Session-Persistence)
- [US-35: Auth Session Refactor](../../../Artifacts/User-Stories)
- Supabase Auth Docs: https://supabase.com/docs/guides/auth
- OWASP CSRF Prevention: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- OWASP XSS Prevention: https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
