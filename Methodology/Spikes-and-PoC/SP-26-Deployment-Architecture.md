---
title: SP-26-Deployment-Architecture
---
# Spike SP-26: Deployment Architecture

## Objective
Define the cloud deployment architecture, team-managed reverse proxy topology, TLS certificate placement, edge network isolation, host port allocation, and public path routing (including SonarQube under `/sonar/`) for Qatu Marketplace.

## Timebox
- Date: 2026-11-24
- Scope: Reverse proxy topology, Docker edge network, host port allocation, SonarQube path-based integration, and rollback procedures.

## Participants
- Gabriel Mamani (@Gadrlee)
- Alejandro Botina (@CodeWithBotinaOficial)
- Agustín Mounier (@agusmounier)

## Context
Qatu Marketplace is scheduled for deployment onto an authorized Ubuntu LTS VM via Ansible (ADR-025) using Docker Compose (ADR-016). The host IP is expected on 2026-11-25/26. The university provides DNS for `codigorotosa.devops.jala.edu` under the wildcard `*.devops.jala.edu`, CA-signed TLS certificate files, and network routing. The reverse proxy is team-managed. A single shared SonarQube instance must serve both `qatu-api` and `qatu-client` and be reachable by GitLab.com shared runners. Databases and auth are hosted externally via Supabase (ADR-020). Environment variables and secrets follow the hybrid model established in ADR-026.

## Options Considered

### Option 1 — University-managed reverse proxy
- **Pros:** Lowest operational overhead; university manages TLS termination and routing directly.
- **Cons:** Violates the confirmed requirement for a team-managed reverse proxy; prevents custom path routing and header manipulation; requires external tickets for every routing adjustment.

### Option 2 — Team-managed containerized nginx `lb` service on a shared external edge network (Recommended)
- **Pros:** Preserves dev/prod parity with ADR-018; keeps proxy configuration version-controlled in Ansible templates; isolates host exposure to a single container; cleanly routes `/sonar/*` to SonarQube and `/` plus `/v1/*` to `client`; bind-mounts host certificates read-only.
- **Cons:** Requires a shared external Docker bridge network initialized before compose services start; adds one internal proxy hop.

### Option 3 — Team-managed host-level nginx (installed natively on the VM)
- **Pros:** Direct filesystem access to certificates without container bind mounts; traditional Linux system administration model.
- **Cons:** Diverges from the ADR-018 containerized proxy model; introduces host configuration drift outside Compose; harder to test and validate in local environments.

### Option 4 — Traefik / Caddy with automated ACME
- **Pros:** Automatic TLS certificate issuance and dynamic container routing discovery.
- **Cons:** ACME cannot issue certificates under university-owned `*.devops.jala.edu` without external DNS/HTTP challenge control; conflicts with mandatory university-provided CA certificates; introduces unnecessary runtime complexity.

### Option 5 — L4 Port Forwarding via University Gateway Subdomains ✅ **Selected**
- **Pros:** Each service gets a clean, dedicated subdomain (`dev-codigorotosa`, `devapi-codigorotosa`, `sonar-codigorotosa` under `.devops.jala.edu`); TLS termination and certificate management handled entirely by the university gateway; `lb` nginx is reduced to a simple client-serving container on port 80; no `SONAR_WEB_CONTEXT` path prefix needed; GitLab runners reach SonarQube directly at its own subdomain.
- **Cons:** Gateway routing rules are university-controlled; staging environments require university-allocated additional subdomains and NAT rules; three host ports (`80`, `5000`, `9000`) are exposed.

## Investigation

