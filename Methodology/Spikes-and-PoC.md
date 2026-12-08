---
title: Spikes-and-PoC
---
# Spikes and Proof of Concept (PoC)

## Purpose
Spikes are time-boxed investigations used to reduce uncertainty before making technical decisions. A spike answers a specific question, evaluates options, and produces a recommendation. A Proof of Concept (PoC) is a small implementation that demonstrates feasibility.

## When to Use
- When the team needs to choose between technologies (language, database, authentication provider, messaging system, architecture, testing framework, build tool).
- When the team needs to validate an approach before committing to it.

## Timebox
Each spike must have a defined timebox. For this project, typical timeboxes are between 1 and 4 hours, depending on complexity.

## Spike Template

```markdown
# Spike: [Title]

## Objective
What question are we trying to answer?

## Timebox
Start: YYYY-MM-DD HH:MM
End: YYYY-MM-DD HH:MM

## Participants
List of team members involved.

## Options Considered
- Option 1
- Option 2
- Option 3

## Investigation
What was researched, tested, or prototyped?

## Findings
What were the results? Include evidence such as links, code snippets, benchmarks, or screenshots.

## Recommendation
Which option is recommended and why?

## Decision
Final decision made by the team.

## Date
YYYY-MM-DD
```

## Planned Spikes

The following spikes are required by the project constraints:

| ID | Topic | Question |
|----|-------|----------|
| SP-01 | Backend Language | Should we use C# or JavaScript/TypeScript? |
| SP-02 | Database | Should we use PostgreSQL, MongoDB, or another database? |
| SP-03 | Authentication | Should we use Firebase or Supabase? |
| SP-04 | Messaging System | Should we use RabbitMQ, Kafka, Redis Pub/Sub, or another system? |
| SP-05 | Backend Architecture | Should we use Onion, Clean, Hexagonal, or another architecture? |
| SP-06 | Testing Framework | Which testing framework best fits the chosen backend and frontend stacks? |
| SP-07 | Build Tool | Which build tool should we use for the frontend (Vite, esbuild, webpack, etc.)? |
| SP-08 | CSS Framework | Which CSS framework should we use for the frontend? |
| SP-09 | Database ID Format | Which primary key format should we use (UUID v4, UUID v7, BIGINT, ULID)? |
| SP-10 | Image Storage | How should we store and serve product images and user avatars? |
| SP-11 | Session Persistence | How should we persist frontend sessions across reloads and restarts? |
| SP-12 | Auth Session Strategy | How should we migrate the auth session from localStorage to HttpOnly cookies while preserving Supabase Auth? |
| SP-13 | OAuth Social Login | How should Google OAuth via Supabase hand off to the HttpOnly cookie session? |
| SP-14 | Message Broker Reliability | How should RabbitMQ events be persisted, retried, deduplicated, and dead-lettered? |
| SP-15 | Account Management | How should we handle user identities when supporting both Email/Password and Google OAuth? |
| SP-16 | Containerization | How should we containerize the full stack (dev + prod) with multi-stage builds, secure networking, and GHCR publishing? |
| SP-17 | Seller Orders / Status | How should sellers see their order lines, transition shared order status, and notify buyers without breaking dual-role `/orders`? |
| [SP-18](Spikes-and-PoC/SP-18-Image-Delivery-URL-Strategy) | Image Delivery URL Strategy | How should image URLs hide Supabase internals while working in local development and production? |
| [SP-19](Spikes-and-PoC/SP-19-Supabase-Schema-Ownership) | Supabase Auth Schema Ownership | How should Supabase-managed schemas and the Sequelize-owned `public` schema be separated and bootstrapped? |
| [SP-20](Spikes-and-PoC/SP-20-Cache-Strategy) | Cache Strategy | Which responses may be cached safely without adding unnecessary operational complexity or weakening consistency? |
| [SP-21](Spikes-and-PoC/SP-21-Forgot-Password-Flow) | Forgot Password Flow | How should Supabase password recovery work with backend-managed HttpOnly sessions? |
| [SP-22](Spikes-and-PoC/SP-22-Admin-Reports-Frontend-Tooling) | Admin Reports Frontend Tooling | How should the Vanilla JS frontend present sales, users, and products reports accessibly without a heavy framework? |
| [SP-23](Spikes-and-PoC/SP-23-Api-Key-Authentication) | API Key Authentication | How should scoped machine credentials be issued, stored, rotated, revoked, and authorized? |
| [SP-24](Spikes-and-PoC/SP-24-Cloud-Deployment-With-Ansible) | Cloud Deployment with Ansible | How should Qatu containers be deployed repeatably to an authorized cloud VM and rolled back safely? |
| [SP-25](Spikes-and-PoC/SP-25-Environment-Variable-Management) | Environment Variable Management | How should environment variables and secrets be managed securely across local development, GitLab CI/CD, and Ansible server provisioning? |
| [SP-26](Spikes-and-PoC/SP-26-Deployment-Architecture) | Deployment Architecture | How should the reverse proxy topology, TLS certificates, edge networking, and path-based routing for SonarQube be structured? |
| [SP-27](Spikes-and-PoC/SP-27-Quality-Gates-And-Release-Versioning) | Quality Gates and Release Versioning | What Quality Gate conditions, coverage tooling, scanner CI pipeline, and release versioning should be adopted for the upcoming release? |
| [SP-28](Spikes-and-PoC/SP-28-Ansible-Deployment-Strategy) | Ansible Deployment Strategy | What concrete Ansible role structure, secret flow, certificate delivery, idempotency guarantees, and rollback procedures should govern VM deployment? |
| [SP-29](Spikes-and-PoC/SP-29-Time-Zone-Handling) | Time Zone Handling | How should timestamps remain canonical in UTC while being presented consistently for user locales and time zones? |
| [SP-30](Spikes-and-PoC/SP-30-Audit-Logging) | Audit Logging | How should security- and state-sensitive events be recorded safely across durable database and operational file sinks? |
| [SP-31](Spikes-and-PoC/SP-31-Production-Readiness-Gap-Analysis) | Production Readiness Gap Analysis | Which production and dual-CI gaps must be closed before production deployment? |
| [SP-32](Spikes-and-PoC/SP-32-Frontend-Build-Time-Configuration) | Frontend Build-Time Configuration & Security | How should environment-specific public frontend configuration be supplied at runtime for one immutable image? |
| [SP-33](Spikes-and-PoC/SP-33-Acceptance-Testing-Strategy) | Acceptance Testing Strategy | How do we automate the 6-endpoint acceptance tests in CI? |
| [SP-34](Spikes-and-PoC/SP-34-Blue-Green-Deployment-Automation) | Blue/Green Deployment Automation | How should API and frontend slots, traffic switching, and rollback be automated? |
| [SP-35](Spikes-and-PoC/SP-35-Password-Recovery-Deployment) | Password Recovery Deployment | How should environment-specific callbacks and Supabase/SMTP configuration be verified? |

## PoC Guidelines
- A PoC must be minimal and focused on demonstrating feasibility.
- Code from a PoC is not production code and must not be merged into main branches.
- Findings from a PoC must be documented in the corresponding spike page.

## Storage
All spike and PoC documentation must be stored in the Wiki under `Methodology/Spikes-and-PoC` or in the `Artifacts` section, linked from the relevant ADR.