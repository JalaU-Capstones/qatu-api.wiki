---
title: User-Stories
---
# User Stories

## Status
Draft approved by the team on 2026-10-04. Acceptance criteria are subject to refinement during Sprint Planning.

## Purpose
This document contains all user stories for the Qatu Marketplace project with their detailed acceptance criteria. Each user story follows the format: "As a [role], I want [feature], so that [benefit]." Acceptance criteria are written in Given/When/Then format (Gherkin) to be testable and unambiguous.

## Story Points Scale

| Points | Complexity | Description |
|--------|------------|-------------|
| 1 | Trivial | Very simple change, no unknowns |
| 2 | Simple | Straightforward task, minimal complexity |
| 3 | Moderate | Some complexity, well understood |
| 5 | Complex | Significant work, some unknowns |
| 8 | Very Complex | Large task, multiple components |
| 13 | Epic-sized | Too large, must be split |

---

## EP-01: Authentication and User Management

### US-01: Buyer Registration

**As a** visitor, **I want** to register as a buyer **so that** I can purchase products.

**Priority:** Must
**Status:** Done
**Estimate:** 3 SP
**Epic:** EP-01
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Successful registration
  Given I am an unauthenticated visitor on the registration page
  When I enter a valid email, password, username, and full name
  And I submit the registration form
  Then a new user is created in Supabase Auth
  And a profile record is created with the buyer role
  And I am redirected to the home page
  And I receive a valid JWT session

Scenario: Email already registered
  Given I am on the registration page
  When I enter an email that already exists
  And I submit the registration form
  Then I see an error message "Email already registered"
  And no new user is created

Scenario: Invalid email format
  Given I am on the registration page
  When I enter an invalid email format
  And I submit the registration form
  Then I see a field-level validation error

Scenario: Weak password
  Given I am on the registration page
  When I enter a password that does not meet minimum requirements
  And I submit the registration form
  Then I see an error message describing the password requirements
```

---

### US-02: Buyer Login

**As a** buyer, **I want** to log in **so that** I can access my account.

**Priority:** Must
**Status:** Done
**Estimate:** 2 SP
**Epic:** EP-01
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Successful login
  Given I am a registered buyer on the login page
  When I enter my valid email and password
  And I submit the login form
  Then I receive a valid JWT session
  And I am redirected to the home page

Scenario: Invalid credentials
  Given I am on the login page
  When I enter an invalid email or password
  And I submit the login form
  Then I see an error message "Invalid credentials"
  And I remain on the login page

Scenario: Unconfirmed email
  Given I am on the login page
  When I enter credentials for an unconfirmed email
  Then I see a message prompting me to confirm my email
```

---

### US-03: Social Login

**As a** buyer, **I want** to log in with a social provider **so that** I can access my account without a password.

**Priority:** Could
**Estimate:** 5 SP
**Epic:** EP-01
**Repository:** client

**Acceptance Criteria:**

```gherkin
Scenario: Successful Google login
  Given I am on the login page
  When I click "Continue with Google"
  And I authorize the application in the Google consent screen
  Then I am redirected back to the application
  And I receive a valid JWT session
  And I am logged in as a buyer

Scenario: User denies authorization
  Given I am on the login page
  When I click "Continue with Google"
  And I deny the authorization
  Then I am redirected back to the login page
  And I see a message "Authorization cancelled"

Scenario: First-time social login creates profile
  Given I am a first-time user logging in with Google
  When I authorize the application
  Then a profile record is created with the buyer role
  And I am redirected to the home page
```

---

### US-04: Profile Management

**As a** buyer, **I want** to view and edit my profile **so that** my information is up to date.

**Priority:** Should
**Estimate:** 3 SP
**Epic:** EP-01
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: View own profile
  Given I am an authenticated user
  When I navigate to my profile page
  Then I see my username, full name, avatar, and bio

Scenario: Update profile
  Given I am an authenticated user on my profile page
  When I modify my full name, bio, or avatar
  And I save the changes
  Then the profile is updated in the database
  And I see a confirmation message

Scenario: Update with invalid data
  Given I am on my profile page
  When I enter invalid data (e.g., too long bio)
  And I save the changes
  Then I see validation errors
  And the profile is not updated
