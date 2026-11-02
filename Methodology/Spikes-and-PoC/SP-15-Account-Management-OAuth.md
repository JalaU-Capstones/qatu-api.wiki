---
title: SP-15-Account-Management-OAuth
---
# Spike SP-15: Account Management for OAuth and Email/Password

## Objective
Determine the strategy for managing user identities when the system supports both Email/Password and Google OAuth via Supabase Auth. Resolve whether Account Linking (one user, multiple login methods) is in scope, and how this impacts US-04 (Profile Management).

## Timebox
- Date: 2026-11-02
- Scope: Architecture decision and documentation; implementation is out of scope.

## Context
The system supports two authentication paths:
1. Email/Password via Supabase `signUp` and `signInWithPassword`.
2. Google OAuth via Supabase `signInWithOAuth` and the backend `/auth/oauth/exchange` endpoint.

Both paths create a row in `auth.users` for a new user and trigger `handle_new_user` to create a `profiles` row.

The identity question is what happens when someone registers with Email/Password and later signs in with Google using the same email address. Supabase Auth can automatically link identities when the email addresses match and are verified; otherwise the methods may not resolve to the same user.

## Options Considered

### Option 1: No Account Linking (MVP Default)
- A user is either a Password User or an OAuth User.
- Using the other method with the same email may fail or leave the user with a separate account, depending on provider configuration.
- **Pros:** Simplest; no extra implementation.
- **Cons:** Poor user experience if someone forgets which method they used; duplicate profiles can fragment user data.

### Option 2: Automatic Account Linking by Verified Email
- Rely on Supabase Auth to link identities when the email matches and is verified. Keep email confirmation enabled for password accounts.
- **Pros:** Better user experience; one Supabase user and profile can represent linked identities without a custom linking UI.
- **Cons:** Requires careful provider and email-verification configuration. Linking identities does not create a password credential for a Google-only user.

### Option 3: Manual Account Linking (Settings Page)
- A logged-in user visits `/profile/settings` and explicitly links a Google account.
- **Pros:** The user explicitly controls linking.
- **Cons:** Requires `linkIdentity`, UI for managing linked accounts, and handling conflicts such as an identity already linked to another user. Exceeds capstone scope.

## Investigation
- Supabase Auth stores identities under a user in `auth.users`; a linked identity uses the existing user's UUID rather than creating a second user.
- Automatic linking depends on a matching verified email. Email confirmation for password accounts must remain enabled so an unverified address cannot be treated as proof of identity.
- Automatic identity linking does not add a password credential to an OAuth-only account. A user who starts with Google and later wants password access must establish that credential through the supported password recovery flow.
- The profile trigger runs when a new `auth.users` row is inserted. Linking an identity to an existing user does not create another user row or profile.
- US-04 concerns editing profile data; linked-identity management is a separate authentication feature.

## Findings
- Automatic linking by verified email is the smallest MVP approach that avoids separate profiles for identities Supabase links.
- Email verification is a required condition of the decision; do not disable password email confirmation.
- US-04 should not include a Manage Linked Accounts interface.

## Recommendation
Adopt **Option 2 (Automatic Account Linking by Verified Email)**. Rely on Supabase Auth's native linking behavior only when the email is verified. Do not promise that Google sign-in creates a password credential; password access for a Google-first user requires password setup or recovery.

For US-04, limit Profile Management to editing the `profiles` table (name, bio, and avatar). Account linking remains a Supabase authentication configuration concern, not a frontend feature in the MVP.

## Decision
**Accepted.** See ADR-015.

## Date
2026-11-02

## References
- [ADR-015: Account Management and Identity Linking](../../Architecture/ADR/ADR-015-Account-Management)
- [ADR-013: OAuth Social Login](../../Architecture/ADR/ADR-013-OAuth-Social-Login)
- Supabase Auth — User Management: https://supabase.com/docs/guides/auth/managing-user-data
- Supabase Auth — Identity Linking: https://supabase.com/docs/guides/auth/auth-identity-linking
