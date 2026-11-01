---
title: ADR-013-OAuth-Social-Login
---
# ADR-013: OAuth Social Login (Google via Supabase)

## Status
Accepted

## Date
2026-10-31

## Context

US-03 (Social Login) requires adding a "Continue with Google" button to the login and register pages. ADR-003 selected Supabase Auth as the identity provider. ADR-012 established the strict session contract: access + refresh tokens live in `HttpOnly; Secure; SameSite=Strict` cookies set by the backend, **never** in JS-accessible storage.

The challenge: **OAuth is initiated in the browser**, but the session must end up in **HttpOnly cookies** set by our backend, without ever exposing the token to JavaScript beyond the minimal handoff window. This ADR records the chosen trade-off and the concrete implementation pattern.

Spike SP-13 evaluated four options: frontend-mediated (Pattern A), fully backend-mediated (Pattern B), implicit flow, and custom OAuth client. Only Pattern A and Pattern B were viable; Pattern A was selected for the MVP given Sprint 4's timebox.

## Decision

**The team adopts Pattern A: frontend-mediated Supabase OAuth with immediate token handoff and SDK session cleanup.**

### Concrete flow

1. **Frontend initiation:** The user clicks "Continue with Google". The frontend calls:
   ```js
   supabase.auth.signInWithOAuth({
     provider: 'google',
     options: {
       redirectTo: `${window.location.origin}/auth/callback`,
       flowType: 'pkce',
     },
   });
   ```
2. **User authorizes** on Google's consent screen.
3. **Supabase Auth** exchanges the Google code, creates or updates the user, and redirects the browser to `<frontend>/auth/callback?code=<short-lived-code>`.
4. **Frontend `/auth/callback` page** — the Supabase SDK (initialized with `detectSessionInUrl: true`) automatically exchanges the code for a session via Supabase's own token endpoint. The SDK holds `session.access_token` in memory.
5. **Frontend immediately calls** `POST /v1/auth/oauth/exchange` with `{ access_token }` (Ajax, same-origin or via CORS to the API).
6. **Backend `/oauth/exchange` endpoint** verifies the token via `supabase.auth.getUser(token)` (reuses the `authMiddleware` logic). Sets `access_token` + `refresh_token` + `csrf_token` cookies via the existing `cookieHelper.setSessionCookies`. Returns `{ user, profile, roles }`.
7. **Frontend calls** `supabase.auth.signOut({ scope: 'local' })` to clear the SDK session from memory. From this point forward, all authenticated requests use cookies only — no token in JS.
8. **Frontend navigates** to the return path (from `authRedirectStore`, or `/`).

### Concrete implementation requirements

- **Supabase client configuration (frontend):**
  ```js
  import { createClient } from '@supabase/supabase-js';
  export const supabase = createClient(
    import.meta.env.VITE_SUPABASE_URL,
    import.meta.env.VITE_SUPABASE_ANON_KEY,
    {
      auth: {
        persistSession: false,      // NEVER write tokens to localStorage
        autoRefreshToken: false,    // cookies handle refresh (client.js handles /auth/refresh)
        detectSessionInUrl: true,   // needed on /auth/callback to extract code from URL
        flowType: 'pkce',           // never implicit
      },
    }
  );
  ```
- **New backend endpoint `POST /v1/auth/oauth/exchange`:**
  - Body: `{ access_token: string }`
  - Verifies via `supabase.auth.getUser(access_token)`.
  - On valid user → `setSessionCookies(res, { accessToken, refreshToken, csrfToken })`. Note: the access token is the same one Supabase issued; we do NOT re-issue.
  - **Refresh token** must come from `supabase.auth.refreshSession()` or the OAuth callback response — verify the concrete mechanism during implementation. If the SDK session has a `refresh_token` available at exchange time, use it; if not, issue a `signOut` and let the user re-login on next access.
  - Rate-limited: 10 requests/min/IP.
  - Error handling: 401 on invalid token; 429 on rate limit; 500 on unexpected.
