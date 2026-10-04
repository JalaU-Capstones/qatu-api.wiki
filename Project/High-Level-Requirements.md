---
title: High-Level-Requirements
---
# High-Level Requirements

## Functional Requirements

### Product Catalog and Search
- Buyers can browse a general product catalog.
- Buyers can search for products by name, category, or other attributes.
- Sellers can publish and unpublish products in their store.

### Shopping Cart and Checkout
- Buyers can add products to a shopping cart.
- Buyers can complete a checkout process to place an order.

### Registration, Login, and Roles
- Users can register and log in as buyers or sellers.
- A registered user can request to become a seller. This request must be approved by an administrator.
- Social login may be included.

### Order Management
- Buyers can view their order history.
- Sellers can manage orders for their products.
- Administrators can view system-wide orders and reports.

### Administration Panel
- Administrators can approve seller applications.
- Administrators can collect information, statistics, and reports from the system.

### Notifications
- The system must support notifications for relevant events (e.g., order status, seller approval).

### Ratings and Communication
- Buyers can rate a seller or a specific product only if they have previously purchased it.
- Buyers and sellers can have a brief dialogue about a specific product.

## Non-Functional Requirements

### Security
- Authentication and authorization must be implemented.
- Payment data must be handled securely.
- The API must follow OWASP API Security Top 10 recommendations from the planning phase.

### Performance
- The system must provide optimal performance and speed.

### Availability
- The system must be available for use during expected operating hours.

### Responsiveness
- The frontend must be a responsive web application.

## Technical Constraints

- Backend language: C# or JavaScript/TypeScript. Decision pending via spikes.
- Backend database: Free choice, SQLite not allowed. PostgreSQL or MongoDB preferred. Decision pending via spikes.
- Authentication: Firebase or Supabase. Decision pending via spikes.
- Messaging system: Free choice. RabbitMQ, Kafka, or Redis Pub/Sub considered. Decision pending via spikes.
- Backend architecture: Free choice. Team has previous experience with Onion Architecture.
- Frontend language: HTML, CSS, Vanilla JavaScript. React, Vue, and similar frameworks are not allowed.
- Frontend architecture: MVVM.
- API documentation: OpenAPI/Swagger. Team has previous experience.

## Prioritization
The team has not yet applied MoSCoW prioritization. This will be done during backlog definition in Sprint 1 planning.