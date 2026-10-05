---
title: Epics-and-Milestones
---
# Epics and Milestones

## Status
Approved by the team on 2026-10-05.

## Purpose
This document provides the exact configuration for creating Epics and Milestones at the subgroup level (`grupo-2`) in GitLab. Epics represent large bodies of work, and Milestones represent time-boxed periods (sprints) and release points. Both are created at the subgroup level and inherited by the `api` and `client` repositories.

## How to Create Epics in GitLab

1. Navigate to the subgroup: `https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2`
2. In the left sidebar, go to **Epics** > **New epic**.
3. Enter the **Title**, **Description**, **Assignees**, **Labels**, **Parent**, **Milestone**, **Start date**, **Due date**, **Health status**, and **Color** exactly as specified below.
4. Click **Create epic**.
5. Repeat for each epic.

**Note:** Only epics with the `epic::` labels and Must/Should priority are created. All 14 epics are listed below.

## How to Create Milestones in GitLab

1. Navigate to the subgroup: `https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2`
2. In the left sidebar, go to **Issues** > **Milestones** > **New milestone**.
3. Enter the **Title**, **Start date**, **Due date**, and **Description** exactly as specified below.
4. Click **Create milestone**.
5. Repeat for each milestone.

---

# Milestones

## Sprint Milestones

### Sprint 1

| Field | Value |
|-------|-------|
| Title | `Sprint 1` |
| Start Date | 2026-10-06 |
| Due Date | 2026-10-13 |
| Description | See below |

**Description (markdown):**
```markdown
## Sprint 1

**Dates:** October 6, 2026 – October 13, 2026
**Scrum Master:** Alejandro Botina (@CodeWithBotinaOficial)
**Tech Lead:** Alejandro Botina (@CodeWithBotinaOficial)
**Product Owner:** Juan Esteves (@juan.esteves.jalauniversity)

### Sprint Goal
Set up the project foundation and deliver the first vertical slice of authentication and security.

### Sprint Backlog
- US-01: Buyer Registration
- US-02: Buyer Login
- US-29: CI/CD Pipeline
- US-30: Automated Migrations
- US-24: Input Validation (deferred if capacity insufficient)
- US-25: Row Level Security Policies (deferred if capacity insufficient)

### Ceremonies
- Planning: 2026-10-06 (85 min)
- Daily Scrums: 2026-10-07 to 2026-10-12
- Review: 2026-10-13
- Retrospective: 2026-10-13

### References
- [Sprint 1 Wiki Page](Sprints/Sprint-01)
- [Sprint 1 Planning Notes](Artifacts/Meeting-Notes/Sprint-01-Planning)
- [Sprint 1 Retrospective](Artifacts/Retrospectives/Sprint-01-Retrospective)
```

---

### Sprint 2

| Field | Value |
|-------|-------|
| Title | `Sprint 2` |
| Start Date | 2026-10-13 |
| Due Date | 2026-10-20 |
| Description | See below |

**Description (markdown):**
```markdown
## Sprint 2

**Dates:** October 13, 2026 – October 20, 2026
**Scrum Master:** Agustin Mounier (@agusmounier)
**Tech Lead:** Agustin Mounier (@agusmounier)
**Product Owner:** Juan Esteves (@juan.esteves.jalauniversity)

### Sprint Goal
Deliver product catalog, search, and complete the security foundation.

### Sprint Backlog
- US-05: Browse Catalog
- US-06: Search Products
- US-07: View Product Detail
- US-24: Input Validation (if not completed in Sprint 1)
- US-25: Row Level Security Policies (if not completed in Sprint 1)
- US-26: Rate Limiting and Secure Headers

### References
- [Sprint 2 Wiki Page](Sprints/Sprint-02)
```

---

### Sprint 3

| Field | Value |
|-------|-------|
| Title | `Sprint 3` |
| Start Date | 2026-10-20 |
| Due Date | 2026-10-27 |
| Description | See below |

