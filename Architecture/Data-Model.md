---
title: Data-Model
---
---
title: Data-Model
---
# Data Model

> **ID Format:** All tables use `uuid` primary keys with `gen_random_uuid()` (ADR-009). Foreign keys to `auth.users(id)` are `uuid`. RLS policies use `(select auth.uid())` for performance. See ADR-009 for details and the migration path to UUID v7.
>
> **Image Storage:** Product images and user avatars are stored in Supabase Storage (ADR-010). The database stores paths (`profiles.avatar_path`, `products.primary_image_path`, `product_images.path`), not full URLs. URLs are constructed on demand using the Supabase public URL pattern or image transformation parameters.

## Overview

The Qatu Marketplace data model is implemented in PostgreSQL 17 (Supabase-managed). It uses a relational schema with JSONB columns for semi-structured data. Authentication data is managed by Supabase Auth in the `auth.users` table. Application-specific user data is stored in a `profiles` table that references `auth.users`.

All tables have Row Level Security (RLS) enabled. Policies are defined in migrations and enforce authorization rules at the database level.

## Design Conventions

These conventions apply to all tables unless explicitly stated otherwise.

| Convention | Rule |
|------------|------|
| **Primary keys** | `id uuid primary key default gen_random_uuid()` |
| **Foreign keys** | `{entity}_id uuid references {table}(id)` with explicit `on delete` behavior |
| **Timestamps** | `created_at timestamptz not null default now()` and `updated_at timestamptz not null default now()` |
| **`updated_at` maintenance** | Managed by trigger `handle_updated_at` (see Triggers section) |
| **Naming** | Tables plural, snake_case (`seller_applications`). Columns singular, snake_case. |
| **Soft delete** | Applied selectively (`products.deleted_at`, `messages.deleted_at`). Not applied universally to avoid complexity. |
| **Money** | `numeric(12, 2)` with `CHECK (value >= 0)`. Currency stored separately (`currency text default 'USD'`). |
| **Enumerations** | Modeled as `text` with `CHECK (col in (...))`. Chosen over PostgreSQL `enum` types for easier evolution. |
| **JSONB** | Used only for genuinely semi-structured data (`products.attributes`, `notifications.payload`, `audit_logs.changes`). |
| **Indexes** | All foreign keys indexed. Common query patterns have composite or partial indexes. GIN indexes for JSONB and full-text search. |
| **RLS** | Enabled on all application tables. Policies use `(select auth.uid())` for performance. |
| **Trigger functions** | Defined in `public` schema with `security definer` where needed. |

## Enumerations Reference

| Enum | Values | Used In |
|------|--------|---------|
| Product state | `draft`, `published`, `unpublished`, `archived` | `products.state` |
| Order status | `pending`, `confirmed`, `shipped`, `delivered`, `cancelled`, `refunded` | `orders.status` |
| Payment status | `pending`, `processing`, `completed`, `failed`, `refunded` | `payments.status` |
| Payment method | `simulated`, `stripe`, `paypal`, `cash_on_delivery` | `payments.method` |
| Seller application status | `pending`, `approved`, `rejected`, `withdrawn` | `seller_applications.status` |
| Role name | `buyer`, `seller`, `admin` | `roles.name` |
| Notification type | `order_placed`, `order_status_changed`, `message_received`, `seller_approved`, `seller_rejected`, `rating_received` | `notifications.type` |

## Entity-Relationship Overview

- A `profile` belongs to one `auth.users` record (1:1).
- A `profile` can have many `user_roles`. A `role` can be assigned to many `profiles` through `user_roles`.
- A `profile` (as seller) can have many `products`.
- A `profile` (as buyer) can have many `orders`.
- A `profile` can submit many `seller_applications`.
- A `seller_application` is reviewed by one `profile` (admin).
- A `product` belongs to one `category` and one `profile` (seller). A `category` can have many `products` and can have a parent `category`.
- A `product` can have many `product_images`.
- An `order` belongs to one `profile` (buyer). An `order` has many `order_items`. An `order` has one `payment`.
- An `order_item` references one `product` and one `order`.
- A `rating` belongs to one `profile` (buyer), references one `order`, and references one `product` and/or one `seller`.
- A `conversation` involves one buyer and one seller, and may reference a `product`. A `conversation` has many `messages`.
- A `message` belongs to one `profile` (sender) and one `conversation`.
- A `notification` belongs to one `profile`.
- A `cart_item` belongs to one `profile` and references one `product`.
- An `audit_log` records an action by one `profile` on any entity.

## Tables

### `auth.users`

Managed by Supabase Auth. Not modified directly by the application. Referenced by `profiles.id`.

### `profiles`

Stores application-specific user data. One row per authenticated user, created automatically on signup via trigger.

```sql
create table public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  username text not null unique,
  full_name text,
  email text,
  avatar_path text,
  bio text,
  locale text not null default 'en',
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  constraint profiles_username_format check (username ~ '^[a-zA-Z0-9_]{3,30}$'),
  constraint profiles_bio_length check (char_length(bio) <= 500)
);

create unique index idx_profiles_username on public.profiles (lower(username));
create index idx_profiles_email on public.profiles (lower(email));
```

### `roles`

Lookup table for roles. Seeded with `buyer`, `seller`, `admin`.

