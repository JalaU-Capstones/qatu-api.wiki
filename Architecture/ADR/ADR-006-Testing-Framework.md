---
title: ADR-006-Testing-Framework
---
# ADR-006: Testing Framework

## Status
Accepted

## Date
2026-10-03

## Context
The Qatu Marketplace project requires a testing strategy covering backend unit tests, backend integration tests, frontend unit tests, infrastructure integration tests (PostgreSQL and RabbitMQ), and performance tests. The confirmed technology stack is JavaScript with Node.js and Express.js, PostgreSQL with Sequelize, Supabase Auth, and RabbitMQ. The team has basic JavaScript knowledge but limited experience with testing frameworks in a production context. A spike (SP-06) was conducted to evaluate options against criteria including alignment with the stack, speed, learning curve, ecosystem maturity in 2026, and CI/CD integration.

## Decision
The team adopts the following testing stack:

| Layer | Tool | Purpose |
|-------|------|---------|
| Backend unit and integration | Vitest + Supertest | Run unit and integration tests for Express.js API; Supertest provides HTTP assertions |
| Frontend unit and spec | Jasmine | Run unit and spec tests for Vanilla JavaScript frontend in browsers and Node.js |
| Integration (DB and MQ) | Testcontainers | Spin up real PostgreSQL and RabbitMQ instances in Docker for isolated integration tests |
| Performance | k6 | Execute load, stress, and spike tests via JavaScript scripts in CI/CD |

### Rationale

**Vitest over Jest and Mocha:** Vitest is the recommended default for greenfield Express projects in 2026. It offers native ESM and TypeScript support, fast watch mode, built-in assertions and mocking, and a low learning curve. Jest remains a viable alternative but is slower for ESM-based projects and carries historical baggage from the CommonJS era. Mocha requires manual configuration with Chai and Sinon, adding unnecessary complexity.

**Jasmine for frontend:** Jasmine is framework-agnostic, runs in browsers and Node.js without external dependencies, and is suitable for vanilla JavaScript projects. It has a low learning curve and is mature and maintained. Playwright can be added later if end-to-end browser testing becomes necessary.

**Testcontainers for integration:** Testcontainers provides real PostgreSQL and RabbitMQ instances in Docker, eliminating the need to mock infrastructure. This ensures that integration tests validate actual database queries, transactions, and message flows. Supertest complements this by providing clean HTTP assertions for Express routes.

**k6 for performance:** k6 uses JavaScript for test scripts, aligning with the team's language. It supports CI/CD execution, offers modern features such as Edge Load Injection for distributed testing, and has a low learning curve. Artillery is a viable alternative for simpler YAML-based scenarios.

## Consequences

### Positive
- The testing stack aligns with the JavaScript ecosystem, minimizing context switching.
- Vitest provides fast feedback during development, supporting weekly sprints.
- Testcontainers ensures that integration tests validate real infrastructure, reducing the risk of environment-specific bugs.
- k6 integrates with GitLab CI/CD and provides meaningful performance metrics.
- The team can learn all tools with minimal ramp-up time, given their JavaScript knowledge.

### Negative
- Testcontainers requires Docker to be available in development and CI environments.
- Jasmine lacks built-in snapshot testing and advanced features compared to Jest, but this is not a critical requirement for the frontend.
- The team must configure Vitest and Supertest for the Express project, which requires initial setup effort.
- Performance testing with k6 requires learning the k6 scripting API, though it is JavaScript-based.

### Neutral
- The testing stack covers all required layers (unit, integration, performance) without overlap.
- The Definition of Done (DoD) will reference this testing stack for completion criteria.
- The testing strategy document (Architecture/Testing-Strategy) will be updated to reflect these tool choices.

## Alternatives Considered
- **Jest:** Mature and widely used, but slower for ESM projects and less aligned with the 2026 ecosystem direction.
- **Mocha + Chai + Sinon:** Flexible but requires multiple libraries and manual configuration.
- **Node.js built-in test runner:** Stable but smaller ecosystem and fewer features.
- **Playwright for frontend E2E:** Not chosen as the primary frontend test tool due to the project's focus on unit and spec testing; can be added later if needed.
- **Artillery for performance:** Viable alternative with YAML configuration; k6 was chosen for its JavaScript scripting and modern features.
- **JMeter:** Rejected due to GUI-heavy workflow and older architecture, despite improved CI/CD integration in version 6.0.

## References
- Spike SP-06: Testing Framework
- Vitest documentation: https://vitest.dev
- Supertest documentation: https://github.com/ladjs/supertest
- Jasmine documentation: https://jasmine.github.io
- Testcontainers documentation: https://testcontainers.com
- k6 documentation: https://k6.io/docs
- QASkills.sh: JavaScript Testing in 2026 - The Complete Guide
- GitNation: Ashes to Ashes, Spec to Spec - The Rebirth of Modern Testing (2026)
- soapjs/node-integr8: Framework-agnostic integration testing with Testcontainers
- Tricentis: Performance Testing Best Practices
- 2026 Open Source Performance Testing Tools Comparison