---
title: Epics
---
# Epics

## Status
Approved by the team on 2026-10-04. Epics are subject to refinement as the project progresses.

## Purpose
This document provides detailed descriptions of each Epic in the Qatu Marketplace project. Each Epic represents a large body of work that delivers significant value to the product. Epics are broken down into User Stories, which are tracked in GitLab and linked from this page.

## Epic Overview

| Epic ID | Title | Priority | Total SP | User Stories |
|---------|-------|----------|----------|--------------|
| EP-01 | Authentication and User Management | Must | 13 | US-01, US-02, US-03, US-04 |
| EP-02 | Product Catalog and Search | Must | 11 | US-05, US-06, US-07 |
| EP-03 | Shopping Cart and Checkout | Must | 13 | US-08, US-09, US-10 |
| EP-04 | Order Management | Must | 11 | US-11, US-12, US-13 |
| EP-05 | Seller Management | Must | 17 | US-14, US-15, US-16, US-17 |
| EP-06 | Administration and Reporting | Should | 11 | US-18, US-19 |
| EP-07 | Ratings and Communication | Should | 13 | US-20, US-21, US-22 |
| EP-08 | Notifications | Should | 5 | US-23 |
| EP-09 | Security and Compliance | Must | 16 | US-24, US-25, US-26 |
| EP-10 | Performance and Availability | Should | 5 | US-27 |
| EP-11 | Responsive Frontend | Must | 8 | US-28 |
| EP-12 | Infrastructure and DevOps | Must | 8 | US-29, US-30 |
| EP-13 | Documentation and API Contract | Must | 7 | US-31, US-32 |
| EP-14 | Testing and Quality | Must | 16 | US-33, US-34 |

---

## EP-01: Authentication and User Management

**Priority:** Must

**Description:**
This Epic covers all functionality related to user identity, authentication, and profile management. It includes registration, login, social login (optional), and profile viewing/editing. The system must support three roles: buyer (default), seller (after approval), and administrator (internal). Authentication is delegated to Supabase Auth, which issues JWTs that the backend verifies on every protected request.

**Objective:**
Enable users to securely create accounts, authenticate, and manage their profiles, with role-based access control enforced by Supabase Auth and PostgreSQL Row Level Security.

**Success Criteria:**
- Users can register with email and password.
- Users can log in and receive a valid JWT.
- Users can log in with a social provider (Google, GitHub) if configured.
- Users can view and edit their own profile.
- The `buyer` role is assigned by default upon registration.
- The `seller` role is assigned only after admin approval.
- The `admin` role is assigned internally (seeded).
- Unauthenticated users cannot access protected endpoints (401).
- Unauthorized users cannot access resources they do not own (403).
- All authentication endpoints are rate-limited (10 requests/minute per IP).
- Passwords are never stored in the application database; Supabase Auth handles hashing.

**Related User Stories:**
- US-01: Buyer Registration
- US-02: Buyer Login
- US-03: Social Login
- US-04: Profile Management

**Dependencies:**
- Supabase Auth project provisioned for each environment.
- JWT secret configured in backend environment variables.
- `profiles` table with RLS policies.
- `roles` and `user_roles` tables seeded with buyer, seller, admin roles.

**Risks:**
- Supabase Auth integration complexity (mitigated by spike SP-03).
- Social login provider configuration delays (mitigated by making it Could priority).

---

## EP-02: Product Catalog and Search

**Priority:** Must

**Description:**
This Epic covers the public product catalog, search, and product detail pages. Buyers can browse published products, search by keyword and filters (category, price range), and view detailed product information including name, description, price, stock, seller, category, attributes (JSONB), and ratings.

**Objective:**
Provide a fast, intuitive, and responsive product discovery experience for buyers, with flexible search and filtering capabilities.

**Success Criteria:**
- Published products are visible to all visitors without authentication.
- The catalog is paginated (20 products per page by default, max 100).
- Search matches product name and description.
- Filters include category, price range, and seller.
- Product detail includes all relevant fields and seller information.
- Unpublished or non-existent products return 404.
- The catalog page loads in under 1 second on a standard connection.
- Search results are relevant and sorted predictably (default: newest first).

