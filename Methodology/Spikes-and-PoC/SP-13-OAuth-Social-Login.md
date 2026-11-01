---
title: SP-13-OAuth-Social-Login
---
# Spike SP-13: OAuth Social Login with Google + Supabase

## Objective
Determine the safest, most professional way to add "Continue with Google" login to the Qatu Marketplace, using Supabase Auth as the identity provider and respecting the HttpOnly cookie session contract (ADR-012). Resolve the ambiguities that the implementing engineer (Agustin) will face: whether the backend needs new endpoints, how to configure dev vs prod, what security pitfalls to avoid, and how to keep CORS a non-issue in production.

## Timebox
- Start: 2026-10-31 20:00
- End: 2026-10-31 21:00
- Duration: 60 minutes (Sprint 4: 2026-10-27 → 2026-11-03)

## Participants
- Agustin Mounier (@agusmounier) — implementer
- Gabriel Mamani (@Gadrilee) — Tech Lead Sprint 4
- Alejandro Botina (@CodeWithBotinaOficial) — session infrastructure author
- Leonardo Pitre (@Leotopo) — architect

## Context

Sprint 4 backlog includes **US-03: Social Login** (Agustin). The session contract was finalized in Sprint 3 (ADR-012): access + refresh tokens live in `HttpOnly; Secure; SameSite=Strict` cookies set by the backend on login/register/refresh. There is NO token in JS-accessible storage.

This spike resolves the open question: **how does OAuth fit into that contract?**

### Constraints

1. **ADR-003** chose Supabase Auth as the identity provider. Google OAuth must go through Supabase, not a custom OAuth client.
2. **ADR-012** forbids tokens in `localStorage` / `sessionStorage` / JSON body. Any OAuth design that ends with the token in JS is non-compliant unless explicitly accepted as a documented compromise.
3. **Sprint 4 is a stabilization sprint** — "close carryover + finish features". Agustin has limited time. The solution must be implementable in ~2 days.
4. **The frontend is a vanilla JS SPA** — no React/Next. Supabase JS SDK works, but no framework helpers.
5. **CORS must remain painless in production.** OAuth flows notoriously conflict with strict CORS when done incorrectly.

### What OAuth actually is (short recap for Agustin)

OAuth 2.0 is a delegated authentication protocol. The user does NOT give Qatu their Google password. Instead:

1. Qatu redirects the browser to Google's consent screen.
2. Google authenticates the user and asks: "Do you allow Qatu to read your email, name, and avatar?"
3. Google returns a short-lived authorization `code` to Qatu's callback URL.
4. Qatu exchanges the code for tokens (access + refresh + ID token) via Google's token endpoint.
5. Qatu verifies the ID token, creates/updates the local user, and establishes its own session.

The crucial detail: **the code exchange happens server-side** (or in a trusted SDK that mimics server-side). If done purely client-side without PKCE, the token ends up in the URL fragment — a well-known security pitfall.

## Options Considered

### Option 1 — Frontend-mediated Supabase OAuth with immediate token handoff (Pattern A)

Flow:
1. Frontend calls `supabase.auth.signInWithOAuth({ provider: 'google', options: { redirectTo: '<frontend>/auth/callback', flowType: 'pkce' } })`.
2. Browser redirects to Google → Supabase Auth → returns to `<frontend>/auth/callback?code=...`.
3. Supabase SDK (with `detectSessionInUrl: true`) exchanges the code → `session.access_token`.
4. Frontend immediately calls `POST /v1/auth/oauth/exchange` with `{ access_token }` (Ajax).
5. Backend verifies via `supabase.auth.getUser(token)`, sets HttpOnly cookies, returns `{ user, profile, roles }`.
6. Frontend calls `supabase.auth.signOut({ scope: 'local' })` to clear the SDK session from memory. Subsequent requests use cookies only.

