---
title: SP-03-Authentication-Provider
---
# Spike SP-03: Authentication Provider

## Objective
Determine whether the Qatu Marketplace backend should use Firebase Authentication or Supabase Auth as the external Identity and Access Management (IAM) provider, based on project constraints, team experience, and integration with the chosen database and backend language.

## Timebox
Start: 22:58  
End: 23:02  
Duration: 5 Minutes  

## Participants
- Agustin Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## Options Considered
1. Firebase Authentication (Google)
2. Supabase Auth (open-source, built on GoTrue and PostgreSQL)

## Investigation
The project constraints allow Firebase or Supabase. One team member (Alejandro) has prior experience with both and recommends Supabase. The following criteria were used for comparison:

- Authentication methods supported (email/password, OAuth, magic link, phone, MFA, passkeys)
- Authorization model and integration with the chosen database (PostgreSQL)
- Session management and token handling
- Pricing and free tier
- Vendor lock-in and portability
- Integration with the chosen backend language (JavaScript/TypeScript)
- Team familiarity and learning curve
- Security features and standards compliance

## Findings

| Criterion | Firebase Authentication | Supabase Auth |
|-----------|------------------------|---------------|
| Authentication methods | Email/password, OAuth (Google, Facebook, Twitter, GitHub, Apple), phone, anonymous, MFA, passkeys[reference:0] | Email/password, OAuth (Google, GitHub, Apple), magic link, OTP, phone, anonymous, MFA, passkeys[reference:1][reference:2] |
| Authorization model | Security Rules (external, document-oriented). Authorization logic is separate from the database schema. | Row Level Security (RLS) integrated directly into PostgreSQL. Policies are written in SQL and enforced at the database level.[reference:3] |
| Session/token model | Proprietary session management. Integrates with Firestore and Google Cloud services. | Standard signed JWTs. Every request carries a token with user ID and role. Tokens integrate natively with RLS.[reference:4] |
| Database integration | NoSQL-first (Firestore, Realtime Database). Firebase Data Connect (PostgreSQL) is newer and less mature.[reference:5] | Built on PostgreSQL. Auth, storage, and real-time all read from and enforce policies in the same Postgres database.[reference:6] |
| Pricing (free tier) | Free tier: 50,000 MAU for email/OAuth, 10,000 phone auth per month. Usage-based billing beyond free tier.[reference:7] | Free tier: 50,000 MAU. Pro plan starts at $25/month with unlimited MAU (infrastructure-based billing).[reference:8] |
| Pricing model | Usage-based pay-as-you-go (Blaze) on top of Spark free tier. Costs can become harder to predict due to per-operation billing.[reference:9] | Predictable tiered pricing ($0 / $25 / $599 / custom). Infrastructure-based, easier to reason about at the project level.[reference:10] |
| Vendor lock-in | Proprietary, fully-managed Google ecosystem. Moving away requires significant migration effort.[reference:11] | Open-source (Apache-2.0), built on GoTrue. Self-hostable. Data portability via pg_dump.[reference:12][reference:13] |
| Team familiarity | One member has experience. Team has basic JavaScript knowledge. | One member has experience and recommends it. Team has basic JavaScript knowledge. |
| Security | Industry standards (OAuth 2.0, OpenID Connect). MFA available with Identity Platform upgrade.[reference:14] | JWT-based, integrates with Postgres RLS. OAuth 2.1 authorization code flow with PKCE. Custom access token hooks.[reference:15] |

### Key Observations

**Authorization integration:** The most significant difference is how each provider handles authorization. Supabase Auth integrates natively with PostgreSQL Row Level Security (RLS), meaning authorization policies are written in SQL and enforced at the database level. This is a natural fit for a marketplace where buyers should only see their own orders, sellers should only manage their own products, and administrators need elevated access.[reference:16]

Firebase uses Security Rules that are defined separately from the data model and are document-oriented. While powerful, this creates two policy systems (auth rules and database rules) that must be kept in sync manually.

**Database alignment:** The team's initial preference for PostgreSQL (see SP-02) strongly aligns with Supabase Auth. If the team chooses PostgreSQL, Supabase Auth provides a unified stack where authentication, authorization, and data access all operate within the same Postgres instance. This reduces complexity and the risk of authorization gaps.[reference:17]

**Pricing predictability:** Supabase offers a predictable tiered pricing model ($0 / $25 / $599) that is easier to reason about for a project of this scope. Firebase's usage-based billing can become harder to predict as the application scales, particularly with per-operation costs for reads, writes, and invocations.[reference:18]

**Portability:** Supabase is open-source and self-hostable. Firebase is proprietary and fully managed. For a capstone project where the team is learning, the ability to understand and potentially self-host the auth layer is an educational advantage. It also reduces the risk of vendor lock-in if the project evolves beyond the course.[reference:19][reference:20]

## Recommendation
Supabase Auth is recommended as the external IAM provider for Qatu Marketplace. This recommendation is based on the following:

- Native integration with PostgreSQL RLS, which aligns with the team's database preference and provides a unified authorization model.
- Standard JWT-based sessions that integrate cleanly with a RESTful API backend in JavaScript/TypeScript.
- Predictable, tiered pricing that is easier to manage for a short, intensive project.
- Open-source and self-hostable, providing educational value and reducing vendor lock-in.
- Team member Alejandro has prior experience and can mentor the rest of the team.

Firebase Authentication remains a viable alternative if the team later decides on a NoSQL database (Firestore) or requires deep mobile platform integration. However, given the project's focus on a relational marketplace domain and the team's PostgreSQL preference, Supabase Auth is the stronger architectural fit.

This recommendation is preliminary and must be confirmed by the team during the spike session.

## Decision
TBD

## Date
TBD

## References
- ADR-003: Authentication Provider
- Supabase Auth documentation: https://supabase.com/docs/guides/auth
- Firebase Authentication documentation: https://firebase.google.com/docs/auth
- Bytebase: Supabase vs Firebase Complete Comparison 2026
- Contra Collective: Supabase Auth vs Firebase Auth 2026