**Related User Stories:**
- US-05: Browse Catalog
- US-06: Search Products
- US-07: View Product Detail

**Dependencies:**
- `products` and `categories` tables with appropriate indexes.
- GIN index on `products.attributes` for JSONB queries.
- Seed data for categories.
- RLS policies allowing public read of published products.

**Risks:**
- Performance degradation with large catalogs (mitigated by indexes and pagination).
- Complex search queries slowing down the database (mitigated by limiting search fields and using PostgreSQL full-text search).

---

## EP-03: Shopping Cart and Checkout

**Priority:** Must

**Description:**
This Epic covers the shopping cart and the checkout process. Authenticated buyers can add products to a cart, update quantities, remove items, and clear the cart. Checkout creates an order, decrements inventory, creates a payment record, clears the cart, and publishes an `OrderPlaced` event to RabbitMQ. The entire checkout is a single database transaction to ensure consistency.

**Objective:**
Provide a seamless and reliable purchase flow that guarantees data integrity and triggers asynchronous processing for notifications and post-purchase actions.

**Success Criteria:**
- Authenticated buyers can add, update, and remove cart items.
- Cart totals are recalculated accurately on every change.
- Checkout validates stock availability before committing.
- Order creation, inventory decrement, payment record creation, and cart clearing are atomic (all or nothing).
- An `OrderPlaced` event is published to RabbitMQ after a successful checkout.
- Insufficient stock returns a 422 error and rolls back the transaction.
- Concurrent checkouts for the last unit result in only one success.
- Unauthenticated users are redirected to login when attempting to add to cart.

**Related User Stories:**
- US-08: Add to Cart
- US-09: Update or Remove Cart Items
- US-10: Checkout

**Dependencies:**
- `cart_items`, `orders`, `order_items`, `payments` tables.
- RabbitMQ exchange and queue for `OrderPlaced` events.
- RLS policies for cart and orders.
- Inventory management logic in the domain layer.

**Risks:**
- Race conditions during concurrent checkouts (mitigated by database transactions and row-level locking).
- RabbitMQ publish failures after transaction commit (mitigated by outbox pattern or retry logic).
- Payment gateway simulation complexity (mitigated by using a stub payment service).

---

## EP-04: Order Management

**Priority:** Must

**Description:**
This Epic covers order viewing and status management for both buyers and sellers. Buyers can view their order history. Sellers can view orders containing their products and update order status (e.g., confirmed, shipped, delivered, cancelled). Status transitions are validated (e.g., cannot move from delivered to pending). Notifications are sent to buyers when the status changes.

**Objective:**
Provide visibility and control over orders for both buyers and sellers, ensuring a smooth fulfillment process.

**Success Criteria:**
- Buyers see a paginated list of their own orders only.
- Sellers see orders that contain their products only.
- Sellers can update order status according to allowed transitions.
- Invalid status transitions return 422.
- Buyers receive a notification when the order status changes.
- Sellers cannot access orders that do not contain their products (403).
- Order history shows order ID, date, status, and total.

**Related User Stories:**
- US-11: View Order History
- US-12: Seller View Orders
- US-13: Update Order Status

**Dependencies:**
- `orders` and `order_items` tables with RLS policies.
- Notification system (EP-08) for status change notifications.
- Domain logic for valid status transitions.

**Risks:**
- Complex status transition rules causing bugs (mitigated by a state machine in the domain layer and unit tests).
- Sellers attempting to update orders not belonging to them (mitigated by RLS and middleware checks).

---

## EP-05: Seller Management

**Priority:** Must

**Description:**
This Epic covers the seller lifecycle: applying to become a seller, admin approval, and managing a store with product creation, publishing, and unpublishing. A buyer can submit a seller application. An admin reviews and approves or rejects it. If approved, the `seller` role is assigned. Sellers can create draft products, publish them, and unpublish them. Products can have JSONB attributes for flexibility.

