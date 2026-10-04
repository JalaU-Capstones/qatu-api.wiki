---
title: Contribution-Log
---
# C4 Diagrams - Contribution Log

## Purpose
This document records the individual contributions of each team member to the Week 1 laboratory activity (C4 diagrams for Qatu Marketplace). It is part of the complementary document required by the laboratory.

## Team Members

| Name | GitLab Username | Assigned C4 Level | Role in Activity |
|------|-----------------|-------------------|------------------|
| Alejandro Botina | @CodeWithBotinaOficial | Level 1: Context Diagram | Author, Scrum Master, Tech Lead |
| Agustin Mounier | @agusmounier | Level 2: Container Diagram | Author, Infrastructure reviewer |
| Leonardo Pitre | @Leotopo | Level 3: Component Diagram | Author, Backend reviewer |
| Gabriel Mamani | @Gadrilee | Level 4: Code Diagram (Optional) | Author, Complementary document editor |

## Contribution Details

### Alejandro Botina (@CodeWithBotinaOficial)

- **Assigned Diagram:** Level 1 - Context Diagram
- **Contribution:** Authored the Context Diagram in Plantuml C4 syntax. Identified the four human actors (Buyer, Seller, Administrator, Practitioner) and the five external systems (Supabase Auth, RabbitMQ, Payment Gateway, Email Service, Render). Documented the design decisions behind treating Supabase Auth and RabbitMQ as external systems. Reviewed Agustin's Container Diagram for consistency with the Context Diagram.
- **Evidence:** Diagram and design decisions in this Wiki page. Meeting recording link: TBD.
- **Time Spent:** 2 hours.

### Agustin Mounier (@agusmounier)

- **Assigned Diagram:** Level 2 - Container Diagram
- **Contribution:** Authored the Container Diagram in Mermaid C4 syntax. Identified the four main containers (SPA, Backend API, PostgreSQL, RabbitMQ) and their technologies. Documented communication protocols and hosting on Render. Reviewed Leonardo's Component Diagram for alignment with the Container Diagram.
- **Evidence:** Diagram and design decisions in this Wiki page. Meeting recording link: TBD.
- **Time Spent:** TBD.

### Leonardo Pitre (@Leotopo)

- **Assigned Diagram:** Level 3 - Component Diagram
- **Contribution:** Authored the Component Diagram in Mermaid C4 syntax. Detailed the four Onion Architecture layers (presentation, application, domain, infrastructure) and their components. Documented dependency inversion and the role of application ports. Reviewed Gabriel's Code Diagram if included.
- **Evidence:** Diagram and design decisions in this Wiki page. Meeting recording link: TBD.
- **Time Spent:** TBD.

### Gabriel Mamani (@Gadrilee)

- **Assigned Diagram:** Level 4 - Code Diagram (Optional)
- **Contribution:** Authored the optional Code Diagram in Mermaid class diagram syntax. Modeled the core domain entities and their relationships. Compiled the complementary document, integrating each member's design decisions. Reviewed Alejandro's Context Diagram for consistency.
- **Evidence:** Diagram and design decisions in this Wiki page. Meeting recording link: TBD.
- **Time Spent:** TBD.

## Collaboration Meetings

| Date | Meeting | Participants | Duration | Recording Link |
|------|---------|--------------|----------|----------------|
| 2026-10-04 | C4 diagram kickoff and assignment | All members | 30 min | TBD |
| 2026-10-05 | Diagram review and integration | All members | 45 min | TBD |

## Roles Summary

- **Alejandro Botina:** Scrum Master, Tech Lead, Context Diagram author.
- **Agustin Mounier:** Container Diagram author, infrastructure alignment.
- **Leonardo Pitre:** Component Diagram author, backend architecture alignment.
- **Gabriel Mamani:** Code Diagram author, complementary document editor.

## Notes
- All members contributed to the review of at least one other member's diagram.
- The complementary document (Architectural Decisions and Collaboration Log) is compiled from this page and the design decisions sections above.
- Recordings of meetings are stored in Microsoft Teams and linked here for the laboratory submission.