- **Pros:** Simple. Uses the SDK's built-in PKCE. Only ONE new backend endpoint.
- **Cons:** Access token transits through JS for ~500ms between step 3 and step 5. Bounded window. Token TTL = 1h; a stolen token grants at most 1h unless the attacker also hijacks `admin.signOut`.
- **MVP feasibility:** HIGH. ~1 day of work.

### Option 2 — Fully backend-mediated OAuth handshake (Pattern B)

Flow:
1. Frontend links to `/v1/auth/oauth/google` on the backend.
2. Backend generates the OAuth URL with its own `code_challenge` (S256) + random `state`.
3. Backend stores `code_verifier` in a signed HttpOnly cookie keyed by `state`.
4. User authorizes → Google → Supabase → `<backend>/v1/auth/oauth/callback?code=...&state=...`.
5. Backend reads `code_verifier` from cookie, calls `supabase.auth.exchangeCodeForSession(code, verifier)`, gets the session server-side.
6. Backend sets HttpOnly cookies, redirects to `<frontend>/`.

- **Pros:** Zero token exposure to JS. The gold standard for confidential clients.
- **Cons:** Two new backend endpoints + state/verifier cookie lifecycle management + more tests. ~3-4 days of work. `exchangeCodeForSession` requires the PKCE verifier, which must be plumbed manually.
- **MVP feasibility:** MEDIUM-LOW given the Sprint 4 timebox.

### Option 3 — Implicit flow (REJECT)
Token in URL fragment (`#access_token=...`). Visible in browser history, referrer headers, proxy logs.
- **Verdict:** Rejected. OAuth 2.1 removes implicit; Supabase discourages it. Not even considered as a fallback.

### Option 4 — Custom OAuth client (bypass Supabase)

Would require the team to implement Google OAuth from scratch (Client ID, code exchange, ID token verification, refresh token rotation).

- **Verdict:** Rejected. Contradicts ADR-003, weeks of work, worse security posture.

## Investigation

### Field mapping from Google (what comes from OAuth vs what doesn't)

| Field | Source | Reliable? |
|---|---|---|
| `email` | Google | ✅ Verified by Google |
| `email_verified` | Google | ✅ Always `true` for Google |
| `full_name` (from `name`) | Google | ✅ Usually present, may be empty |
| `avatar_url` (from `picture`) | Google | ✅ Present, hostname = `lh3.googleusercontent.com` |
| `username` | **NOT from OAuth** | ❌ Google has no username concept. The `profiles.username` column has a UNIQUE constraint and cannot be null. |
| `password` | N/A | N/A — OAuth users have no local password |

**Solution for `username`:** The `handle_new_user` trigger (migration 19) inserts a `profiles` row on signup. For OAuth users, `raw_user_meta_data->>'username'` is null. Two options:

- (a) **Auto-generate in the trigger:** `<email_prefix>_<4_random_chars>` (e.g., `jdoe_g8x2`). Unique via random suffix. User customizes later via US-04 (Profile Management).
- (b) **Backend `/oauth/exchange` detects the null username and returns `{ needs_username: true }`**, prompting the frontend to show a "choose your username" screen before the session is fully established.

**Recommendation:** (a) for MVP. Simple, no extra UI, users can change it in US-04.

### Local development setup

1. Supabase local (`npx supabase start`) — creates a full stack on ports 54321+.
2. Add Google credentials to `supabase/config.toml`:
   ```toml
   [auth.external.google]
   enabled = true
   client_id = "env(GOOGLE_CLIENT_ID)"
   secret = "env(GOOGLE_CLIENT_SECRET)"
   ```
3. Google Cloud Console → OAuth 2.0 Client → Authorized redirect URI: `http://localhost:54321/auth/v1/callback` (Supabase local port — NOT the frontend port).
4. Frontend `.env`:
   ```env
   VITE_SUPABASE_URL=http://localhost:54321
   VITE_SUPABASE_ANON_KEY=<local-anon-key-from-supabase-start>
   ```
