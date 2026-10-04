---
title: ADR-003-Authentication-Provider
---
# ADR-003: Authentication Provider

## Status
**Accepted**
## Date
2026-10-03

## Context
The Qatu Marketplace project requires an external Identity and Access Management provider to handle user registration, authentication, session management, and authorization. The project permits either Firebase Authentication or Supabase Auth. The team has selected PostgreSQL as the primary database and JavaScript with Node.js and Express.js as the backend language stack. One team member has prior experience with both providers and recommends Supabase Auth.

Requirements include email and password authentication, social login, role differentiation, seller registration and approval workflow, and protected data access. The project spans approximately seven one-week sprints concluding in November 2026.

## Decision
**Use Supabase Auth as the authentication and authorization provider.**

### Rationale
| Factor | Justification |
|---|---|
| Database alignment | Supabase Auth runs on PostgreSQL. Authentication data and application data reside in the same database instance. This allows direct foreign key relationships between user identities and application records without synchronization complexity. |
| Authorization model | Row Level Security policies enforce access control at the database level using SQL. This creates a single consistent authorization layer rather than separate rules for authentication and data. |
| Token standard | Supabase issues standard JSON Web Tokens. These tokens are verified in the Express.js backend using standard libraries and do not require proprietary SDKs. |
| Data portability | User data resides in standard PostgreSQL tables. Export, backup, and migration use familiar tools. The implementation is open source and may be self-hosted if necessary. |
| Mentorship availability | A team member already has working knowledge of Supabase Auth and can guide implementation and onboarding. |
| Feature completeness | All required capabilities including email verification, OAuth provider integration, session management, and multi-factor authentication are available without additional paid upgrades. |
| Pricing clarity | Tiered pricing structure is predictable and easy to budget for the project duration. |

## Consequences

### Positive
- Single database instance hosts authentication data, application data, and authorization policies, reducing operational complexity
- Row Level Security ensures consistent access control whether data is accessed through the Express API or directly via database tools
- Standard JWTs simplify integration with middleware, custom authorization logic, and future service expansion
- Foreign keys link authenticated users directly to profiles, orders, products, and other domain entities
- Learning experience extends to understanding the full authentication stack
- No vendor lock-in; data and implementation remain portable

### Tradeoffs and Mitigations
| Challenge | Mitigation |
|---|---|
| Team must learn Row Level Security syntax and policy design | Follow official Supabase guides; implement policies incrementally; review together in code reviews |
| Supabase specific authentication patterns differ from generic implementations | Use the standard supabase-js client in the frontend and verify tokens independently in the backend for maximum control |
| OAuth provider configuration requires careful setup | Document redirect URLs and application credentials; maintain environment variable separation for development and production |
| User management through Supabase dashboard may overlap with application user management | Define clear boundaries: authentication and session state in Supabase; extended profile and business logic in application tables |

### Alternatives Rejected
| Alternative | Reason |
|---|---|
| Firebase Authentication | Authorization model is designed for NoSQL databases; policy system operates independently from PostgreSQL; proprietary platform increases lock-in risk; pricing is usage-based and less predictable |
| Auth0, Clerk, AWS Cognito | Excluded by project constraints; focus remains on the two specified options |

## Implementation Notes
- Create a Supabase project and configure PostgreSQL connection details in environment variables
- Establish foreign key relationships from application user tables to auth.users
- Implement middleware in Express.js to validate JWT tokens on protected routes
- Define Row Level Security policies for orders, products, and seller resources to enforce ownership and visibility rules
- Configure OAuth providers including Google as specified in requirements
- Implement seller approval workflow: new users register normally; an administrator updates a role flag in the database to grant seller privileges
- Store environment variables including project URL and public keys securely; do not commit credentials to version control

## Team
- Agustin Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## References
- Spike SP-03: Authentication Provider
- Supabase Auth documentation https://supabase.com/docs/guides/auth
- Firebase Authentication documentation https://firebase.google.com/docs/auth
- SD4 Course Materials Qatu Marketplace Definition
- GitLab Repository https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api