```

---

### US-35: Auth Session Refactor (HttpOnly Cookies)

**As a** security-conscious developer, **I want** the authentication session to use HttpOnly cookies instead of `localStorage` **so that** XSS attacks cannot exfiltrate the session token, and so that the platform meets pre-release security standards.

**Priority:** Must
**Status:** Done
**Estimate:** 5 SP
**Epic:** EP-01
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Login sets HttpOnly cookie
  Given I am a registered buyer on the login page
  When I submit valid credentials
  Then the backend responds with Set-Cookie headers containing the access and refresh tokens
  And the cookies are HttpOnly, Secure, and SameSite=Strict (or Lax)
  And no token is exposed in the JSON response body
  And the frontend stores no token in localStorage or sessionStorage

Scenario: Authenticated requests use the cookie
  Given I am authenticated with a valid HttpOnly cookie
  When I make a request to a protected endpoint
  Then the browser automatically includes the cookie
  And the backend extracts the token from the cookie instead of the Authorization header
  And the request succeeds with the correct user identity

Scenario: Access token refresh
  Given my access token has expired
  And my refresh token is still valid
  When I make a request to a protected endpoint
  Then the backend returns 401 with a REFRESH_REQUIRED code
  And the frontend calls POST /v1/auth/refresh
  And the backend issues new access and refresh cookies
  And the original request is retried automatically

Scenario: Logout clears the session
  Given I am authenticated with a valid HttpOnly cookie
  When I call POST /v1/auth/logout
  Then the backend invalidates the session on Supabase
  And the response clears both cookies (Set-Cookie with Max-Age=0)
  And subsequent requests to protected endpoints return 401

Scenario: Current user endpoint
  Given I have a valid HttpOnly cookie
  When I call GET /v1/auth/me
  Then I receive my user profile and roles
  And the response contains no token (the token lives only in the cookie)

Scenario: Cookie flags are enforced
  Given a response that sets a session cookie
  Then the cookie has HttpOnly; Secure; SameSite=Strict; Path=/
  And the cookie value is not readable from document.cookie
```

**Technical Notes:**
- Backend: add `POST /v1/auth/logout`, `GET /v1/auth/me`, `POST /v1/auth/refresh` endpoints.
- Backend: replace `authMiddleware` bearer-token extraction with cookie-based extraction (with a fallback to Bearer for backward compatibility during migration).
- Frontend: remove `localStorage` usage from `authStore` (or repurpose it for non-sensitive UI state).
- Frontend: use `credentials: 'include'` on all authenticated requests (`apiFetch` helper).
- Frontend: automatically call `/refresh` on 401 with `REFRESH_REQUIRED` (retry once, then redirect to `/login`).
- Requires CORS update: `Access-Control-Allow-Credentials: true` + specific origin (no wildcard).
- CSRF protection required: either double-submit cookie or Origin/Referer validation.
- See ADR-012 for the decision rationale and SP-12 for the design analysis.

**Definition of Done:**
- Code reviewed and merged.
- Unit tests pass (backend + frontend).
- Integration test with a real browser (Puppeteer) verifying the full login → refresh → logout cycle.
- Cookie flags verified in DevTools (HttpOnly, Secure, SameSite).
- No token present in `localStorage`, `sessionStorage`, or JSON response bodies.
- OWASP Top 10 CSRF + XSS mitigations verified.
- API documentation (OpenAPI) updated with the new endpoints and cookie security scheme.
- Wiki updated with ADR-012 and SP-12.

**References:**
- [ADR-012: Auth Session Strategy](../Architecture/ADR/ADR-012-Auth-Session-HttpOnly)
- [SP-12: Auth Session Spike](../Methodology/Spikes-and-PoC/SP-12-Auth-Session-HttpOnly)
- [ADR-003: Authentication Provider](../Architecture/ADR/ADR-003-Authentication-Provider)
- [ADR-011: Session Persistence](../Architecture/ADR/ADR-011-Session-Persistence) — this story supersedes ADR-011's MVP decision

---

## EP-02: Product Catalog and Search

### US-05: Browse Catalog

**As a** buyer, **I want** to browse the product catalog **so that** I can discover products.

**Priority:** Must
**Status:** Done
**Estimate:** 3 SP
**Epic:** EP-02
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: View published products
  Given I am a visitor on the catalog page
  When the page loads
  Then I see a paginated grid of published products
  And each product shows name, price, and thumbnail

Scenario: Empty catalog
  Given there are no published products
  When I visit the catalog page
  Then I see an empty state message "No products available"

Scenario: Pagination
  Given there are more than 20 published products
  When I view the catalog page
  Then I see the first 20 products
  And I see pagination controls
  When I click "Next page"
  Then I see the next set of products
