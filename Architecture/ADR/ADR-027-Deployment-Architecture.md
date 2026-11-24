---
title: ADR-027-Deployment-Architecture
---
# ADR-027: Deployment Architecture

## Status
Proposed

## Date
2026-11-24

## Context
Qatu Marketplace uses multi-stage containerized services (ADR-016) with tiered network isolation and an nginx load balancer (ADR-018), provisioned on an authorized Ubuntu VM using Ansible (ADR-025). The host domain is `codigorotosa.devops.jala.edu` under the university wildcard `*.devops.jala.edu`. External PostgreSQL, authentication, and storage are managed via Supabase (ADR-020).

In ADR-026, the team established a hybrid secrets management strategy and identified an open requirement regarding the public endpoint shape for SonarQube (`SONAR_HOST_URL`). The reverse proxy must be team-managed, support both the client SPA and backend API, and expose a shared SonarQube instance to GitLab.com shared runners while maintaining defense-in-depth across container tiers. This ADR resolves the deployment topology, network boundaries, certificate placement, host port allocations, and the routing contract for all public endpoints.

## Decision
Adopt a **team-managed containerized nginx `lb` reverse proxy attached to a shared external `qatu-edge` network**, enforcing path-based routing for SonarQube at `https://codigorotosa.devops.jala.edu/sonar/`.

- **SonarQube routing and URL contract:**
  - The final public URL for SonarQube is `https://codigorotosa.devops.jala.edu/sonar/`.
  - Path-based routing is adopted because the university wildcard certificate covers single-level subdomains (`*.devops.jala.edu`) and does not match deeper multi-level subdomains such as `sonarqube.codigorotosa.devops.jala.edu`.
  - SonarQube runs with `SONAR_WEB_CONTEXT=/sonar` to ensure all internal links, API requests, redirects, and static assets correctly resolve through the reverse proxy.
  - This decision formally resolves the endpoint shape question deferred in SP-25.
- **Edge network and tiered isolation:**
  - An external Docker bridge network named `qatu-edge` is created by Ansible prior to launching service stacks.
  - The `lb`, `client`, and `sonarqube` containers attach to `qatu-edge`.
  - The `api` and `rabbitmq` containers do NOT attach to `qatu-edge`. The `lb` proxies `/v1/*` requests to `client:8080`, which proxies them to `api:3000` across the internal `qatu-net` bridge, adhering to the multi-tier isolation defined in ADR-018.
- **Host port mapping:**
  - Only `lb` binds to host ports: port `80` (HTTP to HTTPS redirection) and port `443` (TLS termination).
  - All application containers (`client:8080`, `api:3000`, `sonarqube:9000`, `rabbitmq:5672/15672`) bind no public host ports.
  - RabbitMQ management is accessible exclusively through an SSH tunnel to the host.
- **TLS termination and certificate placement:**
  - University-provided CA certificates are placed at `/opt/qatu/certs/fullchain.pem` and `/opt/qatu/certs/privkey.pem` with ownership `root:qatu` and permissions `0640`.
  - The `lb` service mounts `/opt/qatu/certs/` read-only and enforces TLS 1.2+ (`ssl_protocols TLSv1.2 TLSv1.3`), strong ciphers (`HIGH:!aNULL:!MD5`), and HSTS (`max-age=31536000; includeSubDomains`).
- **Public routing table:**
  - `/` and SPA paths -> `client:8080` (serves static frontend).
  - `/v1/*` -> `client:8080` -> `api:3000` (API endpoints).
  - `/sonar/` and `/sonar/*` -> `sonarqube:9000` (code quality analysis and web interface).
  - `/healthz` -> `lb` returns HTTP 200.
  - HTTP `80` -> 301 Redirect to HTTPS `443`.

The decision is based on [SP-26: Deployment Architecture](../../Methodology/Spikes-and-PoC/SP-26-Deployment-Architecture).

## Consequences

### Positive
- Preserves containerized dev/prod architectural parity established in ADR-018.
- Eliminates dependency on DNS delegation or multi-level wildcard certificate issuance from the university.
- Minimizes the host attack surface by restricting host network exposure exclusively to ports 80 and 443 on the `lb` container.
- Backend API, database connections, and message broker are shielded behind internal Docker bridges.
- Enables automated static code analysis from GitLab.com shared runners over standard HTTPS.

### Negative
- SonarQube asset paths, redirects, and API calls depend strictly on `SONAR_WEB_CONTEXT=/sonar` being set correctly at container startup.
- Any future pre-production (staging) environment requires a separate hostname allocation and cannot use deep subdomains under the dev hostname.
- External reachability from GitLab.com runners depends on university firewall rules keeping inbound port 443 open to the public internet.

## Alternatives Considered
- **University-managed reverse proxy:** Rejected because it removes team control over routing rules, proxy headers, and SonarQube path mapping, violating core project requirements.
- **Team-managed host-level nginx:** Rejected because running nginx directly on the host diverges from the containerized Compose topology and complicates configuration reproducibility.
- **Subdomain routing (`sonarqube.codigorotosa.devops.jala.edu`):** Rejected because university-issued wildcard certificates (`*.devops.jala.edu`) do not cover multi-level subdomains, and the team lacks DNS delegation authority.
- **Traefik / Caddy with automated ACME:** Rejected because ACME challenge verification cannot run against university-controlled authoritative DNS zones, and university CA certificates are already supplied.

## References
- [SP-26: Deployment Architecture](../../Methodology/Spikes-and-PoC/SP-26-Deployment-Architecture)
- [ADR-016: Containerization](ADR-016-Containerization)
- [ADR-018: DevOps Topology](ADR-018-DevOps-Topology)
- [ADR-020: Database Topology and Schema Ownership](ADR-020-Database-Topology-and-Schema-Ownership)
- [ADR-025: Cloud Deployment with Ansible](ADR-025-Cloud-Deployment-With-Ansible)
- [ADR-026: Environment Variable Management](ADR-026-Environment-Variable-Management)
- [SP-25: Environment Variable Management](../../Methodology/Spikes-and-PoC/SP-25-Environment-Variable-Management)
- [DevOps Architecture](../DevOps)