**Description (markdown):**
```markdown
## Sprint 3

**Dates:** October 20, 2026 – October 27, 2026
**Scrum Master:** Leonardo Pitre (@Leotopo)
**Tech Lead:** Leonardo Pitre (@Leotopo)
**Product Owner:** Juan Esteves (@juan.esteves.jalauniversity)

### Sprint Goal
Deliver the shopping cart and checkout flow with transactional integrity.

### Sprint Backlog
- US-08: Add to Cart
- US-09: Update or Remove Cart Items
- US-10: Checkout
- US-30: Automated Migrations (if not completed in Sprint 1)

### References
- [Sprint 3 Wiki Page](Sprints/Sprint-03)
```

---

### Sprint 4

| Field | Value |
|-------|-------|
| Title | `Sprint 4` |
| Start Date | 2026-10-27 |
| Due Date | 2026-11-03 |
| Description | See below |

**Description (markdown):**
```markdown
## Sprint 4

**Dates:** October 27, 2026 – November 3, 2026
**Scrum Master:** Gabriel Mamani (@Gadrilee)
**Tech Lead:** Gabriel Mamani (@Gadrilee)
**Product Owner:** Juan Esteves (@juan.esteves.jalauniversity)

### Sprint Goal
Deliver order management and seller application workflow. Midterm release.

### Sprint Backlog
- US-11: View Order History
- US-12: Seller View Orders
- US-13: Update Order Status
- US-14: Apply as Seller
- US-15: Approve or Reject Seller Application

### Midterm Release
This sprint ends with the Midterm Release. Partial delivery is evaluated by the Product Owner.

### References
- [Sprint 4 Wiki Page](Sprints/Sprint-04)
- [Midterm Release Milestone](#midterm-release)
```

---

### Sprint 5

| Field | Value |
|-------|-------|
| Title | `Sprint 5` |
| Start Date | 2026-11-03 |
| Due Date | 2026-11-10 |
| Description | See below |

**Description (markdown):**
```markdown
## Sprint 5

**Dates:** November 3, 2026 – November 10, 2026
**Scrum Master:** Alejandro Botina (@CodeWithBotinaOficial)
**Tech Lead:** Alejandro Botina (@CodeWithBotinaOficial)
**Product Owner:** Juan Esteves (@juan.esteves.jalauniversity)

### Sprint Goal
Deliver seller product management and ratings.

### Sprint Backlog
- US-16: Create and Publish Product
- US-17: Unpublish Product
- US-20: Rate Product or Seller
- US-28: Responsive Design

### References
- [Sprint 5 Wiki Page](Sprints/Sprint-05)
```

---

### Sprint 6

| Field | Value |
|-------|-------|
| Title | `Sprint 6` |
| Start Date | 2026-11-10 |
| Due Date | 2026-11-17 |
| Description | See below |

**Description (markdown):**
```markdown
## Sprint 6

**Dates:** November 10, 2026 – November 17, 2026
**Scrum Master:** Agustin Mounier (@agusmounier)
**Tech Lead:** Agustin Mounier (@agusmounier)
**Product Owner:** Juan Esteves (@juan.esteves.jalauniversity)

### Sprint Goal
Deliver communication, notifications, and administration.

### Sprint Backlog
- US-21: Contact Seller
- US-22: Reply to Buyer Messages
- US-23: Receive Notifications
- US-18: View Reports
- US-19: Manage Categories

### References
- [Sprint 6 Wiki Page](Sprints/Sprint-06)
```

---

### Sprint 7

| Field | Value |
|-------|-------|
| Title | `Sprint 7` |
| Start Date | 2026-11-17 |
| Due Date | 2026-11-24 |
| Description | See below |

**Description (markdown):**
```markdown
## Sprint 7

**Dates:** November 17, 2026 – November 24, 2026
**Scrum Master:** Gabriel Mamani (@Gadrilee)
**Tech Lead:** Gabriel Mamani (@Gadrilee)
**Product Owner:** Juan Esteves (@juan.esteves.jalauniversity)

### Sprint Goal
Complete testing, documentation, and final release.

### Sprint Backlog
- US-31: OpenAPI Specification
- US-32: Swagger UI
- US-33: Unit Tests
- US-34: Integration Tests
- US-27: Performance Tests

### Final Release
This sprint ends with the Final Release. The complete project is presented to the Product Owner.

### References
- [Sprint 7 Wiki Page](Sprints/Sprint-07)
- [Final Release Milestone](#final-release)
```

