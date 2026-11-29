---
title: Backend-Implementation-Guide
---
# Backend Implementation Guide

## Status
Approved by the team on 2026-10-09.

## Purpose
This guide provides a concise, practical roadmap for building the Qatu Marketplace backend API. It defines the **order of construction**, the **patterns to follow** in each Onion Architecture layer, and how the work maps to the 7 sprints. It is not a replacement for the architecture documentation; it is the "how to start coding" companion.

## Guiding Principles

1. **Build bottom-up, validate top-down.** Start with the database and domain, but always validate a feature through the full stack in the same sprint (vertical slice).
2. **One vertical slice per sprint.** Each sprint delivers at least one end-to-end feature (frontend → API → domain → database).
3. **No layer skips.** The Presentation layer never touches the database directly. The Domain layer never imports Express, Sequelize, or amqplib.
4. **Interfaces before implementations.** Define repository and service interfaces in the Domain or Application layer before writing Sequelize or RabbitMQ code.
5. **Tests first for critical paths.** For checkout, payments, and authorization, write the test before the implementation.

## Build Order (Bottom-Up)

The backend is built in the following order. Each step depends on the previous one.

```mermaid
graph TD
    A[1. Database schema and migrations] --> B[2. Domain entities and value objects]
    B --> C[3. Repository interfaces]
    C --> D[4. Application use cases and DTOs]
    D --> E[5. Infrastructure: Sequelize repositories]
    E --> F[6. Infrastructure: Supabase Auth integration]
    F --> G[7. Infrastructure: RabbitMQ publisher and consumer]
    G --> H[8. Presentation: Express routes, controllers, middleware]
    H --> I[9. API documentation: OpenAPI + Swagger UI]
    I --> J[10. Integration tests with Testcontainers]
```

### Step 1: Database Schema and Migrations

- **Where:** `src/infrastructure/persistence/migrations/`
- **Tool:** Sequelize CLI
- **What to do:**
  - Create one migration per table (profiles, roles, user_roles, seller_applications, categories, products, orders, order_items, payments, ratings, conversations, messages, notifications, cart_items).
  - Enable Row Level Security (RLS) on each table.
  - Write RLS policies for select, insert, update, and delete per role.
  - Add indexes: foreign keys, `state` columns, `created_at`, and GIN on `products.attributes`.
- **Reference:** `Architecture/Data-Model`, ADR-002, ADR-003.
- **Order:** Profiles → roles → user_roles → seller_applications → categories → products → orders → order_items → payments → ratings → conversations → messages → notifications → cart_items.

### Step 2: Domain Entities and Value Objects

- **Where:** `src/domain/entities/` and `src/domain/value-objects/`
- **What to do:**
  - Create plain JavaScript classes for each entity: `User`, `Product`, `Order`, `OrderItem`, `Payment`, `Rating`, `Conversation`, `Message`, `Notification`, `Category`, `SellerApplication`.
  - Entities contain business rules as methods (e.g., `order.calculateTotal()`, `product.decrementStock(quantity)`).
  - Create value objects: `Email`, `Money`, `Address`, `ProductAttributes`.
  - Value objects are immutable and validate themselves on creation.
- **Constraint:** No imports from Express, Sequelize, amqplib, or Supabase. Pure JavaScript.
- **Reference:** `Architecture/Backend`, ADR-005.
- **Tests:** Unit tests in `src/domain/**/__tests__/`.

### Step 3: Repository Interfaces

- **Where:** `src/domain/repositories/`
- **What to do:**
  - Define JavaScript interfaces (or JSDoc-typed classes) for each repository: `UserRepository`, `ProductRepository`, `OrderRepository`, etc.
  - Each interface declares methods: `findById`, `findAll`, `create`, `update`, `delete`, and domain-specific queries.
  - Return domain entities, not Sequelize models.
- **Constraint:** No implementation. No Sequelize imports.
- **Reference:** ADR-005.

### Step 4: Application Use Cases and DTOs

- **Where:** `src/application/use-cases/` and `src/application/dtos/`
- **What to do:**
  - Create one class per use case: `RegisterUser`, `CreateProduct`, `PlaceOrder`, `ApproveSeller`, `RateProduct`, etc.
  - Each use case receives its dependencies (repositories, ports) via constructor injection.
  - Use cases orchestrate domain logic and return DTOs.
  - Define DTOs for input and output. DTOs filter fields and prevent mass assignment.
  - Define ports for infrastructure services: `MessagePublisher`, `AuthService`, `Logger`.
