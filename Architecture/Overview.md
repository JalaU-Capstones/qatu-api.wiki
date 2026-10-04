---
title: Overview
---
# Architecture Overview

## Purpose
This document provides a high-level view of the Qatu Marketplace architecture. It describes the main components, their responsibilities, and how they interact. The architecture follows Onion Architecture for the backend, MVVM for the frontend, and integrates external services for authentication and messaging.

## High-Level Architecture

The system is composed of the following main components:

- **Frontend SPA:** Vanilla JavaScript single-page application built with Vite, following MVVM. Served as a static site.
- **Backend API:** RESTful API built with Node.js, Express.js, following Onion Architecture.
- **Database:** PostgreSQL, managed by Render, with Sequelize as ORM and Row Level Security for authorization.
- **Authentication Provider:** Supabase Auth, external IAM service issuing JWTs.
- **Message Broker:** RabbitMQ, used for asynchronous notifications and event-driven communication.
- **Deployment Platform:** Render, hosting the API, frontend, and managed PostgreSQL and RabbitMQ.

## Component Diagram

```mermaid
graph TD
    subgraph Client
        Browser[Web Browser]
    end

    subgraph Frontend
        SPA[SPA - Vanilla JS + Vite]
    end

    subgraph Backend
        API[Express.js API - Onion Architecture]
    end

    subgraph Data
        DB[(PostgreSQL)]
        MQ[(RabbitMQ)]
    end

    subgraph External
        Supabase[Supabase Auth]
    end

    Browser --> SPA
    SPA -->|HTTPS REST| API
    SPA -->|OAuth/JWT| Supabase
    API -->|Sequelize| DB
    API -->|amqplib| MQ
    API -->|JWT Verification| Supabase
```

## Component Descriptions

### Frontend SPA
- **Technology:** HTML, CSS, Vanilla JavaScript (ES2022), Vite, MVVM.
- **Responsibilities:**
  - Render user interface for buyers, sellers, and administrators.
  - Handle user interactions and client-side routing.
  - Communicate with the backend API via HTTPS.
  - Manage authentication state using Supabase Auth client.
  - Enforce basic client-side validation.
- **Deployment:** Static site hosted on Render.

### Backend API
- **Technology:** JavaScript (Node.js), Express.js, Onion Architecture, Sequelize, Joi, Pino, Helmet, amqplib.
- **Responsibilities:**
  - Expose RESTful endpoints for all domain operations.
  - Enforce authentication via JWT verification.
  - Enforce authorization via PostgreSQL Row Level Security.
  - Validate all input using Joi schemas.
  - Orchestrate use cases through application services.
  - Publish domain events to RabbitMQ for asynchronous processing.
  - Persist data via Sequelize repositories.
  - Serve OpenAPI documentation.
- **Deployment:** Node.js web service on Render.

### Database
- **Technology:** PostgreSQL, managed by Render.
- **Responsibilities:**
  - Store all application data: users, products, orders, payments, ratings, conversations, notifications, cart items.
  - Enforce Row Level Security policies for authorization.
  - Provide ACID transactions for order placement and payment processing.
  - Support JSONB columns for flexible product attributes.
- **Access:** Only the backend API accesses the database. The frontend never connects directly to the database.

### Authentication Provider
- **Technology:** Supabase Auth.
- **Responsibilities:**
  - Manage user registration, login, and session management.
  - Issue JWTs for authenticated users.
  - Handle password hashing and storage.
  - Support social login providers (optional).
  - Provide user identity to the backend via JWT.
- **Integration:** The backend verifies JWTs using the Supabase JWT secret. The frontend uses the Supabase JavaScript client for authentication flows.

### Message Broker
- **Technology:** RabbitMQ, managed by Render or CloudAMQP.
- **Responsibilities:**
  - Handle asynchronous communication between backend components.
  - Publish domain events (e.g., OrderPlaced, SellerApproved).
  - Deliver notifications to users.
  - Support priority queues for critical messages.
  - Ensure message persistence and reliability.
- **Integration:** The backend connects to RabbitMQ using amqplib. Exchanges and queues are declared idempotently at startup.

## Data Flow

### User Registration and Login
```mermaid
sequenceDiagram
    participant User
    participant SPA
    participant Supabase
    participant API
    participant DB

    User->>SPA: Enter credentials
    SPA->>Supabase: Sign up / Sign in
    Supabase-->>SPA: JWT
    SPA->>API: Request with JWT
    API->>Supabase: Verify JWT
    Supabase-->>API: User ID
    API->>DB: Query with RLS
    DB-->>API: Data
    API-->>SPA: Response
    SPA-->>User: Render view
```

### Order Placement
```mermaid
sequenceDiagram
    participant Buyer
    participant SPA
    participant API
    participant DB
    participant MQ

    Buyer->>SPA: Checkout
    SPA->>API: POST /orders
    API->>DB: Begin transaction
    API->>DB: Create order and order items
    API->>DB: Decrement inventory
    API->>DB: Create payment record
    API->>DB: Commit transaction
    API->>MQ: Publish OrderPlaced event
    API-->>SPA: Order confirmation
    SPA-->>Buyer: Render confirmation
```

### Seller Application Approval
```mermaid
sequenceDiagram
    participant Seller
    participant SPA
    participant API
    participant DB
    participant MQ

    Seller->>SPA: Apply as seller
    SPA->>API: POST /seller-applications
    API->>DB: Insert application
    API-->>SPA: Application submitted
    Admin->>SPA: Review application
    SPA->>API: PATCH /admin/seller-applications/:id
    API->>DB: Update application status
    API->>DB: Assign seller role
    API->>MQ: Publish SellerApproved event
    API-->>SPA: Application approved
    MQ-->>API: Send notification
    API->>DB: Insert notification
```

## Deployment Architecture

```mermaid
graph LR
    subgraph Render
        FE[Static Site - Frontend]
        BE[Web Service - API]
        PG[(PostgreSQL)]
        RMQ[(RabbitMQ)]
    end

    subgraph Supabase
        AUTH[Supabase Auth]
    end

    Users[Users] --> FE
    FE --> BE
    FE --> AUTH
    BE --> PG
    BE --> RMQ
    BE --> AUTH
```

## Security Architecture

- **Authentication:** Supabase Auth issues JWTs. The backend verifies JWTs on every protected request.
- **Authorization:** PostgreSQL Row Level Security enforces row-level access. Policies are defined in migrations.
- **Transport Security:** HTTPS/TLS for all communication.
- **Input Validation:** Joi schemas validate all request data.
- **Rate Limiting:** Applied per IP and per user.
- **Security Headers:** Helmet sets CSP, HSTS, X-Frame-Options, and others.
- **Secrets Management:** Environment variables via GitLab CI/CD and Render.
- **OWASP API Security Top 10:** Mitigations integrated from design phase.

## References
- ADR-001: Backend Language
- ADR-002: Database
- ADR-003: Authentication Provider
- ADR-004: Messaging System
- ADR-005: Backend Architecture
- ADR-006: Testing Framework
- ADR-007: Frontend Build Tool