```sql
create table public.roles (
  id smallint primary key generated always as identity,
  name text not null unique,
  description text,
  created_at timestamptz not null default now(),
  constraint roles_name_check check (name in ('buyer', 'seller', 'admin'))
);
```

### `user_roles`

Join table between `profiles` and `roles`.

```sql
create table public.user_roles (
  profile_id uuid not null references public.profiles(id) on delete cascade,
  role_id smallint not null references public.roles(id) on delete cascade,
  assigned_at timestamptz not null default now(),
  assigned_by uuid references public.profiles(id) on delete set null,
  primary key (profile_id, role_id)
);

create index idx_user_roles_role_id on public.user_roles (role_id);
```

### `seller_applications`

Stores seller applications submitted by buyers.

```sql
create table public.seller_applications (
  id uuid primary key default gen_random_uuid(),
  profile_id uuid not null references public.profiles(id) on delete cascade,
  business_name text not null,
  business_description text not null,
  contact_phone text,
  contact_email text,
  status text not null default 'pending'
    check (status in ('pending', 'approved', 'rejected', 'withdrawn')),
  reviewed_by uuid references public.profiles(id) on delete set null,
  reviewed_at timestamptz,
  rejection_reason text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  constraint seller_applications_business_name_length check (char_length(business_name) between 2 and 120),
  constraint seller_applications_description_length check (char_length(business_description) between 20 and 2000)
);

create index idx_seller_applications_profile_id on public.seller_applications (profile_id);
create index idx_seller_applications_status on public.seller_applications (status) where status = 'pending';
```

### `categories`

Product categories. Supports one level of nesting via `parent_id`.

```sql
create table public.categories (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  slug text not null unique,
  description text,
  parent_id uuid references public.categories(id) on delete set null,
  position integer not null default 0,
  is_active boolean not null default true,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  constraint categories_name_length check (char_length(name) between 2 and 80),
  constraint categories_slug_format check (slug ~ '^[a-z0-9]+(?:-[a-z0-9]+)*$')
);

create index idx_categories_parent_id on public.categories (parent_id);
create index idx_categories_active on public.categories (is_active) where is_active = true;
```

### `products`

Products offered by sellers. `state` controls visibility. `deleted_at` supports soft delete.

```sql
create table public.products (
  id uuid primary key default gen_random_uuid(),
  seller_id uuid not null references public.profiles(id) on delete cascade,
  category_id uuid references public.categories(id) on delete set null,
  name text not null,
  slug text not null,
  description text,
  price numeric(12, 2) not null check (price >= 0),
  currency text not null default 'USD',
  stock integer not null default 0 check (stock >= 0),
  attributes jsonb not null default '{}'::jsonb,
  primary_image_path text,
  state text not null default 'draft'
    check (state in ('draft', 'published', 'unpublished', 'archived')),
  average_rating numeric(3, 2) not null default 0 check (average_rating between 0 and 5),
  ratings_count integer not null default 0 check (ratings_count >= 0),
  published_at timestamptz,
  deleted_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  search_vector tsvector generated always as (
    setweight(to_tsvector('simple', coalesce(name, '')), 'A') ||
    setweight(to_tsvector('simple', coalesce(description, '')), 'B')
  ) stored,
  constraint products_name_length check (char_length(name) between 3 and 200),
  constraint products_slug_format check (slug ~ '^[a-z0-9]+(?:-[a-z0-9]+)*$'),
  constraint products_currency_check check (currency in ('USD', 'EUR', 'BOB', 'PEN', 'ARS', 'COP', 'MXN', 'BRL')),
  constraint products_published_state check (
    (state = 'published' and published_at is not null) or state <> 'published'
  ),
  unique (seller_id, slug)
);

create index idx_products_seller_id on public.products (seller_id);
create index idx_products_category_id on public.products (category_id);
create index idx_products_state on public.products (state) where deleted_at is null;
create index idx_products_attributes on public.products using gin (attributes);
create index idx_products_search on public.products using gin (search_vector);
create index idx_products_price on public.products (price) where state = 'published' and deleted_at is null;
create index idx_products_created_at on public.products (created_at desc) where state = 'published' and deleted_at is null;
```

### `product_images`

Additional images for a product. The primary image path is stored in `products.primary_image_path`.

```sql
create table public.product_images (
  id uuid primary key default gen_random_uuid(),
  product_id uuid not null references public.products(id) on delete cascade,
  path text not null,
  alt_text text,
  position integer not null default 0,
  created_at timestamptz not null default now(),
  constraint product_images_alt_text_length check (char_length(alt_text) <= 200)
);

create index idx_product_images_product_id on public.product_images (product_id, position);
```

### `orders`

Orders placed by buyers. `order_number` is a human-readable reference.

