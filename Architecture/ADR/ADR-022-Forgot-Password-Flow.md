---
title: ADR-022-Forgot-Password-Flow
---
# ADR-022: Forgot Password Flow

## Status
Accepted

## Date
2026-11-18

## Context
Supabase Auth owns Qatu passwords and recovery credentials. ADR-012 establishes backend-managed HttpOnly access/refresh cookies and CSRF protection. A browser-owned recovery session or custom reset-token store would create a second auth path and weaken that boundary.

## Decision
Adopt a **backend-mediated Supabase Auth recovery flow**:

1. The recovery request uses Supabase Auth and returns the same generic success response whether or not the submitted email exists.
2. Configure recovery links to an exact allowlisted Qatu callback. The callback accepts only the expected recovery exchange and must not trust an arbitrary redirect destination.
3. Verify/exchange the one-time, expiring Supabase recovery credential server-side. Never persist it in local/session storage, include it in application logs, or expose it to unrelated analytics.
4. After successful verification, establish the standard backend-managed HttpOnly session. Provide a recovery-specific password update that does not require the old password, validates the new password, requires the ADR-012 CSRF token, and invalidates or rotates the recovery session after completion.
5. Keep the authenticated password-change flow separate. Reject expired, replayed, malformed, or invalid recovery credentials without revealing account existence.

Implementation must confirm the selected Supabase Auth SDK/API flow, redirect allowlist, expiry behavior, and single-use behavior through tests before release. This ADR does not authorize the frontend to retain Supabase session tokens.

This decision is based on [SP-21: Forgot Password Flow](../../Methodology/Spikes-and-PoC/SP-21-Forgot-Password-Flow) and complements [ADR-012: Auth Session (HttpOnly Cookies)](ADR-012-Auth-Session-HttpOnly).

## Consequences

### Positive
- Supabase remains the authority for passwords and recovery credentials.
- Recovery returns to the existing HttpOnly-cookie session model.
- Generic responses reduce email-account enumeration.
- One-time and expiring recovery credentials limit replay exposure.

### Negative
- Requires backend callback/exchange and a recovery-specific password update path.
- Provider redirect configuration, email delivery, expiry handling, and browser-flow tests become release requirements.
- A recovery session and normal authenticated session need distinct state handling until the password update completes.

## Alternatives Considered
- **Frontend Supabase SDK owns recovery/session:** rejected because it can introduce a browser-managed session outside ADR-012.
- **Custom reset tokens:** rejected because it duplicates identity-provider credential lifecycle and security controls.
- **Reuse ordinary password change:** rejected because a user who forgot the password cannot provide the current password.

## References
- [SP-21: Forgot Password Flow](../../Methodology/Spikes-and-PoC/SP-21-Forgot-Password-Flow)
- [ADR-012: Auth Session (HttpOnly Cookies)](ADR-012-Auth-Session-HttpOnly)
- [ADR-003: Authentication Provider](ADR-003-Authentication-Provider)
- [Supabase Auth documentation](https://supabase.com/docs/guides/auth)
