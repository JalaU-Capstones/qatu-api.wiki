---
title: ADR-036-Lab-7-Blue-Green-Deployment
---
# ADR-036: Lab 7 Blue/Green Deployment

## Status
Accepted

## Date
2026-12-08

## Context
Lab Week 7 requires automated Development deployment with Recreate and production deployment with Blue/Green switching for both API and frontend. ADR-033 and ADR-034 currently guarantee immutable LTS promotion and prior-LTS rollback, but do not implement an explicit pair of Blue/Green service slots or production traffic switch.

## Decision

1. **Development Recreate:** on an approved DEV deployment, stop and replace the existing API and client containers from the declared DEV or `latest` artifact, wait for health checks, run acceptance checks, and fail the pipeline on any failed check.
2. **Production Blue/Green:** maintain inactive and active deployment labels for both API and client. The inactive slot downloads the exact `LTS-X.Y.Z` artifact for both components, runs migrations and smoke checks, and becomes Green only after all checks pass.
3. **Traffic switch:** use host-port/L4 routing or a team-managed proxy switch so requests move to the validated Green slot atomically. The former active slot becomes Blue and remains stopped or idle for a bounded rollback window.
4. **Rollback:** reroute traffic to the last known-good Green/Blue slot and restore the previous LTS tags or labels. Database rollback is not automatic; migrations must be backward-compatible or require a separately documented data rollback.
5. **Automation:** GitLab CI is the delivery evidence for Lab 7. GitHub Actions must expose equivalent manual validation if GitLab is unavailable.
6. **API slot names:** production containers are named `qatu-api-blue` and `qatu-api-green`.
7. **State persistence:** `/opt/qatu/api/blue-green-state/active-slot` is authoritative for the active slot. `previous-slot`, `active-release.json`, `previous-release.json`, and `candidate-release.json` retain rollback state.
8. **Gated traffic switch:** the candidate may not receive traffic until Docker health and in-container `/health` readiness pass. `qatu-lb` is updated only after validation.
9. **Atomic Nginx reload:** Ansible renders the upstream configuration, runs `nginx -t`, then runs `nginx -s reload`. A failed test or reload aborts the deployment; a candidate failure never changes active state.

## Consequences

### Positive
- Adds demonstrable zero-downtime traffic switching and fast operational rollback.
- Separates release artifact promotion from environment deployment.
- Gives the live demo a clear active/inactive state to explain.

### Negative
- Requires slot-aware Compose labels, proxy/routing configuration, and additional smoke-test automation.
- Dual-slot API instances may both access migrations or shared Supabase state, so migration safety remains mandatory.
- Rollback is fast only for an application-compatible migration and artifact.

## Alternatives Considered

**Recreate in Production:** rejected because it does not meet the Lab 7 Blue/Green requirement.

**Rolling update:** rejected because Docker Compose and the L4 topology do not provide a sufficient traffic-switch checkpoint.

**Application feature flags:** rejected as insufficient for infrastructure-level Blue/Green evidence.

## References
- [ADR-033: CD Pipeline and LTS Tagging](ADR-033-CD-Pipeline-And-LTS-Tagging)
- [ADR-034: Production Deployment](ADR-034-Production-Deployment)
- [SP-34: Blue/Green Deployment Automation](../../Methodology/Spikes-and-PoC/SP-34-Blue-Green-Deployment-Automation)
- Laboratory Week 7 Continuous Deployment Submission
