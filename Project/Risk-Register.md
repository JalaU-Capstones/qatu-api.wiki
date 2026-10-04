---
title: Risk-Register
---
# Risk Register

## Status
Approved by the team on 2026-10-04.

## Risk Assessment Scale

| Likelihood | Description |
|------------|-------------|
| High | More than 50% chance of occurring |
| Medium | 20% to 50% chance of occurring |
| Low | Less than 20% chance of occurring |

| Impact | Description |
|--------|-------------|
| High | Significant delay, quality reduction, or project failure |
| Medium | Moderate delay or quality reduction |
| Low | Minor inconvenience or easily recoverable |

## Risk Register

| ID | Risk | Category | Likelihood | Impact | Mitigation | Owner | Status |
|----|------|----------|------------|--------|------------|-------|--------|
| R-01 | Team members have limited experience with the chosen stack (Node.js, Express.js, PostgreSQL, Sequelize, Supabase, RabbitMQ, Vite) | Technical | High | High | Conduct spikes before Sprint 1. Pair programming. Knowledge sharing sessions. Document decisions and patterns. | Tech Lead | Open |
| R-02 | Short timeline (7 sprints) for a full marketplace application | Schedule | High | High | Prioritize MoSCoW. Limit scope to Must and Should. Focus on MVP. Weekly sprint reviews to detect delays early. | Product Owner | Open |
| R-03 | Integration complexity between RabbitMQ, Supabase Auth, and PostgreSQL RLS | Technical | Medium | High | Conduct spikes. Write integration tests with Testcontainers. Document integration patterns. Early end-to-end testing. | Tech Lead | Open |
| R-04 | Security vulnerabilities (OWASP API Security Top 10) | Security | Medium | High | Security by design. Input validation with Joi. RLS policies. Code reviews. Dependency scanning. Security checklist in Definition of Done. | Tech Lead | Open |
| R-05 | Performance degradation under load | Performance | Medium | Medium | Define performance budgets. Run k6 tests before releases. Optimize queries and indexes. Monitor response times. | Tech Lead | Open |
| R-06 | Schema migration errors or data loss during database evolution | Data | Medium | High | Use versioned migrations. Test migrations in staging. Maintain rollback scripts. Backup database before migrations. | Tech Lead | Open |
| R-07 | External service downtime (Supabase, RabbitMQ, Render) | External | Low | High | Monitor service status. Implement retry logic. Document fallback procedures. Use managed services with SLAs. | Tech Lead | Open |
| R-08 | Rotating Scrum Master and Tech Lead roles cause confusion or loss of continuity | Team | Medium | Medium | Document role responsibilities. Create handover notes at the end of each sprint. Follow ceremony discipline. | Scrum Master | Open |
| R-09 | Scope creep from new requirements or feature requests | Schedule | Medium | High | Freeze scope after Sprint 1. Require Product Owner approval for changes. Maintain a backlog with MoSCoW prioritization. | Product Owner | Open |
| R-10 | Team member unavailable due to illness, personal reasons, or academic workload | Team | Medium | Medium | Cross-train team members. Document code and decisions. Pair programming. Flexible task assignment. | Scrum Master | Open |
| R-11 | Miscommunication or coordination issues due to remote work | Team | Medium | Medium | Daily standups. Clear communication channels (Teams, GitLab). Working agreements. Sprint planning and reviews. | Scrum Master | Open |
| R-12 | CI/CD pipeline failures or configuration issues | Technical | Medium | Medium | Test pipeline in early sprints. Document pipeline configuration. Keep pipeline simple. Monitor build times. | Tech Lead | Open |
| R-13 | Insufficient test coverage leading to undetected defects | Quality | Medium | High | Define coverage targets (80% backend, 70% frontend). Include testing in Definition of Done. Run tests in CI. Code reviews. | Tech Lead | Open |
| R-14 | Poor user experience or usability issues | Quality | Low | Medium | Follow responsive design principles. Conduct user acceptance testing with the practitioner. Gather feedback early. | Product Owner | Open |
| R-15 | Data migration from test data or seed data causes inconsistencies | Data | Low | Medium | Use seeders for consistent test data. Test migrations in staging. Validate data after migration. | Tech Lead | Open |

## Risk Response Strategies

- **Avoid:** Change the plan to eliminate the risk (e.g., reduce scope).
- **Mitigate:** Reduce likelihood or impact (e.g., spikes, training, testing).
- **Transfer:** Shift the risk to a third party (e.g., managed services with SLAs).
- **Accept:** Acknowledge the risk and prepare a contingency plan.

The team primarily uses mitigation and acceptance for the risks listed above.

## Monitoring and Review

- Risks are reviewed during sprint planning and retrospectives.
- New risks are added to the register as they are identified.
- Risk status is updated (Open, Mitigated, Closed, Occurred).
- The Tech Lead is responsible for maintaining the risk register.
- The Product Owner is informed of high-impact risks.

## Notes
- This register is a living document and will be updated throughout the project.
- The risk assessment scale is qualitative and based on team consensus.
- Quantitative risk analysis (e.g., probability x impact) may be added if needed.