- **Reference:** `Project/Use-Cases`, ADR-005.
- **Tests:** Unit tests with mocked repositories and ports.

### Step 5: Infrastructure - Sequelize Repositories

- **Where:** `src/infrastructure/persistence/repositories/` and `src/infrastructure/persistence/models/`
- **What to do:**
  - Create Sequelize models that match the schema.
  - Implement each repository interface using the models.
  - Map Sequelize rows to domain entities.
  - Use transactions for multi-table operations (checkout).
  - Use row-level locking (`SELECT ... FOR UPDATE`) in checkout to prevent race conditions.
- **Reference:** ADR-002, ADR-005.
- **Tests:** Integration tests with Testcontainers.

### Step 6: Infrastructure - Supabase Auth Integration

- **Where:** `src/infrastructure/auth/`
- **What to do:**
  - Create a `SupabaseAuthService` that implements the `AuthService` port.
  - Verify JWTs using the Supabase JWT secret.
  - Extract the user ID (`sub`) and role from the token.
  - Provide the user context to the database session for RLS.
- **Reference:** ADR-003, `Architecture/Security`.
- **Tests:** Integration tests with a mocked JWT.

### Step 7: Infrastructure - RabbitMQ Publisher and Consumer

- **Where:** `src/infrastructure/messaging/`
- **What to do:**
  - Create a `RabbitMQPublisher` that implements the `MessagePublisher` port.
  - Declare exchanges and queues idempotently at startup.
  - Publish domain events: `OrderPlaced`, `SellerApproved`, `SellerRejected`, `OrderStatusChanged`, `MessageSent`.
  - Create a consumer that listens to events and triggers side effects (e.g., creating notifications).
  - Configure dead-letter queues for failed messages.
- **Reference:** ADR-004.
- **Tests:** Integration tests with Testcontainers (RabbitMQ container).

### Step 8: Presentation - Express Routes, Controllers, Middleware

- **Where:** `src/presentation/`
- **What to do:**
  - Create controllers that call use cases. Controllers are thin.
  - Create routes that map HTTP methods and paths to controllers.
  - Create middleware:
    - `authMiddleware`: verifies JWT and attaches user context.
    - `validationMiddleware`: applies Joi schemas to request bodies, query params, and route params.
    - `errorHandler`: maps domain and application errors to HTTP status codes.
    - `rateLimiter`: applies per-IP and per-user rate limits.
    - `securityHeaders`: applies Helmet.
  - Register all middleware in the correct order.
- **Reference:** `Architecture/API-Design`, `Architecture/Security`.
- **Tests:** Integration tests with Supertest.

### Step 9: API Documentation - OpenAPI + Swagger UI

- **Where:** `src/presentation/docs/openapi.yaml`
- **What to do:**
  - Write the OpenAPI 3.0 specification incrementally as endpoints are built.
  - Serve Swagger UI at `/api-docs` in development and staging.
  - Update the specification in every merge request that changes an endpoint.
- **Reference:** ADR-013 (Documentation), `Architecture/API-Design`.

### Step 10: Integration Tests with Testcontainers

- **Where:** `src/**/*.integration.test.js`
- **What to do:**
  - Spin up PostgreSQL and RabbitMQ containers per test suite.
  - Run migrations against the container.
  - Seed test data.
  - Test the full flow: HTTP request → use case → repository → database.
  - Clean up after each suite.
- **Reference:** ADR-006, `Architecture/Testing-Strategy`.

## Audit Logging Vertical Slice

Implement the administrator audit query and dual-sink event path using the [Audit Logging Implementation Plan](Audit-Logging-Implementation-Plan) and [Audit Logging OpenAPI Contract](Audit-Logging-OpenAPI-Contract). Extend the existing `audit_logs` model and migration rather than creating a second table. Keep database audit writes transactional with required state changes; file-sink failures are reported operationally but must not break a committed business transaction.

## Sprint Mapping

The following table maps the backend build order to the 7 sprints. Frontend work happens in parallel.