- **Field mapping (from Google user_metadata):**
  - `email` ✅ — from `user.email`
  - `full_name` ✅ — from `user.user_metadata.full_name` or `user.user_metadata.name`
  - `avatar_url` ✅ — from `user.user_metadata.avatar_url` or `user.user_metadata.picture`. Store directly in `profiles.avatar_path` (URL, not the image blob).
  - `username` ❌ — NOT from OAuth. The `handle_new_user` trigger MUST auto-generate `<email_prefix>_<4_random_chars>` for OAuth users. Profile management (US-04) lets the user customize later.
- **Existing trigger update (migration 19):** the `handle_new_user` trigger function currently reads `raw_user_meta_data->>'username'`. It MUST detect null/empty and generate a fallback. This is a small SQL change to a prior migration OR a new migration that replaces the function (`CREATE OR REPLACE FUNCTION`).
- **First-time OAuth user flow:**
  - Supabase creates `auth.users` row with `raw_user_meta_data: { email, full_name, avatar_url, provider: 'google' }`.
  - Trigger `handle_new_user` inserts `profiles` with auto-generated username.
  - User lands on frontend with cookies set → `/auth/me` works.

### Security requirements (mandatory)

| Requirement | Why |
|---|---|
| **PKCE flow only** | Prevents authorization code interception. Supabase SDK uses PKCE natively. |
| **`persistSession: false`** | SDK must NEVER write the token to `localStorage` (ADR-012 compliance). |
| **`signOut({ scope: 'local' })` after `/oauth/exchange`** | Clears the SDK's in-memory session so JS no longer holds the token. |
| **Verify the token server-side** | `supabase.auth.getUser(token)` on the backend — never trust the frontend's claim. |
| **Redirect URL whitelist in Supabase dashboard** | Prevents open-redirect attacks. Exact URLs, no wildcards. |
| **`service_role_key` NEVER in frontend** | Only `VITE_SUPABASE_ANON_KEY`. Full DB bypass otherwise. |
| **`/oauth/exchange` rate-limited** | Prevents credential-stuffing-style abuse. |
| **`state` parameter** (handled by SDK) | CSRF protection for the OAuth redirect. |
| **`email_verified` from Google** | Safe to trust — Google verifies all emails. |

### Anti-patterns (forbidden)

1. ❌ **Implicit flow** (`#access_token=...` in URL fragment). Visible in history, referrer, proxies.
2. ❌ **Storing `service_role_key`** anywhere in the frontend code or bundle.
3. ❌ **Using `fetch()` for the OAuth redirect** — must be a top-level navigation. `fetch()` will trigger CORS on Google's consent screen (which won't respond with `Access-Control-Allow-Origin` for your origin).
4. ❌ **Trusting `user_metadata` from the frontend** on the backend — always verify via `supabase.auth.getUser(token)`.
5. ❌ **Reusing the dev Client ID in prod** (or vice versa).
6. ❌ **Wildcard redirect URLs in Supabase dashboard** (`https://*.example.com/auth/callback`). Use exact match.
7. ❌ **Sharing a single Supabase project across dev/staging/prod** — users from one env mix with another.
8. ❌ **Forgetting to call `signOut` after the exchange** — the SDK session persists in memory, and if `persistSession: true` (default), also in `localStorage`.
9. ❌ **Making `username` nullable** to accommodate OAuth users — breaks the UNIQUE constraint contract and downstream profile pages.
10. ❌ **Publishing the OAuth consent screen only after users report failures** — publish it before the production release.

### CORS non-issue

The OAuth redirect flow has no AJAX. The only Ajax call is `/oauth/exchange`, which uses the existing `corsMiddleware` with `ALLOWED_ORIGINS`. **No special CORS handling is needed for OAuth.** If the team ever sees CORS errors during OAuth, the cause is a `fetch()` on the redirect URL (bug), not a CORS configuration problem.

## Consequences

### Positive

