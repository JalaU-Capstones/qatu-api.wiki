---
title: Security
---
# Security

## Overview
Security is a first-class concern for Qatu Marketplace. The system handles user authentication, personal data, product information, orders, and payment-related data. This document describes the security controls implemented across the stack.

## Security Principles

- **Defense in depth:** Multiple layers of security controls.
- **Least privilege:** Users and services have only the permissions they need.
- **Secure by default:** Security is enabled unless explicitly disabled.
- **Fail securely:** Errors do not leak sensitive information.
- **Zero trust:** Verify every request, even from internal services.

## Authentication

### Supabase Auth
Authentication is delegated to Supabase Auth, an external Identity and Access Management (IAM) provider. Supabase Auth handles:
- User registration and login
- Password hashing and storage
- JWT issuance and validation
- Social login (if implemented)
- Multi-factor authentication (MFA) support

### JWT Verification
Every protected API request includes a JWT in the `Authorization: Bearer <token>` header. The backend verifies the JWT signature using the Supabase JWT secret. The token payload contains the user ID (`sub`) and role claims. Expired or invalid tokens return 401 Unauthorized.

### Session Management
- JWTs have a short expiration time (1 hour by default).
- Refresh tokens are used to obtain new access tokens.
- The frontend stores tokens in memory (not localStorage) to mitigate XSS risks.
- On logout, the client discards the tokens.

## Authorization

### PostgreSQL Row Level Security (RLS)
Authorization is enforced at the database level using PostgreSQL RLS. Every table has RLS enabled, and policies define which rows a user can select, insert, update, or delete. The API passes the authenticated user's ID and role to the database session, and RLS policies evaluate access.

Example policy for `orders`:
```sql
CREATE POLICY "Buyers can view their own orders"
ON orders FOR SELECT
USING (buyer_id = auth.uid());
```

Example policy for `products`:
```sql
CREATE POLICY "Sellers can manage their own products"
ON products FOR ALL
USING (seller_id = auth.uid());
```

### Role-Based Access Control (RBAC)
Roles are stored in the `roles` table and assigned to users via `user_roles`. The API checks roles for admin-only endpoints (e.g., approving seller applications, viewing reports). RLS policies also reference roles where needed.

Roles:
- `buyer`: Default role for registered users.
- `seller`: Assigned after admin approval of a seller application.
- `admin`: Internal role for system administrators.

## Data Protection

### Encryption in Transit
- All communication uses HTTPS (TLS 1.2 or higher).
- HSTS is enabled to enforce HTTPS.
- Secure cookies are used for any cookie-based state.

### Encryption at Rest
- PostgreSQL data is encrypted at rest by the hosting provider (Render or equivalent).
- Supabase Auth data is encrypted at rest.
- RabbitMQ messages are persisted with encryption at rest if supported by the broker.

### Sensitive Data Handling
- Passwords are never stored in the application database. Supabase Auth handles password hashing.
- Payment data is not stored in the application database. Only payment status and transaction IDs are stored.
- Personally Identifiable Information (PII) is minimized and protected by RLS.

## Input Validation

- All request bodies, query parameters, and route parameters are validated using Joi schemas.
- Validation rules enforce type, format, length, and allowed values.
- Invalid input returns 400 Bad Request with field-level error details.
- SQL injection is prevented by using Sequelize's parameterized queries and avoiding raw SQL where possible.
- XSS is mitigated by escaping output and using Content Security Policy (CSP) headers.

## OWASP API Security Top 10 Mitigations

| Risk | Mitigation |
|------|------------|
| API1: Broken Object Level Authorization | RLS policies enforce row-level access. Every query is scoped to the authenticated user. |
| API2: Broken Authentication | Supabase Auth handles authentication. JWTs are verified on every request. Short expiration and refresh tokens. |
| API3: Excessive Data Exposure | Responses include only necessary fields. DTOs are used to filter output. |
| API4: Lack of Resources and Rate Limiting | Rate limiting is applied per IP and per user. Request size limits are enforced. |
| API5: Broken Function Level Authorization | Role checks in middleware and RLS policies. Admin endpoints require admin role. |
| API6: Mass Assignment | DTOs define allowed fields. Sequelize models use explicit attribute lists. |
| API7: Security Misconfiguration | Helmet sets secure headers. CORS is restricted. Error messages do not leak stack traces in production. |
| API8: Injection | Parameterized queries via Sequelize. Input validation with Joi. Output encoding. |
| API9: Improper Assets Management | API versioning. Deprecated endpoints are documented and removed. |
| API10: Insufficient Logging and Monitoring | Pino logs all requests and errors. Audit logs for sensitive operations. Monitoring alerts on anomalies. |

## Security Headers

Helmet is used to set the following headers:
- `Content-Security-Policy`
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Strict-Transport-Security`
- `X-XSS-Protection`
- `Referrer-Policy`

## CORS

CORS is configured to allow requests only from the frontend origin:
```javascript
app.use(cors({
  origin: process.env.FRONTEND_URL,
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization']
}));
```

## Secrets Management

- Development: `.env` file, included in `.gitignore`. A `.env.example` file lists required variables without values.
- CI/CD: GitLab CI/CD protected variables. Secrets are masked in job logs.
- Production: Environment variables managed by the deployment platform (Render). Supabase keys and RabbitMQ credentials are never exposed in code or documentation.

## Logging and Monitoring

- Pino logs all requests with method, path, status code, response time, user ID (if authenticated), and request ID.
- Errors are logged with stack traces and context.
- Sensitive data (passwords, tokens, payment details) is never logged.
- Audit logs record sensitive operations: seller approval, product deletion, order status changes, admin actions.
- Logs are stored in the deployment platform's logging system and retained for 30 days.

## Security Testing

- Static analysis: ESLint with security plugins.
- Dependency scanning: `npm audit` in CI pipeline.
- Dynamic analysis: OWASP ZAP (if time permits) in staging.
- Manual code reviews: Every merge request is reviewed by at least one other team member.
- Security checklist: Included in the Definition of Done.

## Incident Response

- Security incidents are reported to the Tech Lead and Product Owner.
- Affected credentials are rotated immediately.
- A post-mortem is conducted within 24 hours.
- Findings are documented and preventive measures are implemented.

## Storage RLS Policies

Supabase Storage uses Row Level Security on the `storage.objects` table. Policies are defined for the `avatars` and `product-images` buckets (ADR-010).

- **Avatars:** Public read. Authenticated users can insert, update, and delete only their own avatar (`storage.foldername(name))[1] = auth.uid()`).
- **Product images:** Public read. Authenticated sellers can insert, update, and delete images only for their own products (verified via a `products` table lookup).

See ADR-010 for the full policy definitions.

## References
- ADR-003: Authentication Provider
- ADR-005: Backend Architecture
- OWASP API Security Top 10: https://owasp.org/www-project-api-security/
- Supabase Auth documentation: https://supabase.com/docs/guides/auth
- Helmet documentation: https://helmetjs.github.io/
- Joi documentation: https://joi.dev/