---

## Release Milestones

### Midterm Release

| Field | Value |
|-------|-------|
| Title | `Midterm Release` |
| Start Date | 2026-10-06 |
| Due Date | 2026-11-03 |
| Description | See below |

**Description (markdown):**
```markdown
## Midterm Release

**Date:** November 3, 2026 (end of Sprint 4)
**Scope:** Partial delivery of the Qatu Marketplace capstone project.

### Included Epics
- EP-01: Authentication and User Management
- EP-02: Product Catalog and Search
- EP-03: Shopping Cart and Checkout
- EP-04: Order Management
- EP-05: Seller Management
- EP-09: Security and Compliance (partial)
- EP-12: Infrastructure and DevOps (partial)
- EP-14: Testing and Quality (partial)

### Deliverables
- Working authentication (registration, login)
- Product catalog and search
- Shopping cart and checkout
- Order management
- Seller application and approval
- CI/CD pipeline
- Database migrations
- Unit tests for delivered features
- API documentation for delivered endpoints

### Evaluation
The Product Owner evaluates the partial delivery during the Sprint 4 Review. Feedback is incorporated into Sprints 5 to 7.
```

---

### Final Release

| Field | Value |
|-------|-------|
| Title | `Final Release` |
| Start Date | 2026-10-06 |
| Due Date | 2026-11-24 |
| Description | See below |

**Description (markdown):**
```markdown
## Final Release

**Date:** November 24, 2026 (end of Sprint 7)
**Scope:** Complete delivery of the Qatu Marketplace capstone project.

### Included Epics
- All 14 Epics (EP-01 to EP-14)

### Deliverables
- Fully functional marketplace (catalog, cart, checkout, orders, seller management, administration, ratings, messaging, notifications)
- Complete API documentation (OpenAPI + Swagger UI)
- Unit and integration tests with coverage targets met
- Performance test results
- Security controls (OWASP API Security Top 10 mitigations)
- Responsive frontend
- CI/CD pipeline with automated deployment
- Complete Wiki documentation
- Sprint artifacts (meeting notes, retrospectives, reports)

### Evaluation
The Product Owner evaluates the complete delivery during the Sprint 7 Review. This is the final evaluation of the capstone project.
```

---

# Epics

## Epic Configuration Table

| Epic ID | Title | Assignees | Labels | Parent | Milestone | Start Date | Due Date | Health Status | Color |
|---------|-------|-----------|--------|--------|-----------|------------|----------|---------------|-------|
| EP-01 | Authentication and User Management | All members | `epic::authentication`, `priority::must`, `component::backend`, `component::frontend` | None | Midterm Release | 2026-10-06 | 2026-10-20 | On track | `#1D76DB` |
| EP-02 | Product Catalog and Search | All members | `epic::catalog`, `priority::must`, `component::backend`, `component::frontend` | None | Midterm Release | 2026-10-13 | 2026-10-27 | On track | `#0E8A16` |
| EP-03 | Shopping Cart and Checkout | All members | `epic::cart`, `priority::must`, `component::backend`, `component::frontend`, `component::database` | None | Midterm Release | 2026-10-20 | 2026-11-03 | On track | `#FBCA04` |
| EP-04 | Order Management | All members | `epic::orders`, `priority::must`, `component::backend`, `component::frontend` | None | Midterm Release | 2026-10-27 | 2026-11-03 | On track | `#D93F0B` |
| EP-05 | Seller Management | All members | `epic::seller`, `priority::must`, `component::backend`, `component::frontend`, `component::database` | None | Midterm Release | 2026-10-27 | 2026-11-10 | On track | `#5319E7` |
| EP-06 | Administration and Reporting | All members | `epic::admin`, `priority::should`, `component::backend`, `component::frontend` | None | Final Release | 2026-11-10 | 2026-11-17 | On track | `#B60205` |
| EP-07 | Ratings and Communication | All members | `epic::ratings`, `priority::should`, `component::backend`, `component::frontend`, `component::database` | None | Final Release | 2026-11-03 | 2026-11-17 | On track | `#C2E0C6` |
| EP-08 | Notifications | All members | `epic::notifications`, `priority::should`, `component::backend`, `component::frontend`, `component::infrastructure` | None | Final Release | 2026-11-10 | 2026-11-17 | On track | `#BFD4F2` |
| EP-09 | Security and Compliance | All members | `epic::security`, `priority::must`, `component::backend`, `component::database`, `security` | None | Midterm Release | 2026-10-06 | 2026-11-03 | On track | `#000000` |
| EP-10 | Performance and Availability | All members | `epic::performance`, `priority::should`, `component::backend`, `component::infrastructure` | None | Final Release | 2026-11-10 | 2026-11-24 | On track | `#E99695` |
| EP-11 | Responsive Frontend | All members | `epic::frontend`, `priority::must`, `component::frontend` | None | Midterm Release | 2026-10-13 | 2026-11-10 | On track | `#F9D0C4` |
| EP-12 | Infrastructure and DevOps | All members | `epic::devops`, `priority::must`, `component::infrastructure`, `component::backend`, `component::frontend` | None | Final Release | 2026-10-06 | 2026-11-24 | On track | `#006B75` |
| EP-13 | Documentation and API Contract | All members | `epic::documentation`, `priority::must`, `component::backend`, `type::documentation` | None | Final Release | 2026-11-17 | 2026-11-24 | On track | `#0075CA` |
| EP-14 | Testing and Quality | All members | `epic::testing`, `priority::must`, `component::backend`, `component::frontend`, `technical-debt` | None | Final Release | 2026-10-06 | 2026-11-24 | On track | `#D4C5F9` |