```

---

### US-06: Search Products

**As a** buyer, **I want** to search for products by keyword and filters **so that** I can find what I need.

**Priority:** Must
**Status:** Done
**Estimate:** 5 SP
**Epic:** EP-02
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Search by keyword
  Given I am on the catalog page
  When I enter "phone" in the search field
  And I submit the search
  Then I see products whose name or description contains "phone"

Scenario: Filter by category
  Given I am on the catalog page
  When I select the category "Electronics"
  Then I see only products in the "Electronics" category

Scenario: Filter by price range
  Given I am on the catalog page
  When I set a price range from 100 to 500
  Then I see only products with a price between 100 and 500

Scenario: Combined search and filters
  Given I am on the catalog page
  When I enter "phone" and select "Electronics" and set a price range
  Then I see products matching all criteria

Scenario: No results
  Given I am on the catalog page
  When I search for a term with no matches
  Then I see a "No results found" message
  And I see suggestions to modify the search
```

---

### US-07: View Product Detail

**As a** buyer, **I want** to view product details **so that** I can make an informed purchase decision.

**Priority:** Must
**Status:** Done
**Estimate:** 3 SP
**Epic:** EP-02
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: View product detail
  Given I am on the catalog page
  When I click on a product
  Then I see the product detail page with name, description, price, stock, seller, category, attributes, and ratings

Scenario: Product not found
  Given I navigate to a product URL that does not exist
  Then I see a 404 not-found page

Scenario: Unpublished product
  Given I navigate to an unpublished product URL
  Then I see a 404 not-found page
```

---

## EP-03: Shopping Cart and Checkout

### US-08: Add to Cart

**As a** buyer, **I want** to add products to my cart **so that** I can purchase multiple items at once.

**Priority:** Must
**Status:** Done
**Estimate:** 3 SP
**Epic:** EP-03
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Add product to empty cart
  Given I am an authenticated buyer viewing a product
  When I click "Add to cart"
  Then the product is added to my cart with quantity 1
  And I see a confirmation message
  And the cart indicator updates

Scenario: Add same product again
  Given the product is already in my cart
  When I click "Add to cart" again
  Then the quantity is incremented by 1
  And the cart total updates

Scenario: Add out-of-stock product
  Given a product has stock 0
  When I click "Add to cart"
  Then I see an error message "Product out of stock"
  And the product is not added

Scenario: Unauthenticated user
  Given I am not authenticated
  When I click "Add to cart"
  Then I am redirected to the login page
```

---

### US-09: Update or Remove Cart Items

**As a** buyer, **I want** to update or remove items in my cart **so that** I can control my order.

**Priority:** Must
**Status:** Done
**Estimate:** 2 SP
**Epic:** EP-03
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Update quantity
  Given I have a product in my cart with quantity 1
  When I change the quantity to 3
  Then the cart is updated with quantity 3
  And the total is recalculated

Scenario: Remove item
  Given I have items in my cart
  When I click "Remove" on a product
  Then the product is removed from the cart
  And the total is recalculated

Scenario: Clear cart
  Given I have items in my cart
  When I click "Clear cart"
  Then all items are removed
  And I see an empty cart
```

---

### US-10: Checkout

**As a** buyer, **I want** to checkout **so that** I can place an order.

**Priority:** Must
**Status:** Done
**Estimate:** 8 SP
**Epic:** EP-03
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Successful checkout
  Given I am an authenticated buyer with items in my cart
  And all products are in stock
  When I confirm the checkout
  Then an order is created with order items
  And product stock is decremented
  And a payment record is created with status pending
  And the cart is cleared
  And an OrderPlaced event is published to RabbitMQ
  And I am redirected to the order confirmation page

Scenario: Insufficient stock during checkout
  Given I have a product in my cart
  And the product stock has become insufficient
  When I confirm the checkout
  Then the transaction is rolled back
  And I see an error message "Insufficient stock for [product]"
  And the cart is not cleared

Scenario: Empty cart
  Given I have no items in my cart
  When I navigate to checkout
  Then I see a message "Your cart is empty"
  And I cannot proceed

Scenario: Concurrent checkout
  Given two buyers attempt to purchase the last unit of a product
  When both submit checkout at the same time
  Then only one order succeeds
  And the other receives a stock error

Scenario: Transaction failure
  Given a database error occurs during checkout
  When I confirm the checkout
  Then the transaction is rolled back
  And I see a generic error message
  And the error is logged
```

