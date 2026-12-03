---
title: SP-33-Acceptance-Testing-Strategy
---
# Spike SP-33: Acceptance Testing Strategy

## Objective
Define a reliable, automated acceptance testing strategy to validate the Qatu API after deployment to the Dev environment, fulfilling the Week 6 CD requirements.

## Timebox
- Duration: 1 hour
- Date: 2026-12-02

## Participants
- Not recorded (documentation-only review).

## Context
ADR-033 requires the deployed API to be checked with `curl` against at least six endpoints before its image is promoted to LTS. Containers may take time to start, and database migrations must finish before the API can serve requests. This spike defines the endpoint checks and retry behavior for both GitHub Actions and GitLab CI.

## Options Considered

### Option A — Manual endpoint checks
Run the checks manually after deployment.
- **Pros:** No CI scripting is required.
- **Cons:** Results are inconsistent, difficult to reproduce, and cannot reliably gate LTS promotion.

### Option B — Shared acceptance script (Recommended)
Create one shell script in the `qatu-api` repository and invoke it from both CI platforms after Dev deployment.
- **Pros:** Both pipelines use the same endpoint list, retry behavior, and pass/fail criteria.
- **Cons:** The script must be maintained when the API contract changes.

## Investigation

### Endpoint Selection
The checks cover health, database reads, not-found handling, request validation, and authentication without requiring seed data or authentication tokens:

1. `GET /health` — Expected: `200 OK` (validates routing and that the container is up).
2. `GET /v1/products` — Expected: `200 OK` (validates database connectivity and the ORM).
3. `GET /v1/categories` — Expected: `200 OK` (validates database reads).
4. `GET /v1/products/00000000-0000-0000-0000-000000000000` — Expected: `404 Not Found` (validates not-found handling).
5. `POST /v1/auth/login` with an empty JSON body — Expected: `400 Bad Request` (validates request-body validation).
6. `GET /v1/auth/me` without a session — Expected: `401 Unauthorized` (validates authentication middleware).

The health endpoint is currently mounted at `/health`, outside the `/v1` route prefix. The login route validates the request body and returns `400` when required fields are missing.

### Retry Logic
The script will:
- Try each endpoint up to 10 times, waiting 10 seconds between attempts.
- Compare each response with that endpoint's expected status.
- Retry transient `502` and `503` responses during startup; fail immediately on other `5xx` responses.
- Fail if any endpoint does not return its expected status within the retry limit.
- Succeed only when all six endpoint checks pass.

## Findings
The selected checks use public or intentionally unauthenticated routes and do not depend on complex seed data. The API health route is `/health`; the other routes use the `/v1` prefix. Login-body validation currently returns `400`, so the test can assert one exact status instead of accepting multiple codes.

## Recommendation
Create `scripts/acceptance-test.sh` in the `qatu-api` repository. The script will accept a base URL as an argument (for example, `https://<DEV_API_URL>`) and check the six endpoints above. Both CI pipelines will invoke it after the Dev deployment step.

## Decision
Adopt the six endpoint checks and retry behavior described in this spike. Update the endpoint list whenever the API contract changes, and require every check to pass before promoting the tested image to LTS.

## Date
2026-12-02

## References
- [ADR-033: CD Pipeline and LTS Tagging](../../Architecture/ADR/ADR-033-CD-Pipeline-And-LTS-Tagging)
- [GitLab Issue #14](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/issues/14)