**Notes:**
- **Assignees:** All members are assigned to every epic because the team is small (4 members) and works collaboratively. Individual issues within each epic are assigned to specific members.
- **Parent:** No epic has a parent epic. All 14 epics are top-level.
- **Health Status:** All epics start as "On track" because the project has just begun. Health status is updated during sprint reviews.
- **Color:** Colors match the `epic::` labels defined in `Methodology/Labels`.
- **Dates:** Start and due dates reflect the expected active period for each epic. They may overlap because epics are developed in parallel across sprints.

---

## Epic Descriptions for GitLab

The following markdown content is used in the **Description** field of each epic in GitLab. Each description is a condensed version of the full Wiki page, with a link back to the Wiki for details.

### EP-01: Authentication and User Management

```markdown
## Description
User identity, authentication, and profile management. Includes registration, login, social login (optional), and profile viewing/editing. Roles: buyer (default), seller (after approval), admin (internal). Authentication delegated to Supabase Auth.

## Objective
Enable users to securely create accounts, authenticate, and manage their profiles, with role-based access control enforced by Supabase Auth and PostgreSQL Row Level Security.

## Success Criteria
- Users can register with email and password.
- Users can log in and receive a valid JWT.
- Users can log in with a social provider if configured.
- Users can view and edit their own profile.
- Buyer role assigned by default; seller role after admin approval; admin role seeded.
- Unauthenticated users receive 401; unauthorized users receive 403.
- Authentication endpoints rate-limited (10 req/min per IP).

## Related User Stories
- US-01: Buyer Registration
- US-02: Buyer Login
- US-03: Social Login
- US-04: Profile Management

## Dependencies
- Supabase Auth project per environment.
- JWT secret in backend environment variables.
- `profiles`, `roles`, `user_roles` tables with RLS policies.

## Risks
- Supabase Auth integration complexity (mitigated by spike SP-03).
- Social login configuration delays (mitigated by Could priority).

## References
- [Artifacts/Epics](Artifacts/Epics)
- [Project/Use-Cases](Project/Use-Cases)
- [Architecture/Security](Architecture/Security)
```

### EP-02: Product Catalog and Search