```sql
create sequence public.order_number_seq start with 100000;

create table public.orders (
  id uuid primary key default gen_random_uuid(),
  order_number text not null unique default 'ORD-' || lpad(nextval('public.order_number_seq')::text, 8, '0'),
  buyer_id uuid not null references public.profiles(id) on delete restrict,
  status text not null default 'pending'
    check (status in ('pending', 'confirmed', 'shipped', 'delivered', 'cancelled', 'refunded')),
  currency text not null default 'USD',
  subtotal numeric(12, 2) not null default 0 check (subtotal >= 0),
  shipping_cost numeric(12, 2) not null default 0 check (shipping_cost >= 0),
  tax numeric(12, 2) not null default 0 check (tax >= 0),
  total numeric(12, 2) not null default 0 check (total >= 0),
  shipping_address jsonb,
  notes text,
  cancellation_reason text,
  confirmed_at timestamptz,
  shipped_at timestamptz,
  delivered_at timestamptz,
  cancelled_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  constraint orders_currency_check check (currency in ('USD', 'EUR', 'BOB', 'PEN', 'ARS', 'COP', 'MXN', 'BRL')),
  constraint orders_total_consistency check (total = subtotal + shipping_cost + tax)
);

create index idx_orders_buyer_id on public.orders (buyer_id);
create index idx_orders_status on public.orders (status);
create index idx_orders_created_at on public.orders (created_at desc);
create index idx_orders_number on public.orders (order_number);
```

### `order_items`

Line items for each order. Snapshots product name and price at order time.

```sql
create table public.order_items (
  id uuid primary key default gen_random_uuid(),
  order_id uuid not null references public.orders(id) on delete cascade,
  product_id uuid references public.products(id) on delete set null,
  product_name text not null,
  product_image_path text,
  quantity integer not null check (quantity > 0),
  unit_price numeric(12, 2) not null check (unit_price >= 0),
  subtotal numeric(12, 2) generated always as (quantity * unit_price) stored,
  created_at timestamptz not null default now()
);

create index idx_order_items_order_id on public.order_items (order_id);
create index idx_order_items_product_id on public.order_items (product_id);
```

### `payments`

One payment per order. `provider_payment_id` stores the external provider's reference.

```sql
create table public.payments (
  id uuid primary key default gen_random_uuid(),
  order_id uuid not null unique references public.orders(id) on delete cascade,
  amount numeric(12, 2) not null check (amount >= 0),
  currency text not null default 'USD',
  method text not null
    check (method in ('simulated', 'stripe', 'paypal', 'cash_on_delivery')),
  provider text,
  provider_payment_id text,
  status text not null default 'pending'
    check (status in ('pending', 'processing', 'completed', 'failed', 'refunded')),
  metadata jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create index idx_payments_order_id on public.payments (order_id);
create index idx_payments_status on public.payments (status);
```

### `ratings`

Buyer ratings for products and/or sellers. A rating requires a delivered order.

```sql
create table public.ratings (
  id uuid primary key default gen_random_uuid(),
  buyer_id uuid not null references public.profiles(id) on delete cascade,
  order_id uuid not null references public.orders(id) on delete cascade,
  product_id uuid references public.products(id) on delete cascade,
  seller_id uuid references public.profiles(id) on delete cascade,
  rating smallint not null check (rating between 1 and 5),
  title text,
  comment text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  constraint ratings_target_check check (product_id is not null or seller_id is not null),
  constraint ratings_title_length check (title is null or char_length(title) <= 120),
  constraint ratings_comment_length check (comment is null or char_length(comment) <= 2000)
);

create unique index idx_ratings_unique_product on public.ratings (buyer_id, product_id) where product_id is not null;
create unique index idx_ratings_unique_seller on public.ratings (buyer_id, seller_id) where seller_id is not null;
create index idx_ratings_product_id on public.ratings (product_id);
create index idx_ratings_seller_id on public.ratings (seller_id);
create index idx_ratings_buyer_id on public.ratings (buyer_id);
```

### `conversations`

Conversations between a buyer and a seller about a product. Unique per (buyer, seller, product).

```sql
create table public.conversations (
  id uuid primary key default gen_random_uuid(),
  buyer_id uuid not null references public.profiles(id) on delete cascade,
  seller_id uuid not null references public.profiles(id) on delete cascade,
  product_id uuid references public.products(id) on delete set null,
  last_message_at timestamptz not null default now(),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  constraint conversations_distinct_participants check (buyer_id <> seller_id)
);

create unique index idx_conversations_unique on public.conversations (buyer_id, seller_id, coalesce(product_id, '00000000-0000-0000-0000-000000000000'::uuid));
create index idx_conversations_buyer_id on public.conversations (buyer_id, last_message_at desc);
create index idx_conversations_seller_id on public.conversations (seller_id, last_message_at desc);
```

### `messages`

Individual messages within a conversation. Soft delete supported via `deleted_at`.

```sql
create table public.messages (
  id uuid primary key default gen_random_uuid(),
  conversation_id uuid not null references public.conversations(id) on delete cascade,
  sender_id uuid not null references public.profiles(id) on delete cascade,
  content text not null,
  read_at timestamptz,
  edited_at timestamptz,
  deleted_at timestamptz,
  created_at timestamptz not null default now(),
  constraint messages_content_length check (char_length(content) between 1 and 5000)
);

create index idx_messages_conversation_id on public.messages (conversation_id, created_at);
create index idx_messages_unread on public.messages (conversation_id, sender_id) where read_at is null and deleted_at is null;
```

### `notifications`

In-app notifications for users. `payload` contains event-specific metadata.

```sql
create table public.notifications (
  id uuid primary key default gen_random_uuid(),
  profile_id uuid not null references public.profiles(id) on delete cascade,
  type text not null check (type in (
    'order_placed', 'order_status_changed', 'message_received',
    'seller_approved', 'seller_rejected', 'rating_received'
  )),
  title text not null,
  body text,
  action_url text,
  payload jsonb not null default '{}'::jsonb,
  read_at timestamptz,
  created_at timestamptz not null default now()
);

create index idx_notifications_profile_id on public.notifications (profile_id, created_at desc);
create index idx_notifications_unread on public.notifications (profile_id) where read_at is null;
```

