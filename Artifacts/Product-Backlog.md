---
title: Product-Backlog
---
# Product Backlog

## Status
Draft approved by the team on 2026-10-04. The backlog is maintained in GitLab as Epics and Issues. This page provides an overview of the structure, prioritization, and initial items.

## Purpose
The Product Backlog is the single source of truth for all work to be done on the Qatu Marketplace project. It is a prioritized list of Epics, User Stories, and Tasks that deliver value to the product. The backlog is dynamic and evolves as the project progresses.

## Prioritization Method
The team uses the MoSCoW method:

- **Must have:** Critical for the project to function. Without these, the product is not viable.
- **Should have:** Important but not critical. Workarounds may exist, but these add significant value.
- **Could have:** Nice to have. Included if time and resources permit.
- **Won't have:** Explicitly out of scope for this project.

## Backlog Structure in GitLab

- **Epics:** High-level features or functional areas. Created at the group level.
- **Issues:** User Stories, Tasks, Bugs, and Spikes. Created at the group level and assigned to the appropriate repository (`api` or `client`).
- **Milestones:** Represent sprints (Sprint 1 to Sprint 7) and major releases (Midterm, Final).
- **Labels:** Used to categorize and filter issues. See the Labels section below.
- **Board:** A Kanban board is used to visualize the flow of work (To Do, In Progress, Review, Done).

## Epics

| Epic ID | Epic Title | Priority | Description |
|---------|------------|----------|-------------|
| EP-01 | Authentication and User Management | Must | User registration, login, social login, profile management, role assignment (buyer, seller, admin). |
| EP-02 | Product Catalog and Search | Must | Browse, search, and view product details. Category management. |
| EP-03 | Shopping Cart and Checkout | Must | Add to cart, update quantities, remove items, checkout, create order. |
| EP-04 | Order Management | Must | View orders (buyer), manage orders (seller), update order status, order history. |
| EP-05 | Seller Management | Must | Apply as seller, admin approval, manage store, publish/unpublish products. |
| EP-06 | Administration and Reporting | Should | Admin panel, approve sellers, view reports and statistics, manage categories. |
| EP-07 | Ratings and Communication | Should | Rate products and sellers after purchase, buyer-seller messaging about products. |
| EP-08 | Notifications | Should | In-app notifications for order events, seller approval, messages. |
| EP-09 | Security and Compliance | Must | OWASP API Security Top 10 mitigations, input validation, RLS policies, secure headers, rate limiting. |
| EP-10 | Performance and Availability | Should | Optimize queries, caching, performance testing with k6, monitoring. |
| EP-11 | Responsive Frontend | Must | Mobile-first, responsive design across devices. |
| EP-12 | Infrastructure and DevOps | Must | GitLab CI/CD, deployment to Render, database migrations, RabbitMQ provisioning, environment configuration. |
| EP-13 | Documentation and API Contract | Must | OpenAPI specification, Swagger UI, Wiki documentation. |
| EP-14 | Testing and Quality | Must | Unit, integration, performance tests. Coverage targets. Definition of Done enforcement. |

## Initial User Stories

User stories follow the format: "As a [role], I want [feature], so that [benefit]."