---

## EP-04: Order Management

### US-11: View Order History

**As a** buyer, **I want** to view my order history **so that** I can track my purchases.

**Priority:** Must
**Status:** Done
**Estimate:** 3 SP
**Epic:** EP-04
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: View own orders
  Given I am an authenticated buyer
  When I navigate to the orders page
  Then I see a paginated list of my orders
  And each order shows ID, date, status, and total

Scenario: No orders
  Given I have no orders
  When I navigate to the orders page
  Then I see an empty state message "No orders yet"

Scenario: Cannot see other buyers' orders
  Given I am an authenticated buyer
  When I try to access another buyer's order
  Then I receive a 403 Forbidden response
```

---

### US-12: Seller View Orders

**As a** seller, **I want** to view orders for my products **so that** I can fulfill them.

**Priority:** Must
**Estimate:** 5 SP
**Epic:** EP-04
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: View orders containing own products
  Given I am an authenticated seller
  When I navigate to the seller orders dashboard
  Then I see orders that contain my products
  And each order shows buyer, products, quantity, and status

Scenario: Seller cannot see orders without their products
  Given I am an authenticated seller
  When I view the orders dashboard
  Then I do not see orders that do not contain my products
```

**References:** [SP-17](../Methodology/Spikes-and-PoC/SP-17-Order-Status-and-Seller-Visibility), [ADR-017: Order Status Transitions](../Architecture/ADR/ADR-017-Order-Status-Transitions)

---

### US-13: Update Order Status

**As a** seller, **I want** to update the order status **so that** buyers know the progress.

**Priority:** Must
**Estimate:** 3 SP
**Epic:** EP-04
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Update order status
  Given I am an authenticated seller viewing an order with my product
  When I change the status from "confirmed" to "shipped"
  Then the order status is updated
  And the buyer receives a notification

Scenario: Invalid status transition
  Given an order is in "delivered" status
  When I attempt to change it to "pending"
  Then I receive an error "Invalid status transition"
  And the status is not changed

Scenario: Update other seller's order
  Given I am an authenticated seller
  When I attempt to update an order that does not contain my products
  Then I receive a 403 Forbidden response
```

**References:** [SP-17](../Methodology/Spikes-and-PoC/SP-17-Order-Status-and-Seller-Visibility), [ADR-017: Order Status Transitions](../Architecture/ADR/ADR-017-Order-Status-Transitions), [ADR-014: Message Broker](../Architecture/ADR/ADR-014-Message-Broker)

---

## EP-05: Seller Management

### US-14: Apply as Seller

**As a** buyer, **I want** to apply to become a seller **so that** I can sell products.

**Priority:** Must
**Estimate:** 5 SP
**Epic:** EP-05
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Submit seller application
  Given I am an authenticated buyer with no pending application
  When I fill in the seller application form and submit
  Then a seller_application is created with status "pending"
  And I see a confirmation message

Scenario: Duplicate application
  Given I already have a pending seller application
  When I try to submit another one
  Then I see an error "You already have a pending application"

Scenario: Already a seller
  Given I already have the seller role
  When I navigate to the application page
  Then I see a message "You are already a seller"
```

---

### US-15: Approve or Reject Seller Application

**As an** admin, **I want** to approve or reject seller applications **so that** only legitimate sellers can sell.

**Priority:** Must
**Estimate:** 5 SP
**Epic:** EP-05
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Approve application
  Given I am an authenticated admin
  And there is a pending seller application
  When I approve the application
  Then the application status becomes "approved"
  And the applicant receives the seller role
  And a SellerApproved event is published
  And the applicant is notified

Scenario: Reject application
  Given I am an authenticated admin
  And there is a pending seller application
  When I reject the application
  Then the application status becomes "rejected"
  And the applicant is notified

Scenario: Non-admin access
  Given I am not an admin
  When I try to access the seller applications admin page
  Then I receive a 403 Forbidden response
```

---

### US-16: Create and Publish Product

**As a** seller, **I want** to create and publish a product **so that** buyers can see it.

**Priority:** Must
**Estimate:** 5 SP
**Epic:** EP-05
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Create draft product
  Given I am an authenticated seller
  When I fill in product details and save as draft
  Then a product is created with state "draft"
  And I see a confirmation message

Scenario: Publish product
  Given I have a draft product
  When I click "Publish"
  Then the product state becomes "published"
  And the product appears in the public catalog

Scenario: Validation errors
  Given I am creating a product
  When I submit with missing required fields or invalid price
  Then I see field-level validation errors
  And the product is not created
```