### `cart_items`

Shopping cart items for authenticated buyers. Unique per (profile, product).

```sql
create table public.cart_items (
  id uuid primary key default gen_random_uuid(),
  profile_id uuid not null references public.profiles(id) on delete cascade,
  product_id uuid not null references public.products(id) on delete cascade,
  quantity integer not null check (quantity > 0 and quantity <= 1000),
  saved_for_later boolean not null default false,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  unique (profile_id, product_id)
);

create index idx_cart_items_profile_id on public.cart_items (profile_id) where saved_for_later = false;
```

### `audit_logs`

Records sensitive operations for compliance and investigation. Write-only from the application.

```sql
create table public.audit_logs (
  id bigint primary key generated always as identity,
  actor_id uuid references public.profiles(id) on delete set null,
  action text not null,
  entity_type text not null,
  entity_id uuid,
  changes jsonb not null default '{}'::jsonb,
  ip_address inet,
  user_agent text,
  created_at timestamptz not null default now()
);

create index idx_audit_logs_actor_id on public.audit_logs (actor_id, created_at desc);
create index idx_audit_logs_entity on public.audit_logs (entity_type, entity_id, created_at desc);
create index idx_audit_logs_action on public.audit_logs (action, created_at desc);
```

## Triggers and Functions

### `handle_updated_at`

Sets `updated_at` on every update for tables that have that column.

```sql
create or replace function public.handle_updated_at()
returns trigger
language plpgsql
as $$
begin
  new.updated_at := now();
  return new;
end;
$$;

do $$
declare
  t text;
begin
  foreach t in array array[
    'profiles', 'seller_applications', 'categories', 'products',
    'orders', 'payments', 'ratings', 'conversations', 'cart_items'
  ]
  loop
    execute format(
      'create trigger set_updated_at before update on public.%I
       for each row execute function public.handle_updated_at();', t
    );
  end loop;
end;
$$;
```

### `handle_new_user`

Creates a `profiles` row and assigns the `buyer` role after a new user signs up via Supabase Auth.

> **Note:** The `handle_new_user` trigger was updated in Sprint 4 to support OAuth signups. It sanitizes the email prefix (removing dots, plus signs, etc.) and truncates it to ensure the generated username always fits the `^[a-zA-Z0-9_]{3,30}$` constraint.

```sql
create or replace function public.handle_new_user()
returns trigger
language plpgsql
security definer
set search_path = public
as $$
declare
  username_source text;
  base_username text;
  candidate_username text;
  suffix integer := 0;
  buyer_role_id smallint;
begin
  username_source := coalesce(
    nullif(new.raw_user_meta_data->>'username', ''),
    split_part(coalesce(new.email, ''), '@', 1)
  );
  base_username := regexp_replace(username_source, '[^a-zA-Z0-9_]', '', 'g');

  if length(base_username) < 3 then
    base_username := 'user_' || substring(replace(new.id::text, '-', '') from 1 for 10);
  end if;

  base_username := left(base_username, 20);
  candidate_username := base_username;

  while exists (select 1 from public.profiles where lower(username) = lower(candidate_username)) loop
    suffix := suffix + 1;
    candidate_username := left(base_username, 20 - length(suffix::text) - 1) || '_' || suffix::text;
  end loop;

  insert into public.profiles (id, username, full_name, email, avatar_path)
  values (
    new.id,
    candidate_username,
    new.raw_user_meta_data->>'full_name',
    new.email,
    new.raw_user_meta_data->>'avatar_path'
  );

  select id into buyer_role_id from public.roles where name = 'buyer';
  if buyer_role_id is not null then
    insert into public.user_roles (profile_id, role_id) values (new.id, buyer_role_id);
  end if;

  return new;
end;
$$;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function public.handle_new_user();
```

### `handle_new_message`

Updates `conversations.last_message_at` when a message is inserted.

```sql
create or replace function public.handle_new_message()
returns trigger
language plpgsql
as $$
begin
  update public.conversations
  set last_message_at = new.created_at
  where id = new.conversation_id;
  return new;
end;
$$;

create trigger on_message_created
  after insert on public.messages
  for each row execute function public.handle_new_message();
```

### `handle_product_rating`

Recomputes `products.average_rating` and `ratings_count` on ratings changes.

```sql
create or replace function public.handle_product_rating()
returns trigger
language plpgsql
as $$
declare
  target_product uuid;
begin
  target_product := coalesce(new.product_id, old.product_id);
  if target_product is not null then
    update public.products
    set average_rating = coalesce((select round(avg(rating)::numeric, 2) from public.ratings where product_id = target_product), 0),
        ratings_count = (select count(*) from public.ratings where product_id = target_product)
    where id = target_product;
  end if;
  return coalesce(new, old);
end;
$$;

create trigger on_rating_change
  after insert or update or delete on public.ratings
  for each row execute function public.handle_product_rating();
```

### `handle_product_published_at`

Sets `published_at` when a product transitions to `published` state.

