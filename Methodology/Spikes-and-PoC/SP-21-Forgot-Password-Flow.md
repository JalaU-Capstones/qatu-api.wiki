---
title: SP-21-Forgot-Password-Flow
---
# Spike SP-21: Forgot Password Flow (Supabase Auth)

## Objective
Define a safe password-recovery flow that uses Supabase Auth, works with Qatu's backend-managed HttpOnly session cookies, and avoids exposing recovery credentials to browser storage, logs, or unrelated routes.

## Timebox
- Date: 2026-11-18
- Scope: Flow and threat review; implementation and live email-provider testing are separate work.

## Participants
- Gabriel Mamani (@Gadrlee)
- Alejandro Botina (@CodeWithBotinaOficial)
- Agustín Mounier (@agusmounier)

## Context
Supabase Auth owns passwords and issues the credentials used by the API. ADR-012 moved access and refresh tokens into backend-set HttpOnly cookies and uses a readable double-submit CSRF cookie for state-changing requests. A recovery flow must preserve that boundary rather than creating a second browser-owned session.

## Options Considered

### Option 1 — Frontend Supabase SDK handles recovery and password update
- **Pros:** Uses the browser SDK's built-in recovery helpers.
- **Cons:** Risks creating a browser-managed Supabase session that bypasses the backend cookie contract and expands frontend auth responsibilities.

### Option 2 — Backend-mediated recovery with Supabase Auth
- Backend requests the recovery email and accepts the one-time recovery credential at an allowlisted callback/API boundary.
- Backend verifies it with Supabase Auth, establishes the normal cookie session, and permits a recovery-only password update.
- **Pros:** Keeps token handling and session issuance aligned with ADR-012.
- **Cons:** Requires careful callback validation, credential redaction, and a distinct recovery update path.

### Option 3 — Custom password-reset tokens and storage
- **Pros:** Full control of token and email flow.
- **Cons:** Duplicates identity-provider security responsibilities and creates a second credential system.

## Investigation

### Findings
1. Supabase Auth should remain the authority for password recovery; Qatu should not generate or store its own reset tokens.
2. Recovery links must use an exact allowlisted redirect to the Qatu recovery route. The callback must validate the recovery exchange and never treat an arbitrary redirect parameter as trusted.
3. Supabase recovery credentials are time-limited and single-use. The application must handle expired, already-used, malformed, and mismatched credentials without revealing whether an email address has an account.
4. A successful recovery must result in the existing HttpOnly-cookie session pattern, not a token persisted by the SPA.
5. Recovery-specific session state should authorize only the password change until completion; the normal access token, refresh token, and CSRF behavior remain governed by ADR-012.
6. This is a design review; SMTP delivery, provider redirect settings, and end-to-end single-use behavior still require implementation-time verification.

## Recommendation
Use a **backend-mediated Supabase Auth recovery flow**. Return the same generic response for known and unknown email addresses. Configure Supabase's recovery redirect to an exact allowlisted Qatu callback. Exchange the one-time recovery credential with Supabase Auth server-side, do not log it or store it in local/session storage, and establish the normal HttpOnly cookie session only after successful verification. Provide a recovery-specific password update that does not require the old password, requires CSRF protection, validates the new password, and invalidates or rotates the recovery session on completion. Reject expired, replayed, or invalid links with a safe retry path. Keep the existing authenticated password-change endpoint separate.

This recommendation is the basis for [ADR-022: Forgot Password Flow](../../Architecture/ADR/ADR-022-Forgot-Password-Flow).

## Decision
**Accepted.** See ADR-022.

## Date
2026-11-18

## References
- [ADR-022: Forgot Password Flow](../../Architecture/ADR/ADR-022-Forgot-Password-Flow)
- [ADR-012: Auth Session (HttpOnly Cookies)](../../Architecture/ADR/ADR-012-Auth-Session-HttpOnly)
- [ADR-003: Authentication Provider](../../Architecture/ADR/ADR-003-Authentication-Provider)
- [Supabase Auth documentation](https://supabase.com/docs/guides/auth)