```markdown
## Description
Public product catalog, search, and product detail pages. Buyers browse published products, search by keyword and filters (category, price range), and view detailed product information including JSONB attributes and ratings.

## Objective
Provide a fast, intuitive, and responsive product discovery experience for buyers, with flexible search and filtering capabilities.

## Success Criteria
- Published products visible without authentication.
- Catalog paginated (20 per page default, max 100).
- Search matches name and description.
- Filters: category, price range, seller.
- Product detail includes all fields and seller info.
- Unpublished or non-existent products return 404.
- Catalog page loads in under 1 second.
- Search results sorted predictably (newest first by default).

## Related User Stories
- US-05: Browse Catalog
- US-06: Search Products
- US-07: View Product Detail

## Dependencies
- `products` and `categories` tables with indexes.
- GIN index on `products.attributes`.
- Seed data for categories.
- RLS policies for public read of published products.

## Risks
- Performance degradation with large catalogs (mitigated by indexes and pagination).
- Complex search queries slowing the database (mitigated by limiting search fields and full-text search).

## References
- [Artifacts/Epics](Artifacts/Epics)
- [Architecture/Data-Model](Architecture/Data-Model)
```

### EP-03: Shopping Cart and Checkout

```markdown
## Description
Shopping cart and checkout process. Authenticated buyers add products, update quantities, remove items, and clear the cart. Checkout creates an order, decrements inventory, creates a payment record, clears the cart, and publishes an `OrderPlaced` event to RabbitMQ. Entire checkout is a single database transaction.

## Objective
Provide a seamless and reliable purchase flow that guarantees data integrity and triggers asynchronous processing.

## Success Criteria
- Authenticated buyers can add, update, and remove cart items.
- Cart totals recalculated accurately.
- Checkout validates stock before committing.
- Order creation, inventory decrement, payment record, and cart clearing are atomic.
- `OrderPlaced` event published after successful checkout.
- Insufficient stock returns 422 and rolls back.
- Concurrent checkouts for last unit result in only one success.
- Unauthenticated users redirected to login.

## Related User Stories
- US-08: Add to Cart
- US-09: Update or Remove Cart Items
- US-10: Checkout

## Dependencies
- `cart_items`, `orders`, `order_items`, `payments` tables.
- RabbitMQ exchange and queue for `OrderPlaced`.
- RLS policies for cart and orders.
- Inventory management logic.

## Risks
- Race conditions during concurrent checkouts (mitigated by transactions and row-level locking).
- RabbitMQ publish failures after commit (mitigated by outbox pattern or retry).
- Payment gateway simulation complexity (mitigated by stub service).

## References
- [Artifacts/Epics](Artifacts/Epics)
- [Architecture/Data-Model](Architecture/Data-Model)
- [Architecture/Backend](Architecture/Backend)
```

### EP-04: Order Management

```markdown
## Description
Order viewing and status management for buyers and sellers. Buyers view their order history. Sellers view orders containing their products and update status (confirmed, shipped, delivered, cancelled). Status transitions validated. Notifications sent to buyers on status change.

## Objective
Provide visibility and control over orders for both buyers and sellers, ensuring a smooth fulfillment process.

## Success Criteria
- Buyers see only their own orders (paginated).
- Sellers see only orders containing their products.
- Sellers update status according to allowed transitions.
- Invalid transitions return 422.
- Buyers receive notification on status change.
- Sellers cannot access orders without their products (403).
- Order history shows ID, date, status, total.

## Related User Stories
- US-11: View Order History
- US-12: Seller View Orders
- US-13: Update Order Status

## Dependencies
- `orders` and `order_items` tables with RLS policies.
- Notification system (EP-08) for status change notifications.
- Domain logic for valid status transitions.

## Risks
- Complex status transition rules causing bugs (mitigated by state machine and unit tests).
- Sellers attempting to update orders not belonging to them (mitigated by RLS and middleware).

## References
- [Artifacts/Epics](Artifacts/Epics)
- [Project/Use-Cases](Project/Use-Cases)
```

### EP-05: Seller Management