### Findings
1. **SonarQube path-based routing under `/sonar/` and wildcard-depth constraint:**
   The university wildcard certificate covers `*.devops.jala.edu`, which matches single-level subdomains such as `codigorotosa.devops.jala.edu`. Under RFC 6125, wildcard certificates do not match multi-level domain names (e.g., `sonarqube.codigorotosa.devops.jala.edu`). Additionally, the team lacks DNS delegation authority to create arbitrary subdomains under `devops.jala.edu`. Therefore, path-based routing (`https://codigorotosa.devops.jala.edu/sonar/`) is mandatory.
   SonarQube Community Edition (target LTS 10.x, e.g., 10.7) supports path contexts by setting `SONAR_WEB_CONTEXT=/sonar`. The nginx `lb` configuration maps the route as follows:
   ```nginx
   location /sonar/ {
       proxy_pass http://sonarqube:9000;
       proxy_set_header Host $host;
       proxy_set_header X-Real-IP $remote_addr;
       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       proxy_set_header X-Forwarded-Proto https;
       proxy_redirect default;
   }
   ```
   Configuring `SONAR_WEB_CONTEXT=/sonar` ensures SonarQube emits redirect headers, cookies, API endpoints, and web assets with the correct `/sonar/` prefix, preventing broken asset links or redirect loops.

2. **Shared edge network design (`qatu-edge`):**
   Ansible creates an external Docker bridge network named `qatu-edge` prior to launching Compose stacks (`docker network create qatu-edge`).
   - *Attached containers:* `lb`, `client`, and `sonarqube`.
   - *Excluded containers:* `api` and `rabbitmq`.
   - *Rationale:* Following the defense-in-depth model from ADR-018, `api` must NOT connect directly to the edge network. The `lb` container forwards `/v1/*` to `client:8080`, and `client` proxies `/v1/*` to `api:3000` through the internal `qatu-net` bridge. This guarantees that backend application and broker components remain inaccessible from the edge tier.

3. **Host port allocation on the VM:**
   To minimize external attack vectors, only the `lb` container binds to host network interfaces:
   - Host `80/tcp` -> mapped to `lb:80` (strictly for HTTP to HTTPS redirection).
   - Host `443/tcp` -> mapped to `lb:443` (TLS termination).
   - `sonarqube:9000`, `client:8080`, and `api:3000` publish NO host ports (isolated within Docker networks).
   - `rabbitmq` (AMQP 5672 and Management 15672) publishes NO host ports. Operator management of RabbitMQ is handled via an encrypted SSH tunnel:
     `ssh -L 15672:localhost:15672 -N user@codigorotosa.devops.jala.edu`

4. **TLS certificate placement and permissions:**
   University-provided CA-signed certificates (PEM format) are staged on the host at:
   - Certificate chain: `/opt/qatu/certs/fullchain.pem`
   - Private key: `/opt/qatu/certs/privkey.pem`
   - File permissions: mode `0640`, ownership `root:qatu`.
   - The `/opt/qatu/certs/` directory is mounted read-only into the `lb` container. Ansible manages file placement and permissions (provisioning sources are refined in SP-28).

5. **HTTP to HTTPS redirection:**
   Port 80 traffic received by `lb` is unconditionally redirected:
   `return 301 https://$host$request_uri;` ensuring all client exchanges use encrypted channels.

6. **HSTS and TLS security policy:**
   Inheriting ADR-018 standards:
   - Protocols: `ssl_protocols TLSv1.2 TLSv1.3;` (TLS 1.0 and 1.1 rejected).
   - Ciphers: `ssl_ciphers HIGH:!aNULL:!MD5;`.
   - Header: `Strict-Transport-Security: max-age=31536000; includeSubDomains;` enforcing HTTPS across user sessions.

7. **SonarQube reachability from GitLab.com runners:**
   GitLab.com shared runners execute external jobs over public networks. University firewall policy permitting inbound TCP port 443 to the dev server IP is a mandatory prerequisite. If the university network restricts inbound 443 to internal IP ranges, GitLab runners will fail to submit scan reports to `SONAR_HOST_URL`.

8. **Pre-prod (staging) server topology as future extension:**
   A staging server would reuse the same Ansible playbook and Compose topology with a separate inventory group. However, because a second public hostname under `*.devops.jala.edu` is unconfirmed and deep subdomains (`staging.codigorotosa.devops.jala.edu`) violate wildcard depth, pre-prod/staging is declared OUT OF SCOPE until university infrastructure clarifies DNS and cert allocation for secondary hosts.