```sql
create or replace function public.handle_product_published_at()
returns trigger
language plpgsql
as $$
begin
  if new.state = 'published' and (old.state is distinct from 'published' or new.published_at is null) then
    new.published_at := coalesce(new.published_at, now());
  end if;
  return new;
end;
$$;

create trigger set_product_published_at
  before insert or update on public.products
  for each row execute function public.handle_product_published_at();
```

## Indexes Summary

All foreign keys are indexed. Additional indexes exist for common query patterns and filtered use cases (partial indexes). The key performance indexes are:

- `products.search_vector` (GIN) for full-text search.
- `products.attributes` (GIN) for JSONB queries.
- `products (state)` partial where `deleted_at is null` for catalog queries.
- `products (price)` partial where `state = 'published'` for price range filtering.
- `orders (buyer_id)` and `orders (status)` for order dashboards.
- `messages (conversation_id, created_at)` for conversation retrieval.
- `notifications (profile_id, created_at desc)` for the notifications panel.
- `notifications (profile_id) where read_at is null` for unread badge counts.
- `cart_items (profile_id) where saved_for_later = false` for the active cart.

## Row Level Security Policies

RLS is enabled on every application table. Policies use `(select auth.uid())` to cache the result per query. Policies are declared with `to authenticated` unless public access is intended.

### `profiles`

```sql
alter table public.profiles enable row level security;

-- Public can view profiles (marketplace requires seller names, avatars, ratings)
create policy "Profiles are publicly readable"
on public.profiles for select
using (true);

-- Users can update their own profile
create policy "Users can update own profile"
on public.profiles for update
to authenticated
using ((select auth.uid()) = id)
with check ((select auth.uid()) = id);

-- Users cannot insert or delete directly; handled by trigger and cascade from auth.users
```

### `roles`

```sql
alter table public.roles enable row level security;

-- Authenticated users can read roles
create policy "Roles are readable by authenticated users"
on public.roles for select
to authenticated
using (true);

-- Only admins can modify roles
create policy "Admins can manage roles"
on public.roles for all
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
)
with check (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);
```

### `user_roles`

```sql
alter table public.user_roles enable row level security;

-- Users can read their own roles
create policy "Users can read own roles"
on public.user_roles for select
to authenticated
using (profile_id = (select auth.uid()));

-- Admins can read all roles
create policy "Admins can read all user_roles"
on public.user_roles for select
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);

-- Admins can manage user_roles
create policy "Admins can manage user_roles"
on public.user_roles for all
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
)
with check (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);
```

### `seller_applications`

```sql
alter table public.seller_applications enable row level security;

-- Users can view their own applications
create policy "Users can view own seller applications"
on public.seller_applications for select
to authenticated
using (profile_id = (select auth.uid()));

-- Admins can view all applications
create policy "Admins can view all seller applications"
on public.seller_applications for select
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);

-- Authenticated users can submit an application for themselves
create policy "Users can submit own seller application"
on public.seller_applications for insert
to authenticated
with check (profile_id = (select auth.uid()) and status = 'pending');

-- Users can withdraw their own pending application
create policy "Users can withdraw own pending application"
on public.seller_applications for update
to authenticated
using (profile_id = (select auth.uid()) and status = 'pending')
with check (profile_id = (select auth.uid()) and status in ('pending', 'withdrawn'));

-- Admins can update applications (approve/reject)
create policy "Admins can update seller applications"
on public.seller_applications for update
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
)
with check (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);
```

### `categories`

```sql
alter table public.categories enable row level security;

create policy "Categories are publicly readable"
on public.categories for select
using (true);

create policy "Admins can manage categories"
on public.categories for all
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
)
with check (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);
```

### `products`

```sql
alter table public.products enable row level security;

-- Anyone can view published, non-deleted products
create policy "Published products are publicly readable"
on public.products for select
using (state = 'published' and deleted_at is null);

-- Sellers can view their own products regardless of state
create policy "Sellers can view own products"
on public.products for select
to authenticated
using (seller_id = (select auth.uid()));

-- Admins can view all products
create policy "Admins can view all products"
on public.products for select
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);

-- Sellers can create products
create policy "Sellers can create products"
on public.products for insert
to authenticated
with check (
  seller_id = (select auth.uid())
  and exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'seller'
  )
);

-- Sellers can update their own products
create policy "Sellers can update own products"
on public.products for update
to authenticated
using (seller_id = (select auth.uid()))
with check (seller_id = (select auth.uid()));

-- Sellers can soft-delete their own products
create policy "Sellers can soft-delete own products"
on public.products for update
to authenticated
using (seller_id = (select auth.uid()))
with check (seller_id = (select auth.uid()));

-- Hard delete only by admins
create policy "Admins can delete products"
on public.products for delete
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);
```

### `product_images`

```sql
alter table public.product_images enable row level security;

create policy "Product images of published products are publicly readable"
on public.product_images for select
using (
  exists (
    select 1 from public.products p
    where p.id = product_id and p.state = 'published' and p.deleted_at is null
  )
);

create policy "Sellers can view own product images"
on public.product_images for select
to authenticated
using (
  exists (
    select 1 from public.products p
    where p.id = product_id and p.seller_id = (select auth.uid())
  )
);

create policy "Sellers can manage own product images"
on public.product_images for all
to authenticated
using (
  exists (
    select 1 from public.products p
    where p.id = product_id and p.seller_id = (select auth.uid())
  )
)
with check (
  exists (
    select 1 from public.products p
    where p.id = product_id and p.seller_id = (select auth.uid())
  )
);
```