**Objective:**
Enable a controlled onboarding of sellers and provide them with the tools to manage their product catalog.

**Success Criteria:**
- Buyers can submit a seller application with business details.
- Duplicate pending applications are rejected (409).
- Only admins can list and review applications.
- Admin approval assigns the `seller` role and publishes a `SellerApproved` event.
- Admin rejection updates the application status and notifies the applicant.
- Sellers can create draft products, publish them, and unpublish them.
- Only the owning seller can modify their products (RLS enforced).
- Published products appear in the public catalog; unpublished products do not.

**Related User Stories:**
- US-14: Apply as Seller
- US-15: Approve or Reject Seller Application
- US-16: Create and Publish Product
- US-17: Unpublish Product

**Dependencies:**
- `seller_applications` table with RLS policies.
- `products` table with seller ownership.
- RabbitMQ for `SellerApproved` and `SellerRejected` events.
- Admin role seeded.

**Risks:**
- Admin approval workflow delays (mitigated by clear UI and notifications).
- Products with invalid data being published (mitigated by Joi validation and domain rules).
- Seller accidentally unpublishing products with pending orders (mitigated by checking order status before unpublishing, or allowing it with warnings).

---

## EP-06: Administration and Reporting

**Priority:** Should

**Description:**
This Epic covers the administration panel and reporting features. Admins can view sales, user, and product statistics. Admins can also manage product categories (create, update, delete). Reports are aggregated from the database and displayed as charts or tables.

**Objective:**
Provide administrators with the insights needed to monitor marketplace health and manage the category taxonomy.

**Success Criteria:**
- Admins can view sales reports (total revenue, orders by period).
- Admins can view user reports (counts of buyers, sellers, pending applications).
- Admins can view product reports (published, draft, unpublished counts, top-selling products).
- Admins can create, update, and delete categories.
- Deleting a category with products returns 409.
- Non-admins receive 403 when accessing admin reports.

**Related User Stories:**
- US-18: View Reports
- US-19: Manage Categories

**Dependencies:**
- Aggregation queries on `orders`, `order_items`, `products`, `profiles`, `seller_applications`.
- `categories` table with RLS policies.
- Admin role seeded.

**Risks:**
- Complex aggregation queries impacting database performance (mitigated by read replicas if needed, or materialized views).
- Category deletion causing orphaned products (mitigated by restricting deletion when products exist).

---

## EP-07: Ratings and Communication

**Priority:** Should

**Description:**
This Epic covers buyer ratings for products and sellers, and buyer-seller communication about specific products. Buyers can rate only after a delivered purchase. Ratings include a 1-5 score and an optional comment. Conversations are created between a buyer and a seller, optionally linked to a product. Messages are stored and participants are notified.

**Objective:**
Build trust through ratings and enable direct communication between buyers and sellers.

**Success Criteria:**
- Buyers can rate a product or seller only if they have a delivered order for that product/seller.
- Duplicate ratings are rejected (409).
- Average ratings are calculated and displayed on product/seller pages.
- Buyers and sellers can start a conversation about a product.
- Existing conversations are reused.
- Messages are stored and participants can view them.
- Only conversation participants can access messages (403 otherwise).
- Notifications are sent when a new message is received.

**Related User Stories:**
- US-20: Rate Product or Seller
- US-21: Contact Seller
- US-22: Reply to Buyer Messages

**Dependencies:**
- `ratings`, `conversations`, `messages` tables with RLS policies.
- Notification system (EP-08) for message notifications.
- Order data to verify purchase before rating.

**Risks:**
- Abuse of messaging (spam) (mitigated by rate limiting and reporting features).
- Fake ratings (mitigated by requiring a delivered purchase).

---

## EP-08: Notifications

**Priority:** Should

**Description:**
This Epic covers in-app notifications for users. Notifications are created for order status changes, new messages, seller application decisions, and other relevant events. Users can view a list of notifications and mark them as read.

**Objective:**
Keep users informed about important events without leaving the application.

