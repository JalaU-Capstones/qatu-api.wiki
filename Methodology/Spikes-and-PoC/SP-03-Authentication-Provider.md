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
| Authentication methods | Email/password, OAuth (Google, Facebook, Twitter, GitHub, Apple), phone, anonymous, MFA, passkeys | Email/password, OAuth (Google, GitHub, Apple), magic link, OTP, phone, anonymous, MFA, passkeys |
| Authorization model | Security Rules (external, document-oriented). Authorization logic is separate from the database schema. | Row Level Security (RLS) integrated directly into PostgreSQL. Policies are written in SQL and enforced at the database level. |
| Session/token model | Proprietary session management. Integrates with Firestore and Google Cloud services. | Standard signed JWTs. Every request carries a token with user ID and role. Tokens integrate natively with RLS. |
| Database integration | NoSQL-first (Firestore, Realtime Database). Firebase Data Connect (PostgreSQL) is newer and less mature.[reference:5] | Built on PostgreSQL. Auth, storage, and real-time all read from and enforce policies in the same Postgres database. |
| Pricing (free tier) | Free tier: 50,000 MAU for email/OAuth, 10,000 phone auth per month. Usage-based billing beyond free tier. | Free tier: 50,000 MAU. Pro plan starts at $25/month with unlimited MAU (infrastructure-based billing). |
| Pricing model | Usage-based pay-as-you-go (Blaze) on top of Spark free tier. Costs can become harder to predict due to per-operation billing. | Predictable tiered pricing ($0 / $25 / $599 / custom). Infrastructure-based, easier to reason about at the project level. |
| Vendor lock-in | Proprietary, fully-managed Google ecosystem. Moving away requires significant migration effort. | Open-source (Apache-2.0), built on GoTrue. Self-hostable. Data portability via pg_dump. |
| Team familiarity | One member has experience. Team has basic JavaScript knowledge. | One member has experience and recommends it. Team has basic JavaScript knowledge. |
| Security | Industry standards (OAuth 2.0, OpenID Connect). MFA available with Identity Platform upgrade. | JWT-based, integrates with Postgres RLS. OAuth 2.1 authorization code flow with PKCE. Custom access token hooks. |

### Key Observations

**Authorization integration:** The most significant difference is how each provider handles authorization. Supabase Auth integrates natively with PostgreSQL Row Level Security (RLS), meaning authorization policies are written in SQL and enforced at the database level. This is a natural fit for a marketplace where buyers should only see their own orders, sellers should only manage their own products, and administrators need elevated access.

Firebase uses Security Rules that are defined separately from the data model and are document-oriented. While powerful, this creates two policy systems (auth rules and database rules) that must be kept in sync manually.

**Database alignment:** The team's initial preference for PostgreSQL (see SP-02) strongly aligns with Supabase Auth. If the team chooses PostgreSQL, Supabase Auth provides a unified stack where authentication, authorization, and data access all operate within the same Postgres instance. This reduces complexity and the risk of authorization gaps.

**Pricing predictability:** Supabase offers a predictable tiered pricing model ($0 / $25 / $599) that is easier to reason about for a project of this scope. Firebase's usage-based billing can become harder to predict as the application scales, particularly with per-operation costs for reads, writes, and invocations.

**Portability:** Supabase is open-source and self-hostable. Firebase is proprietary and fully managed. For a capstone project where the team is learning, the ability to understand and potentially self-host the auth layer is an educational advantage. It also reduces the risk of vendor lock-in if the project evolves beyond the course.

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
October 3, 2026  

## References
- ADR-003: Authentication Provider
- Supabase Auth documentation: https://supabase.com/docs/guides/auth
- Firebase Authentication documentation: https://firebase.google.com/docs/auth
- Bytebase: Supabase vs Firebase Complete Comparison 2026
- Contra Collective: Supabase Auth vs Firebase Auth 2026