---

### US-17: Unpublish Product

**As a** seller, **I want** to unpublish a product **so that** it is no longer available.

**Priority:** Must
**Estimate:** 2 SP
**Epic:** EP-05
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Unpublish product
  Given I have a published product
  When I click "Unpublish"
  Then the product state becomes "unpublished"
  And the product no longer appears in the public catalog

Scenario: Unpublish other seller's product
  Given I am an authenticated seller
  When I attempt to unpublish a product that does not belong to me
  Then I receive a 403 Forbidden response
```

---

## EP-06: Administration and Reporting

### US-18: View Reports

**As an** admin, **I want** to view sales, user, and product reports **so that** I can monitor the marketplace.

**Priority:** Should
**Estimate:** 8 SP
**Epic:** EP-06
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: View sales report
  Given I am an authenticated admin
  When I navigate to the reports page
  Then I see sales statistics (total revenue, orders by period)

Scenario: View user report
  Given I am an authenticated admin
  When I view the user report
  Then I see counts of buyers, sellers, and pending applications

Scenario: View product report
  Given I am an authenticated admin
  When I view the product report
  Then I see counts of published, draft, and unpublished products
  And top-selling products
```

---

### US-19: Manage Categories

**As an** admin, **I want** to manage categories **so that** products are organized.

**Priority:** Should
**Estimate:** 3 SP
**Epic:** EP-06
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Create category
  Given I am an authenticated admin
  When I create a category with a name
  Then the category is created
  And it appears in the category list

Scenario: Update category
  Given a category exists
  When I update its name
  Then the category is updated

Scenario: Delete category
  Given a category exists with no products
  When I delete it
  Then the category is removed

Scenario: Delete category in use
  Given a category has products assigned
  When I try to delete it
  Then I see an error "Category in use"
```

---

## EP-07: Ratings and Communication

### US-20: Rate Product or Seller

**As a** buyer, **I want** to rate a product or seller after purchase **so that** I can share my experience.

**Priority:** Should
**Estimate:** 5 SP
**Epic:** EP-07
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Rate product after purchase
  Given I have a delivered order for a product
  When I submit a rating (1-5) with an optional comment
  Then the rating is stored
  And the product's average rating is updated

Scenario: Rate seller after purchase
  Given I have a delivered order from a seller
  When I submit a seller rating
  Then the rating is stored
  And the seller's average rating is updated

Scenario: Rate without purchase
  Given I have not purchased the product
  When I try to submit a rating
  Then I receive a 403 Forbidden response

Scenario: Duplicate rating
  Given I already rated the product
  When I try to submit another rating
  Then I receive a 409 Conflict response
```

---

### US-21: Contact Seller

**As a** buyer, **I want** to contact a seller about a product **so that** I can ask questions.

**Priority:** Should
**Estimate:** 5 SP
**Epic:** EP-07
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Start conversation
  Given I am an authenticated buyer on a product page
  When I click "Contact seller" and send a message
  Then a conversation is created (or reused if existing)
  And the message is stored
  And the seller receives a notification

Scenario: Reuse existing conversation
  Given a conversation already exists between me and the seller for the product
  When I send a new message
  Then the message is added to the existing conversation

Scenario: Empty message
  Given I am sending a message
  When I submit an empty message
  Then I see a validation error
```

---

### US-22: Reply to Buyer Messages

**As a** seller, **I want** to reply to buyer messages **so that** I can provide support.

**Priority:** Should
**Estimate:** 3 SP
**Epic:** EP-07
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Reply to message
  Given I am an authenticated seller with an existing conversation
  When I send a reply
  Then the message is stored
  And the buyer receives a notification

Scenario: View conversations list
  Given I am an authenticated seller
  When I navigate to my messages
  Then I see a list of conversations I am a participant in

Scenario: Access other conversation
  Given a conversation I am not a participant in
  When I try to access its messages
  Then I receive a 403 Forbidden response
```

---

## EP-08: Notifications

### US-23: Receive Notifications

**As a** user, **I want** to receive notifications for order updates and messages **so that** I stay informed.

**Priority:** Should
**Estimate:** 5 SP
**Epic:** EP-08
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Receive order notification
  Given I am a buyer with a delivered order
  When the seller updates the order status
  Then I receive a notification

