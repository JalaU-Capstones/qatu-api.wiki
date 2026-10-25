---
title: ADR-011-Session-Persistence
---
# ADR-011: Frontend Session Persistence Strategy

## Status
Accepted

## Date
2026-10-24

## Context
An exhaustive audit of the frontend authentication flow (FE-04, commit `087b05b` on branch `fix/frontend-router-consolidation`) revealed that authentication state in the Qatu Marketplace client is maintained exclusively in ephemeral memory via `AuthStore`. When a user navigates or reloads the browser, all session state is lost: Puppeteer runtime testing demonstrated that refreshing any page resets the application to an unauthenticated state, displaying "Iniciar sesión" in `HeaderView` and wiping `user`, `profile`, and `token` from memory. Browser `localStorage`, `sessionStorage`, and cookies remain completely empty after login.

The project is operating under strict constraints for Sprint 3 and the upcoming Midterm Release. The team has four developers allocating approximately 40 hours per sprint. On the backend (`api/`), only `POST /v1/auth/register` and `POST /v1/auth/login` are mounted in Express routes; `POST /v1/auth/logout` and `GET /v1/auth/me` are currently not implemented. Crucially, the backend's `LoginResponseDTO` returns `{ user, profile, roles, token }` but does not expose Supabase's `refresh_token`, and the Supabase access token carries a default Time-To-Live (TTL) of 3,600 seconds (1 hour).

Additionally, the audit identified critical auxiliary auth defects: `HeaderView` has no logout button or dropdown menu (meaning sessions cannot be terminated by the user once created), user `roles` returned by the backend are dropped by `AuthViewModel` during login/registration, the `rememberMe` checkbox in `AuthView` is purely decorative, and shopping cart items reset on reload because cart state is not synchronized with any persistent storage. The team conducted Spike SP-11 to evaluate five session persistence alternatives against security, survivability, token lifecycle, backend impact, and sprint feasibility.

## Decision
**The team adopts Option 1: Client-Side `localStorage` Persistence under the key `qatu.auth.session` for the Sprint 3 / Midterm MVP.**

### Decision Scope and Specifications
- **Storage Target & Key:** Store the serialized session object in `window.localStorage` under the discrete key `qatu.auth.session`.
- **Payload Schema:** The stored session object must contain `{ token, user, profile, roles, savedAt }`. Capturing `roles` from the backend's `data.roles` resolves the role-loss bug identified in FE-04 and establishes a foundation for client-side role-based routing (buyer vs. seller vs. admin).
- **Synchronous Bootstrapping:** In `src/main.js`, `authStore.loadFromStorage()` must execute synchronously during application initialization before router resolution and page view mounting. If a valid session object is present, `AuthStore` is hydrated immediately, enabling `HeaderView` to render the user avatar on the initial paint without flickering.
- **Store Encapsulation:** `AuthStore` encapsulates all read, write, and clear operations for `localStorage`. `authStore.setSession(data)` persists the session, while `authStore.clearSession()` removes `qatu.auth.session` and resets in-memory observables.
- **Logout UI Implementation:** Implement a user profile dropdown menu and an explicit "Cerrar sesión" (Logout) action in `HeaderView.js`. Triggering logout clears `localStorage`, resets `AuthStore`, and navigates the user to `/login`.
- **API Error Handling:** If any API request returns an HTTP 401 Unauthorized (e.g., expired JWT after 1 hour), the API client or interceptor invokes `authStore.clearSession()` and redirects to `/login`.

## Consequences

### Positive
- **Zero Backend Dependencies:** Can be implemented and verified entirely within the frontend codebase (`client/`) in under 4 developer hours, avoiding backend backlog congestion in Sprint 3.
- **Immediate Journey Survivability:** Authenticated user journeys (catalog browsing, cart management, checkout preparation, profile viewing) survive page reloads, deep links, and browser restarts.
- **Cross-Tab Continuity:** Session state is naturally shared across all tabs and windows under the same origin.
- **Role Retention:** Preserves user roles across sessions, unblocking navigation guards and role-specific views for sellers and buyers.
- **Straightforward Observability:** Easy to inspect, debug, and automate in unit tests (Jasmine/Vitest) and end-to-end integration tests (Puppeteer).

