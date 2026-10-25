---
title: SP-11-Session-Persistence
---
# Spike SP-11: Frontend Session Persistence

## Objective
Determine how the Qatu Marketplace frontend should persist authentication sessions across reloads and browser restarts, given the current backend contract and Sprint 3 constraints.

## Timebox
- Start: 2026-10-24 19:30
- End: 2026-10-24 20:30
- Duration: 60 minutes (Sprint 3: 2026-10-20 → 2026-10-27)

## Participants
- Agustin Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## Context and Constraints
An exhaustive audit of the frontend authentication flow (FE-04, commit `087b05b` on branch `fix/frontend-router-consolidation`) confirmed that session state is currently kept purely in-memory in `AuthStore`:
1. **Reload loses authentication session:** Runtime Puppeteer testing (Phase 3) demonstrated that refreshing the browser immediately clears the active user session and resets the header to the anonymous "Iniciar sesión" state. Browser `localStorage`, `sessionStorage`, and cookies are completely empty.
2. **No logout UI or flow:** `HeaderView.js` lacks any logout button or dropdown menu; `authStore.clearSession()` is only called in unit tests.
3. **No `GET /v1/auth/me` endpoint in backend:** `api/src/presentation/routes/authRoutes.js` only exposes `POST /v1/auth/register` and `POST /v1/auth/login`. While `/auth/me` is documented in OpenAPI, it is not implemented in Express routes.
4. **Six auth callbacks are dead code:** `onLoginSuccess`, `onRegisterSuccess`, `onLogin`, `onRegister`, `onGoogleAuth`, and `onForgotPassword` are declared in `AuthViewModel` but never passed by `AuthPageView` or `main.js`.
5. **Cart count resets to 0 on reload:** Shopping cart state is held in ephemeral viewmodel memory.
6. **User roles are discarded:** The backend returns `data.roles` in the login response, but `AuthViewModel` extracts only `{ token, user, profile }`, preventing role-based routing or access control.
7. **`rememberMe` is decorative:** The checkbox in `AuthView` updates internal state but is ignored by `submitLogin()`.
8. **Header avatar click is a no-op:** `onProfileClick` is never assigned in `main.js`.

### Backend API and Security Constraints
- **Backend Auth Endpoints:** `POST /v1/auth/register` and `POST /v1/auth/login`. Neither `POST /v1/auth/logout` nor `GET /v1/auth/me` is currently mounted.
- **Payload Shape:** `POST /v1/auth/login` returns `{ data: { user, profile, roles, token }, meta: { timestamp } }`. The login response DTO does **not** expose a `refresh_token`.
- **JWT TTL:** Supabase default access-token lifetime is 1 hour (3600 seconds). The backend auth middleware verifies JWTs using `supabase.auth.getUser(token)` and rejects expired tokens with 401 Unauthorized.
- **Sprint Context:** Sprint 3 (with 4 developers delivering ~40 hours/sprint). Midterm Release is scheduled for Sprint 4. The persistence solution must unblock authenticated user flows without destabilizing ongoing sprint commitments.

## Options Considered
1. **Option 1: Client-Side `localStorage` Persistence** — Store session object in `localStorage` and rehydrate `AuthStore` on boot.
2. **Option 2: Client-Side `sessionStorage` Persistence** — Store session in `sessionStorage` (cleared on tab close).
3. **Option 3: Server-Set `httpOnly` Cookies** — Backend sets authentication cookies with `httpOnly`, `Secure`, and `SameSite` flags.
4. **Option 4: Browser Supabase SDK (`@supabase/supabase-js`)** — Frontend initializes Supabase client directly in browser to handle session storage, auto-refresh, and OAuth.
5. **Option 5: Server Rehydration via `GET /v1/auth/me`** — Store only raw JWT in browser and fetch user/profile/roles from backend on reload.

## Investigation

### Evaluation Criteria
- **Security:** Resistance to XSS exfiltration and credential theft.
- **Session Survivability:** Session persistence across page reloads, browser restarts, new tabs, and deep-link navigations.
- **Token Refresh:** Ability to handle Supabase 1-hour JWT expiration without forcing disruptive re-logins.
- **Backend Impact:** Development hours and regression risk required on the Express backend (`api/`).
- **Frontend Impact:** Development hours and architectural complexity on the Vanilla JS client (`client/`).
- **Alignment with ADR-003:** Consistency with the project's foundational decision to use Supabase Auth on PostgreSQL.
- **Sprint 3 Feasibility:** Ability to complete, test, and merge within the remaining days of Sprint 3.
- **Testability:** Ease of testing with Jasmine unit tests and headless Puppeteer E2E specs.

### Comparison Matrix

| Criterion | Option 1: `localStorage` | Option 2: `sessionStorage` | Option 3: `httpOnly` Cookies | Option 4: Supabase SDK | Option 5: `GET /auth/me` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Security** | 2/5 | 2.5/5 | 5/5 | 3/5 | 3/5 |
| **Session Survivability** | 5/5 | 2/5 | 5/5 | 5/5 | 5/5 |
| **Token Refresh** | 2/5 | 2/5 | 3/5 | 5/5 | 2/5 |
| **Backend Impact** | 5/5 | 5/5 | 1/5 | 2/5 | 2/5 |
| **Frontend Impact** | 5/5 | 5/5 | 3/5 | 2/5 | 3/5 |
| **Alignment with ADR-003** | 4/5 | 4/5 | 3/5 | 5/5 | 4/5 |
| **Sprint 3 Feasibility** | 5/5 | 5/5 | 1/5 | 2/5 | 2/5 |
| **Testability** | 5/5 | 5/5 | 2/5 | 3/5 | 4/5 |
| **Total Score (out of 40)** | **33/40** | **30.5/40** | **23/40** | **27/40** | **25/40** |