| Sprint | Backend Focus | Vertical Slice Delivered |
|--------|---------------|--------------------------|
| Sprint 1 | Steps 1, 2, 8 (partial), 9 (partial) | Registration and login (US-01, US-02) |
| Sprint 2 | Steps 2, 3, 4, 5, 8 (partial) | Product catalog and detail (US-05, US-06, US-07) |
| Sprint 3 | Steps 5, 6, 7, 8 | Shopping cart and checkout (US-08, US-09, US-10) |
| Sprint 4 | Steps 5, 8 | Order management and seller applications (US-11 to US-15) |
| Sprint 5 | Steps 5, 7, 8 | Product publishing and ratings (US-16, US-17, US-20) |
| Sprint 6 | Steps 7, 8 | Messaging, notifications, admin reports (US-18, US-19, US-21 to US-23) |
| Sprint 7 | Steps 9, 10 | Full OpenAPI, integration tests, performance tests (US-27, US-31 to US-34) |

## Vertical Slice Example: Sprint 1 Registration

This is the concrete work for Sprint 1 as a vertical slice.

### Database
- Migration: `create-profiles-table.js` (with RLS policies).
- Migration: `create-roles-table.js` and seed buyers, sellers, admins.
- Migration: `create-user-roles-table.js`.

### Domain
- Entity: `User` with `applyAsSeller()` and `becomeSeller()` methods.
- Value object: `Email` with validation.
- Repository interface: `UserRepository`.

### Application
- Use case: `RegisterUser` (creates a profile after Supabase Auth signup).
- Use case: `GetCurrentUser` (returns the authenticated user's profile).
- DTOs: `RegisterUserInput`, `UserOutput`.
- Port: `AuthService`.

### Infrastructure
- Sequelize model: `Profile`.
- Repository: `SequelizeUserRepository`.
- Auth: `SupabaseAuthService`.

### Presentation
- Route: `POST /v1/auth/register`.
- Route: `GET /v1/auth/me`.
- Middleware: `authMiddleware`, `validationMiddleware`.

### API Documentation
- Add both endpoints to `openapi.yaml`.

### Tests
- Unit: `User.test.js`, `RegisterUser.test.js`.
- Integration: `auth.integration.test.js` with Testcontainers.

## Common Patterns

### Dependency Injection
Use cases receive dependencies via constructor. No framework needed.

```javascript
export class RegisterUser {
  constructor(userRepository, authService, logger) {
    this.userRepository = userRepository;
    this.authService = authService;
    this.logger = logger;
  }

  async execute(input) {
    // ...
  }
}
```

### Error Mapping
Define domain errors and map them in the presentation layer.

```javascript
export class DomainError extends Error {
  constructor(code, message) {
    super(message);
    this.code = code;
  }
}

// In errorHandler middleware
if (err instanceof DomainError) {
  return res.status(mapCodeToStatus(err.code)).json({ error: err.message });
}
```

### Transaction Pattern for Checkout

```javascript
const transaction = await sequelize.transaction();
try {
  const order = await orderRepository.create(orderData, transaction);
  await productRepository.decrementStock(productId, quantity, transaction);
  await paymentRepository.create(paymentData, transaction);
  await transaction.commit();
} catch (error) {
  await transaction.rollback();
  throw error;
}
```

### RabbitMQ Publish After Commit

```javascript
await transaction.commit();
await messagePublisher.publish('order.events', 'OrderPlaced', { orderId: order.id });
```

If the publish fails, log it and retry. Do not roll back the order.

## Anti-Patterns to Avoid

- **Fat controllers:** Controllers must be thin. Move logic to use cases.
- **Domain importing Sequelize:** Domain must be framework-agnostic.
- **Repositories returning Sequelize models:** Return domain entities.
- **Use cases calling Express:** Use cases have no knowledge of HTTP.
- **Validation in the domain:** Domain validates business rules. Input validation belongs in the presentation layer with Joi.
- **Direct database access in the frontend:** The frontend never connects to PostgreSQL.
- **Committing secrets:** Never commit `.env`, service role keys, or JWT secrets.

## References
- Architecture/Backend
- Architecture/Data-Model
- Architecture/API-Design
- Architecture/Security
- Architecture/Testing-Strategy
- Architecture/Audit-Logging-OpenAPI-Contract
- Architecture/Audit-Logging-Implementation-Plan
- Project/Use-Cases
- ADR-001 to ADR-008
- Artifacts/Design/Mockups-Guide