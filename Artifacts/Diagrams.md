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

### Diagram (PlantUML)

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

LAYOUT_WITH_LEGEND()

title Container Diagram - Qatu Marketplace

' ACTORES
Person(buyer, "Buyer", "Registered user who browses products, places orders, rates sellers, and communicates with sellers.")
Person(seller, "Seller", "Approved user who publishes products, manages store listings, and processes orders.")
Person(admin, "Administrator", "System manager who approves sellers, views reports, and maintains platform configuration.")
Person(supervisor, "Supervisor / Product Owner", "Academic supervisor who guides the team and evaluates deliverables.")

' SISTEMAS EXTERNOS
System_Ext(supabase, "Supabase Auth", "External Identity and Access Management provider.")
System_Ext(rabbitmq, "RabbitMQ", "Message broker for asynchronous event communication.")
System_Ext(payment, "Payment Gateway", "Simulated integration for processing payment transactions.")
System_Ext(email, "Email Service", "Sends transactional notifications like order confirmations.")
System_Ext(render, "Render", "Cloud hosting platform (PaaS). Hosts the frontend, API, PostgreSQL database, and RabbitMQ instance.")

' CONTENEDORES DEL SISTEMA
System_Boundary(c1, "Qatu Marketplace") {
    Container(spa, "Single-Page Application", "Vanilla JS, Vite", "Provides the UI following the MVVM pattern. Rendered in the client's browser.")
    Container(api, "Backend API", "Node.js, Express.js", "Orchestrates business logic via Onion Architecture. Exposes RESTful endpoints.")
    ContainerDb(db, "Primary Database", "PostgreSQL, Sequelize", "Stores profiles, orders, and inventory. Uses JSONB for flexible product attributes.")
}

' RELACIONES
Rel(buyer, spa, "Browses, orders, messages", "HTTPS / Browser")
Rel(seller, spa, "Manages catalog, fulfills orders", "HTTPS / Browser")
Rel(admin, spa, "Moderates platform", "HTTPS / Browser")
Rel(supervisor, spa, "Reviews UI deliverables", "HTTPS / Browser")

Rel(spa, supabase, "Authenticates user, retrieves JWT", "HTTPS / REST")
Rel(spa, api, "Makes API calls via Fetch", "JSON / HTTPS")

Rel(api, supabase, "Verifies JWT tokens", "HTTPS")
Rel(api, db, "Reads and writes data", "Sequelize / TCP")
Rel(api, rabbitmq, "Publishes and consumes domain events", "AMQP (amqplib)")
Rel(api, payment, "Initiates payment, receives status", "HTTPS / Simulated API")
Rel(api, email, "Dispatches transactional messages", "HTTPS / SMTP")