```markdown
## Description
Seller lifecycle: applying to become a seller, admin approval, and managing a store with product creation, publishing, and unpublishing. Buyers submit applications. Admins approve or reject. Approved sellers get the `seller` role. Products support JSONB attributes.

## Objective
Enable controlled onboarding of sellers and provide them with tools to manage their product catalog.

## Success Criteria
- Buyers submit seller applications with business details.
- Duplicate pending applications rejected (409).
- Only admins list and review applications.
- Admin approval assigns `seller` role and publishes `SellerApproved` event.
- Admin rejection updates status and notifies applicant.
- Sellers create, publish, and unpublish products.
- Only owning seller can modify their products (RLS enforced).
- Published products appear in public catalog; unpublished do not.

## Related User Stories
- US-14: Apply as Seller
- US-15: Approve or Reject Seller Application
- US-16: Create and Publish Product
- US-17: Unpublish Product

## Dependencies
- `seller_applications` table with RLS policies.
- `products` table with seller ownership.
- RabbitMQ for `SellerApproved` and `SellerRejected` events.
- Admin role seeded.

## Risks
- Admin approval workflow delays (mitigated by clear UI and notifications).
- Invalid product data being published (mitigated by Joi validation and domain rules).
- Seller unpublishing products with pending orders (mitigated by checking order status).

## References
- [Artifacts/Epics](Artifacts/Epics)
- [Architecture/Data-Model](Architecture/Data-Model)
```

### EP-06: Administration and Reporting

```markdown
## Description
Administration panel and reporting features. Admins view sales, user, and product statistics. Admins manage product categories (create, update, delete). Reports aggregated from the database.

## Objective
Provide administrators with the insights needed to monitor marketplace health and manage the category taxonomy.

## Success Criteria
- Admins view sales reports (revenue, orders by period).
- Admins view user reports (buyers, sellers, pending applications).
- Admins view product reports (published, draft, unpublished, top-selling).
- Admins create, update, and delete categories.
- Deleting a category with products returns 409.
- Non-admins receive 403.

## Related User Stories
- US-18: View Reports
- US-19: Manage Categories

## Dependencies
- Aggregation queries on `orders`, `order_items`, `products`, `profiles`, `seller_applications`.
- `categories` table with RLS policies.
- Admin role seeded.

## Risks
- Complex aggregation queries impacting performance (mitigated by read replicas or materialized views).
- Category deletion causing orphaned products (mitigated by restricting deletion when products exist).

## References
- [Artifacts/Epics](Artifacts/Epics)
- [Architecture/API-Design](Architecture/API-Design)
```

### EP-07: Ratings and Communication

```markdown
## Description
Buyer ratings for products and sellers, and buyer-seller communication about specific products. Buyers rate only after a delivered purchase. Ratings include 1-5 score and optional comment. Conversations created between buyer and seller, optionally linked to a product. Messages stored and participants notified.

## Objective
Build trust through ratings and enable direct communication between buyers and sellers.

## Success Criteria
- Buyers rate only with a delivered order for that product/seller.
- Duplicate ratings rejected (409).
- Average ratings calculated and displayed.
- Buyers and sellers start conversations about products.
- Existing conversations reused.
- Messages stored and viewable by participants.
- Only participants access messages (403 otherwise).
- Notifications sent on new message.

## Related User Stories
- US-20: Rate Product or Seller
- US-21: Contact Seller
- US-22: Reply to Buyer Messages

## Dependencies
- `ratings`, `conversations`, `messages` tables with RLS policies.
- Notification system (EP-08) for message notifications.
- Order data to verify purchase before rating.

## Risks
- Abuse of messaging (mitigated by rate limiting and reporting).
- Fake ratings (mitigated by requiring delivered purchase).

## References
- [Artifacts/Epics](Artifacts/Epics)
- [Architecture/Data-Model](Architecture/Data-Model)
```

### EP-08: Notifications

```markdown
## Description
In-app notifications for users. Created for order status changes, new messages, seller application decisions, and other relevant events. Users view a list and mark as read.

## Objective
Keep users informed about important events without leaving the application.

## Success Criteria
- Users receive notifications for order updates, new messages, and seller application decisions.
- Notifications stored with type and payload.
- Users view paginated list.
- Users mark individual notifications as read.
- Users mark all as read.
- Unread notifications visually distinguished.

## Related User Stories
- US-23: Receive Notifications

## Dependencies
- `notifications` table with RLS policies.
- RabbitMQ events (`OrderPlaced`, `SellerApproved`, `MessageSent`) trigger notification creation.
- Frontend notification panel.

## Risks
- Notification flooding (mitigated by rate limiting and aggregation).
- Missed notifications due to RabbitMQ failures (mitigated by persistence and retry).

## References
- [Artifacts/Epics](Artifacts/Epics)
- [Architecture/Overview](Architecture/Overview)
```

