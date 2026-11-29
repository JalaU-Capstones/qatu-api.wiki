---
title: API-Design
---
# API Design

## Overview
The Qatu Marketplace API is a RESTful API built with Express.js. It follows the principles of Representational State Transfer (REST) and uses JSON for request and response bodies. The API is documented using OpenAPI 3.0 and served via Swagger UI.

## Design Principles

- **Resource-oriented:** Each entity is exposed as a resource with a unique URI.
- **Stateless:** Each request contains all information needed for processing. No session state is stored on the server.
- **Uniform interface:** Standard HTTP methods (GET, POST, PUT, PATCH, DELETE) are used consistently.
- **Layered system:** The API is organized in layers (presentation, application, domain, infrastructure) following Onion Architecture.
- **Cacheable:** Responses indicate cacheability where appropriate.
- **Code on demand (optional):** Not used.

## Base URL
```text
https://api.qatu.example.com/v1
```
During development: `http://localhost:3000/v1`

## Versioning
The API version is included in the URL path (`/v1`). Breaking changes will result in a new version (`/v2`). Non-breaking changes (additive) are introduced without changing the version.

## Authentication
Protected endpoints authenticate with the Supabase Auth session stored in backend-set cookies. The `access_token` and `refresh_token` cookies are HttpOnly; state-changing requests also send the readable `csrf_token` cookie value in the `X-CSRF-Token` header. During migration, the backend also accepts a bearer token in the `Authorization` header as a transitional fallback (ADR-012):
```http
Authorization: Bearer <jwt>
```
Public endpoints (e.g., product catalog, registration, login, and OAuth exchange) do not require an existing session.

## Authorization
Authorization is enforced at the database level using PostgreSQL Row Level Security (RLS). The API layer validates the JWT and passes the user context to the database, where RLS policies determine which rows are accessible. This ensures that even if an endpoint is misconfigured, data access remains restricted.

## Resource Endpoints

### Authentication
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /auth/register | Register a new user | No |
| POST | /auth/login | Login and set session cookies | No |
| POST | /auth/logout | Invalidate session and clear cookies | Yes |
| GET | /auth/me | Get current user profile | Yes |

### `POST /v1/auth/oauth/exchange`
- **Description:** Handles the OAuth token handoff from the frontend after a Google login. Verifies the Supabase access token, sets the HttpOnly session cookies, and returns the user profile.
- **Request Body:** `{ access_token: string, refresh_token: string }`
- **Response:** `{ data: { user, profile, roles }, meta }`
- **Security:** Public endpoint (the token in the body is the authentication). Rate-limited to 10 req/min/IP.
- **Cookies:** Sets `access_token`, `refresh_token`, and `csrf_token`.

### `PATCH /v1/auth/password`
- **Description:** Allows an authenticated user to change their password. Required because the frontend cannot use the Supabase SDK directly (the session is in HttpOnly cookies).
- **Request Body:** `{ current_password: string, new_password: string }`
- **Security:** Requires authentication (session cookie). The backend verifies the `current_password` using Supabase Auth before updating to `new_password`.
- **Response:** `200 OK` or `401 Unauthorized` (if current password is wrong).

### Profiles
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | /profiles/:id | Get public profile | No |
| PATCH | /profiles/me | Update own profile (full_name, bio, locale, avatar_path) | Yes |

### Seller Applications
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /seller-applications | Apply to become a seller | Yes |
| GET | /seller-applications/me | Get own application status | Yes |
| GET | /admin/seller-applications | List all applications | Admin |
| PATCH | /admin/seller-applications/:id | Approve or reject application | Admin |

### Categories
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | /categories | List categories | No |
| POST | /admin/categories | Create category | Admin |
| PATCH | /admin/categories/:id | Update category | Admin |
| DELETE | /admin/categories/:id | Delete category | Admin |

### Products
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | /products | List published products (search, filter, paginate) | No |
| GET | /products/:id | Get product details | No |
| POST | /products | Create product (seller) | Seller |
| PATCH | /products/:id | Update own product | Seller |
| DELETE | /products/:id | Delete own product | Seller |
| PATCH | /products/:id/publish | Publish product | Seller |
| PATCH | /products/:id/unpublish | Unpublish product | Seller |
| GET | /seller/products | List own products | Seller |

### Cart
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | /cart | Get current cart | Yes |
| POST | /cart/items | Add item to cart | Yes |
| PATCH | /cart/items/:id | Update item quantity | Yes |
| DELETE | /cart/items/:id | Remove item from cart | Yes |
| DELETE | /cart | Clear cart | Yes |

### Orders
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /orders | Place order (checkout) | Buyer |
| GET | /orders | List own orders | Buyer |
| GET | /orders/:id | Get order details | Buyer/Admin |
| PATCH | /orders/:id/status | Update order status | Seller/Admin |