**Success Criteria:**
- Users receive notifications for order updates, new messages, and seller application decisions.
- Notifications are stored in the `notifications` table with a type and payload.
- Users can view a paginated list of their notifications.
- Users can mark individual notifications as read.
- Users can mark all notifications as read.
- Unread notifications are visually distinguished.

**Related User Stories:**
- US-23: Receive Notifications

**Dependencies:**
- `notifications` table with RLS policies.
- RabbitMQ events (OrderPlaced, SellerApproved, MessageSent) trigger notification creation.
- Frontend notification panel.

**Risks:**
- Notification flooding (mitigated by rate limiting and aggregation).
- Missed notifications due to RabbitMQ failures (mitigated by persistence and retry).

---

## EP-09: Security and Compliance

**Priority:** Must

**Description:**
This Epic covers security controls across the stack: input validation, Row Level Security policies, rate limiting, secure headers, and OWASP API Security Top 10 mitigations. Security is integrated from the design phase and enforced in every layer.

**Objective:**
Protect user data, prevent unauthorized access, and ensure the API is resilient against common attacks.

**Success Criteria:**
- All endpoints validate input with Joi schemas.
- Invalid input returns 400 with field-level errors.
- RLS is enabled on all application tables.
- RLS policies enforce ownership and role-based access.
- Rate limiting is applied per IP and per user.
- Helmet sets security headers (CSP, HSTS, X-Frame-Options, etc.).
- CORS is restricted to the frontend origin.
- Secrets are managed via environment variables and GitLab CI/CD.
- OWASP API Security Top 10 mitigations are documented and tested.

**Related User Stories:**
- US-24: Input Validation
- US-25: Row Level Security Policies
- US-26: Rate Limiting and Secure Headers

**Dependencies:**
- PostgreSQL RLS enabled.
- Helmet, express-rate-limit, Joi libraries installed.
- GitLab CI/CD protected variables.

**Risks:**
- Overly restrictive RLS policies breaking legitimate access (mitigated by thorough testing).
- Rate limiting affecting legitimate users (mitigated by generous limits for authenticated users).

---

## EP-10: Performance and Availability

**Priority:** Should

**Description:**
This Epic covers performance optimization and availability measures. It includes defining performance budgets, running k6 performance tests, optimizing database queries and indexes, and monitoring response times. The goal is to ensure the system remains responsive under expected load.

**Objective:**
Deliver a performant and available marketplace that meets user expectations.

**Success Criteria:**
- p95 response time for API endpoints is under 500ms under expected load.
- Performance tests with k6 run in staging before releases.
- Bottlenecks are identified and addressed.
- Database indexes are optimized for common queries.
- Monitoring alerts on error rates and response times.
- System availability is at least 99% during operating hours.

**Related User Stories:**
- US-27: Performance Tests

**Dependencies:**
- k6 scripts in `performance/` directory.
- Staging environment with realistic data.
- Monitoring tools (Render metrics, uptime monitoring).

**Risks:**
- Performance degradation under unexpected load (mitigated by load testing and scaling options).
- Database connection pool exhaustion (mitigated by connection pooling and monitoring).

---

## EP-11: Responsive Frontend

**Priority:** Must

**Description:**
This Epic covers the responsive design of the frontend. The application must work well on desktop, tablet, and mobile devices. The layout adapts using CSS Grid, Flexbox, and media queries. A mobile-first approach is used.

**Objective:**
Provide a consistent and usable experience across all devices.

**Success Criteria:**
- Desktop (1920x1080): full-width layout, all elements visible.
- Tablet (768x1024): adapted grid or stacked layout.
- Mobile (375x667): vertical stacking, hamburger menu, all elements reachable.
- Touch interactions work on touch devices.
- No horizontal scrolling on any device.
- Lighthouse mobile score is at least 80 for performance and accessibility.

**Related User Stories:**
- US-28: Responsive Design

**Dependencies:**
- CSS framework or custom CSS.
- Vite build tool.
- Testing on real devices or browser emulators.

**Risks:**
- Overlooking specific device breakpoints (mitigated by testing on multiple devices).
- CSS framework limitations (mitigated by custom CSS where needed).