### EP-09: Security and Compliance

```markdown
## Description
Security controls across the stack: input validation, Row Level Security policies, rate limiting, secure headers, and OWASP API Security Top 10 mitigations. Security integrated from design and enforced in every layer.

## Objective
Protect user data, prevent unauthorized access, and ensure the API is resilient against common attacks.

## Success Criteria
- All endpoints validate input with Joi schemas.
- Invalid input returns 400 with field-level errors.
- RLS enabled on all application tables.
- RLS policies enforce ownership and role-based access.
- Rate limiting per IP and per user.
- Helmet sets security headers (CSP, HSTS, X-Frame-Options).
- CORS restricted to frontend origin.
- Secrets managed via environment variables and GitLab CI/CD.
- OWASP API Security Top 10 mitigations documented and tested.

## Related User Stories
- US-24: Input Validation
- US-25: Row Level Security Policies
- US-26: Rate Limiting and Secure Headers

## Dependencies
- PostgreSQL RLS enabled.
- Helmet, express-rate-limit, Joi libraries installed.
- GitLab CI/CD protected variables.

## Risks
- Overly restrictive RLS policies breaking legitimate access (mitigated by testing).
- Rate limiting affecting legitimate users (mitigated by generous limits for authenticated users).

## References
- [Artifacts/Epics](Artifacts/Epics)
- [Architecture/Security](Architecture/Security)
```

### EP-10: Performance and Availability

```markdown
## Description
Performance optimization and availability measures. Includes performance budgets, k6 performance tests, query and index optimization, and response time monitoring.

## Objective
Deliver a performant and available marketplace that meets user expectations.

## Success Criteria
- p95 API response time under 500ms under expected load.
- k6 performance tests run in staging before releases.
- Bottlenecks identified and addressed.
- Database indexes optimized for common queries.
- Monitoring alerts on error rates and response times.
- System availability at least 99% during operating hours.

## Related User Stories
- US-27: Performance Tests

## Dependencies
- k6 scripts in `performance/` directory.
- Staging environment with realistic data.
- Monitoring tools (Render metrics, uptime monitoring).

## Risks
- Performance degradation under unexpected load (mitigated by load testing and scaling options).
- Database connection pool exhaustion (mitigated by connection pooling and monitoring).

## References
- [Artifacts/Epics](Artifacts/Epics)
- [Architecture/Testing-Strategy](Architecture/Testing-Strategy)
```

### EP-11: Responsive Frontend

```markdown
## Description
Responsive design of the frontend. Works well on desktop, tablet, and mobile devices. Layout adapts using CSS Grid, Flexbox, and media queries. Mobile-first approach.

## Objective
Provide a consistent and usable experience across all devices.

## Success Criteria
- Desktop (1920x1080): full-width layout, all elements visible.
- Tablet (768x1024): adapted grid or stacked layout.
- Mobile (375x667): vertical stacking, hamburger menu, all elements reachable.
- Touch interactions work on touch devices.
- No horizontal scrolling on any device.
- Lighthouse mobile score at least 80 for performance and accessibility.

## Related User Stories
- US-28: Responsive Design

## Dependencies
- CSS framework or custom CSS.
- Vite build tool.
- Testing on real devices or browser emulators.

## Risks
- Overlooking specific device breakpoints (mitigated by testing on multiple devices).
- CSS framework limitations (mitigated by custom CSS where needed).

## References
- [Artifacts/Epics](Artifacts/Epics)
- [Architecture/Frontend](Architecture/Frontend)
```

### EP-12: Infrastructure and DevOps

