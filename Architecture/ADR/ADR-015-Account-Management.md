---
title: ADR-015-Account-Management
---
# ADR-015: Account Management and Identity Linking

## Status
Accepted

## Date
2026-11-02

## Context
The platform supports both Email/Password and Google OAuth via Supabase Auth. We need to define what happens when a user tries to use both methods with the same email address, and what the scope of US-04 (Profile Management) is.

## Decision
**We adopt Supabase's automatic identity linking for matching verified email addresses and exclude manual account linking from the MVP.**

1. **Identity Source of Truth:** `auth.users` in Supabase is the single source of truth. A user has one `id` (UUID) regardless of how many identities are linked to that user.
2. **Automatic Linking:** Supabase Auth may link a Google identity to an existing user when the email addresses match and are verified. Email confirmation for password accounts must remain enabled. An OAuth-only account does not gain a password credential merely because someone attempts password sign-in; password access must be established through the supported password setup or recovery flow.
3. **No Duplicate Profiles for Linked Identities:** `handle_new_user` creates a profile when a new row is inserted into `auth.users`. A linked identity uses the existing user ID, so it shares that user's `profiles` row.
4. **Scope of US-04:** Profile Management (`PATCH /v1/profiles/me`) will only update the `profiles` table (bio, full name, and avatar). It will not include UI for linking or unlinking Google accounts.

## Consequences
### Positive
- No custom account-linking implementation is required.
- A user whose verified email identities are linked can use those identities with one profile.
- Profile data remains unified under one user ID.

### Negative
- If a user signs up with a typo in their email, recovery may be difficult.
- A Google-first user who wants password login must set up a password separately.
- There is no explicit Manage Connections UI in the profile page; this is acceptable for the MVP.

## Alternatives Considered
- **Manual Linking UI:** Rejected. Requires implementing `linkIdentity`, building a settings page, and handling edge cases (for example, a Google account already linked to another user). Too complex for the capstone scope.
- **Isolated Identities (No Linking):** Rejected. This creates a poor user experience and can fragment profile data when users choose different sign-in methods.

## References
- [SP-15: Account Management for OAuth and Email/Password](../../Methodology/Spikes-and-PoC/SP-15-Account-Management-OAuth)
- [ADR-013: OAuth Social Login](ADR-013-OAuth-Social-Login)
- Supabase Auth — User Management: https://supabase.com/docs/guides/auth/managing-user-data
- Supabase Auth — Identity Linking: https://supabase.com/docs/guides/auth/auth-identity-linking