### `orders`

```sql
alter table public.orders enable row level security;

-- Buyers can view their own orders
create policy "Buyers can view own orders"
on public.orders for select
to authenticated
using (buyer_id = (select auth.uid()));

-- Sellers can view orders that contain their products
create policy "Sellers can view orders containing their products"
on public.orders for select
to authenticated
using (
  exists (
    select 1
    from public.order_items oi
    join public.products p on p.id = oi.product_id
    where oi.order_id = public.orders.id
      and p.seller_id = (select auth.uid())
  )
);

-- Admins can view all orders
create policy "Admins can view all orders"
on public.orders for select
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);

-- Buyers can create orders for themselves
create policy "Buyers can create own orders"
on public.orders for insert
to authenticated
with check (buyer_id = (select auth.uid()));

-- Buyers can cancel their own pending orders
create policy "Buyers can cancel own pending orders"
on public.orders for update
to authenticated
using (buyer_id = (select auth.uid()) and status = 'pending')
with check (buyer_id = (select auth.uid()) and status in ('pending', 'cancelled'));

-- Sellers can update status of orders that contain their products
create policy "Sellers can update status of own product orders"
on public.orders for update
to authenticated
using (
  exists (
    select 1
    from public.order_items oi
    join public.products p on p.id = oi.product_id
    where oi.order_id = public.orders.id
      and p.seller_id = (select auth.uid())
  )
)
with check (
  exists (
    select 1
    from public.order_items oi
    join public.products p on p.id = oi.product_id
    where oi.order_id = public.orders.id
      and p.seller_id = (select auth.uid())
  )
);

-- Admins can manage all orders
create policy "Admins can manage all orders"
on public.orders for all
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
)
with check (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);
```

### `order_items`

```sql
alter table public.order_items enable row level security;

create policy "Buyers can view own order items"
on public.order_items for select
to authenticated
using (
  exists (
    select 1 from public.orders o
    where o.id = order_id and o.buyer_id = (select auth.uid())
  )
);

create policy "Sellers can view order items of own products"
on public.order_items for select
to authenticated
using (
  exists (
    select 1 from public.products p
    where p.id = product_id and p.seller_id = (select auth.uid())
  )
);

create policy "Admins can view all order items"
on public.order_items for select
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);

-- Inserts happen through the checkout transaction (service role or backend)
-- No direct user insert policy
```

### `payments`

```sql
alter table public.payments enable row level security;

create policy "Buyers can view own payments"
on public.payments for select
to authenticated
using (
  exists (
    select 1 from public.orders o
    where o.id = order_id and o.buyer_id = (select auth.uid())
  )
);

create policy "Admins can view all payments"
on public.payments for select
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);

-- Inserts and updates happen via the backend with the service role
```

### `ratings`

```sql
alter table public.ratings enable row level security;

create policy "Ratings are publicly readable"
on public.ratings for select
using (true);

create policy "Buyers can insert ratings for delivered orders"
on public.ratings for insert
to authenticated
with check (
  buyer_id = (select auth.uid())
  and exists (
    select 1 from public.orders o
    where o.id = order_id
      and o.buyer_id = (select auth.uid())
      and o.status = 'delivered'
  )
  and (
    (product_id is not null and exists (
      select 1 from public.order_items oi
      where oi.order_id = ratings.order_id and oi.product_id = ratings.product_id
    ))
    or
    (seller_id is not null and exists (
      select 1
      from public.order_items oi
      join public.products p on p.id = oi.product_id
      where oi.order_id = ratings.order_id and p.seller_id = ratings.seller_id
    ))
  )
);

create policy "Buyers can update own ratings"
on public.ratings for update
to authenticated
using (buyer_id = (select auth.uid()))
with check (buyer_id = (select auth.uid()));

create policy "Buyers can delete own ratings"
on public.ratings for delete
to authenticated
using (buyer_id = (select auth.uid()));

create policy "Admins can manage all ratings"
on public.ratings for all
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
)
with check (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);
```

### `conversations`

```sql
alter table public.conversations enable row level security;

create policy "Participants can view own conversations"
on public.conversations for select
to authenticated
using (
  buyer_id = (select auth.uid()) or seller_id = (select auth.uid())
);

create policy "Authenticated users can create conversations"
on public.conversations for insert
to authenticated
with check (
  (buyer_id = (select auth.uid()) or seller_id = (select auth.uid()))
  and buyer_id <> seller_id
);

create policy "Participants can update own conversations"
on public.conversations for update
to authenticated
using (
  buyer_id = (select auth.uid()) or seller_id = (select auth.uid())
)
with check (
  buyer_id = (select auth.uid()) or seller_id = (select auth.uid())
);

create policy "Admins can view all conversations"
on public.conversations for select
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);
```

### `messages`

