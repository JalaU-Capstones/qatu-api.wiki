---
title: Overview
---
# Project Overview

## Product Name
Qatu Marketplace

## Description
Qatu (Quechua word for store) is an online digital marketplace where sellers can offer products to interested buyers.

## Core Features
- Product catalog and search
- Shopping cart and checkout
- Registration, login, and roles
- Order management
- Administration panel
- Notifications
- Security for authentication and payment data
- Optimal performance
- Availability
- Responsive system

## Actors
- Buyer: searches products, views catalog, adds products to cart, places orders, rates products and sellers, initiates conversations.
- Seller: applies for seller role, publishes products, manages store, handles orders.
- Administrator: approves seller accounts, reviews reports, manages the system.

## Technical Constraints (Finalized)

- **Backend language:** JavaScript (Node.js) with Express.js (ADR-001).
- **Backend database:** PostgreSQL 17 with Sequelize ORM and JSONB columns (ADR-002).
- **Authentication:** Supabase Auth (Email/Password + Google OAuth) with HttpOnly cookies for session management (ADR-003, ADR-012).
- **Messaging system:** RabbitMQ with Transactional Outbox (ADR-004, ADR-014).
- **Backend architecture:** Onion Architecture (ADR-005).
- **Frontend language:** HTML, CSS, Vanilla JavaScript (ES2022) (ADR-007).
- **Frontend architecture:** MVVM (Model-View-ViewModel) with a custom Router.
- **Frontend build tool:** Vite (ADR-007).
- **CSS Framework:** Bulma + custom Design Tokens (ADR-008).
- **API documentation:** OpenAPI 3.1 / Swagger UI.
- **Version control:** GitLab.
- **Ceremonies:** Microsoft Teams.

## References
- SD4-Semana-1.pdf