Scenario: Receive message notification
  Given I am a seller
  When a buyer sends me a message
  Then I receive a notification

Scenario: View notifications
  Given I have notifications
  When I open the notifications panel
  Then I see a list of notifications with timestamps

Scenario: Mark as read
  Given I have unread notifications
  When I click on a notification
  Then it is marked as read

Scenario: Mark all as read
  Given I have multiple unread notifications
  When I click "Mark all as read"
  Then all notifications are marked as read
```

---

## EP-09: Security and Compliance

### US-24: Input Validation

**As a** security-conscious developer, **I want** input validation on all endpoints **so that** the API is protected against injection and malformed data.

**Priority:** Must
**Status:** Done
**Estimate:** 5 SP
**Epic:** EP-09
**Repository:** api

**Acceptance Criteria:**

```gherkin
Scenario: Valid input
  Given a request with valid input
  When it reaches the endpoint
  Then it is processed normally

Scenario: Invalid input
  Given a request with missing or invalid fields
  When it reaches the endpoint
  Then the request is rejected with 400
  And the response includes field-level errors

Scenario: SQL injection attempt
  Given a request with SQL injection in a field
  When it reaches the endpoint
  Then the input is escaped and treated as data
  And no SQL is executed from the input
```

---

### US-25: Row Level Security Policies

**As a** security-conscious developer, **I want** RLS policies on all tables **so that** data access is restricted by role and ownership.

**Priority:** Must
**Estimate:** 8 SP
**Epic:** EP-09
**Repository:** api

**Acceptance Criteria:**

```gherkin
Scenario: Buyer cannot see other buyers' orders
  Given I am an authenticated buyer
  When I query orders
  Then I only see my own orders

Scenario: Seller cannot see other sellers' products
  Given I am an authenticated seller
  When I query products
  Then I can see all published products
  But I can only modify my own products

Scenario: Admin can see all
  Given I am an authenticated admin
  When I query any table
  Then I can see all rows

Scenario: Unauthenticated access denied
  Given I am not authenticated
  When I try to query protected tables
  Then I receive no rows or an auth error
```

---

### US-26: Rate Limiting and Secure Headers

**As a** security-conscious developer, **I want** rate limiting and secure headers **so that** the API is hardened.

**Priority:** Must
**Estimate:** 3 SP
**Epic:** EP-09
**Repository:** api

**Acceptance Criteria:**

```gherkin
Scenario: Rate limit exceeded
  Given I make more than 100 requests per minute from the same IP to a public endpoint
  When I make another request
  Then I receive 429 Too Many Requests
  And the response includes X-RateLimit headers

Scenario: Security headers present
  Given any response from the API
  Then it includes Helmet security headers (CSP, HSTS, X-Frame-Options, etc.)
```

---

## EP-10: Performance and Availability

### US-27: Performance Tests

**As a** developer, **I want** to run performance tests with k6 **so that** I can identify bottlenecks before release.

**Priority:** Should
**Estimate:** 5 SP
**Epic:** EP-10
**Repository:** api

**Acceptance Criteria:**

```gherkin
Scenario: Run load test
  Given the API is running in staging
  When I run the k6 load test script
  Then I receive a report with response times, throughput, and error rate

Scenario: Identify bottleneck
  Given the load test results
  When the p95 response time exceeds 500ms
  Then the test is marked as failed
  And the bottleneck is investigated

Scenario: Performance baseline
  Given a fresh deployment
  When performance tests pass
  Then the baseline is documented in the Wiki
```

---

## EP-11: Responsive Frontend

### US-28: Responsive Design

**As a** buyer, **I want** the frontend to be responsive **so that** I can use it on any device.

**Priority:** Must
**Estimate:** 8 SP
**Epic:** EP-11
**Repository:** client

**Acceptance Criteria:**

```gherkin
Scenario: Desktop view
  Given I open the frontend on a desktop (1920x1080)
  Then the layout uses the full width appropriately
  And all elements are visible

Scenario: Tablet view
  Given I open the frontend on a tablet (768x1024)
  Then the layout adapts (grid or stacked)
  And all elements are usable

Scenario: Mobile view
  Given I open the frontend on a mobile device (375x667)
  Then the layout stacks vertically
  And the navigation is a hamburger menu
  And all elements are reachable

Scenario: Touch interactions
  Given I am on a touch device
  When I tap buttons and links
  Then they respond appropriately