```sql
alter table public.messages enable row level security;

create policy "Participants can view messages in own conversations"
on public.messages for select
to authenticated
using (
  exists (
    select 1 from public.conversations c
    where c.id = conversation_id
      and (c.buyer_id = (select auth.uid()) or c.seller_id = (select auth.uid()))
  )
);

create policy "Participants can send messages in own conversations"
on public.messages for insert
to authenticated
with check (
  sender_id = (select auth.uid())
  and exists (
    select 1 from public.conversations c
    where c.id = conversation_id
      and (c.buyer_id = (select auth.uid()) or c.seller_id = (select auth.uid()))
  )
);

create policy "Senders can edit own messages within 5 minutes"
on public.messages for update
to authenticated
using (
  sender_id = (select auth.uid())
  and created_at > now() - interval '5 minutes'
  and deleted_at is null
)
with check (
  sender_id = (select auth.uid())
  and deleted_at is null
);

create policy "Senders can soft-delete own messages"
on public.messages for update
to authenticated
using (sender_id = (select auth.uid()))
with check (sender_id = (select auth.uid()));

create policy "Admins can manage all messages"
on public.messages for all
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
)
with check (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);
```

### `notifications`

```sql
alter table public.notifications enable row level security;

create policy "Users can view own notifications"
on public.notifications for select
to authenticated
using (profile_id = (select auth.uid()));

create policy "Users can mark own notifications as read"
on public.notifications for update
to authenticated
using (profile_id = (select auth.uid()))
with check (profile_id = (select auth.uid()));

create policy "Users can delete own notifications"
on public.notifications for delete
to authenticated
using (profile_id = (select auth.uid()));

-- Inserts happen via the backend (service role) when events are consumed from RabbitMQ
```

### `cart_items`

```sql
alter table public.cart_items enable row level security;

create policy "Users can view own cart items"
on public.cart_items for select
to authenticated
using (profile_id = (select auth.uid()));

create policy "Users can add items to own cart"
on public.cart_items for insert
to authenticated
with check (profile_id = (select auth.uid()));

create policy "Users can update own cart items"
on public.cart_items for update
to authenticated
using (profile_id = (select auth.uid()))
with check (profile_id = (select auth.uid()));

create policy "Users can remove own cart items"
on public.cart_items for delete
to authenticated
using (profile_id = (select auth.uid()));
```

### `audit_logs`

```sql
alter table public.audit_logs enable row level security;

create policy "Admins can view all audit logs"
on public.audit_logs for select
to authenticated
using (
  exists (
    select 1 from public.user_roles ur
    join public.roles r on r.id = ur.role_id
    where ur.profile_id = (select auth.uid()) and r.name = 'admin'
  )
);

-- Inserts are performed by the backend using the service role
```

## Storage Buckets (Reference)

Image storage is defined in ADR-010 and documented in `Architecture/Security`. Two public buckets exist:

- `avatars`: Public read. Authenticated users can only manage their own folder (`{user_id}/`).
- `product-images`: Public read. Sellers can only manage files inside folders matching their product IDs.

RLS policies on `storage.objects` follow the same pattern as the tables above.

## Migrations and Seeding Strategy

- **Migrations:** Sequelize migrations stored in `src/infrastructure/persistence/migrations`. One migration per logical change. Migrations run automatically on deployment via `npx sequelize-cli db:migrate`.
- **Order:** Roles → profiles (via trigger) → user_roles → seller_applications → categories → products → product_images → orders → order_items → payments → ratings → conversations → messages → notifications → cart_items → audit_logs.
- **Seeders:** Idempotent seeders create the three roles (`buyer`, `seller`, `admin`), a base category tree, and an initial admin user. Seeders are applied only in development and staging.
- **RLS in migrations:** Every migration that creates a table must enable RLS and add the policies defined in this document. Policies are part of the schema and must be versioned.
- **Rollback:** Every migration must have a working `down` step.

