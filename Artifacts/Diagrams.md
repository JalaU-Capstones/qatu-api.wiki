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

### Diagram (Plantuml)

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml

LAYOUT_WITH_LEGEND()

title System Context Diagram - Qatu Marketplace

' ==============================================
' PERSONS / ACTORS
' ==============================================
Person(buyer, "Buyer", "Registered user who browses products, places orders, rates sellers, and communicates with sellers.")
Person(seller, "Seller", "Approved user who publishes products, manages store listings, and processes orders.")
Person(admin, "Administrator", "System manager who approves sellers, views reports, and maintains platform configuration.")
Person(supervisor, "Supervisor / Product Owner", "Academic supervisor who guides the team and evaluates deliverables.")

' ==============================================
' MAIN SYSTEM
' ==============================================
System(qatu, "Qatu Marketplace", "Digital marketplace connecting buyers and sellers. Features: product catalog, search, cart, checkout, order management, ratings, messaging, and administration.")

' ==============================================
' EXTERNAL SYSTEMS
' ==============================================
System_Ext(supabase, "Supabase Auth", "External Identity and Access Management provider. Handles registration, login, social login, JWT issuance, and password recovery.")
System_Ext(rabbitmq, "RabbitMQ", "Message broker for asynchronous event communication. Routes order placement, seller approval, and notification events.")
System_Ext(payment, "Payment Gateway (Simulated)", "Processes payment transactions. Implemented as a simulated integration for this project.")
System_Ext(email, "Email Service", "Sends transactional notifications: order confirmations, password resets.")
System_Ext(render, "Render", "Cloud hosting platform. Hosts the frontend, API, PostgreSQL database, and RabbitMQ instance.")

' ==============================================
' RELATIONSHIPS — USERS → SYSTEM
' ==============================================
Rel(buyer, qatu, "Browses, searches, adds to cart, places orders, views history, rates, sends messages", "HTTPS / Browser")
Rel(seller, qatu, "Applies as seller, manages store, publishes products, fulfills orders, replies to messages", "HTTPS / Browser")
Rel(admin, qatu, "Approves sellers, reviews metrics, manages categories, moderates content", "HTTPS / Browser")
Rel(supervisor, qatu, "Reviews deliverables, validates functionality, provides feedback", "HTTPS / GitLab + Teams")

' ==============================================
' RELATIONSHIPS — SYSTEM → EXTERNAL
' ==============================================
Rel(qatu, supabase, "Authenticates users, verifies JWT tokens, retrieves identity", "HTTPS / REST + JWT")
Rel(qatu, rabbitmq, "Publishes and consumes domain events and notifications", "AMQP")
Rel(qatu, payment, "Initiates payment, receives transaction status", "HTTPS / Simulated API")
Rel(qatu, email, "Dispatches transactional messages", "HTTPS / SMTP")
Rel(qatu, render, "Deployment and runtime environment", "Platform APIs")

@enduml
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
    }

    class Product {
    }

    class Order {
    }

    class OrderItem {
    }

    class Payment {
    }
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