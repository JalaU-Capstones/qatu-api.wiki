---
title: SP-06-Testing-Framework
---
# Spike SP-06: Testing Framework

## Objective
Determine the testing frameworks and tools for the Qatu Marketplace project across backend, frontend, integration, and performance testing, based on the confirmed technology stack (JavaScript, Node.js, Express.js, PostgreSQL, Sequelize, Supabase Auth, RabbitMQ) and the team's experience level.

## Timebox
Start: 2026-10-03 23:45  
End: 2026-10-04 00:10  
Duration: 25 minutes  

## Participants
- Agustin Mounier (@agusmounier)
- Gabriel Mamani (@Gadrilee)
- Leonardo Pitre (@Leotopo)
- Alejandro Botina (@CodeWithBotinaOficial)

## Options Considered

### Backend Unit and Integration Testing
1. Vitest
2. Jest
3. Mocha + Chai + Sinon
4. Node.js built-in test runner (`node:test`)

### Frontend Testing
1. Jasmine
2. Vitest
3. Playwright
4. Test While Developing (TWD)

### Integration Testing (Database and Messaging)
1. Testcontainers
2. Supertest (for HTTP API testing)
3. Manual mocking

### Performance Testing
1. k6
2. Artillery
3. Apache JMeter
4. Gatling

## Investigation
The project requires a testing strategy that covers unit tests, integration tests, and performance tests. The team has basic JavaScript knowledge but no deep experience with testing frameworks in a production context.

The following criteria were used for comparison:

- Alignment with the chosen stack (Express.js, Vanilla JavaScript, PostgreSQL, RabbitMQ)
- Speed and developer experience (watch mode, ESM support, TypeScript compatibility if adopted)
- Learning curve for a team with basic testing experience
- Community support and ecosystem maturity in 2026
- Integration with CI/CD (GitLab CI)
- Ability to test real database and messaging infrastructure without excessive mocking

## Findings

### Backend Unit and Integration Testing

| Criterion | Vitest | Jest | Mocha + Chai + Sinon | node:test |
|-----------|--------|------|----------------------|-----------|
| Speed | Very fast (Vite-powered, native ESM) | Moderate (CommonJS-first, slower cold starts) | Fast (lightweight runner) | Fast (built-in) |
| ESM support | Native | Partial (requires configuration) | Requires setup | Native |
| TypeScript support | Excellent (out of the box) | Good (via ts-jest) | Requires ts-node | Native (Node.js 20+) |
| Built-in assertions | Yes | Yes | No (requires Chai) | Yes |
| Built-in mocking | Yes (vi.fn, vi.spyOn, vi.mock) | Yes (jest.fn, jest.spyOn, jest.mock) | No (requires Sinon) | Yes (mock) |
| Snapshot testing | Yes | Yes | No | No |
| Watch mode | Yes (fast) | Yes | Requires nodemon | Yes (--watch) |
| Express.js alignment | High (recommended for greenfield Express projects) | High (official for NestJS) | High (mature) | Moderate |
| Community (2026) | Surging, widely adopted | Large, mature | Large, mature | Growing |
| Learning curve | Low | Low | Moderate (multiple libraries) | Low |

Sources: The 2026 JavaScript testing landscape identifies Vitest as the practical default for unit and integration tests in Vite-based applications, with Jest remaining a strong choice for existing Jest ecosystems. For Express projects, Vitest is recommended for greenfield development, while Jest is preferred for brownfield projects with existing Jest suites. Vitest provides built-in assertions, mocks, snapshots, and coverage integration, and is praised for its speed, reliability, and developer experience. Jest, while mature, has been described as stranded in the CommonJS desert during the ESM migration, though it retains a large ecosystem. Mocha requires manual configuration with assertion and mocking libraries. The Node.js built-in test runner is stable but has a smaller ecosystem and fewer features.

### Frontend Testing

| Criterion | Jasmine | Vitest | Playwright | TWD |
|-----------|---------|--------|------------|-----|
| Target | Unit/spec testing | Unit/integration | End-to-end/browser | In-browser development |
| Vanilla JS support | Excellent (framework-agnostic) | Good | Good | Excellent |
| Browser testing | Yes (major browsers) | Via jsdom/happy-dom | Yes (Chromium, Firefox, WebKit) | Yes (real browser) |
| Learning curve | Low | Low | Moderate | Low |
| 2026 relevance | Mature, maintained | Modern, surging | Industry standard for E2E | Emerging |
| CI/CD integration | Yes | Yes | Yes | Limited |

Sources: Jasmine is a mature, MIT-licensed framework that runs in browsers and Node.js without external dependencies, suitable for vanilla JavaScript, React, Vue, Angular, or framework-free projects. It is ideal for unit and spec testing but is not a browser automation or E2E tool. Vitest can run frontend unit tests with jsdom or happy-dom but is primarily backend-oriented. Playwright is the industry standard for cross-browser end-to-end testing, with isolated browser contexts, web-first assertions, and one API for Chromium, Firefox, and WebKit. TWD is an emerging tool that runs frontend tests in the developer's real browser, against the real backend, without jsdom or a separate E2E stack.