### Payments
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /orders/:id/payment | Process payment | Buyer |
| GET | /orders/:id/payment | Get payment status | Buyer/Admin |

### Ratings
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /ratings | Rate a product or seller | Buyer (with purchase) |
| GET | /products/:id/ratings | List product ratings | No |
| GET | /sellers/:id/ratings | List seller ratings | No |

### Conversations and Messages
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | /conversations | List own conversations | Yes |
| POST | /conversations | Start a conversation | Buyer/Seller |
| GET | /conversations/:id/messages | List messages | Participant |
| POST | /conversations/:id/messages | Send message | Participant |

### Notifications
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | /notifications | List own notifications | Yes |
| PATCH | /notifications/:id/read | Mark as read | Yes |
| PATCH | /notifications/read-all | Mark all as read | Yes |

### Admin Reports
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | /admin/reports/sales | Sales statistics | Admin |
| GET | /admin/reports/users | User statistics | Admin |
| GET | /admin/reports/products | Product statistics | Admin |

### Admin Audit Logs
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | /admin/audit-logs | Query sanitized audit records with actor, action/event, resource, time-range, and pagination filters | Admin |

See the [Audit Logging OpenAPI Contract](Audit-Logging-OpenAPI-Contract) for query parameters, response schemas, and `401`/`403`/`400`/`500` behavior. The endpoint is read-only and authorization is enforced server-side.

## Request and Response Format

### Request Headers
```http
Content-Type: application/json
Authorization: Bearer <jwt>
Accept: application/json
```

### Successful Response (200 OK)
```json
{
  "data": {
    "id": "uuid",
    "name": "Product name",
    "price": 29.99
  },
  "meta": {
    "timestamp": "2026-10-04T12:00:00Z"
  }
}
```

### Paginated Response (200 OK)
```json
{
  "data": [
    { "id": "uuid1", "name": "Product 1" },
    { "id": "uuid2", "name": "Product 2" }
  ],
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 100,
    "total_pages": 5
  }
}
```

### Error Response (4xx, 5xx)
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      { "field": "email", "message": "Email is required" }
    ]
  },
  "meta": {
    "timestamp": "2026-10-04T12:00:00Z"
  }
}
```

## HTTP Status Codes

| Code | Meaning | Usage |
|------|---------|-------|
| 200 | OK | Successful GET, PATCH, PUT |
| 201 | Created | Successful POST that creates a resource |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Validation error, malformed request |
| 401 | Unauthorized | Missing or invalid JWT |
| 403 | Forbidden | Valid JWT but insufficient permissions |
| 404 | Not Found | Resource does not exist |
| 409 | Conflict | Duplicate resource (e.g., email already registered) |
| 422 | Unprocessable Entity | Semantic validation error |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server error |

## Query Parameters

### Pagination
- `page` (integer, default 1): Page number
- `per_page` (integer, default 20, max 100): Items per page

### Sorting
- `sort` (string): Field to sort by (e.g., `price`, `created_at`)
- `order` (string, `asc` or `desc`, default `asc`): Sort direction

### Filtering
- `search` (string): Full-text search on relevant fields
- `category_id` (uuid): Filter products by category
- `min_price` (number): Minimum price
- `max_price` (number): Maximum price
- `seller_id` (uuid): Filter products by seller
- `state` (string): Filter by product state (for sellers/admins)

### Example
```http
GET /v1/products?search=phone&category_id=uuid&min_price=100&max_price=500&sort=price&order=desc&page=1&per_page=10
```

## API Documentation
The API is documented using OpenAPI 3.0. The specification file is located at `src/presentation/docs/openapi.yaml`. Swagger UI is served at `/api-docs` in development and staging environments.

The documentation includes:
- All endpoints with methods, parameters, and request/response schemas
- Authentication requirements
- Example requests and responses
- Error codes

## Error Handling
- Centralized error handling middleware in the presentation layer.
- Domain and application errors are mapped to appropriate HTTP status codes.
- Validation errors return 400 with field-level details.
- Authentication errors return 401.
- Authorization errors return 403.
- Not found errors return 404.
- Unexpected errors return 500 and are logged with full context (stack trace, request ID, user ID).

## Rate Limiting
- Rate limiting is applied to all endpoints.
- Authentication endpoints: 10 requests per minute per IP.
- Public endpoints: 100 requests per minute per IP.
- Authenticated endpoints: 1000 requests per minute per user.
- Rate limit headers are included in responses:
  - `X-RateLimit-Limit`
  - `X-RateLimit-Remaining`
  - `X-RateLimit-Reset`

## References
- ADR-001: Backend Language
- ADR-005: Backend Architecture
- [Audit Logging OpenAPI Contract](Audit-Logging-OpenAPI-Contract)
- [Audit Logging Implementation Plan](Audit-Logging-Implementation-Plan)
- ADR-031: Audit Logging
- OpenAPI Specification: https://spec.openapis.org/oas/v3.0.3