```markdown
## Description
CI/CD pipeline, deployment automation, database migrations, and environment configuration. Pipeline runs lint, tests, and build on every merge request. Deployment to staging and production is automated. Migrations run on deployment.

## Objective
Enable reliable, repeatable, and automated delivery of the application.

## Success Criteria
- GitLab CI/CD pipeline runs lint, unit tests, integration tests, and build.
- Merge requests blocked if any stage fails.
- Deployments to staging and production automated.
- Database migrations run on deployment.
- Seeders run in development and staging.
- Environment variables managed per environment.
- Rollback possible for backend and frontend.

## Related User Stories
- US-29: CI/CD Pipeline
- US-30: Automated Migrations

## Dependencies
- GitLab CI/CD configuration (`.gitlab-ci.yml`).
- Render deployment configuration.
- Sequelize migrations and seeders.
- Docker for local development (PostgreSQL, RabbitMQ).

## Risks
- Pipeline failures blocking development (mitigated by testing pipeline early).
- Migration errors causing downtime (mitigated by testing migrations in staging and having rollback scripts).

## References
- [Artifacts/Epics](Artifacts/Epics)
- [Architecture/Deployment-and-Environments](Architecture/Deployment-and-Environments)
```

### EP-13: Documentation and API Contract

```markdown
## Description
OpenAPI specification and Swagger UI. API documented with OpenAPI 3.0, including all endpoints, parameters, request/response schemas, and examples. Swagger UI served in development and staging.

## Objective
Provide a clear, accurate, and testable API contract that serves as the single source of truth.

## Success Criteria
- `openapi.yaml` exists in the API repository.
- Specification valid according to OpenAPI 3.0.
- Every endpoint has description, parameters, and response schemas.
- Swagger UI accessible at `/api-docs` in development.
- Specification updated when endpoints change (Definition of Done).
- Examples included for request and response bodies.

## Related User Stories
- US-31: OpenAPI Specification
- US-32: Swagger UI

## Dependencies
- OpenAPI 3.0 specification file.
- `swagger-ui-express` library.
- Backend routes and controllers.

## Risks
- Specification becoming outdated (mitigated by Definition of Done and code reviews).
- Complex schemas hard to maintain (mitigated by modularizing the specification).

## References
- [Artifacts/Epics](Artifacts/Epics)
- [Architecture/API-Design](Architecture/API-Design)
```

### EP-14: Testing and Quality

```markdown
## Description
Unit tests, integration tests, and testing infrastructure. Unit tests with Vitest (backend) and Jasmine (frontend). Integration tests with Vitest + Supertest + Testcontainers against real PostgreSQL and RabbitMQ. Coverage targets: 80% backend, 70% frontend.

## Objective
Ensure the system is reliable, regressions are caught early, and the Definition of Done is enforceable.

## Success Criteria
- Unit tests run locally and in CI.
- Integration tests with Testcontainers and real PostgreSQL/RabbitMQ.
- Backend unit test coverage at least 80%.
- Frontend unit test coverage at least 70%.
- Critical paths (authentication, checkout, payment) have integration tests.
- Tests block merge requests on failure.
- Test results published as artifacts.

## Related User Stories
- US-33: Unit Tests
- US-34: Integration Tests

## Dependencies
- Vitest, Supertest, Jasmine, Testcontainers installed.
- Docker available in development and CI.
- Test data management strategy.

## Risks
- Testcontainers requiring Docker in CI (mitigated by GitLab CI services or Docker-in-Docker).
- Low test coverage due to time constraints (mitigated by prioritizing critical paths and realistic targets).
- Flaky tests undermining confidence (mitigated by isolating tests and deterministic data).

## References
- [Artifacts/Epics](Artifacts/Epics)
- [Architecture/Testing-Strategy](Architecture/Testing-Strategy)
```

---

## Health Status Guidelines

| Status | When to Use |
|--------|-------------|
| On track | The epic is progressing as planned. No blockers or risks are currently impacting it. |
| Needs attention | The epic has minor risks or delays that require monitoring but are not yet critical. |
| At risk | The epic is significantly behind schedule or has major blockers that threaten its completion. |

Health status is reviewed and updated during Sprint Reviews and Retrospectives.

## References
- Methodology/Labels
- Artifacts/Epics
- Artifacts/Product-Backlog
- Sprints/Sprint-01 to Sprints/Sprint-07
- Architecture/Overview