### Negative and Known Limitations
- **XSS Exposure:** Data stored in `localStorage` is accessible via JavaScript and vulnerable to Cross-Site Scripting (XSS) exfiltration. This risk is mitigated for the MVP by strict input sanitization, Bulma's CSS-only architecture (no untrusted script injection), and absence of user-generated HTML rendering.
- **1-Hour Hard Expiration:** Because the backend does not return `refresh_token`, the frontend cannot silently refresh expired JWTs. After 60 minutes of inactivity, API calls will return 401 and require the user to log in again.
- **Decorative `rememberMe` Status Quo:** Because all logins persist to `localStorage` for the MVP, the `rememberMe` checkbox remains functionally redundant until a multi-tier persistence strategy is introduced in Phase 2.

### Neutral
- Standardizes token storage in alignment with common single-page application architectures and does not prevent migrating to cookie-based or SDK-managed persistence in later milestones.

## Alternatives Considered

### Option 2: Client-Side `sessionStorage` Persistence
- **Description:** Store the authentication session in `window.sessionStorage`.
- **Reason Rejected:** State is discarded whenever a tab or browser window is closed. It does not survive opening links in new tabs or standard mobile browser task switching, resulting in a frustrating user experience for a marketplace.

### Option 3: Server-Set `httpOnly` Cookies
- **Description:** Backend sets access and refresh tokens in `httpOnly`, `Secure`, `SameSite=Lax` cookies during `/login` and `/register`.
- **Reason Rejected:** Requires significant backend architectural rework: modifying Express route controllers, setting cookie headers, handling CORS credentials across distinct domains, and implementing CSRF defenses (`csurf` or double-submit cookies). This exceeds the Sprint 3 timebox and carries substantial regression risk.

### Option 4: Browser Supabase SDK (`@supabase/supabase-js`)
- **Description:** Initialize the Supabase client directly in the frontend browser to manage tokens, local storage, automatic background refresh, and OAuth flows.
- **Reason Rejected:** Bypasses or duplicates the Express backend's Onion Architecture for authentication. Integrating it properly requires exposing public Supabase credentials to Vite and modifying backend auth contracts. Designated as the preferred long-term evolution path (Phase 2+).

### Option 5: Server Rehydration via `GET /v1/auth/me`
- **Description:** Store only the raw JWT string locally and request user, profile, and roles from `GET /v1/auth/me` upon application load.
- **Reason Rejected:** The endpoint `GET /v1/auth/me` is not implemented in the backend router (`api/src/presentation/routes/authRoutes.js`). Additionally, it introduces an asynchronous network round-trip on every page reload, causing layout shifts and UI delays.

## Evolution Path (Phase 2+)
For Phase 2 (post-midterm / Sprint 5+), the session architecture can evolve along one of two paths:
1. **Supabase SDK Adoption (Recommended for Client):** Expose `SUPABASE_URL` and `SUPABASE_ANON_KEY` to the Vite client, initialize `@supabase/supabase-js`, and delegate session persistence and auto-refresh to the official client, while retaining Express API for marketplace business logic.
2. **Backend Token Refresh & httpOnly Cookies:** Enhance Express backend with `POST /v1/auth/refresh` and `GET /v1/auth/me`, returning session credentials in `httpOnly` cookies with rotating refresh tokens.

## References
- [Spike SP-11: Frontend Session Persistence](Methodology/Spikes-and-PoC/SP-11-Session-Persistence)
- [ADR-003: Authentication Provider](Architecture/ADR/ADR-003-Authentication-Provider)
- FE-04 Auth Flow Audit Report (commit `087b05b` on `fix/frontend-router-consolidation`)
- Supabase Auth Documentation: https://supabase.com/docs/guides/auth
- OWASP HTML5 Local Storage Security Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Cheat_Sheet.html
