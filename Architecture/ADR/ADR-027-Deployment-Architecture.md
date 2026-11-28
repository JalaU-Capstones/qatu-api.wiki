---
title: ADR-027-Deployment-Architecture
---
# ADR-027: Deployment Architecture

## Status
Accepted

## Date
2026-11-24

## Context
Qatu Marketplace uses multi-stage containerized services (ADR-016) with tiered network isolation and an nginx load balancer (ADR-018), provisioned on an authorized Ubuntu VM using Ansible (ADR-025). The host domain is `codigorotosa.devops.jala.edu` under the university wildcard `*.devops.jala.edu`. External PostgreSQL, authentication, and storage are managed via Supabase (ADR-020).

In ADR-026, the team established a hybrid secrets management strategy and identified an open requirement regarding the public endpoint shape for SonarQube (`SONAR_HOST_URL`). The reverse proxy must be team-managed, support both the client SPA and backend API, and expose a shared SonarQube instance to GitLab.com shared runners while maintaining defense-in-depth across container tiers. This ADR resolves the deployment topology, network boundaries, certificate placement, host port allocations, and the routing contract for all public endpoints.

## Decision
Adopt the **university-provided L4 port-forwarding topology**, where each service is exposed on a dedicated subdomain of `devops.jala.edu` routed by the university gateway (NAT) directly to a specific host port on the team VM. The team-managed `lb` nginx container is **simplified**: it only serves the client SPA on host port 80. API and SonarQube traffic does **not** transit `lb`; it arrives on separate host ports directly to their containers.

### L4 Port-Forwarding Topology (University Gateway → VM Host Ports)

| External DNS (HTTPS) | Host Port on VM | Internal Container / Port |
|---|---|---|
| `https://dev-codigorotosa.devops.jala.edu` | `80` | `client` (nginx) → `8080` |
| `https://devapi-codigorotosa.devops.jala.edu` | `5000` | `api` (Node) → `3000` |
| `https://sonar-codigorotosa.devops.jala.edu` | `9000` | `sonarqube` → `9000` |

The university gateway terminates TLS and provides the wildcard certificate for `*.devops.jala.edu`. Each subdomain is an independent L4 NAT rule; there is no shared reverse proxy hop.

### Container Port Mapping (Docker)

| Container | Internal Port | Host Port Binding |
|---|---|---|
| `client` (nginx) | `8080` | `80` |
| `api` (Node) | `3000` | `5000` |
| `sonarqube` | `9000` | `9000` |
| `rabbitmq` | `5672` / `15672` | none (SSH tunnel) |

### `lb` Nginx Container Role (Simplified)

The `lb` container is **retired from path-based routing**. It now **only** serves the client SPA on port 80 — no `/sonar` or `/v1` routing. The university gateway eliminates the need for team-managed path-based routing:
- SonarQube is reached directly via `https://sonar-codigorotosa.devops.jala.edu` (NAT → host `9000`).
- The API is reached directly via `https://devapi-codigorotosa.devops.jala.edu` (NAT → host `5000`).
- `SONAR_WEB_CONTEXT` remains unset (or `/`); no path prefix required.

### CORS and Environment Variables

Because the client SPA (`https://dev-codigorotosa.devops.jala.edu`) and the API (`https://devapi-codigorotosa.devops.jala.edu`) are on **different subdomains**, CORS is required. However, to avoid CORS on API calls from the client, the client nginx proxies `/v1` to `http://qatu-api:3000` (same-origin forwarding). Environment variables must be set as follows:

- `VITE_API_BASE_URL=/v1` — client build arg; nginx on the client container proxies `/v1` to `api:3000`.
- `FRONTEND_URL=https://dev-codigorotosa.devops.jala.edu` — API runtime env.
- `ALLOWED_ORIGINS=https://dev-codigorotosa.devops.jala.edu` — API runtime env (CORS allow-list).

### Host Port Allocations

- Host `80/tcp` → `client:8080` (university gateway routes `dev-codigorotosa` subdomain here).
- Host `5000/tcp` → `api:3000` (university gateway routes `devapi-codigorotosa` subdomain here).
- Host `9000/tcp` → `sonarqube:9000` (university gateway routes `sonar-codigorotosa` subdomain here).
- RabbitMQ publishes no host ports; management via SSH tunnel.

### Public Endpoints

- **Client SPA:** `https://dev-codigorotosa.devops.jala.edu`
- **API:** `https://devapi-codigorotosa.devops.jala.edu/v1/...`
- **SonarQube:** `https://sonar-codigorotosa.devops.jala.edu`

The decision is based on [SP-26: Deployment Architecture](../../Methodology/Spikes-and-PoC/SP-26-Deployment-Architecture).

## Consequences

### Positive
- Eliminates team-managed path-based routing complexity; `lb` is reduced to a simple static-file nginx server.
- Each service has a clean, independent public URL — no path prefixes or `SONAR_WEB_CONTEXT` required.
- TLS termination and certificate management are handled entirely by the university gateway; the team has zero cert-management overhead.
- API and SonarQube host ports (`5000`, `9000`) are NAT-forwarded directly, removing the internal proxy hop.
- GitLab.com shared runners reach SonarQube at `https://sonar-codigorotosa.devops.jala.edu` without firewall exceptions beyond those already managed by the university.
- Client nginx proxy for `/v1` avoids CORS on API calls without requiring a separate CORS configuration in the browser.

### Negative
- The team has no control over gateway routing rules; any subdomain or port change requires a university ticket.
- Three separate host ports (`80`, `5000`, `9000`) are exposed, increasing the host attack surface relative to the original single-port (`443`) design.
- Pre-production (staging) environments require the university to allocate additional subdomains and NAT rules.
- CORS must still be configured on the API (`ALLOWED_ORIGINS`) for non-proxied cross-origin calls (e.g., from scripts, tools, or direct API consumers).

## Alternatives Considered
- **University-managed reverse proxy:** Rejected because it removes team control over routing rules, proxy headers, and SonarQube path mapping, violating core project requirements.
- **Team-managed host-level nginx:** Rejected because running nginx directly on the host diverges from the containerized Compose topology and complicates configuration reproducibility.
- **Subdomain routing (`sonarqube.codigorotosa.devops.jala.edu`):** Rejected in the original design because university-issued wildcard certificates (`*.devops.jala.edu`) do not cover multi-level subdomains, and the team lacks DNS delegation authority.
- **Traefik / Caddy with automated ACME:** Rejected because ACME challenge verification cannot run against university-controlled authoritative DNS zones, and university CA certificates are already supplied.
- **Team-managed `lb` path-based routing (original Option 2 from SP-26):** Superseded by Option 5. The university clarified that each service receives its own first-level subdomain with dedicated L4 NAT rules, making team-managed path-based routing unnecessary.

## References
- [SP-26: Deployment Architecture](../../Methodology/Spikes-and-PoC/SP-26-Deployment-Architecture)
- [ADR-016: Containerization](ADR-016-Containerization)
- [ADR-018: DevOps Topology](ADR-018-DevOps-Topology)
- [ADR-020: Database Topology and Schema Ownership](ADR-020-Database-Topology-and-Schema-Ownership)
- [ADR-025: Cloud Deployment with Ansible](ADR-025-Cloud-Deployment-With-Ansible)
- [ADR-026: Environment Variable Management](ADR-026-Environment-Variable-Management)
- [SP-25: Environment Variable Management](../../Methodology/Spikes-and-PoC/SP-25-Environment-Variable-Management)
- [DevOps Architecture](../DevOps)