### Detailed Analysis of Options

#### Option 1: `localStorage` (MVP Recommendation)
- **Pros:** Zero backend changes required. Solves the reload bug immediately. Survives page reloads, tab duplication, and browser restarts. Seamless integration into `authStore.js` with minimal lines of code. Rehydration in `main.js` is synchronous, avoiding UI flicker or complex loading spinners. Very easy to unit-test with Jasmine and assert with Puppeteer.
- **Cons:** Tokens stored in `localStorage` are accessible to any JavaScript running in the page origin. If an XSS vulnerability occurs, the token can be exfiltrated. (Mitigated by backend Helmet CSP headers, strict input sanitization, and avoiding `eval()` or unescaped innerHTML injections). Does not automatically solve the 1-hour JWT expiration; after 1 hour, requests return 401 and the user must log in again.

#### Option 2: `sessionStorage`
- **Pros:** Zero backend changes. Token is automatically discarded when the browser tab is closed, slightly reducing the window of opportunity for physical device access.
- **Cons:** Fails on common user journeys: opening a product in a new tab logs the user out in that tab; reopening a closed browser window loses the session; navigating via external links creates a fresh unauthenticated session. Fails usability expectations for an e-commerce marketplace.

#### Option 3: Server-Set `httpOnly` Cookies
- **Pros:** Gold standard for web security. JavaScript cannot read `httpOnly` cookies, preventing token exfiltration via XSS. Cookies are automatically attached by the browser on cross-origin/same-origin requests.
- **Cons:** High development cost and operational risk for Sprint 3 (~12–16 hours). Requires significant modifications to `api/`: converting `AuthController` to emit `Set-Cookie` headers, configuring Express CORS to allow credentials (`credentials: true`), managing domain/SameSite cookie attributes between localhost:5173 and localhost:3000, and implementing CSRF token protection. Would introduce severe delivery risk ahead of the Sprint 4 Midterm deadline.

#### Option 4: Browser Supabase SDK (`@supabase/supabase-js`)
- **Pros:** Native implementation of ADR-003 in the browser. Handles PKCE OAuth flows, automatic session storage in localStorage, and background token refresh using refresh tokens before the 1-hour access token expires.
- **Cons:** Requires adding a ~150 KB external library dependency to the Vanilla JS bundle. Requires modifying `LoginResponseDTO` in the backend to expose `refresh_token`, or refactoring the frontend to bypass the Express auth layer and authenticate directly with Supabase. Estimated ~8–12 hours of cross-repo work; deferred to Phase 2.

#### Option 5: Server Rehydration via `GET /v1/auth/me`
- **Pros:** Only the raw token needs to be stored locally; user profile and permissions are validated by the server upon boot.
- **Cons:** The backend does not implement `GET /v1/auth/me` in its Express routes. Frontend would be blocked on backend implementation. Introduces an asynchronous boot phase requiring splash screens or loading states before route resolution. Does not solve token refresh.

## Findings
1. The frontend cannot implement session validation via `GET /v1/auth/me` or auto-refresh via `refresh_token` in Sprint 3 because neither capability is exposed by the backend Express routes or DTOs today.
2. The current 1-hour JWT TTL means users will need to re-authenticate after 60 minutes of inactivity; however, restoring the session across reloads immediately fixes the critical usability bug where F5/refresh forced an instant logout.
3. Client-side `localStorage` persistence can be implemented cleanly in `authStore.js` within 2–3 hours with zero backend dependencies, directly unblocking role-based access control, cart association, and logout workflows for the Sprint 4 Midterm release.

## Recommendation
Adopt **Option 1 (`localStorage`)** for the Sprint 3 / Sprint 4 MVP, persisting `{ token, user, profile, roles }` under the key `qatu.auth.session`. Concurrently implement the missing logout UI in `HeaderView` to allow explicit session clearance.

Schedule **Option 4 (Supabase SDK)** as the Phase 2 architectural evolution for a post-Midterm sprint once the backend exposes `refresh_token` in `LoginResponseDTO`, providing seamless background token refresh.

See [Architecture/ADR/ADR-011-Session-Persistence](ADR/ADR-011-Session-Persistence) for the formal decision.

## Decision
**Accepted:** The team confirms adoption of Option 1 (`localStorage`) for MVP session persistence, with a documented migration path to Option 4 (Supabase SDK) in Phase 2.

## Date
2026-10-24

## References
- ADR-011: Frontend Session Persistence Strategy
- ADR-003: Authentication Provider
- FE-04 Audit Commit `087b05b` (Branch `fix/frontend-router-consolidation`)
- Backend DTO Contract: `api/src/application/dtos/LoginDTO.js`
- Supabase Auth Documentation: https://supabase.com/docs/guides/auth