| Story ID | Epic | User Story | Priority | Estimate (SP) | Status |
|----------|------|------------|----------|---------------|--------|
| US-01 | EP-01 | As a visitor, I want to register as a buyer so that I can purchase products. | Must | 3 | Done |
| US-02 | EP-01 | As a buyer, I want to log in so that I can access my account. | Must | 2 | Done |
| US-03 | EP-01 | As a buyer, I want to log in with a social provider so that I can access my account without a password. | Could | 5 | To Do |
| US-04 | EP-01 | As a buyer, I want to view and edit my profile so that my information is up to date. | Should | 3 | To Do |
| US-05 | EP-02 | As a buyer, I want to browse the product catalog so that I can discover products. | Must | 3 | Done |
| US-06 | EP-02 | As a buyer, I want to search for products by keyword and filters so that I can find what I need. | Must | 5 | Done |
| US-07 | EP-02 | As a buyer, I want to view product details so that I can make an informed purchase decision. | Must | 3 | Done |
| US-08 | EP-03 | As a buyer, I want to add products to my cart so that I can purchase multiple items at once. | Must | 3 | Done |
| US-09 | EP-03 | As a buyer, I want to update or remove items in my cart so that I can control my order. | Must | 2 | Done |
| US-10 | EP-03 | As a buyer, I want to checkout so that I can place an order. | Must | 8 | Done |
| US-11 | EP-04 | As a buyer, I want to view my order history so that I can track my purchases. | Must | 3 | Done |
| US-12 | EP-04 | As a seller, I want to view orders for my products so that I can fulfill them. | Must | 5 | To Do |
| US-13 | EP-04 | As a seller, I want to update the order status so that buyers know the progress. | Must | 3 | To Do |
| US-14 | EP-05 | As a buyer, I want to apply to become a seller so that I can sell products. | Must | 5 | To Do |
| US-15 | EP-05 | As an admin, I want to approve or reject seller applications so that only legitimate sellers can sell. | Must | 5 | To Do |
| US-16 | EP-05 | As a seller, I want to create and publish a product so that buyers can see it. | Must | 5 | To Do |
| US-17 | EP-05 | As a seller, I want to unpublish a product so that it is no longer available. | Must | 2 | To Do |
| US-18 | EP-06 | As an admin, I want to view sales, user, and product reports so that I can monitor the marketplace. | Should | 8 | To Do |
| US-19 | EP-06 | As an admin, I want to manage categories so that products are organized. | Should | 3 | To Do |
| US-20 | EP-07 | As a buyer, I want to rate a product or seller after purchase so that I can share my experience. | Should | 5 | To Do |
| US-21 | EP-07 | As a buyer, I want to contact a seller about a product so that I can ask questions. | Should | 5 | To Do |
| US-22 | EP-07 | As a seller, I want to reply to buyer messages so that I can provide support. | Should | 3 | To Do |
| US-23 | EP-08 | As a user, I want to receive notifications for order updates and messages so that I stay informed. | Should | 5 | To Do |
| US-24 | EP-09 | As a security-conscious developer, I want input validation on all endpoints so that the API is protected against injection and malformed data. | Must | 5 | Done |
| US-25 | EP-09 | As a security-conscious developer, I want RLS policies on all tables so that data access is restricted by role and ownership. | Must | 8 | To Do |
| US-26 | EP-09 | As a security-conscious developer, I want rate limiting and secure headers so that the API is hardened. | Must | 3 | To Do |
| US-27 | EP-10 | As a developer, I want to run performance tests with k6 so that I can identify bottlenecks before release. | Should | 5 | To Do |
| US-28 | EP-11 | As a buyer, I want the frontend to be responsive so that I can use it on any device. | Must | 8 | To Do |
| US-29 | EP-12 | As a developer, I want a CI/CD pipeline that runs lint, tests, and build so that merges are safe. | Must | 5 | Done |
| US-30 | EP-12 | As a developer, I want automated database migrations so that schema changes are applied consistently. | Must | 3 | Done |
| US-31 | EP-13 | As a developer, I want an OpenAPI specification so that the API is documented and testable. | Must | 5 | Done |
| US-32 | EP-13 | As a developer, I want Swagger UI available in development so that I can explore the API. | Must | 2 | To Do |
| US-33 | EP-14 | As a developer, I want unit tests for all use cases so that regressions are caught early. | Must | 8 | To Do |
| US-34 | EP-14 | As a developer, I want integration tests with Testcontainers so that database and messaging interactions are verified. | Must | 8 | To Do |
| US-35 | EP-01 | As a security-conscious developer, I want the authentication session to use HttpOnly cookies instead of `localStorage` so that XSS attacks cannot exfiltrate the session token. | Must | 5 | Done |
| US-36 | EP-12 | As a developer, I want the full stack containerized with multi-stage Dockerfiles, dev/prod compose topology, and GHCR-published images so that builds are reproducible and the DevOps Lab Week 2 requirements are met. | Must | 8 | To Do |

*Estimate (SP): Story Points (1, 2, 3, 5, 8, 13). These are initial estimates and will be refined during Sprint Planning.*

## Backlog Management

- The Product Owner (practitioner) is responsible for prioritizing the backlog.
- The team estimates stories during Sprint Planning.
- Stories are moved to the sprint backlog when they meet the Definition of Ready.
- The Definition of Done must be met before a story is considered complete.
- The backlog is reviewed and refined continuously, especially during Sprint Planning and Backlog Refinement sessions (if time permits).
- The Kanban board in GitLab visualizes the flow of work.

## Labels

The following labels are used in GitLab to categorize issues:

| Label | Purpose |
|-------|---------|
| `type::feature` | New feature or functionality |
| `type::bug` | Bug or defect |
| `type::task` | Technical task or chore |
| `type::spike` | Investigation or research |
| `priority::must` | Must-have for the project |
| `priority::should` | Should-have |
| `priority::could` | Could-have |
| `status::todo` | Not started |
| `status::in-progress` | Currently being worked on |
| `status::review` | In code review |
| `status::done` | Completed |
| `epic::authentication` | Related to EP-01 |
| `epic::catalog` | Related to EP-02 |
| `epic::cart` | Related to EP-03 |
| `epic::orders` | Related to EP-04 |
| `epic::seller` | Related to EP-05 |
| `epic::admin` | Related to EP-06 |
| `epic::ratings` | Related to EP-07 |
| `epic::notifications` | Related to EP-08 |
| `epic::security` | Related to EP-09 |
| `epic::performance` | Related to EP-10 |
| `epic::frontend` | Related to EP-11 |
| `epic::devops` | Related to EP-12 |
| `epic::documentation` | Related to EP-13 |
| `epic::testing` | Related to EP-14 |
| `repo::api` | Issue belongs to the API repository |
| `repo::client` | Issue belongs to the client repository |

## Milestones

| Milestone | Description | Due Date |
|-----------|-------------|----------|
| Sprint 1 | October 6 – October 13, 2026 | 2026-10-13 |
| Sprint 2 | October 13 – October 20, 2026 | 2026-10-20 |
| Sprint 3 | October 20 – October 27, 2026 | 2026-10-27 |
| Sprint 4 | October 27 – November 3, 2026 | 2026-11-03 |
| Sprint 5 | November 3 – November 10, 2026 | 2026-11-10 |
| Sprint 6 | November 10 – November 17, 2026 | 2026-11-17 |
| Sprint 7 | November 17 – November 24, 2026 | 2026-11-24 |
| Midterm Release | Partial delivery (end of Sprint 4) | 2026-11-03 |
| Final Release | Complete delivery (end of Sprint 7) | 2026-11-24 |

## References
- Project/High-Level-Requirements
- Project/Use-Cases
- Project/Scope-and-Constraints
- Project/Definition-of-Ready
- Project/Definition-of-Done
- Architecture/Overview