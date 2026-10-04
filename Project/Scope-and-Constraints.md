---
title: Scope-and-Constraints
---
# Scope and Constraints

## Status
Approved by the team on 2026-10-04.

## In Scope

The following features and capabilities are in scope for the Qatu Marketplace capstone project:

### Functional Scope

- Product catalog and search
- Shopping cart and checkout
- User registration, login, and role management (buyer, seller, administrator)
- Seller application and approval workflow
- Product publishing and unpublishing
- Order management for buyers and sellers
- Administration panel for seller approval and system reports
- Notifications for relevant events
- Ratings for products and sellers (after purchase)
- Buyer-seller communication about specific products
- Social login (optional, subject to Supabase configuration)

### Non-Functional Scope

- Security: authentication, authorization, input validation, OWASP API Security Top 10 mitigations
- Performance: optimal response times and throughput for expected load
- Availability: system available during expected operating hours
- Responsiveness: frontend works on desktop, tablet, and mobile screen sizes
- Maintainability: Onion Architecture, MVVM, testing, documentation
- Portability: deployment on Render or compatible platforms

### Technical Scope

- Backend: JavaScript, Node.js, Express.js, Onion Architecture
- Database: PostgreSQL with Sequelize and JSONB
- Authentication: Supabase Auth with Row Level Security
- Messaging: RabbitMQ with amqplib
- Frontend: HTML, CSS, Vanilla JavaScript, MVVM, Vite
- Testing: Vitest, Supertest, Jasmine, Testcontainers, k6
- Tooling: ESLint, Prettier, Husky, lint-staged
- API documentation: OpenAPI 3.0 with Swagger UI
- Version control: GitLab with GitFlow
- CI/CD: GitLab CI/CD pipelines
- Deployment: Render for API, frontend, PostgreSQL, RabbitMQ

## Out of Scope

The following are explicitly out of scope for this project:

- Native mobile applications (iOS, Android)
- Real payment gateway integration (payment processing is simulated or handled via a stub)
- Real shipping and logistics integration
- Multi-language support (internationalization and localization)
- Multi-currency support
- Advanced analytics and business intelligence beyond basic reports
- Machine learning or recommendation engines
- Real-time chat with WebSockets (polling or REST-based messaging is used)
- Social features beyond product ratings and buyer-seller messaging
- Third-party marketplace integrations (e.g., Amazon, eBay)
- Blockchain or cryptocurrency payments
- Advanced search with Elasticsearch or similar (PostgreSQL full-text search is used)
- Load balancing and horizontal scaling beyond what Render provides
- Disaster recovery beyond automated daily backups

## Constraints

### Time Constraints

- Total duration: 8 weeks (October 5, 2026 to November 27, 2026)
- Sprints: 7 weekly sprints (October 6, 2026 to November 24, 2026)
- Ceremonies: 85 minutes per week for planning, review, retrospective, and daily
- Daily standups: Monday to Friday
- Team availability: Part-time students with other academic and personal commitments

### Technical Constraints

- Backend language: JavaScript or C# (JavaScript chosen)
- Backend database: Free choice, SQLite not allowed (PostgreSQL chosen)
- Authentication: Firebase or Supabase (Supabase chosen)
- Messaging system: Free choice (RabbitMQ chosen)
- Backend architecture: Free choice (Onion Architecture chosen)
- Frontend language: HTML, CSS, Vanilla JavaScript only (no React, Vue, Angular, etc.)
- Frontend architecture: MVVM
- Frontend build tool: Free choice (Vite chosen)
- Testing framework: Free choice (Vitest, Supertest, Jasmine, Testcontainers, k6 chosen)
- API documentation: OpenAPI/Swagger required
- Version control: GitLab required
- Ceremonies: Microsoft Teams required

### Team Constraints

- Team size: 4 members (with possibility of a fifth member joining)
- Roles: Product Owner (practitioner), rotating Scrum Master, rotating Tech Lead
- All members: Developers, testers, DBAs, full stack
- If a fifth member joins, the working structure must remain unchanged

### External Constraints

- Supabase Auth availability and free tier limits (50,000 monthly active users)
- Render free tier limits (if applicable) or paid tier constraints
- RabbitMQ availability and managed service limits
- GitLab CI/CD minutes and storage limits
- Microsoft Teams availability

## Assumptions

- All team members have basic knowledge of JavaScript and web development.
- The team can learn the chosen stack (Node.js, Express.js, PostgreSQL, Sequelize, Supabase, RabbitMQ, Vite) within the project timeline.
- External services (Supabase, Render, RabbitMQ, GitLab, Teams) remain available and operational.
- The practitioner provides timely feedback and approvals.
- The team can meet daily and weekly ceremony commitments.
- No major scope changes will be introduced after Sprint 1.
- A fifth member, if added, can be onboarded without disrupting the process.

## Dependencies

- Supabase Auth for authentication and JWT issuance
- PostgreSQL for data persistence and Row Level Security
- RabbitMQ for asynchronous messaging and notifications
- Render for hosting the API, frontend, database, and message broker
- GitLab for repositories, issues, wiki, and CI/CD
- Microsoft Teams for ceremonies and communication
- OpenAPI/Swagger for API documentation
- Vite for frontend build and development server

## Notes
- Scope is prioritized using MoSCoW (Must, Should, Could, Won't) during backlog definition.
- Any change to scope must be approved by the Product Owner and documented in the backlog.
- Constraints are non-negotiable unless the Product Owner approves an exception.