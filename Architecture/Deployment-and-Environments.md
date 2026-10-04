---
title: Deployment-and-Environments
---
# Deployment and Environments

## Overview
The Qatu Marketplace system is deployed as a set of services: a backend API, a frontend static site, a PostgreSQL database, a RabbitMQ message broker, and Supabase Auth. This document describes the environments, deployment pipeline, and operational procedures.

## Environments

| Environment | Purpose | URL | Database | RabbitMQ | Supabase |
|-------------|---------|-----|----------|----------|----------|
| Development | Local development | http://localhost:3000 (API), http://localhost:5173 (frontend) | Local PostgreSQL (Docker) | Local RabbitMQ (Docker) | Supabase project (dev) |
| Test | Automated testing | N/A | Testcontainers (ephemeral) | Testcontainers (ephemeral) | Mocked or Supabase project (test) |
| Staging | Pre-production verification | https://staging-api.qatu.example.com | Render PostgreSQL (staging) | Render RabbitMQ (staging) | Supabase project (staging) |
| Production | Live system | https://api.qatu.example.com | Render PostgreSQL (production) | Render RabbitMQ (production) | Supabase project (production) |

## Deployment Platform

- **Backend API:** Render (Node.js web service).
- **Frontend:** Render (static site).
- **Database:** Render PostgreSQL (managed).
- **Message Broker:** Render RabbitMQ (managed) or CloudAMQP.
- **Authentication:** Supabase (managed).
- **CI/CD:** GitLab CI/CD.

## CI/CD Pipeline

The GitLab CI pipeline consists of the following stages:

1. **Lint**
   - Run ESLint on backend and frontend.
   - Run Prettier check.
   - Fail if any linting or formatting errors are found.

2. **Test**
   - Backend unit tests: Vitest.
   - Frontend unit tests: Jasmine.
   - Backend integration tests: Vitest + Supertest + Testcontainers.
   - Publish test coverage reports.

3. **Build**
   - Backend: Install production dependencies, no build step (Node.js).
   - Frontend: Vite build, output to `dist/`.
   - Store build artifacts.

4. **Security Scan**
   - Run `npm audit` on backend and frontend.
   - Fail on high-severity vulnerabilities.

5. **Deploy to Staging**
   - Triggered on merge to `develop` branch.
   - Deploy backend to Render staging.
   - Deploy frontend to Render staging.
   - Run database migrations.
   - Run smoke tests.

6. **Deploy to Production**
   - Triggered on merge to `main` branch.
   - Manual approval required.
   - Deploy backend to Render production.
   - Deploy frontend to Render production.
   - Run database migrations.
   - Run smoke tests.

## Environment Variables

Environment variables are managed differently per environment:

- **Development:** `.env` file, not committed. `.env.example` lists required variables.
- **CI/CD:** GitLab CI/CD protected variables. Masked in logs.
- **Staging/Production:** Render environment variables. Secrets are encrypted at rest.

Required variables:
```text
NODE_ENV
PORT
DATABASE_URL
SUPABASE_URL
SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY
RABBITMQ_URL
JWT_SECRET
FRONTEND_URL
```

## Database Migrations

- Sequelize migrations are stored in `src/infrastructure/persistence/migrations`.
- Migrations run automatically on deployment via a release command:
  ```bash
  npx sequelize-cli db:migrate
  ```
- Rollback: `npx sequelize-cli db:migrate:undo`
- Seeders populate initial data (roles, categories, admin user) and run only in development and staging.

## RabbitMQ Provisioning

- Development: Docker container `rabbitmq:3-management`.
- Staging/Production: Render RabbitMQ or CloudAMQP.
- Queues and exchanges are declared idempotently at application startup.
- Dead-letter queues are configured for failed message processing.

## Supabase Auth Provisioning

- One Supabase project per environment (dev, staging, production).
- Row Level Security policies are applied via SQL migrations.
- JWT secret is configured in the backend environment variables.
- Social login providers are configured in the Supabase dashboard.

## Monitoring and Logging

- **Backend:** Pino logs to stdout. Render captures logs and provides a dashboard. Alerts on error rate and response time.
- **Frontend:** No server-side logging. Client-side errors can be sent to a logging service (optional).
- **Database:** Render PostgreSQL metrics (CPU, memory, connections, slow queries).
- **RabbitMQ:** Render RabbitMQ metrics (queue depth, message rate, consumers).
- **Uptime:** Render health checks and external uptime monitoring (e.g., UptimeRobot).

## Rollback Strategy

- **Backend:** Render supports instant rollback to a previous deploy.
- **Frontend:** Render supports instant rollback to a previous deploy.
- **Database:** Migrations are reversible. If a migration causes issues, run `db:migrate:undo` and redeploy the previous version.
- **Feature flags:** Not implemented. Features are deployed behind code branches and merged when ready.

## Disaster Recovery

- **Database backups:** Render PostgreSQL provides automated daily backups with 7-day retention. Point-in-time recovery is available on paid plans.
- **RabbitMQ:** Messages are persisted. If the broker fails, it is restarted and messages are recovered.
- **Supabase Auth:** Managed by Supabase with built-in backups and redundancy.
- **Recovery time objective (RTO):** 1 hour.
- **Recovery point objective (RPO):** 24 hours (daily backups).

## Local Development Setup

1. Clone the repositories:
   ```bash
   git clone https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api.git
   git clone https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/client.git
   ```
2. Start PostgreSQL and RabbitMQ with Docker:
   ```bash
   docker-compose up -d
   ```
3. Install dependencies:
   ```bash
   cd api && npm install
   cd ../client && npm install
   ```
4. Copy `.env.example` to `.env` and fill in values.
5. Run migrations:
   ```bash
   cd api && npx sequelize-cli db:migrate
   ```
6. Start the backend:
   ```bash
   npm run dev
   ```
7. Start the frontend:
   ```bash
   cd ../client && npm run dev
   ```
8. Access the API at `http://localhost:3000` and the frontend at `http://localhost:5173`.

## References
- ADR-001: Backend Language
- ADR-002: Database
- ADR-003: Authentication Provider
- ADR-004: Messaging System
- ADR-007: Frontend Build Tool
- Render documentation: https://render.com/docs
- GitLab CI/CD documentation: https://docs.gitlab.com/ee/ci/