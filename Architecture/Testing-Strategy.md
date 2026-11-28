---
title: Testing-Strategy
---
# Testing Strategy

## Purpose
This document defines the approach for verifying and validating the Qatu Marketplace system. It covers the types of tests to be performed, the levels of testing, the tools to be used, and how testing integrates with the development workflow.

## Scope
This strategy applies to both the backend API and the frontend client. It covers functional and non-functional testing.

## Testing Levels

### Unit Testing
- Focus: Individual functions, methods, or classes in isolation.
- Goal: Verify that each small piece of code works as expected.
- Pattern: Arrange, Act, Assert (AAA).
- Tools: Vitest (backend), Jasmine (frontend).
- When: During development, after refactoring, as part of continuous integration, and before deployment to production.
- Guidance: Can be used to drive development following Test-Driven Development (TDD).

### Integration Testing
- Focus: Interaction between different components or modules.
- Goal: Verify that components communicate correctly, data flows properly, and interfaces are interoperable.
- Approaches: Big Bang, Top-Down, Bottom-Up, Hybrid.
- Tools: Vitest + Supertest + Testcontainers (backend), Playwright (optional for frontend E2E).
- When: After unit tests, during continuous integration, and before releases.
- Infrastructure: Testcontainers spins up real PostgreSQL and RabbitMQ instances in Docker for isolated, deterministic integration tests.

### Performance Testing
- Focus: Evaluating the speed, responsiveness, and stability of the API under various conditions.
- Types:
  - **Load testing (`performance/load.js`):** Evaluates sustained normal traffic (15 VUs) against public read endpoints (`GET /v1/categories`, `GET /v1/products`).
  - **Stress testing (`performance/stress.js`):** Gradually ramps up concurrent load (20 → 50 → 100 → 150 VUs) to identify saturation points and bottlenecks.
  - **Spike testing (`performance/spike.js`):** Simulates a sudden traffic surge (5 → 120 VUs) and subsequent recovery.
  - Endurance (soak) and Volume testing (as needed prior to major scaling).
- Tools: k6.
- SLA & Failure Thresholds (`performance/config.js`):
  - **Response Time:** `p(95) < 500ms` (the test automatically fails if `p95` exceeds `500ms`).
  - **Error Rate:** `< 1%` (`http_req_failed rate<0.01`) under normal load; `< 5%` under stress/spike conditions.
- Execution:
  - Scripts are located in `api/performance/`.
  - Run manually against staging/dev via `BASE_URL=<target_url> k6 run performance/load.js` (and `stress.js` / `spike.js`) or on a scheduled CI pipeline before releases.

## Testing Types

### Functional Testing
- Verifies that the system behaves according to requirements.
- Includes testing of business logic, data formats, responses, and error handling.
- Covers API endpoints, user flows, and role-based access.

### Security Testing
- Aligns with OWASP API Security Top 10 recommendations.
- Areas to test:
  - Broken Object Level Authorization (BOLA)
  - Broken Authentication
  - Excessive Data Exposure
  - Lack of Resources and Rate Limiting
  - Broken Function Level Authorization
  - Mass Assignment
  - Security Misconfiguration
  - Injection
  - Improper Assets Management
  - Insufficient Logging and Monitoring
- Tools: Manual testing, OWASP ZAP (if time permits), `pnpm audit` in CI, SonarQube static security analysis.
- Must be integrated into the development lifecycle from planning to deployment.

### Non-Functional Testing
- Performance (k6)
- Availability (manual checks, healthchecks, monitoring)
- Responsiveness (frontend on different screen sizes, manual and automated)
- Usability (basic checks)

## Test Pyramid

The team follows the test pyramid:
- **Unit tests (70%):** Fast, isolated, run on every commit.
- **Integration tests (20%):** Test interactions between components, run on merge requests.
- **End-to-end tests (10%):** Test critical user journeys, run before releases.

## Tools

| Layer | Tool | Purpose |
|-------|------|---------|
| Backend unit and integration | Vitest + Supertest | Run unit and integration tests for Express.js API |
| Frontend unit and spec | Jasmine + Puppeteer | Run unit and spec tests in headless Chromium for Vanilla JS frontend |
| Code coverage & static analysis | Vitest V8 / `nyc` + `vite-plugin-istanbul` + SonarQube | Generate LCOV coverage reports and enforce Quality Gates |
| Integration (DB and MQ) | Testcontainers | Spin up real PostgreSQL and RabbitMQ instances in Docker |
| Performance | k6 | Execute load, stress, and spike tests via JavaScript scripts |

## Environments

- **Local development:** Unit and integration tests run by developers before committing. `pnpm test` runs Vitest and Jasmine.
- **Continuous Integration (GitLab CI):** Lint, build, unit/integration tests, coverage reporting, SonarQube Quality Gate validation, and Docker image builds run automatically on branches and tags. Performance tests run manually or on a schedule.
- **Staging:** Integration and performance tests run before production deployment.
- **Production:** Monitoring and periodic performance checks.

## Test Data Management

