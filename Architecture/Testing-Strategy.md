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
  - Load testing
  - Endurance (soak) testing
  - Stress testing
  - Spike testing
  - Volume testing
- Tools: k6.
- When: During development, before production deployment, after significant changes, and regularly in production.
- Scripts: Located in `performance/` directory. Run in CI on a scheduled basis or manually.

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
- Tools: Manual testing, OWASP ZAP (if time permits), npm audit in CI.
- Must be integrated into the development lifecycle from planning to deployment.

### Non-Functional Testing
- Performance (k6)
- Availability (manual checks, monitoring)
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
| Frontend unit and spec | Jasmine | Run unit and spec tests for Vanilla JavaScript frontend |
| Integration (DB and MQ) | Testcontainers | Spin up real PostgreSQL and RabbitMQ instances in Docker |
| Performance | k6 | Execute load, stress, and spike tests via JavaScript scripts |

## Environments

- **Local development:** Unit and integration tests run by developers before committing. `npm test` runs Vitest and Jasmine.
- **Continuous Integration (GitLab CI):** Unit and integration tests run automatically on merge requests. Performance tests run on a schedule or manually.
- **Staging:** Integration and performance tests run before production deployment.
- **Production:** Monitoring and periodic performance checks.

## Test Data Management

- Unit tests use mocks and stubs for external dependencies.
- Integration tests use Testcontainers to create isolated database and message broker instances. Test data is seeded per test suite and cleaned up after.
- Performance tests use a dedicated staging environment with realistic data volumes.
- No production data is used in tests.

## CI/CD Integration

- Tests are part of the GitLab CI pipeline.
- A merge request cannot be merged if unit or integration tests fail.
- Pipeline stages:
  1. Lint (ESLint, Prettier)
  2. Unit tests (Vitest, Jasmine)
  3. Integration tests (Vitest + Supertest + Testcontainers)
  4. Build (Vite build, API build)
  5. Performance tests (k6, scheduled)
  6. Security scan (npm audit)
- Test results are published as artifacts and displayed in merge requests.

## Coverage Targets

- Backend unit test coverage: 80% (target)
- Frontend unit test coverage: 70% (target)
- Critical paths (authentication, order placement, payment) must have integration tests.
- Coverage is measured with Vitest's built-in coverage tool and Jasmine's coverage reporter.

## Responsibilities

- All team members are responsible for writing and maintaining tests for the code they produce.
- The Tech Lead (rotative) is responsible for ensuring the testing strategy is followed and for reviewing test coverage.
- The Scrum Master (rotative) facilitates discussions about testing during retrospectives if needed.

## Metrics

- Unit test coverage
- Integration test pass rate
- Performance test results (response times, throughput, error rates)
- Defect density (number of defects found per feature)
- Security findings from OWASP checks

Metrics are tracked in the Artifacts section and reviewed during sprint retrospectives.

## Test Documentation

- Test cases and results are documented in the Wiki under Artifacts/Reports.
- Each sprint review includes a summary of testing activities and results.
- The Definition of Done includes testing requirements.

## References
- ADR-006: Testing Framework
- Vitest documentation: https://vitest.dev
- Supertest documentation: https://github.com/ladjs/supertest
- Jasmine documentation: https://jasmine.github.io
- Testcontainers documentation: https://testcontainers.com
- k6 documentation: https://k6.io/docs