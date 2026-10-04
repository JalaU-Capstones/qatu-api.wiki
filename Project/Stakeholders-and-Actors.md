---
title: Stakeholders-and-Actors
---
# Stakeholders and Actors

## Status
Approved by the team on 2026-10-04.

## Stakeholder Register

| Name | Role | Type | Interest | Influence | Engagement Strategy |
|------|------|------|----------|-----------|---------------------|
| Juan Esteves (@juan.esteves.jalauniversity) | Practitioner / Product Owner | Internal | Ensure the project follows the SDLC, meets academic requirements, and delivers a functional marketplace | High | Weekly sprint planning, review, and retrospective. Regular check-ins. |
| Agustin Mounier (@agusmounier) | Developer, rotating Scrum Master and Tech Lead | Internal | Deliver assigned features, learn the stack, contribute to a successful capstone | High | Daily standups, sprint ceremonies, pair programming, code reviews. |
| Gabriel Mamani (@Gadrilee) | Developer, rotating Scrum Master and Tech Lead | Internal | Deliver assigned features, learn the stack, contribute to a successful capstone | High | Daily standups, sprint ceremonies, pair programming, code reviews. |
| Leonardo Pitre (@Leotopo) | Developer, rotating Scrum Master and Tech Lead | Internal | Deliver assigned features, learn the stack, contribute to a successful capstone | High | Daily standups, sprint ceremonies, pair programming, code reviews. |
| Alejandro Botina (@CodeWithBotinaOficial) | Developer, rotating Scrum Master and Tech Lead | Internal | Deliver assigned features, learn the stack, contribute to a successful capstone | High | Daily standups, sprint ceremonies, pair programming, code reviews. |
| Jala University | Academic institution | External | Provide quality education, evaluate student performance, maintain academic standards | High | Course guidelines, grading rubrics, laboratory sessions. |
| Tutors (assigned by Jala University) | Technical mentors | External | Guide teams, reinforce concepts, verify ceremony execution and artifacts | Medium | Weekly laboratory sessions, ceremony observation, artifact review. |
| Buyers | End users | External | Browse, search, purchase products, rate sellers, communicate with sellers | Medium | User acceptance testing, feedback through surveys or interviews. |
| Sellers | End users | External | Publish products, manage store, handle orders, communicate with buyers | Medium | User acceptance testing, feedback through surveys or interviews. |
| Administrators | End users | External | Approve sellers, view reports, manage system settings | Medium | User acceptance testing, feedback through surveys or interviews. |
| Supabase | Authentication provider | External system | Provide authentication and identity management | Medium | Service availability, integration testing, monitoring. |
| Render | Deployment platform | External system | Host the API, frontend, database, and message broker | Medium | Service availability, deployment pipeline, monitoring. |
| GitLab | DevOps platform | External system | Host repositories, issues, wiki, CI/CD pipelines | High | Daily use for version control, issue tracking, documentation, and automation. |
| Microsoft Teams | Communication platform | External system | Host ceremonies and team communication | Medium | Daily standups, sprint ceremonies, asynchronous communication. |

## Actors

### Human Actors

- **Buyer:** A registered user who browses products, makes purchases, rates sellers and products, and communicates with sellers.
- **Seller:** A registered user approved by an administrator who publishes products, manages a store, and handles orders.
- **Administrator:** An internal user who approves seller applications, views reports, and manages the system.

### System Actors

- **Supabase Auth:** External identity provider that authenticates users and issues JWTs. Participates in registration, login, and social login use cases.
- **RabbitMQ:** Message broker that handles asynchronous events and notifications. Participates in order placement, seller approval, and messaging use cases.
- **PostgreSQL:** Database that stores all application data and enforces Row Level Security. Participates in every data-related use case.
- **Render:** Deployment platform that hosts the API, frontend, database, and message broker. Not directly involved in use cases but provides the runtime environment.

## Actor Generalization

A registered user can be a Buyer by default. A Buyer can apply to become a Seller. A Seller inherits all Buyer capabilities. An Administrator is an internal role with elevated privileges.

```mermaid
graph TD
    User[Registered User]
    Buyer[Buyer]
    Seller[Seller]
    Admin[Administrator]

    User --> Buyer
    Buyer --> Seller
    User --> Admin
```

## Notes
- The Product Owner is the practitioner, Juan Esteves.
- The Scrum Master and Tech Lead roles rotate each sprint among the four team members.
- All team members are developers, testers, DBAs, and full stack.
- End users are represented by the team during development and by the practitioner during reviews.
- External systems are dependencies and must be available for the project to function.