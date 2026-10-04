---
title: SP-03-Authentication-Provider
---
# Spike SP-03: Authentication Provider

## Objective
Determine whether the Qatu Marketplace backend should use Firebase Authentication or Supabase Auth as the external Identity and Access Management provider, based on project constraints, team experience, and integration with the selected database and backend language.

## Timebox
- Start: 2026-10-03 22:58
- End: 2026-10-03 23:02
- Duration: 5 minutes

## Participants
- Agustin Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## Context and Constraints
- Backend stack: JavaScript / Node.js with Express.js
- Database: PostgreSQL with JSONB columns
- Frontend: Vanilla JavaScript
- Project requirements: email and password login, social login, role-based access, user registration, seller approval workflow
- Alejandro Botina has prior experience with both providers and recommends Supabase

## Options Considered
1. Firebase Authentication
2. Supabase Auth

## Investigation and Findings

| Criterion | Firebase Authentication | Supabase Auth |
|---|---|---|
| Authentication methods | Email and password, OAuth providers including Google, Facebook, Twitter, GitHub and Apple, phone, anonymous, MFA with upgrade | Email and password, OAuth providers including Google, GitHub and Apple, magic link, OTP, phone, anonymous, MFA, passkeys |
| Authorization model | Security Rules defined separately from database schema; document-oriented; policies maintained externally | Row Level Security integrated directly in PostgreSQL; policies written in SQL and enforced at the database level |
| Session and token handling | Proprietary session management; integrates with Firebase ecosystem services | Standard JSON Web Tokens; every request includes user identifier and claims; tokens integrate natively with RLS |
| Database integration | Optimized for Firestore and NoSQL; PostgreSQL integration available through newer Data Connect with less maturity | Built on PostgreSQL; authentication data and application data reside in the same instance; foreign keys and triggers connect user records to application tables directly |
| Free tier limits | 50,000 monthly active users for email and OAuth; 10,000 phone authentications per month; usage-based billing beyond limits | 50,000 monthly active users included; infrastructure-based pricing with predictable tiered plans |
| Pricing model | Pay as you go with per-operation costs; billing can become difficult to forecast as usage grows | Fixed tiered pricing; costs based on resources allocated rather than individual operations |
| Vendor lock-in | Proprietary Google service; migration to another provider requires significant redevelopment and data export effort | Open source under Apache-2.0 license; self-hostable; data accessible through standard PostgreSQL tools including pg_dump |
| Team familiarity | One team member has worked with the platform; general learning curve for remaining members | One team member has worked with the platform and recommends it; able to provide mentorship to the rest of the team |
| Security standards | Implements OAuth 2.0 and OpenID Connect; MFA available with Identity Platform upgrade | Implements OAuth 2.1 with PKCE; JWT validation; custom access token hooks; aligns with PostgreSQL security model |

## Key Observations
Authorization integration represents the most significant architectural difference. Supabase Auth applies authorization through Row Level Security policies that execute directly within the database. This aligns naturally with a marketplace model where buyers access only their own orders, sellers manage only their own products, and administrators exercise elevated privileges. Firebase maintains authorization rules independently from the database, creating two separate policy systems that must be maintained and kept in sync manually.

Database alignment strengthens the case for Supabase Auth. With PostgreSQL selected as the primary database, Supabase provides a unified environment where authentication, authorization, and application data operate within the same infrastructure. This reduces integration complexity and eliminates potential consistency gaps between identity and application data.

Portability and educational value favor Supabase for an academic capstone project. The open source licensing and self-hosting capability allow full understanding of the implementation. Firebase is proprietary and tightly coupled to the Google ecosystem, which limits learning opportunities and increases switching costs should the project evolve beyond the course.

Pricing predictability matters for a fixed-duration project with limited resources. Supabase tiered pricing is straightforward to estimate and budget. Firebase usage-based billing introduces uncertainty around costs that scale with individual operations.

## Recommendation
Select Supabase Auth as the external Identity and Access Management provider.

This decision rests on the following factors:
- Native Row Level Security integration creates a unified authorization model consistent with PostgreSQL
- Standard JWT tokens integrate cleanly with the Express.js backend
- Authentication data and application data share the same database instance, simplifying joins and consistency
- Predictable pricing avoids unexpected charges
- Open source implementation supports learning and reduces vendor lock-in
- Team member experience provides an internal mentorship resource
- All required authentication flows including social login and email verification are fully supported

Firebase Authentication remains viable if the database selection changes or if deep mobile integration becomes a priority. Under the current stack and requirements, Supabase Auth provides stronger architectural consistency.

## Decision
**Confirmed: Supabase Auth selected**
- Approved: 2026-10-03
- Integration pattern: validate JWT in Express middleware; enforce Row Level Security for direct database access
- User linkage: reference auth.users table via foreign keys in application tables

## References
- ADR-003: Authentication Provider
- Supabase Auth documentation https://supabase.com/docs/guides/auth
- Firebase Authentication documentation https://firebase.google.com/docs/auth
- Bytebase Supabase versus Firebase Complete Comparison 2026
- Contra Collective Supabase Auth versus Firebase Auth 2026