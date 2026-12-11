---
title: SP-34-Blue-Green-Deployment-Automation
---
# Spike SP-34: Blue/Green Deployment Automation

## Objective
Determine an implementable Blue/Green deployment contract for API and frontend that satisfies Laboratory Week 7 while preserving LTS and rollback guarantees.

## Timebox
- Duration: 2 hours
- Date: 2026-12-08

## Participants
- DevOps team; implementation owner to be assigned by issue.

## Context
The existing Ansible roles pull and start one container per API and client. No explicit inactive slot or traffic switch is defined. The production VM uses L4 university gateway routing, while Docker Compose owns container state.

## Options Considered

### Option A - Compose slots plus nginx/L4 switch
Run active and inactive containers with distinct Compose labels or container names, switch traffic by updating proxy upstreams or host routes, and keep the former Green for rollback.

### Option B - Docker ports plus manual container rename
Reuse one container name and replace it, but require naming/tag metadata to represent Blue/Green.

### Option C - Rolling Compose update
Use `docker compose up -d --force-recreate` with health checks.

## Recommendation
Use two explicit slots and a controlled traffic switch. Recreate is acceptable only in Development. Rolling or recreate-only behavior is insufficient for the production Lab 7 Blue/Green rubric.

## Decision
Use explicit Docker API slots (`qatu-api-blue` and `qatu-api-green`) behind
`qatu-lb`. Persist the active slot and release metadata under
`/opt/qatu/api/blue-green-state`. Deploy only to the inactive slot, wait for
Docker health and in-container `/health`, retain the old slot/release, then
render the LB upstream, run `nginx -t`, and execute `nginx -s reload`.

GitLab CI and GitHub Actions must use the same sequence:
compile/build/test/coverage/SonarQube -> migrate -> acceptance -> promote ->
production Blue/Green deploy. Release and image publication remain tag-only;
there is no manual publication trigger. The same git SHA is pushed to both
remotes and verified before release promotion.

A failed candidate leaves the prior active slot and LB unchanged. A
rollback playbook selects `previous-slot`, restores `previous-release.json`,
validates the prior container, and performs the same LB reload procedure.

## References
- [ADR-033](../../Architecture/ADR/ADR-033-CD-Pipeline-And-LTS-Tagging)
- [ADR-034](../../Architecture/ADR/ADR-034-Production-Deployment)
- [ADR-036](../../Architecture/ADR/ADR-036-Lab-7-Blue-Green-Deployment)