- Unit tests use mocks and stubs for external dependencies.
- Integration tests use Testcontainers to create isolated database and message broker instances. Test data is seeded per test suite and cleaned up after.
- Performance tests use a dedicated staging/dev environment populated with seeded catalog data (`categories` and `products`).
- No production data is used in tests.

## CI/CD Integration

- Tests and Quality Gates are part of the GitLab CI pipeline.
- A merge request cannot be merged if unit/integration tests fail.
- Pipeline stages:
  1. Compile / Lint (ESLint, Prettier, `pnpm audit --prod`)
  2. Build (Vite bundle / OpenAPI bundle)
  3. Unit & Integration tests (Vitest, Jasmine)
  4. Coverage (`coverage/lcov.info` generation)
  5. SonarQube Check & Quality Gate ("Qatu Way")
  6. Container Image Build & Registry Push (on `v*` release tags)
  7. Performance tests (k6, manual/scheduled against staging)
- Test and coverage results are published as artifacts and analyzed in SonarQube.

## Coverage Targets

- Backend unit test coverage: 80% (target)
- Frontend unit test coverage: 70% (target — current baseline ~93.1%)
- Critical paths (authentication, order placement, payment) must have integration tests.
- Coverage is measured with Vitest's V8 coverage provider (backend) and `vite-plugin-istanbul` + `nyc` emitting `coverage/lcov.info` (frontend), tracked in SonarQube.

## Performance Baseline (US-27)

- **Date:** 2026-11-28
- **Environment Evaluated:** Local Staging Environment (`http://localhost:3000`, Node.js + Express + PostgreSQL/Supabase)
- **Tool:** k6
- **Endpoints Tested:** `GET /v1/categories`, `GET /v1/products`
- **Acceptance Threshold (SLA):** `p(95) < 500ms` and `error rate < 1%`

| Scenario | Script | Max VUs | Duration | p95 Response Time | Throughput (`http_reqs`) | Error Rate (`http_req_failed`) | Status |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Load** | `performance/load.js` | 15 | 1m 15s | `5.68 ms` | `22.96 req/s` (1,740 reqs) | `0.00%` | **PASS** |
| **Stress** | `performance/stress.js` | 150 | 1m 30s | `14.10 ms` | `130.47 req/s` (11,790 reqs) | `0.00%` | **PASS** |
| **Spike** | `performance/spike.js` | 120 | 1m 00s | `11.65 ms` | `122.16 req/s` (7,366 reqs) | `0.00%` | **PASS** |

### Bottleneck Analysis
- **Rate Limiter Identification:** During the initial baseline execution with default security settings (`RATE_LIMITS.PUBLIC_MAX = 100` req/min per IP per router), k6 traffic originating from a single host triggered HTTP `429 Too Many Requests` once the 100-request/minute window was reached (`88.54%` failed in load, `98.32%` in stress, `98.65%` in spike), confirming that `express-rate-limit` is the primary throttling boundary under single-IP high concurrency.
- **Application & Database Performance:** With the public rate limit raised for isolated throughput benchmarking, the API handled sustained normal load (`15 VUs`) at `p95 = 5.68 ms`, scaled smoothly under progressive stress up to `150 VUs` (`130.47 req/s`) at `p95 = 14.10 ms`, and absorbed a sudden 24x traffic spike (`5 → 120 VUs`, `122.16 req/s`) at `p95 = 11.65 ms` with `0.00%` failed requests across all scenarios, well below the `500 ms` SLA threshold.

### Bottleneck Analysis
- **Normal Load (`load.js`):** `[Describir comportamiento, ej: Todos los requests respondieron por debajo de los 500ms sin errores bajo 15 usuarios concurrentes.]`
- **Saturation & Spike (`stress.js` / `spike.js`):** `[Indicar a partir de cuántos VUs el p95 superó los 500ms o si el sistema soportó el pico sin degradación, detallando la causa detectada (ej. pool de conexiones PostgreSQL/Sequelize, consultas sin caché o CPU del contenedor).]`

## Responsibilities

- All team members are responsible for writing and maintaining tests for the code they produce.
- The Tech Lead (rotative) is responsible for ensuring the testing strategy is followed and for reviewing test coverage.
- The Scrum Master (rotative) facilitates discussions about testing during retrospectives if needed.

## Metrics

- Unit test coverage
- Integration test pass rate
- Performance test results (p95 response times, throughput, error rates)
- Defect density (number of defects found per feature)
- Security findings from OWASP checks and SonarQube

Metrics are tracked in the Artifacts section and reviewed during sprint retrospectives.

## Test Documentation

- Test cases, performance baselines, and results are documented in the Wiki under `Architecture/Testing-Strategy` and `Artifacts/Reports`.
- Each sprint review includes a summary of testing activities and results.
- The Definition of Done includes testing requirements.

## References
- ADR-006: Testing Framework
- ADR-028: Quality Gates and Release Versioning
- Vitest documentation: https://vitest.dev
- Supertest documentation: https://github.com/ladjs/supertest
- Jasmine documentation: https://jasmine.github.io
- Testcontainers documentation: https://testcontainers.com
- k6 documentation: https://k6.io/docs
- SonarQube documentation: https://docs.sonarsource.com/sonarqube