### Integration Testing (Database and Messaging)

| Tool | Purpose | Alignment with Stack |
|------|---------|---------------------|
| Testcontainers | Spin up real PostgreSQL and RabbitMQ in Docker for integration tests | Excellent |
| Supertest | HTTP assertion library for Express APIs | Excellent |
| Manual mocking | Mock database and messaging in unit tests | Limited for integration |

Sources: Testcontainers is the recommended approach for integration testing with real databases (PostgreSQL, MongoDB, Redis) and message queues (RabbitMQ, Kafka) in isolated, reproducible environments. It is CI/CD compatible and avoids the pitfalls of mocking infrastructure. Supertest is the standard HTTP assertion library for REST API testing with Express and works well with Jest or Vitest. The combination Supertest + Jest/Vitest is identified as best for REST API testing with Express/Fastify, middleware testing, and integration with existing test setups.

### Performance Testing

| Criterion | k6 | Artillery | JMeter | Gatling |
|-----------|-----|-----------|--------|---------|
| Scripting language | JavaScript | YAML/JavaScript | GUI/XML | Scala |
| Learning curve | Low (if JS known) | Low (YAML) | Moderate | High (Scala) |
| Modern features (2026) | Edge load injection, WASM | Cloud-native serverless scaling | TestPlan-as-Code YAML, AI anomaly detection | Reactive Scenario DSL, OpenTelemetry |
| CI/CD integration | Excellent | Excellent | Excellent (Jenkins/GitOps) | Good |
| Team alignment | High (JS known) | High (simple YAML) | Moderate | Low (Scala unknown) |
| Protocol support | HTTP, WebSocket, gRPC | HTTP, WebSocket, Socket.io, gRPC | Broad (all protocols) | HTTP, WebSocket, gRPC |

Sources: k6 is a modern, developer-friendly performance testing tool that writes JavaScript test scripts and executes them via CLI or CI/CD pipelines. In 2026, k6 introduced Edge Load Injection mode, distributing test scripts to Cloudflare Workers or AWS Lambda@Edge for geographically distributed load testing, which improved cold-start latency capture precision by 47%. Artillery is a complete load testing platform supporting HTTP, WebSocket, Socket.io, gRPC, and more, with cloud-native serverless scaling on AWS Lambda and Fargate. JMeter 6.0 (LTS) was refactored with TestPlan-as-Code YAML Schema and Jenkins X/GitOps Pipeline native integration, making it one of the easiest to embed in CI/CD pipelines. Gatling 4.4 offers a Reactive Scenario DSL and OpenTelemetry Collector integration but has a steep learning curve due to Scala.

## Recommendation

### Backend: Vitest + Supertest
Vitest is recommended as the primary test runner for backend unit and integration tests, paired with Supertest for HTTP assertions. This combination provides:
- Native ESM and TypeScript support, aligning with the project's JavaScript stack.
- Built-in assertions, mocking, snapshots, and coverage integration.
- Fast watch mode for rapid feedback during development.
- Recommended for greenfield Express projects in 2026.
- Supertest provides a clean HTTP assertion API for testing Express routes and middleware.

### Frontend: Jasmine
Jasmine is recommended for frontend unit and spec testing. It is:
- Framework-agnostic and suitable for vanilla JavaScript projects.
- Runs in browsers and Node.js without external dependencies.
- Mature and maintained, with support for modern Node versions and evergreen browsers.
- Low learning curve for a team with basic testing experience.

If the team requires end-to-end browser testing, Playwright can be added as a secondary tool for cross-browser user journey tests.

### Integration Testing: Testcontainers + Supertest
Testcontainers is recommended for integration testing with real PostgreSQL and RabbitMQ instances. It:
- Spins up actual databases and services with Docker.
- Provides deterministic, isolated test environments.
- Avoids the pitfalls of mocking infrastructure.
- Is CI/CD compatible and works with Express, NestJS, Fastify, or vanilla Node.js.
- Supertest will be used for HTTP-level integration tests against the Express API.

### Performance Testing: k6
k6 is recommended for performance testing. It:
- Uses JavaScript for test scripts, aligning with the team's language.
- Supports CLI and CI/CD pipeline execution.
- Offers modern features including Edge Load Injection for distributed testing.
- Has a low learning curve for a team with JavaScript knowledge.
- Is developer-friendly and well-documented.

Artillery is a viable alternative if the team prefers YAML-based configuration and simpler setup. JMeter is not recommended due to its GUI-heavy workflow and older architecture, though its 2026 LTS version has improved CI/CD integration.

## Decision
Accepted. The team agrees to the following testing stack:

| Layer | Tool |
|-------|------|
| Backend unit and integration | Vitest + Supertest |
| Frontend unit and spec | Jasmine |
| Integration (DB and MQ) | Testcontainers |
| Performance | k6 |

## Date
2026-10-03

## References
- ADR-006: Testing Framework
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