@enduml
```

### Design Decisions

The Container Diagram reflects the technology stack confirmed in ADR-001 to ADR-007. The frontend is a single-page application built with Vanilla JavaScript and Vite, following MVVM. The backend is a Node.js and Express.js API following Onion Architecture. PostgreSQL is the primary database, with Sequelize as the ORM and JSONB columns for flexible product attributes.

RabbitMQ is modeled as a separate container because it operates independently of the API and handles asynchronous event processing. Supabase Auth is external because it is a managed service that issues JWTs and manages user identities. Render is included as the hosting platform for all containers, though it is transparent to the logical architecture.

The diagram does not include the frontend and backend build pipelines, as those belong to the deployment view rather than the runtime container view.

---

## Level 3: Component Diagram

### Description
The Component Diagram zooms into the Backend API container and shows its internal components: the presentation layer (controllers, routes, middleware), the application layer (use cases, DTOs), the domain layer (entities, value objects, domain services, repository interfaces), and the infrastructure layer (Sequelize repositories, RabbitMQ publisher, Supabase client).

### Diagram (Plantuml)

```plantuml
flowchart TB
    subgraph FRONTEND ["FRONTEND (Vite + Patrón MVVM)"]
        direction TB
        subgraph Vistas ["Capa de Vistas (Views - UI)"]
            V_Catalog["CatalogView"]
            V_Cart["CartView"]
            V_Checkout["CheckoutView"]
        end

        subgraph ViewModels ["Capa ViewModel"]
            VM_Catalog["CatalogViewModel"]
            VM_Cart["CartViewModel"]
            VM_Checkout["CheckoutViewModel"]
        end

        subgraph FE_Services ["Capa Model & Servicios Frontend"]
            HTTP_Client["ApiClient (Axios / Fetch)"]
            FE_State["State Store / Local Storage"]
        end

        Vistas -->|"Data Binding & Eventos"| ViewModels
        ViewModels -->|"Consulta / Actualiza"| FE_State
        ViewModels -->|"Invoca"| HTTP_Client
    end

    HTTP_Client -->|"Peticiones HTTP/REST (JSON)"| API_Layer

    subgraph BACKEND ["BACKEND INTERNO (Node.js + Express.js - Arquitectura Onion)"]
        direction TB

        subgraph API_Layer ["1. Capa de Presentación / API (Express.js)"]
            Ctrl_Product["ProductsController"]
            Ctrl_Order["OrdersController"]
            Ctrl_Auth["AuthController"]
            Middlewares["Middlewares (Supabase Auth Check, Error Handling, CORS)"]
        end

        subgraph INFRA ["4. Capa de Infraestructura (Adapters)"]
            Sequelize_Repos["Sequelize Repositories (PostgreSQL)"]
            RabbitMQ_Adapter["RabbitMQ Adapter (Publish / Subscribe)"]
            Supabase_Adapter["Supabase Auth Adapter / SDK"]
        end

        subgraph APP ["2. Capa de Aplicación (Casos de Uso)"]
            Order_UseCase["CreateOrderUseCase"]
            Catalog_UseCase["GetCatalogUseCase"]
            IRepo_Intf["Interfaces de Repositorio (IOrderRepository)"]
            IMsg_Intf["Interfaces de Mensajería (IMessagePublisher)"]
        end

        subgraph DOMAIN ["3. Capa de Dominio (Core de Negocio - JS Puro)"]
            Entity_Order["Order & OrderItem (Entidades)"]
            Entity_Product["Product (Entidad con atributos JSONB)"]
            VO_Money["Money & Address (Value Objects)"]
            Domain_Events["OrderPlacedEvent"]
            Domain_Services["PricingDomainService"]
        end

        API_Layer -->|"Pasa DTOs & Invocación"| APP
        APP -->|"Reglas de Negocio & Eventos"| DOMAIN
        INFRA -.->|"Implementa Interfaces (DIP)"| APP
        INFRA -.->|"Mapea Modelos Sequelize a Entidades"| DOMAIN
    end

    subgraph EXTERNAL ["INFRAESTRUCTURA Y SERVICIOS EXTERNOS"]
        DB[("PostgreSQL (Tablas Relacionales + JSONB)")]
        RabbitMQ["RabbitMQ (Broker de Mensajes / Eventos)"]
        Supabase["Supabase Auth (Identidad & Tokens JWT)"]
    end

    Sequelize_Repos --> DB
    RabbitMQ_Adapter --> RabbitMQ
    Supabase_Adapter --> Supabase
```

### Design Decisions

The Component Diagram reflects Onion Architecture (ADR-005). Dependencies point inward: the presentation layer depends on the application layer, which depends on the domain layer. Infrastructure components (Sequelize repositories, RabbitMQ publisher, Supabase client) implement interfaces defined in the application layer, inverting the dependency.

Controllers are thin and delegate to use cases. Middleware handles cross-cutting concerns: JWT verification, input validation, rate limiting, and error handling. Use cases orchestrate domain logic and depend on repository interfaces, not concrete implementations. Domain entities and value objects contain business rules and are framework-agnostic.

The RabbitMQ publisher and consumer are separated to distinguish between producing events (e.g., OrderPlaced) and consuming events (e.g., triggering notifications). Both implement application ports.

---

## Level 4: Code Diagram (Optional)

### Description
The Code Diagram provides a class-level view of the domain model, focusing on the entities, value objects, and their relationships. It is optional and will be included if time permits.

### Diagram 


```plantuml
@startuml
title Code Diagram - Domain Model (src/domain)

skinparam classAttributeIconSize 0
skinparam packageStyle rectangle
hide empty members

package "Value Objects" {
    class Email <<ValueObject>> {
        - value : string
        + {static} create(raw : string) : Email
        + toString() : string
    }

    class Money <<ValueObject>> {
        - amount : number
        - currency : string
        + add(other : Money) : Money
        + multiply(factor : number) : Money
        + isNegative() : boolean
    }

    class ProductAttributes <<ValueObject>> {
        - values : Map<string, any>
        + get(key : string) : any
        + toJSON() : object
    }
}

package "Enumerations" {
    enum Role {
        BUYER
        SELLER
        ADMIN
    }

    enum ProductState {
        DRAFT
        PUBLISHED
        UNPUBLISHED
    }

    enum OrderStatus {
        PENDING
        CONFIRMED
        SHIPPED
        DELIVERED
        CANCELLED
    }

    enum PaymentStatus {
        PENDING
        COMPLETED
        FAILED
        REFUNDED
    }

    enum ApplicationStatus {
        PENDING
        APPROVED
        REJECTED
    }
}