```

---

## EP-12: Infrastructure and DevOps

### US-29: CI/CD Pipeline

**As a** developer, **I want** a CI/CD pipeline that runs lint, tests, and build **so that** merges are safe.

**Priority:** Must
**Status:** Done
**Estimate:** 5 SP
**Epic:** EP-12
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Pipeline runs on merge request
  Given I open a merge request
  When the pipeline runs
  Then linting, unit tests, integration tests, and build execute
  And the MR is blocked if any stage fails

Scenario: Successful pipeline
  Given all stages pass
  Then the merge request can be merged

Scenario: Failed pipeline
  Given a stage fails
  Then the merge request is blocked
  And the failure is visible in the MR
```

---

### US-30: Automated Migrations

**As a** developer, **I want** automated database migrations **so that** schema changes are applied consistently.

**Priority:** Must
**Status:** Done
**Estimate:** 3 SP
**Epic:** EP-12
**Repository:** api

**Acceptance Criteria:**

```gherkin
Scenario: Migration runs on deployment
  Given a new migration is committed
  When the deployment runs
  Then the migration is applied to the database

Scenario: Rollback
  Given a migration causes issues
  When I run the rollback command
  Then the migration is reverted

Scenario: Seeders run in staging
  Given the staging database is empty
  When seeders run
  Then roles, categories, and admin user are created
```

---

## EP-13: Documentation and API Contract

### US-31: OpenAPI Specification

**As a** developer, **I want** an OpenAPI specification **so that** the API is documented and testable.

**Priority:** Must
**Status:** Done
**Estimate:** 5 SP
**Epic:** EP-13
**Repository:** api

**Acceptance Criteria:**

```gherkin
Scenario: OpenAPI file exists
  Given the API repository
  Then there is an openapi.yaml file with all endpoints, schemas, and examples

Scenario: Spec is valid
  When I validate the OpenAPI file with a validator
  Then it is valid with no errors

Scenario: Spec is complete
  Then every endpoint has a description, parameters, and response schemas
```

---

### US-32: Swagger UI

**As a** developer, **I want** Swagger UI available in development **so that** I can explore the API.

**Priority:** Must
**Estimate:** 2 SP
**Epic:** EP-13
**Repository:** api

**Acceptance Criteria:**

```gherkin
Scenario: Access Swagger UI
  Given the API is running in development
  When I navigate to /api-docs
  Then I see the Swagger UI with all endpoints

Scenario: Try endpoint
  Given I am in Swagger UI
  When I authorize with a JWT and try an endpoint
  Then the request is sent and the response is displayed
```

---

## EP-14: Testing and Quality

### US-33: Unit Tests

**As a** developer, **I want** unit tests for all use cases **so that** regressions are caught early.

**Priority:** Must
**Estimate:** 8 SP
**Epic:** EP-14
**Repository:** api, client

**Acceptance Criteria:**

```gherkin
Scenario: Unit tests run locally
  Given the codebase
  When I run npm test
  Then all unit tests execute and pass

Scenario: Unit tests run in CI
  Given a merge request
  When the pipeline runs
  Then unit tests execute and block merge on failure

Scenario: Coverage target
  Given backend unit tests
  Then coverage is at least 80%
  Given frontend unit tests
  Then coverage is at least 70%
```

---

### US-34: Integration Tests

**As a** developer, **I want** integration tests with Testcontainers **so that** database and messaging interactions are verified.

**Priority:** Must
**Estimate:** 8 SP
**Epic:** EP-14
**Repository:** api

**Acceptance Criteria:**

```gherkin
Scenario: Integration tests run with real PostgreSQL
  Given Testcontainers is configured
  When I run integration tests
  Then a PostgreSQL container is started
  And tests run against the real database

Scenario: Integration tests run with real RabbitMQ
  Given Testcontainers is configured
  When I run integration tests
  Then a RabbitMQ container is started
  And tests publish and consume messages

Scenario: Integration tests in CI
  Given a merge request
  When the pipeline runs
  Then integration tests execute with Testcontainers
```

---

### US-36: Containerize api + client for DevOps Lab Week 2

**As a** developer of Qatu Marketplace, **I want** the full stack (api, client, database, broker) to be containerized with multi-stage Dockerfiles, a dev/prod compose topology, and GHCR-published images, **so that** the team has reproducible builds, prod parity, secure-by-default configuration, and satisfies the DevOps Lab Week 2 requirements.

