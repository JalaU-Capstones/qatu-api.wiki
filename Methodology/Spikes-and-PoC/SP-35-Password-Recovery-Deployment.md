---
title: SP-35-Password-Recovery-Deployment
---
# Spike SP-35: Password Recovery Deployment

## Objective
Verify environment-specific Password Recovery callback routing, Supabase project allowlists, SMTP constraints, and reverse-proxy behavior for the upcoming live demo.

## Timebox
- Duration: 2 hours
- Date: 2026-12-08

## Participants
- Backend, frontend, and DevOps owners.

## Context
ADR-022 defines the secure backend-mediated recovery flow. ADR-027 defines L4 subdomain routing, ADR-034 defines separate Supabase projects, and ADR-035 defines runtime frontend configuration. Deployment must keep the callback exact and environment-specific.

## Findings

- Recovery callback URL must be derived from `FRONTEND_URL`, not the API URL or a user-supplied redirect.
- The Supabase project allowlist must be configured independently for Dev and Production.
- `window.APP_CONFIG` must not contain the Supabase service-role key or SMTP credentials.
- The SPA must have a recovery route and the API must verify and exchange one-time credentials server-side.
- Production email delivery depends on project SMTP configuration and sender allowlisting; provider delivery failure must be distinguishable from application success.

## Decision
Add password recovery smoke tests to the acceptance and demo checklist. No recovery credential or generated email link may be logged or exported.

## References
- [ADR-022](../../Architecture/ADR/ADR-022-Forgot-Password-Flow)
- [ADR-027](../../Architecture/ADR/ADR-027-Deployment-Architecture)
- [ADR-034](../../Architecture/ADR/ADR-034-Production-Deployment)
- [ADR-035](../../Architecture/ADR/ADR-035-Frontend-Runtime-Configuration)