## DIAGRAM
```mermaid
erDiagram
    AUTH_USERS ||--|| PROFILES : "1:1 identidad"
    PROFILES ||--o{ USER_ROLES : "posee"
    ROLES ||--o{ USER_ROLES : "asignado"
    PROFILES |o--o{ USER_ROLES : "assigned_by"
    
    PROFILES ||--o{ SELLER_APPLICATIONS : "solicita"
    PROFILES |o--o{ SELLER_APPLICATIONS : "reviewed_by"

    CATEGORIES |o--o{ CATEGORIES : "subcategoría (parent_id)"
    CATEGORIES |o--o{ PRODUCTS : "clasifica"
    PROFILES ||--o{ PRODUCTS : "vende (seller_id)"
    PRODUCTS ||--o{ PRODUCT_IMAGES : "galería"

    PROFILES ||--o{ CART_ITEMS : "agrega"
    PRODUCTS ||--o{ CART_ITEMS : "en_carrito"

    PROFILES ||--o{ ORDERS : "compra (buyer_id)"
    ORDERS ||--|{ ORDER_ITEMS : "contiene"
    PRODUCTS |o--o{ ORDER_ITEMS : "referencia"
    ORDERS ||--|| PAYMENTS : "1:1 transacción"

    ORDERS ||--o{ RATINGS : "orden verificada"
    PROFILES ||--o{ RATINGS : "califica (buyer_id)"
    PRODUCTS |o--o{ RATINGS : "producto evaluado"
    PROFILES |o--o{ RATINGS : "vendedor evaluado"

    PROFILES ||--o{ CONVERSATIONS : "comprador"
    PROFILES ||--o{ CONVERSATIONS : "vendedor"
    PRODUCTS |o--o{ CONVERSATIONS : "tema"
    CONVERSATIONS ||--|{ MESSAGES : "hilo"
    PROFILES ||--o{ MESSAGES : "remitente"

    PROFILES ||--o{ NOTIFICATIONS : "recibe"
    PROFILES |o--o{ AUDIT_LOGS : "ejecuta (actor_id)"

    AUTH_USERS {
        uuid id PK
        string email
    }

    PROFILES {
        uuid id PK,FK "auth.users(id)"
        string username UK
        string full_name
        string email
        string avatar_path
        string bio
        string locale
    }

    ROLES {
        smallint id PK
        string name UK
        string description
    }

    USER_ROLES {
        uuid profile_id PK,FK
        smallint role_id PK,FK
        uuid assigned_by FK
        timestamptz assigned_at
    }

    SELLER_APPLICATIONS {
        uuid id PK
        uuid profile_id FK
        string business_name
        string status
        uuid reviewed_by FK
        timestamptz reviewed_at
    }

    CATEGORIES {
        uuid id PK
        uuid parent_id FK
        string name
        string slug UK
        boolean is_active
        integer position
    }

    PRODUCTS {
        uuid id PK
        uuid seller_id FK
        uuid category_id FK
        string name
        string slug
        numeric price
        integer stock
        jsonb attributes
        string state
        numeric average_rating
        integer ratings_count
        tsvector search_vector
        timestamptz deleted_at
    }

    PRODUCT_IMAGES {
        uuid id PK
        uuid product_id FK
        string path
        integer position
    }

    CART_ITEMS {
        uuid id PK
        uuid profile_id FK
        uuid product_id FK
        integer quantity
        boolean saved_for_later
    }

    ORDERS {
        uuid id PK
        string order_number UK
        uuid buyer_id FK
        string status
        numeric subtotal
        numeric shipping_cost
        numeric tax
        numeric total
        jsonb shipping_address
    }

    ORDER_ITEMS {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        string product_name
        string product_image_path
        integer quantity
        numeric unit_price
        numeric subtotal
    }

    PAYMENTS {
        uuid id PK
        uuid order_id FK,UK
        numeric amount
        string method
        string status
        jsonb metadata
    }

    RATINGS {
        uuid id PK
        uuid buyer_id FK
        uuid order_id FK
        uuid product_id FK
        uuid seller_id FK
        smallint rating
        string title
        string comment
    }

    CONVERSATIONS {
        uuid id PK
        uuid buyer_id FK
        uuid seller_id FK
        uuid product_id FK
        timestamptz last_message_at
    }

    MESSAGES {
        uuid id PK
        uuid conversation_id FK
        uuid sender_id FK
        string content
        timestamptz read_at
        timestamptz deleted_at
    }

    NOTIFICATIONS {
        uuid id PK
        uuid profile_id FK
        string type
        string title
        jsonb payload
        timestamptz read_at
    }

    AUDIT_LOGS {
        bigint id PK
        uuid actor_id FK
        string action
        string entity_type
        uuid entity_id
        jsonb changes
        inet ip_address
    }
```

## Future Extension Points

The following extension points are reserved for future iterations. They are documented here to keep the data model stable and avoid disruptive migrations.

| Extension | Approach |
|-----------|----------|
| **Product variants** (color, size, SKU) | Add a `product_variants` table referencing `products(id)` with a unique `sku` per product. Inventory per variant. |
| **Discounts and coupons** | Add `discounts` and `discount_redemptions` tables. `orders` gains `discount_id` and `discount_amount`. |
| **Wishlist** | Add a `wishlist_items` table referencing `profiles(id)` and `products(id)` with a unique constraint. |
| **Product reviews with images** | Extend `ratings` with a `rating_images` table, or add an `images jsonb` column. |
| **Shipping providers and tracking** | Add a `shipments` table with `order_id`, `carrier`, `tracking_number`, `status`, `shipped_at`, `delivered_at`. |
| **Multi-currency pricing** | Add a `product_prices` table with `product_id`, `currency`, `amount` for per-currency pricing. |
| **Multi-language content** | Add translation tables (e.g., `product_translations`) with a `locale` column, or use JSONB columns for translatable fields. |
| **Soft delete universal** | Add `deleted_at` to more tables as needed. Currently applied to `products` and `messages`. |
| **Audit log retention and partitioning** | Partition `audit_logs` by month once volume grows. A retention policy can drop partitions older than N months. |
| **Full-text search refinement** | Currently uses `simple` configuration. If multi-language support is added, switch to `tsvector` with per-locale configurations. |
| **Notifications preferences** | Add a `notification_preferences` table with `profile_id`, `type`, `channel`, `enabled`. |
| **Two-factor authentication** | Handled by Supabase Auth. No schema change required. |
| **Seller payouts** | Add a `payouts` table with `seller_id`, `amount`, `period_start`, `period_end`, `status`. |
| **Product recommendations** | Out of scope for this project. Would require analytics data and a separate service. |

## References

- ADR-002: Database
- ADR-003: Authentication Provider
- ADR-005: Backend Architecture
- ADR-009: Database ID Format
- ADR-010: Image Storage
- Architecture/Security
- Architecture/Backend-Implementation-Guide
- Project/Use-Cases
- Project/High-Level-Requirements
- Supabase Row Level Security: https://supabase.com/docs/guides/database/postgres/row-level-security
- PostgreSQL Generated Columns: https://www.postgresql.org/docs/current/ddl-generated-columns.html
- PostgreSQL Row Security Policies: https://www.postgresql.org/docs/current/ddl-rowsecurity.html
