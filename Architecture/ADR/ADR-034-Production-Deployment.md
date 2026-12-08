---
title: ADR-034-Production-Deployment
---
# ADR-034: Production Deployment, Supabase Setup, and Safe Migrations

## Status
Accepted

## Date
2026-12-02

## Context
Production deployment introduces stricter data-safety and security requirements than Dev. Production will use a Supabase Cloud project separate from Dev. Ansible must deploy the exact LTS image tested in Dev without adding dummy users or products to the production database. The first Admin user also needs a secure bootstrap path. Deployment is performed over SSH using the authorized inventory and access path.

## Decision

1. **Production Supabase project and secrets**
   - Provision a dedicated Supabase Cloud project for production, separate from Dev.
   - Store production Supabase configuration (`SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `SUPABASE_SERVICE_ROLE_KEY`) in the production Ansible Vault. Deliver the Vault password through the protected CI mechanism defined by ADR-026; never commit its value.
   - Enable and configure Row Level Security (RLS) on applicable tables in the application-owned `public` schema, consistent with ADR-020.

2. **Migrations and controlled seeding**
   - The API container's `entrypoint.sh` will run `pnpm db:migrate` on startup, as defined by the deployment contract.
   - The production Ansible playbook must not run the default all-seeders command, which includes development sample data.
   - When initial reference data is required, run only the verified role and category seeders: `pnpm exec sequelize-cli db:seed --seed 20261010000023-seed-roles.js --seed 20261010000024-seed-categories.js`.
   - Do not seed sample products or sample users in production. Review any future seeder changes before adding them to the production allowlist.

3. **Admin user creation**
   - Create a secure `scripts/create-admin.js` bootstrap script in the API repository.
   - The script will use the Supabase Admin API with the production service-role credential to create the Auth user and associate it with the Admin role in `public.profiles` / `public.user_roles`.
   - Supply the credential only to the API-side bootstrap process from the production Vault. Run the script once during initial production provisioning, avoid logging credentials, and do not expose the service-role credential to the client.

4. **Ansible inventory and deployment**
   - Add a separate production inventory at `inventories/prod/hosts.yml`; do not commit live host addresses or institutional hostnames.
   - Deploy the immutable, tested LTS image, for example `ghcr.io/jalau-capstones/qatu-api:LTS-X.Y.Z`. Production must never deploy a Dev tag or rebuild the artifact.
   - Connect over SSH using the approved bastion/ProxyJump configuration where required, following the deployment controls in ADR-025 and ADR-029.

5. **Rollback**
   - If deployment health checks fail, Ansible will redeploy the previous known-good LTS image selected through an explicit deployment variable or protected configuration.
   - Rollback must not select a Dev image or overwrite an existing LTS tag.

## Consequences

### Positive
- Production data remains free of development sample users and products.
- The Admin account is provisioned through a controlled server-side process.
- Production deploys the exact immutable LTS artifact that passed Dev acceptance tests.
- Production data ownership and RLS remain consistent with ADR-020.

### Negative
- Initial production deployment requires manual Supabase project provisioning and secure secret configuration before Ansible runs.
- The production seeder allowlist and filenames must be kept current to prevent accidental sample-data seeding.
- Admin bootstrap requires a protected service-role credential and a controlled one-time execution.

## Alternatives Considered

**Run the default seed command in production.**
Rejected because it may insert development sample users and products into production.

**Create a separate production image.**
Rejected because rebuilding would weaken confidence that the deployed artifact is the same image tested in Dev.

**Create the first Admin user manually in the database.**
Rejected because direct database edits bypass a repeatable, auditable bootstrap process.

## References
- [ADR-020: Database Topology and Schema Ownership](ADR-020-Database-Topology-and-Schema-Ownership)
- [ADR-025: Cloud Deployment with Ansible](ADR-025-Cloud-Deployment-With-Ansible)
- [ADR-029: Ansible Deployment Strategy](ADR-029-Ansible-Deployment-Strategy)
- [ADR-033: CD Pipeline and LTS Tagging](ADR-033-CD-Pipeline-And-LTS-Tagging)
- [GitLab Issue #17](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/devops/tracking/-/issues/17)
