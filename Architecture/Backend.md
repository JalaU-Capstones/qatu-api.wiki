---
title: Backend
---
# Backend Architecture

## Overview
The Qatu Marketplace backend is a RESTful API built with JavaScript on Node.js and Express.js. It follows Onion Architecture to separate concerns and ensure testability, framework independence, and maintainability.

## Technology Stack

| Component | Technology |
|-----------|------------|
| Language | JavaScript (Node.js) |
| Web Framework | Express.js |
| Architecture | Onion Architecture |
| Database | PostgreSQL |
| ORM | Sequelize |
| Authentication | Supabase Auth (JWT + Row Level Security) |
| Messaging | RabbitMQ (amqplib) |
| Testing | Vitest + Supertest + Testcontainers |
| Linting | ESLint |
| Formatting | Prettier |
| Pre-commit | Husky + lint-staged |
| API Documentation | OpenAPI 3.0 + Swagger UI |
| Logging | Pino |
| Validation | Joi |
| Environment | dotenv |
| Deployment | Render (or compatible platform) |

## Onion Architecture Layers

### Domain Layer
Location: `src/domain`

Contains the business logic and domain entities. This layer has no dependencies on any outer layer or infrastructure.

- Entities: `User`, `Product`, `Order`, `OrderItem`, `Payment`, `Rating`, `Conversation`, `Message`, `Notification`, `Category`, `SellerApplication`
- Value Objects: `Email`, `Money`, `Address`, `ProductAttributes`
- Domain Services: Business rules that do not belong to a single entity (e.g., `OrderPricingService`, `InventoryService`)
- Repository Interfaces: Contracts for persistence (e.g., `UserRepository`, `ProductRepository`, `OrderRepository`)
- Domain Events: Events emitted by the domain (e.g., `OrderPlaced`, `SellerApproved`)

### Application Layer
Location: `src/application`

Orchestrates use cases. Depends only on the domain layer.

- Use Cases: One class per use case (e.g., `RegisterUser`, `CreateProduct`, `PlaceOrder`, `ApproveSeller`, `RateProduct`)
- DTOs: Data Transfer Objects for input and output
- Application Services: Coordinate domain objects and repositories
- Interfaces: Ports for infrastructure services (e.g., `MessagePublisher`, `AuthService`)

### Infrastructure Layer
Location: `src/infrastructure`

Implements interfaces defined in the domain and application layers. Contains all framework and technology-specific code.

- Persistence: Sequelize models, repositories, migrations, seeders
- Messaging: RabbitMQ connection, publisher, consumer
- Authentication: Supabase client, JWT verification, RLS policy helpers
- External Services: Email, file storage, payment gateway (if applicable)
- Logging: Pino configuration
- Configuration: Environment variable loading and validation

### Presentation Layer
Location: `src/presentation`

Handles HTTP requests and responses. Depends on the application layer.

- Controllers: Express route handlers
- Routes: Route definitions and middleware binding
- Middleware: Authentication, authorization, validation, error handling, rate limiting
- API Documentation: OpenAPI specification and Swagger UI setup

## Folder Structure

```text
src/
├── domain/
│   ├── entities/
│   ├── value-objects/
│   ├── services/
│   ├── events/
│   └── repositories/
├── application/
│   ├── use-cases/
│   ├── dtos/
│   ├── services/
│   └── ports/
├── infrastructure/
│   ├── persistence/
│   │   ├── models/
│   │   ├── repositories/
│   │   ├── migrations/
│   │   └── seeders/
│   ├── messaging/
│   ├── auth/
│   ├── logging/
│   └── config/
├── presentation/
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   └── docs/
└── server.js
```

## Key Libraries

- `express`: Web framework
- `sequelize`: ORM for PostgreSQL
- `pg`: PostgreSQL driver
- `@supabase/supabase-js`: Supabase client for auth
- `amqplib`: RabbitMQ client
- `joi`: Request validation
- `pino`: Logging
- `helmet`: Security headers
- `cors`: Cross-origin resource sharing
- `express-rate-limit`: Rate limiting
- `swagger-ui-express`: API documentation UI
- `vitest`: Test runner
- `supertest`: HTTP assertions
- `testcontainers`: Integration test infrastructure

## Configuration

Environment variables are loaded via `dotenv` and validated at startup. A `.env.example` file is provided with placeholder values. Sensitive values are never committed to the repository.

Required variables:
- `NODE_ENV`
- `PORT`
- `DATABASE_URL`
- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `RABBITMQ_URL`
- `JWT_SECRET`

In production, these are managed through GitLab CI/CD protected variables and the deployment platform's secret management.

## Error Handling

- Centralized error handling middleware in the presentation layer.
- Domain and application errors are mapped to appropriate HTTP status codes.
- Validation errors return 400 with detailed messages.
- Authentication errors return 401.
- Authorization errors return 403.
- Not found errors return 404.
- Unexpected errors return 500 and are logged with full context.

## Security

- Authentication via Supabase Auth. JWT is verified on every protected route.
- Authorization via PostgreSQL Row Level Security (RLS). Policies are defined in migrations.
- Input validation with Joi on all request bodies, query parameters, and route parameters.
- Rate limiting on authentication and public endpoints.
- Helmet for HTTP security headers.
- CORS configured to allow only the frontend origin.
- Secrets managed through environment variables.
- OWASP API Security Top 10 considered from the design phase.

## Testing

- Unit tests: Vitest, colocated with source files or in `__tests__` directories.
- Integration tests: Vitest + Supertest + Testcontainers (real PostgreSQL and RabbitMQ).
- Performance tests: k6 scripts in a separate `performance/` directory.
- All tests run in GitLab CI on merge requests.

## Deployment

- The API is deployed to Render or a compatible platform.
- Database migrations are run automatically on deployment.
- RabbitMQ is provisioned as a managed service or via Docker in development.
- Supabase Auth is a managed service.
- The OpenAPI specification is served at `/api-docs`.
> **See also:** [Backend Implementation Guide](Architecture/Backend-Implementation-Guide) for the build order, sprint mapping, and common patterns.

## References
- ADR-001: Backend Language
- ADR-002: Database
- ADR-003: Authentication Provider
- ADR-004: Messaging System
- ADR-005: Backend Architecture
- ADR-006: Testing Framework