---

## EP-12: Infrastructure and DevOps

**Priority:** Must

**Description:**
This Epic covers the CI/CD pipeline, deployment automation, database migrations, and environment configuration. The pipeline runs lint, tests, and build on every merge request. Deployment to staging and production is automated. Migrations run on deployment.

**Objective:**
Enable reliable, repeatable, and automated delivery of the application.

**Success Criteria:**
- GitLab CI/CD pipeline runs lint, unit tests, integration tests, and build.
- Merge requests are blocked if any stage fails.
- Deployments to staging and production are automated.
- Database migrations run on deployment.
- Seeders run in development and staging.
- Environment variables are managed per environment.
- Rollback is possible for backend and frontend.

**Related User Stories:**
- US-29: CI/CD Pipeline
- US-30: Automated Migrations

**Dependencies:**
- GitLab CI/CD configuration (`.gitlab-ci.yml`).
- Render deployment configuration.
- Sequelize migrations and seeders.
- Docker for local development (PostgreSQL, RabbitMQ).

**Risks:**
- Pipeline failures blocking development (mitigated by testing pipeline early).
- Migration errors causing downtime (mitigated by testing migrations in staging and having rollback scripts).

---

## EP-13: Documentation and API Contract

**Priority:** Must

**Description:**
This Epic covers the OpenAPI specification and Swagger UI. The API must be documented with OpenAPI 3.0, including all endpoints, parameters, request/response schemas, and examples. Swagger UI is served in development and staging for exploration and testing.

**Objective:**
Provide a clear, accurate, and testable API contract that serves as the single source of truth for frontend and backend developers.

**Success Criteria:**
- `openapi.yaml` exists in the API repository.
- The specification is valid according to OpenAPI 3.0.
- Every endpoint has a description, parameters, and response schemas.
- Swagger UI is accessible at `/api-docs` in development.
- The specification is updated when endpoints change (enforced in Definition of Done).
- Examples are included for request and response bodies.

**Related User Stories:**
- US-31: OpenAPI Specification
- US-32: Swagger UI

**Dependencies:**
- OpenAPI 3.0 specification file.
- `swagger-ui-express` library.
- Backend routes and controllers.

**Risks:**
- Specification becoming outdated (mitigated by including updates in Definition of Done and code reviews).
- Complex schemas being hard to maintain (mitigated by modularizing the specification).

---

## EP-14: Testing and Quality

**Priority:** Must

**Description:**
This Epic covers unit tests, integration tests, and the testing infrastructure. Unit tests are written with Vitest (backend) and Jasmine (frontend). Integration tests use Vitest + Supertest + Testcontainers to run against real PostgreSQL and RabbitMQ. Coverage targets are 80% for backend and 70% for frontend.

**Objective:**
Ensure the system is reliable, regressions are caught early, and the Definition of Done is enforceable.

**Success Criteria:**
- Unit tests run locally with `npm test` and in CI.
- Integration tests run with Testcontainers and real PostgreSQL/RabbitMQ.
- Backend unit test coverage is at least 80%.
- Frontend unit test coverage is at least 70%.
- Critical paths (authentication, checkout, payment) have integration tests.
- Tests block merge requests on failure.
- Test results are published as artifacts.

**Related User Stories:**
- US-33: Unit Tests
- US-34: Integration Tests

**Dependencies:**
- Vitest, Supertest, Jasmine, Testcontainers installed.
- Docker available in development and CI.
- Test data management strategy.

**Risks:**
- Testcontainers requiring Docker in CI (mitigated by using GitLab CI services or Docker-in-Docker).
- Low test coverage due to time constraints (mitigated by prioritizing critical paths and setting realistic targets).
- Flaky tests undermining confidence (mitigated by isolating tests and using deterministic data).

---

## References
- Artifacts/Product-Backlog
- Artifacts/User-Stories
- Project/High-Level-Requirements
- Project/Use-Cases
- Project/Definition-of-Ready
- Project/Definition-of-Done
- Architecture/Overview