---
title: Diagrams
---
# Diagrams

## Status
Approved by the team on 2026-10-04. C4 diagrams are in progress and assigned per team member.

## Purpose
This page centralizes all architectural and technical diagrams for the Qatu Marketplace project. Diagrams are authored in Mermaid format for native rendering in GitLab. Each diagram is linked from the relevant Wiki page (Architecture, Use Cases, Data Model, etc.).

## Diagram Standards

- **Format:** Mermaid (`.md` or `.mmd`) for GitLab rendering. Exported SVG or PNG for external presentations if needed.
- **Tool:** GitLab Wiki Mermaid renderer. Alternative: Mermaid Live Editor (https://mermaid.live) for local preview.
- **Naming:** Descriptive title, kebab-case for file names if stored as separate files.
- **Review:** Every diagram is reviewed by at least one other team member before being considered final.
- **Versioning:** Diagrams are versioned alongside the Wiki page. Changes must be documented in the corresponding sprint page if they occur during a sprint.

## C4 Model Overview

The C4 model provides four levels of abstraction for describing software architecture:

| Level | Name | Description | Audience |
|-------|------|-------------|----------|
| 1 | Context | The system and its interactions with users and external systems. | Everyone |
| 2 | Container | The main containers (applications, services, databases) that make up the system. | Technical team, architects |
| 3 | Component | The components inside each container and their responsibilities. | Developers, architects |
| 4 | Code | Class diagrams or code-level schemas for important components. | Developers |

For Qatu Marketplace, Levels 1, 2, and 3 are mandatory. Level 4 is optional and will be included only if time permits.

## C4 Diagram Assignments (Week 1 Laboratory Activity)

The Week 1 laboratory activity requires the team to deliver the four C4 diagrams as a group. Work is divided among team members to balance load and leverage individual strengths. Each member is responsible for authoring their assigned diagram, documenting their contributions, and reviewing the others.

| Level | Diagram | Assigned To | Justification |
|-------|---------|-------------|---------------|
| 1 | Context Diagram | Alejandro Botina (@CodeWithBotinaOficial) | Scrum Master and Tech Lead for Sprint 1. Leads architectural vision and external integration decisions. |
| 2 | Container Diagram | Agustin Mounier (@agusmounier) | Focus on deployment and infrastructure alignment with Render, Supabase, and RabbitMQ. |
| 3 | Component Diagram | Leonardo Pitre (@Leotopo) | Focus on backend internals, Onion Architecture layers, and frontend MVVM components. |
| 4 | Code Diagram (Optional) | Gabriel Mamani (@Gadrilee) | Focus on domain entities, value objects, and key class relationships. |
| Complementary Document | Architectural Decisions and Collaboration Log | All members | Each member contributes their section. Gabriel Mamani compiles and edits. |

## Collaboration Protocol

Each member must:

1. Author their assigned diagram in Mermaid format.
2. Add the diagram to this Wiki page under the corresponding section.
3. Write a short justification of the design decisions reflected in the diagram (2-3 paragraphs).
4. Review at least one other member's diagram and provide feedback.
5. Record their contribution and role in the complementary document.
6. Provide a link to the meeting recording (if the meeting was recorded) or a summary of the discussion.

## Level 1: Context Diagram

### Description
The Context Diagram shows the Qatu Marketplace system as a single black box and its interactions with human users (Buyer, Seller, Administrator) and external systems (Supabase Auth, RabbitMQ, Payment Gateway, Email Service, Render).

### Diagram (Mermaid)

```mermaid
C4Context
    title System Context Diagram - Qatu Marketplace

    Person(buyer, "Buyer", "A registered user who browses products, makes purchases, rates sellers, and communicates with sellers.")
    Person(seller, "Seller", "A registered user approved by an administrator who publishes products, manages a store, and handles orders.")
    Person(admin, "Administrator", "An internal user who approves seller applications, views reports, and manages the system.")
    Person(practitioner, "Practitioner / Product Owner", "Academic supervisor who guides the team and evaluates deliverables.")

    System(qatu, "Qatu Marketplace", "An online digital marketplace where sellers offer products to buyers. Includes product catalog, cart, checkout, order management, ratings, messaging, and administration.")

    System_Ext(supabase, "Supabase Auth", "External Identity and Access Management (IAM) provider. Handles registration, login, social login, JWT issuance, and password hashing.")
    System_Ext(rabbitmq, "RabbitMQ", "Message broker for asynchronous events and notifications. Handles OrderPlaced, SellerApproved, MessageSent events.")
    System_Ext(payment, "Payment Gateway (Simulated)", "Handles payment processing for orders. Simulated for this project.")
    System_Ext(email, "Email Service (Optional)", "Sends transactional emails such as order confirmations and password resets. Optional for this project.")
    System_Ext(render, "Render", "Cloud platform hosting the API, frontend, PostgreSQL database, and RabbitMQ.")

    Rel(buyer, qatu, "Browses catalog, searches, adds to cart, checks out, views orders, rates products and sellers, sends messages", "HTTPS")
    Rel(seller, qatu, "Applies as seller, manages store, publishes products, handles orders, replies to messages", "HTTPS")
    Rel(admin, qatu, "Approves sellers, views reports, manages categories", "HTTPS")
    Rel(practitioner, qatu, "Reviews deliverables, provides feedback", "HTTPS / Microsoft Teams")

    Rel(qatu, supabase, "Delegates authentication, verifies JWTs, reads user identity", "HTTPS / JWT")
    Rel(qatu, rabbitmq, "Publishes and consumes domain events and notifications", "AMQP")
    Rel(qatu, payment, "Processes payments (simulated)", "HTTPS")
    Rel(qatu, email, "Sends transactional emails (optional)", "HTTPS / SMTP")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="2")
```

### Design Decisions

The Context Diagram treats Qatu Marketplace as a single system to emphasize the boundary between what the team builds and what is external. Supabase Auth and RabbitMQ are modeled as external systems because they are managed services, not components developed by the team. The payment gateway is explicitly marked as simulated, reflecting the project scope which excludes real payment processing. Render is included as an external system because it provides the runtime environment, even though it does not directly participate in use cases.

The diagram distinguishes four human actors: Buyer, Seller, Administrator, and the Practitioner acting as Product Owner. The Practitioner is included because they interact with the system during sprint reviews, even though they are not an end user.

---

## Level 2: Container Diagram

### Description
The Container Diagram shows the main containers that make up Qatu Marketplace: the frontend SPA, the backend API, the PostgreSQL database, the RabbitMQ broker, and the Supabase Auth service. It also shows the technology choices for each container and the communication protocols between them.

### Diagram (Mermaid)

```mermaid
C4Container
    title Container Diagram - Qatu Marketplace

    Person(buyer, "Buyer", "Registered user who purchases products.")
    Person(seller, "Seller", "Approved user who sells products.")
    Person(admin, "Administrator", "Internal user who manages the system.")

    System_Boundary(qatu, "Qatu Marketplace") {
        Container(spa, "Single Page Application", "HTML, CSS, Vanilla JavaScript, Vite, MVVM", "Provides the user interface for buyers, sellers, and administrators. Communicates with the API via HTTPS and with Supabase Auth for authentication.")
        Container(api, "Backend API", "Node.js, Express.js, Onion Architecture", "Exposes RESTful endpoints, enforces authentication and authorization, orchestrates use cases, publishes events to RabbitMQ, and persists data via Sequelize.")
        ContainerDb(db, "PostgreSQL Database", "PostgreSQL 16, Sequelize ORM, JSONB", "Stores all application data: profiles, products, orders, payments, ratings, conversations, notifications, cart items. Enforces Row Level Security.")
        Container(mq, "RabbitMQ Broker", "RabbitMQ 3, amqplib", "Handles asynchronous events and notifications. Exchanges: order.events, seller.events, message.events.")
    }

    System_Ext(supabase, "Supabase Auth", "External IAM. Issues JWTs, manages users, handles password hashing and social login.")
    System_Ext(render, "Render", "Cloud platform hosting the SPA, API, PostgreSQL, and RabbitMQ.")

    Rel(buyer, spa, "Uses", "HTTPS")
    Rel(seller, spa, "Uses", "HTTPS")
    Rel(admin, spa, "Uses", "HTTPS")

    Rel(spa, supabase, "Authenticates, retrieves JWT", "HTTPS / OAuth 2.0 / OIDC")
    Rel(spa, api, "Sends REST requests with JWT", "HTTPS / JSON")

    Rel(api, supabase, "Verifies JWT, reads user identity", "HTTPS / JWT")
    Rel(api, db, "Reads and writes data via Sequelize", "TCP / PostgreSQL protocol")
    Rel(api, mq, "Publishes and consumes events", "AMQP 0-9-1")

    Rel(render, spa, "Hosts", "Static site")
    Rel(render, api, "Hosts", "Node.js web service")
    Rel(render, db, "Hosts", "Managed PostgreSQL")
    Rel(render, mq, "Hosts", "Managed RabbitMQ")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```

### Design Decisions

The Container Diagram reflects the technology stack confirmed in ADR-001 to ADR-007. The frontend is a single-page application built with Vanilla JavaScript and Vite, following MVVM. The backend is a Node.js and Express.js API following Onion Architecture. PostgreSQL is the primary database, with Sequelize as the ORM and JSONB columns for flexible product attributes.

RabbitMQ is modeled as a separate container because it operates independently of the API and handles asynchronous event processing. Supabase Auth is external because it is a managed service that issues JWTs and manages user identities. Render is included as the hosting platform for all containers, though it is transparent to the logical architecture.

The diagram does not include the frontend and backend build pipelines, as those belong to the deployment view rather than the runtime container view.

---

## Level 3: Component Diagram

### Description
The Component Diagram zooms into the Backend API container and shows its internal components: the presentation layer (controllers, routes, middleware), the application layer (use cases, DTOs), the domain layer (entities, value objects, domain services, repository interfaces), and the infrastructure layer (Sequelize repositories, RabbitMQ publisher, Supabase client).

### Diagram (Mermaid)

```mermaid
C4Component
    title Component Diagram - Backend API (Onion Architecture)

    Container_Boundary(api, "Backend API") {

        Component(controllers, "Controllers", "Express.js", "Handle HTTP requests, validate input, call use cases, return responses.")
        Component(routes, "Routes", "Express.js Router", "Define URL mappings and bind middleware to controllers.")
        Component(middleware, "Middleware", "Express.js", "Authentication (JWT verification), authorization, validation, error handling, rate limiting, security headers.")

        Component(useCases, "Use Cases", "JavaScript Classes", "Orchestrate domain logic for each application operation (e.g., RegisterUser, CreateProduct, PlaceOrder).")
        Component(dtos, "DTOs", "JavaScript Objects", "Data Transfer Objects for input and output. Filter fields and prevent mass assignment.")
        Component(appPorts, "Application Ports", "JavaScript Interfaces", "Ports for infrastructure services: MessagePublisher, AuthService, Logger.")

        Component(entities, "Entities", "JavaScript Classes", "Domain entities: User, Product, Order, OrderItem, Payment, Rating, Conversation, Message, Notification, Category, SellerApplication.")
        Component(valueObjects, "Value Objects", "JavaScript Classes", "Immutable value objects: Email, Money, Address, ProductAttributes.")
        Component(domainServices, "Domain Services", "JavaScript Classes", "Business rules spanning multiple entities: OrderPricingService, InventoryService, RatingEligibilityService.")
        Component(domainEvents, "Domain Events", "JavaScript Classes", "Events emitted by the domain: OrderPlaced, SellerApproved, MessageSent.")
        Component(repoInterfaces, "Repository Interfaces", "JavaScript Interfaces", "Contracts for persistence: UserRepository, ProductRepository, OrderRepository, etc.")

        Component(sequelizeRepos, "Sequelize Repositories", "Sequelize", "Implement repository interfaces using Sequelize models.")
        Component(models, "Sequelize Models", "Sequelize", "Define table schemas, associations, and validation.")
        Component(amqpPublisher, "RabbitMQ Publisher", "amqplib", "Publishes domain events to RabbitMQ exchanges.")
        Component(amqpConsumer, "RabbitMQ Consumer", "amqplib", "Consumes events and triggers notifications or other side effects.")
        Component(supabaseClient, "Supabase Client", "supabase-js", "Verifies JWTs and retrieves user identity.")
        Component(logger, "Logger", "Pino", "Structured logging for requests, errors, and events.")
        Component(config, "Configuration", "dotenv", "Loads and validates environment variables.")
    }

    Rel(routes, middleware, "Uses")
    Rel(routes, controllers, "Routes to")
    Rel(controllers, middleware, "Passes through")
    Rel(controllers, useCases, "Calls")
    Rel(useCases, dtos, "Uses")
    Rel(useCases, entities, "Manipulates")
    Rel(useCases, domainServices, "Delegates to")
    Rel(useCases, repoInterfaces, "Depends on")
    Rel(useCases, domainEvents, "Emits")
    Rel(useCases, appPorts, "Depends on")

    Rel(sequelizeRepos, repoInterfaces, "Implements")
    Rel(sequelizeRepos, models, "Uses")
    Rel(amqpPublisher, appPorts, "Implements")
    Rel(supabaseClient, appPorts, "Implements")
    Rel(logger, appPorts, "Implements")
    Rel(config, useCases, "Provides configuration")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

### Design Decisions

The Component Diagram reflects Onion Architecture (ADR-005). Dependencies point inward: the presentation layer depends on the application layer, which depends on the domain layer. Infrastructure components (Sequelize repositories, RabbitMQ publisher, Supabase client) implement interfaces defined in the application layer, inverting the dependency.

Controllers are thin and delegate to use cases. Middleware handles cross-cutting concerns: JWT verification, input validation, rate limiting, and error handling. Use cases orchestrate domain logic and depend on repository interfaces, not concrete implementations. Domain entities and value objects contain business rules and are framework-agnostic.

The RabbitMQ publisher and consumer are separated to distinguish between producing events (e.g., OrderPlaced) and consuming events (e.g., triggering notifications). Both implement application ports.

---

## Level 4: Code Diagram (Optional)

### Description
The Code Diagram provides a class-level view of the domain model, focusing on the entities, value objects, and their relationships. It is optional and will be included if time permits.

### Diagram (Mermaid - placeholder)

```mermaid
classDiagram
    class User {
        +UUID id
        +String username
        +String fullName
        +String email
        +String avatarUrl
        +String bio
        +Date createdAt
        +Date updatedAt
        +applyAsSeller()
        +becomeSeller()
    }

    class Product {
        +UUID id
        +UUID sellerId
        +UUID categoryId
        +String name
        +String description
        +Money price
        +Integer stock
        +JSON attributes
        +ProductState state
        +publish()
        +unpublish()
        +decrementStock(quantity)
    }

    class Order {
        +UUID id
        +UUID buyerId
        +OrderStatus status
        +Money total
        +Date createdAt
        +addItem(product, quantity)
        +calculateTotal()
        +updateStatus(newStatus)
    }

    class OrderItem {
        +UUID id
        +UUID orderId
        +UUID productId
        +Integer quantity
        +Money unitPrice
        +subtotal()
    }

    class Payment {
        +UUID id
        +UUID orderId
        +Money amount
        +String method
        +PaymentStatus status
        +String transactionId
        +complete()
        +fail()
        +refund()
    }

    User "1" --> "*" Product : sells
    User "1" --> "*" Order : places
    Order "1" --> "*" OrderItem : contains
    Order "1" --> "1" Payment : has
    Product "1" --> "*" OrderItem : referenced by
```

### Design Decisions

The Code Diagram focuses on the core domain entities and their relationships. It abstracts away persistence and framework concerns, showing only the domain model. Value objects such as Money and ProductAttributes are modeled as separate classes to encapsulate validation and behavior. Enumerations such as OrderStatus, ProductState, and PaymentStatus are modeled as JavaScript constants or TypeScript enums.

This diagram is optional and will be refined if the team has time after completing Levels 1 to 3 and the complementary document.

---

## Additional Diagrams

The following diagrams are not part of the C4 model but are maintained in this section for completeness:

- Sequence diagrams: See `Project/Use-Cases`.
- State diagrams: See `Project/Use-Cases`.
- Data model: See `Architecture/Data-Model`.
- Deployment architecture: See `Architecture/Overview`.

## References
- SD4-Semana-1.pdf
- Laboratorio-Semana-1-actividad-2.pdf
- Project/Use-Cases
- Architecture/Overview
- Architecture/Data-Model
- Architecture/Backend
- Architecture/Frontend