9. **Domain and public routing table:**
   All public ingress reaches `https://codigorotosa.devops.jala.edu`:

   | Ingress Route | Upstream Service | Intermediate Proxy | Action & Response |
   |---|---|---|---|
   | `/` and frontend routes | `client:8080` (on `qatu-edge`) | `lb` | Serves client SPA static build |
   | `/v1/*` | `client:8080` -> `api:3000` (on `qatu-net`) | `lb` -> `client` | `lb` forwards to `client`; `client` proxies to `api` |
   | `/sonar/` and `/sonar/*` | `sonarqube:9000` (on `qatu-edge`) | `lb` | Serves SonarQube web UI and analysis API |
   | `/healthz` | `lb` internal | None | Returns HTTP 200 OK edge health status |
   | Port 80 (all routes) | N/A | `lb` | HTTP 301 Redirect to `https://$host$request_uri` |

10. **Rollback procedure for reverse proxy:**
    If an `lb` configuration change or certificate deployment causes failures:
    - Redeploy the prior validated `lb` configuration and Compose definition using Ansible.
    - Recreate the container: `docker compose -f /opt/qatu/compose/docker-compose.yml up -d --force-recreate lb`.
    - If certificate files are corrupted, restore backup files from `/opt/qatu/certs.bak/` and reload nginx via `docker exec qatu-lb nginx -s reload`.

## Recommendation
Adopt **Option 5 (L4 Port Forwarding via University Gateway Subdomains)** as it reflects the actual infrastructure provided by the university. The gateway routes each service to a dedicated first-level subdomain and host port:

| External DNS (HTTPS) | Host Port | Container |
|---|---|---|
| `https://dev-codigorotosa.devops.jala.edu` | `80` | `client` (nginx on `8080`) |
| `https://devapi-codigorotosa.devops.jala.edu` | `5000` | `api` (Node on `3000`) |
| `https://sonar-codigorotosa.devops.jala.edu` | `9000` | `sonarqube` (on `9000`) |

This eliminates the need for complex path-based routing in our own nginx `lb` container, removes the `SONAR_WEB_CONTEXT=/sonar` requirement, and delegates TLS/certificate management entirely to the university. The `lb` container is simplified to serve only the client SPA on port 80. Client nginx proxies `/v1` to `http://qatu-api:3000` to avoid CORS on API calls from the browser. `FRONTEND_URL` and `ALLOWED_ORIGINS` are set to `https://dev-codigorotosa.devops.jala.edu` for API CORS compliance.

> **Note:** Options 1–4 from the original spike remain documented above for historical context. Option 2 (team-managed `lb` path-based routing) was the original recommendation but is superseded by Option 5 upon receipt of university infrastructure details.

This recommendation serves as the basis for [ADR-027: Deployment Architecture](../../Architecture/ADR/ADR-027-Deployment-Architecture).

## Decision
**Accepted.** See ADR-027.

## Date
2026-11-24

## References
- [ADR-027: Deployment Architecture](../../Architecture/ADR/ADR-027-Deployment-Architecture)
- [ADR-016: Containerization](../../Architecture/ADR/ADR-016-Containerization)
- [ADR-018: DevOps Topology](../../Architecture/ADR/ADR-018-DevOps-Topology)
- [ADR-020: Database Topology and Schema Ownership](../../Architecture/ADR/ADR-020-Database-Topology-and-Schema-Ownership)
- [ADR-025: Cloud Deployment with Ansible](../../Architecture/ADR/ADR-025-Cloud-Deployment-With-Ansible)
- [ADR-026: Environment Variable Management](../../Architecture/ADR/ADR-026-Environment-Variable-Management)
- [SP-24: Cloud Deployment with Ansible](SP-24-Cloud-Deployment-With-Ansible)
- [SP-25: Environment Variable Management](SP-25-Environment-Variable-Management)
- [DevOps Architecture](../../Architecture/DevOps)