- **Consistent session model** with password-based login: both end with the same HttpOnly cookies, same `authStore` cache, same `/auth/me` boot flow.
- **PKCE + state** provide the OAuth 2.1 security guarantees without custom plumbing.
- **Bounded token exposure:** the access token lives in JS for ~500ms between the SDK exchange and the backend handoff, then is discarded. This window is acceptable for the MVP given the alternative (fully backend-mediated) exceeds Sprint 4's capacity.
- **CORS stays simple** — no additional config needed.
- **`avatar_url` usable directly** — no need to re-upload images.
- **Single backend endpoint** (`/oauth/exchange`) — minimal footprint.

### Negative / Known limitations

- **~500ms token-in-JS window** during the handoff. An XSS in that window could steal the token. Mitigations: (a) CSP from `helmet` on the backend, (b) the token is immediately superseded by cookies, (c) the token TTL is 1h. Documented in SP-13. Phase 3 path: fully backend-mediated OAuth (Pattern B).
- **`username` requires a fallback** in the trigger. Adds a small schema/trigger change.
- **`refresh_token` availability at exchange time** depends on Supabase SDK internals. If the SDK session doesn't expose the refresh token client-side, the backend may need to trigger `supabase.auth.admin.refreshSession` or accept that cookies are short-lived (1h access, no long refresh). Verify during implementation. If `refresh_token` is unavailable, the fallback is: the user re-authenticates via `/oauth/exchange` when the access token expires (via the boot `/me` + `/auth/refresh` cycle that already exists — but `/auth/refresh` needs a refresh token in the cookie. If it's absent, `/me` will fail with `REFRESH_REQUIRED` at TTL — prompting a re-login). This is acceptable for the MVP; US-04 profile flow will smooth it further.
- **Two Supabase projects** (dev + prod) require separate Google OAuth clients. Slightly more ops work.

### Neutral

- ADR-003 (Supabase Auth) is reinforced, not replaced.
- ADR-012's HttpOnly contract is maintained with the documented compromise window.
- Frontend SDK dependency: `@supabase/supabase-js` added to `client/package.json` (only used in `/auth/callback` and the SDK init module).

## Alternatives Considered

### Option 2 — Fully backend-mediated OAuth (rejected for MVP)

Zero token exposure to JS. Requires two backend endpoints (`/v1/auth/oauth/google`, `/v1/auth/oauth/callback`) + PKCE verifier cookie store + more tests. ~3-4 days of work vs ~1 day for Pattern A. Deferred to Phase 3 — tracked in §Evolution Path.

### Option 3 — Implicit flow (rejected unconditionally)

Token in URL fragment. Visible in history, referrer, proxies. Rejected by OAuth 2.1 and by Supabase's own docs. No production-ready system uses this.

### Option 4 — Custom Google OAuth client (rejected)

Bypasses Supabase. Contradicts ADR-003. Weeks of implementation (Google client, code exchange, ID token verification, refresh handling). Rejected.

## Evolution Path (Phase 3)

When the team decides to eliminate the ~500ms token-in-JS window:
1. Add `GET /v1/auth/oauth/google` (backend-initiated PKCE — generates code_challenge + state, stores verifier in a signed cookie).
2. Add `GET /v1/auth/oauth/callback` (backend exchanges the code with the verifier, sets cookies, redirects to frontend).
3. Remove the `/oauth/exchange` endpoint and the `@supabase/supabase-js` dependency from the frontend.
4. Estimated: ~2-3 days.

This is documented in the ADR so future maintainers know the compromise exists and the path forward.

## References
- [Spike SP-13: OAuth Social Login](../../Methodology/Spikes-and-PoC/SP-13-OAuth-Social-Login)
- [ADR-003: Authentication Provider](ADR-003-Authentication-Provider)
- [ADR-012: Auth Session (HttpOnly Cookies)](ADR-012-Auth-Session-HttpOnly)
- [US-03: Social Login](../../Artifacts/User-Stories)
- Supabase Auth — Social Login: https://supabase.com/docs/guides/auth/social-login
- Supabase Auth — PKCE flow: https://supabase.com/docs/guides/auth/sessions/pkce-flow
- OAuth 2.1 draft: https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/