package "Entities" {
    class User {
        - id : UUID
        - email : Email
        - username : string
        - fullName : string
        - roles : Role[]
        + hasRole(role : Role) : boolean
        + assignRole(role : Role) : void
    }

    class SellerApplication {
        - id : UUID
        - applicantId : UUID
        - status : ApplicationStatus
        - reviewedBy : UUID
        - reviewedAt : Date
        + approve(adminId : UUID) : SellerApproved
        + reject(adminId : UUID) : void
    }

    class Category {
        - id : UUID
        - name : string
        - parentId : UUID
    }

    class Product {
        - id : UUID
        - sellerId : UUID
        - categoryId : UUID
        - name : string
        - description : string
        - price : Money
        - stock : number
        - attributes : ProductAttributes
        - state : ProductState
        + publish() : void
        + unpublish() : void
        + decreaseStock(quantity : number) : void
        + isAvailable(quantity : number) : boolean
    }

    class CartItem {
        - id : UUID
        - buyerId : UUID
        - productId : UUID
        - quantity : number
        + changeQuantity(quantity : number) : void
    }

    class Order {
        - id : UUID
        - buyerId : UUID
        - items : OrderItem[]
        - status : OrderStatus
        - total : Money
        + {static} place(buyerId : UUID, items : OrderItem[]) : Order
        + confirm() : void
        + ship() : void
        + deliver() : void
        + cancel() : void
        + calculateTotal() : Money
    }

    class OrderItem {
        - id : UUID
        - productId : UUID
        - quantity : number
        - unitPrice : Money
        + subtotal() : Money
    }

    class Payment {
        - id : UUID
        - orderId : UUID
        - amount : Money
        - method : string
        - status : PaymentStatus
        - transactionId : string
        + complete(transactionId : string) : void
        + fail() : void
        + refund() : void
    }

    class Rating {
        - id : UUID
        - buyerId : UUID
        - productId : UUID
        - sellerId : UUID
        - score : number
        - comment : string
        + {static} create(...) : Rating
    }

    class Conversation {
        - id : UUID
        - buyerId : UUID
        - sellerId : UUID
        - productId : UUID
        + addMessage(senderId : UUID, content : string) : Message
        + isParticipant(userId : UUID) : boolean
    }

    class Message {
        - id : UUID
        - senderId : UUID
        - content : string
        - createdAt : Date
    }

    class Notification {
        - id : UUID
        - recipientId : UUID
        - type : string
        - payload : object
        - readAt : Date
        + markAsRead() : void
    }
}

package "Domain Services" {
    class OrderPricingService <<DomainService>> {
        + calculateTotal(items : OrderItem[]) : Money
    }

    class InventoryService <<DomainService>> {
        + reserve(product : Product, quantity : number) : void
    }
}

package "Domain Events" {
    class OrderPlaced <<DomainEvent>> {
        - eventId : UUID
        - orderId : UUID
        - buyerId : UUID
        - occurredAt : Date
    }

    class SellerApproved <<DomainEvent>> {
        - eventId : UUID
        - userId : UUID
        - occurredAt : Date
    }
}

package "Repository Interfaces" {
    interface UserRepository {
        + findById(id : UUID) : User
        + save(user : User) : void
    }

    interface ProductRepository {
        + findById(id : UUID) : Product
        + search(filters : object) : Product[]
        + save(product : Product) : void
    }

    interface OrderRepository {
        + findById(id : UUID) : Order
        + findByBuyer(buyerId : UUID) : Order[]
        + save(order : Order) : void
    }
}


' RELATIONSHIPS
User "1" --> "*" Role : has
User --> Email
User "1" -- "*" SellerApplication : submits >
SellerApplication --> ApplicationStatus
SellerApplication ..> SellerApproved : raises

User "1" -- "*" Product : sells >
Category "1" -- "*" Product : classifies >
Category "0..1" -- "*" Category : parent of >
Product --> Money
Product --> ProductAttributes
Product --> ProductState

User "1" -- "*" CartItem : owns >
CartItem "*" --> "1" Product

User "1" -- "*" Order : places >
Order "1" *-- "1..*" OrderItem : contains
OrderItem "*" --> "1" Product
Order --> OrderStatus
Order "1" -- "1" Payment : paid by >
Payment --> PaymentStatus
Order ..> OrderPlaced : raises

User "1" -- "*" Rating : writes >
Rating "*" --> "0..1" Product

Conversation "*" --> "1" User : buyer
Conversation "*" --> "1" User : seller
Conversation "1" *-- "*" Message : contains
User "1" -- "*" Notification : receives >

OrderPricingService ..> OrderItem : uses
InventoryService ..> Product : uses

UserRepository ..> User
ProductRepository ..> Product
OrderRepository ..> Order

@enduml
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

## Design and Mockups

Mockups are documented in [Artifacts/Design/Mockups-Guide](Artifacts/Design/Mockups-Guide). They are the visual reference for the frontend implementation and are created in Lovable before coding begins.

Use case diagrams are maintained in [Project/Use-Cases](Project/Use-Cases).

## References
- SD4-Semana-1.pdf
- Laboratorio-Semana-1-actividad-2.pdf
- Project/Use-Cases
- Architecture/Overview
- Architecture/Data-Model
- Architecture/Backend
- Architecture/Frontend