**Priority:** Must
**Status:** To Do
**Estimate:** 8 SP
**Epic:** EP-12
**Repository:** api, client
**Issue:** [#37](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api/-/work_items/37)

**Acceptance Criteria:**

```gherkin
Scenario: Dev environment is reproducible
  Given a fresh clone of `api` and `client`
  When the developer runs `cp .env.example .env` in both repos and `docker compose -f docker-compose.yml -f docker-compose.dev.yml up`
  Then all containers (api, client, postgres, rabbitmq) start healthy
  And the api is reachable at http://localhost:3000/v1
  And the client is reachable at http://localhost:5173
  And postgres is reachable only via pgAdmin at http://localhost:8080
  And rabbitmq management is reachable only at http://localhost:15672

Scenario: Prod environment serves the SPA via nginx
  Given the built multi-stage images
  When the operator runs `docker compose -f docker-compose.yml -f docker-compose.prod.yml up`
  Then nginx serves the SPA on port 80
  And nginx proxies `/v1/` to `api:3000`
  And postgres and rabbitmq are NOT reachable from the host (only `expose`)
  And migrations run automatically before the api accepts traffic

Scenario: Images are small and secure
  Given the built images
  When I run `docker images`
  Then the api image is under 200 MB
  And the client image is under 40 MB
  And neither image contains build tools (TypeScript compiler, dev dependencies)
  And both containers run as non-root users
  And both containers have `security_opt: no-new-privileges` and `cap_drop: ALL`

Scenario: Configuration is externalized
  Given the running containers
  When I grep for hardcoded ports, hosts, or secrets in Dockerfiles, compose files, and source
  Then no hardcoded values are found
  And every configuration value comes from `.env` with a sensible default (`${VAR:-default}`)
  And a `.env.example` exists in both repos documenting every variable

Scenario: Images are published to GHCR
  Given the `publish-image.yml` workflow in both repos
  When a `v*` tag is pushed
  Then the workflow builds and pushes `ghcr.io/jalau-capstones/qatu-api:<tag>` and `ghcr.io/jalau-capstones/qatu-client:<tag>`
  And the same images are also tagged `:latest`
  And `docker pull ghcr.io/jalau-capstones/qatu-api:latest` works
```

**Technical Notes:**
- Design decisions: [SP-16](../../Methodology/Spikes-and-PoC/SP-16-Containerization) and [ADR-016](../../Architecture/ADR/ADR-016-Containerization).
- Deadline: 2026-11-08, 23:59 UTC-4.
- Runtime images: `node:22-alpine` (api), `nginx:1.27-alpine` (client).
- Migrations automated via `api/docker/entrypoint.sh`.
- Full deliverables and best-practice checklist: [issue #37](https://gitlab.com/jala-university1/cohort-5/ES.CSSD-245.GA.T2.26.M2/SD/group-b/grupo-2/api/-/work_items/37).

**Definition of Done:**
- Code reviewed and merged.
- Both Dockerfiles build.
- Dev and prod compose topologies verified end-to-end.
- Migrations run on api startup against an empty DB.
- GHCR workflow produces both images.
- `api/.docs/CONTAINERIZATION.md` and `client/.docs/CONTAINERIZATION.md` exist.

---

## Summary

| Epic | Stories | Total SP |
|------|---------|----------|
| EP-01: Authentication and User Management | 5 | 18 |
| EP-02: Product Catalog and Search | 3 | 11 |
| EP-03: Shopping Cart and Checkout | 3 | 13 |
| EP-04: Order Management | 3 | 11 |
| EP-05: Seller Management | 4 | 17 |
| EP-06: Administration and Reporting | 2 | 11 |
| EP-07: Ratings and Communication | 3 | 13 |
| EP-08: Notifications | 1 | 5 |
| EP-09: Security and Compliance | 3 | 16 |
| EP-10: Performance and Availability | 1 | 5 |
| EP-11: Responsive Frontend | 1 | 8 |
| EP-12: Infrastructure and DevOps | 3 | 16 |
| EP-13: Documentation and API Contract | 2 | 7 |
| EP-14: Testing and Quality | 2 | 16 |
| **Total** | **36** | **167** |

*Note: Total story points will be refined during Sprint Planning. Some stories may be split further if they exceed 8 SP.*

## References
- Artifacts/Product-Backlog
- Project/Use-Cases
- Project/High-Level-Requirements
- Project/Definition-of-Ready
- Project/Definition-of-Done