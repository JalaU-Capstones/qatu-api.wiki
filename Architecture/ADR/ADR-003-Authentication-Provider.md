---
title: ADR-003-Authentication-Provider
---
# ADR-003: Authentication Provider

## Status
Proposed

## Date
October 3, 2026  

## Context
The Qatu Marketplace project requires an external Identity and Access Management (IAM) provider for user authentication and authorization. The project constraints allow Firebase or Supabase. The team's initial preference is Supabase, based on one member's prior experience and the team's preference for PostgreSQL as the primary database. A spike (SP-03) was conducted to evaluate both options against criteria including authentication methods, authorization model, database integration, pricing, vendor lock-in, and team familiarity.

## Decision
TBD. Based on the spike findings, Supabase Auth is the preliminary recommendation, pending team confirmation.

## Consequences

### If Supabase Auth is chosen:
- Native integration with PostgreSQL Row Level Security (RLS) provides a unified authorization model where policies are written in SQL and enforced at the database level.
- Standard JWT-based sessions integrate cleanly with a RESTful API backend in JavaScript/TypeScript.
- Predictable tiered pricing ($0 / $25 / $599) is easier to manage for a short, intensive project than usage-based billing.
- Open-source and self-hostable, reducing vendor lock-in and providing educational value.
- The team must learn Supabase Auth APIs and RLS policy syntax.
- User data is stored in a PostgreSQL schema, which can be connected to the application's own tables via triggers and foreign key references.
- The team member with Supabase experience can mentor others.

### If Firebase Authentication is chosen:
- Mature, battle-tested authentication with broad provider support and strong mobile integration.
- Generous free tier (50,000 MAU for email/OAuth, 10,000 phone auth per month).
- Tight integration with the Firebase ecosystem (Firestore, Cloud Functions, Hosting).
- Authorization uses Security Rules that are separate from the data model, creating two policy systems to maintain.
- NoSQL-first architecture (Firestore) does not align with the team's PostgreSQL preference.
- Proprietary and fully managed, with weaker long-term portability.
- Usage-based billing can become harder to predict as the application scales.

## Alternatives Considered
- Firebase Authentication
- Supabase Auth
- Other managed auth providers (Auth0, Clerk, AWS Cognito) were noted but not in scope due to project constraints.

## References
- Spike SP-03: Authentication Provider
- Supabase Auth documentation: https://supabase.com/docs/guides/auth
- Firebase Authentication documentation: https://firebase.google.com/docs/auth
- Bytebase: Supabase vs Firebase Complete Comparison 2026
- Contra Collective: Supabase Auth vs Firebase Auth 2026
- Gautam Khorana: Supabase Auth vs Firebase Auth 2026