5. Backend `.env` (only for `/oauth/exchange`):
   ```env
   SUPABASE_URL=http://localhost:54321
   SUPABASE_SERVICE_ROLE_KEY=<local-service-role-key>
   ```

### Production setup

1. Supabase Cloud → Auth → URL Configuration:
   - Site URL = `https://<prod-frontend-domain>`
   - Redirect URLs = `https://<prod-frontend-domain>/auth/callback` (**exact match, no wildcards**)
2. Google Cloud Console → OAuth 2.0 Client (production) → Authorized redirect URI: `https://<project-ref>.supabase.co/auth/v1/callback`.
3. OAuth consent screen: publish the app (out of Testing mode), configure branding.
4. Never reuse the dev Client ID in prod. Separate clients per environment.

### CORS analysis

**OAuth redirect flow does NOT trigger CORS.** The user clicks a link → browser navigates top-level to Google → back to Supabase → back to frontend `/auth/callback`. No AJAX involved in the redirect.

**The only Ajax call** is the frontend → backend `POST /v1/auth/oauth/exchange`. That uses the existing `corsMiddleware` with `ALLOWED_ORIGINS`, unchanged.

**Key insight for Agustin:** Do not try to "fix CORS" for OAuth. If you ever see CORS errors during the OAuth flow, you're trying to fetch the consent screen or the callback with `fetch()` — that's the bug. The redirect must be a full browser navigation (`window.location.href = ...` or `signInWithOAuth`), never `fetch`.

## Findings

1. **Pattern A is the only viable MVP option.** Pattern B is more secure but exceeds Sprint 4's 2-day scope. Implicit flow is rejected outright.
2. **A backend endpoint IS required:** `POST /v1/auth/oauth/exchange`. Without it, the token stays in JS indefinitely (either in memory or in `localStorage` if `persistSession` isn't disabled).
3. **`persistSession: false` is mandatory** on the Supabase client. Otherwise the SDK writes the token to `localStorage` under `sb-<project>-auth-token`, defeating ADR-012.
4. **`signOut({ scope: 'local' })` after the exchange** is mandatory to clear the in-memory session.
5. **The `username` gap is real** and would break user registration if the trigger doesn't handle it. Auto-generation in the trigger is the pragmatic MVP answer.
6. **CORS is a non-issue for OAuth** when done right. The only config needed is the existing `corsMiddleware` on the backend.
7. **`avatar_url` from Google can be stored directly** in `profiles.avatar_path` as a URL. Never download the image to our storage in the MVP — that adds storage cost, privacy surface, and cache invalidation complexity.
8. **Rate-limit `/oauth/exchange`** (e.g., 10/min/IP) to prevent credential-stuffing-style abuse of the endpoint.

## Recommendation

**Adopt Option 1 (Pattern A) for the MVP.** Document the ~500ms token-in-JS window as a bounded, accepted compromise. Revisit as Option 2 (fully backend-mediated) in Phase 3 when the team has more bandwidth and if the security posture needs to be tightened further.

## Decision
**Accepted.** See ADR-013 for the formal decision and implementation details.

## Date
2026-10-31

## References
- [ADR-013: OAuth Social Login](../ADR/ADR-013-OAuth-Social-Login)
- [ADR-003: Authentication Provider](../ADR/ADR-003-Authentication-Provider)
- [ADR-012: Auth Session (HttpOnly Cookies)](../ADR/ADR-012-Auth-Session-HttpOnly)
- [SP-12: Auth Session Strategy](SP-12-Auth-Session-HttpOnly)
- [US-03: Social Login](../../Artifacts/User-Stories)
- Supabase Auth — Social Login: https://supabase.com/docs/guides/auth/social-login
- Supabase Auth — PKCE flow: https://supabase.com/docs/guides/auth/sessions/pkce-flow
- OAuth 2.1 draft: https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/
- Google Identity — OAuth 2.0: https://developers.google.com/identity/protocols/oauth2
