---
title: Data-Model
---
# Data Model

> **ID Format:** All tables use `uuid` primary keys with `gen_random_uuid()` (ADR-009). Foreign keys to `auth.users(id)` are `uuid`. RLS policies use `auth.uid()` directly. See ADR-009 for details and the migration path to UUID v7.  
> **Image Storage:** Product images and user avatars are stored in Supabase Storage (ADR-010). The database stores paths (`profiles.avatar_path`, `products.primary_image_path`, `product_images.path`), not full URLs. URLs are constructed on demand using the Supabase public URL pattern or image transformation parameters.

## Overview
The Qatu Marketplace data model is implemented in PostgreSQL. It uses a relational schema with JSONB columns for semi-structured data. Authentication data is managed by Supabase Auth in the `auth.users` table. Application-specific user data is stored in a `profiles` table that references `auth.users`.

All tables have Row Level Security (RLS) enabled. Policies are defined in migrations and enforce authorization rules at the database level.

## Entity-Relationship Diagram

A textual description of the relationships:

- A `profile` belongs to one `auth.users` record (1:1).
- A `profile` can have many `user_roles`.
- A `role` can be assigned to many `profiles` through `user_roles`.
- A `profile` (as seller) can have many `products`.
- A `profile` (as buyer) can have many `orders`.
- A `profile` can submit many `seller_applications`.
- A `seller_application` is reviewed by one `profile` (admin).
- A `product` belongs to one `category`.
- A `category` can have many `products`.
- A `category` can have a parent `category` (self-referencing).
- An `order` belongs to one `profile` (buyer).
- An `order` has many `order_items`.
- An `order_item` belongs to one `product`.
- An `order` has one `payment`.
- A `rating` belongs to one `profile` (buyer) and references one `product` and/or one `seller`.
- A `conversation` involves one buyer and one seller, and may reference a `product`.
- A `conversation` has many `messages`.
- A `message` belongs to one `profile` (sender).
- A `notification` belongs to one `profile`.
- A `cart_item` belongs to one `profile` and references one `product`.

## Tables

### auth.users
Managed by Supabase Auth. Not modified directly by the application.

Columns:
- `id` UUID PRIMARY KEY
- `email` TEXT
- `encrypted_password` TEXT
- `created_at` TIMESTAMPTZ
- `updated_at` TIMESTAMPTZ

### profiles
Stores application-specific user data.

Columns:
- `id` UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE
- `username` TEXT UNIQUE NOT NULL
- `full_name` TEXT
- `avatar_url` TEXT
- `bio` TEXT
- `created_at` TIMESTAMPTZ DEFAULT now()
- `updated_at` TIMESTAMPTZ DEFAULT now()

Indexes:
- `idx_profiles_username` UNIQUE (username)

### roles
Stores available roles.

Columns:
- `id` SERIAL PRIMARY KEY
- `name` TEXT UNIQUE NOT NULL (e.g., 'buyer', 'seller', 'admin')
- `description` TEXT

### user_roles
Join table between profiles and roles.

Columns:
- `profile_id` UUID REFERENCES profiles(id) ON DELETE CASCADE
- `role_id` INTEGER REFERENCES roles(id) ON DELETE CASCADE
- PRIMARY KEY (profile_id, role_id)

### seller_applications
Stores seller applications.

Columns:
- `id` UUID PRIMARY KEY DEFAULT gen_random_uuid()
- `profile_id` UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL
- `status` TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'approved', 'rejected'))
- `reviewed_by` UUID REFERENCES profiles(id)
- `reviewed_at` TIMESTAMPTZ
- `created_at` TIMESTAMPTZ DEFAULT now()
- `updated_at` TIMESTAMPTZ DEFAULT now()

Indexes:
- `idx_seller_applications_profile_id` (profile_id)
- `idx_seller_applications_status` (status)

### categories
Stores product categories.

Columns:
- `id` UUID PRIMARY KEY DEFAULT gen_random_uuid()
- `name` TEXT NOT NULL
- `parent_id` UUID REFERENCES categories(id) ON DELETE SET NULL
- `created_at` TIMESTAMPTZ DEFAULT now()
- `updated_at` TIMESTAMPTZ DEFAULT now()

Indexes:
- `idx_categories_parent_id` (parent_id)

### products
Stores products offered by sellers.

Columns:
- `id` UUID PRIMARY KEY DEFAULT gen_random_uuid()
- `seller_id` UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL
- `category_id` UUID REFERENCES categories(id) ON DELETE SET NULL
- `name` TEXT NOT NULL
- `description` TEXT
- `price` NUMERIC(12, 2) NOT NULL CHECK (price >= 0)
- `stock` INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0)
- `attributes` JSONB DEFAULT '{}'::jsonb
- `state` TEXT NOT NULL DEFAULT 'draft' CHECK (state IN ('draft', 'published', 'unpublished'))
- `created_at` TIMESTAMPTZ DEFAULT now()
- `updated_at` TIMESTAMPTZ DEFAULT now()

Indexes:
- `idx_products_seller_id` (seller_id)
- `idx_products_category_id` (category_id)
- `idx_products_state` (state)
- `idx_products_attributes` GIN (attributes)

### orders
Stores orders placed by buyers.

Columns:
- `id` UUID PRIMARY KEY DEFAULT gen_random_uuid()
- `buyer_id` UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL
- `status` TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'confirmed', 'shipped', 'delivered', 'cancelled'))
- `total` NUMERIC(12, 2) NOT NULL CHECK (total >= 0)
- `created_at` TIMESTAMPTZ DEFAULT now()
- `updated_at` TIMESTAMPTZ DEFAULT now()

Indexes:
- `idx_orders_buyer_id` (buyer_id)
- `idx_orders_status` (status)

### order_items
Stores line items for each order.

Columns:
- `id` UUID PRIMARY KEY DEFAULT gen_random_uuid()
- `order_id` UUID REFERENCES orders(id) ON DELETE CASCADE NOT NULL
- `product_id` UUID REFERENCES products(id) ON DELETE SET NULL
- `quantity` INTEGER NOT NULL CHECK (quantity > 0)
- `unit_price` NUMERIC(12, 2) NOT NULL CHECK (unit_price >= 0)
- `created_at` TIMESTAMPTZ DEFAULT now()

Indexes:
- `idx_order_items_order_id` (order_id)
- `idx_order_items_product_id` (product_id)

### payments
Stores payment records for orders.

Columns:
- `id` UUID PRIMARY KEY DEFAULT gen_random_uuid()
- `order_id` UUID REFERENCES orders(id) ON DELETE CASCADE NOT NULL UNIQUE
- `amount` NUMERIC(12, 2) NOT NULL CHECK (amount >= 0)
- `method` TEXT NOT NULL
- `status` TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'completed', 'failed', 'refunded'))
- `transaction_id` TEXT
- `created_at` TIMESTAMPTZ DEFAULT now()
- `updated_at` TIMESTAMPTZ DEFAULT now()

Indexes:
- `idx_payments_order_id` (order_id)

### ratings
Stores ratings given by buyers to products and sellers.

Columns:
- `id` UUID PRIMARY KEY DEFAULT gen_random_uuid()
- `buyer_id` UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL
- `product_id` UUID REFERENCES products(id) ON DELETE CASCADE
- `seller_id` UUID REFERENCES profiles(id) ON DELETE CASCADE
- `rating` INTEGER NOT NULL CHECK (rating >= 1 AND rating <= 5)
- `comment` TEXT
- `created_at` TIMESTAMPTZ DEFAULT now()

Constraints:
- At least one of `product_id` or `seller_id` must be not null.
- A buyer can rate a product only if they have purchased it (enforced by application logic and RLS policy).

Indexes:
- `idx_ratings_product_id` (product_id)
- `idx_ratings_seller_id` (seller_id)
- `idx_ratings_buyer_id` (buyer_id)

### conversations
Stores conversations between buyers and sellers about products.

Columns:
- `id` UUID PRIMARY KEY DEFAULT gen_random_uuid()
- `buyer_id` UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL
- `seller_id` UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL
- `product_id` UUID REFERENCES products(id) ON DELETE SET NULL
- `created_at` TIMESTAMPTZ DEFAULT now()
- `updated_at` TIMESTAMPTZ DEFAULT now()

Indexes:
- `idx_conversations_buyer_id` (buyer_id)
- `idx_conversations_seller_id` (seller_id)
- `idx_conversations_product_id` (product_id)

### messages
Stores individual messages within a conversation.

Columns:
- `id` UUID PRIMARY KEY DEFAULT gen_random_uuid()
- `conversation_id` UUID REFERENCES conversations(id) ON DELETE CASCADE NOT NULL
- `sender_id` UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL
- `content` TEXT NOT NULL
- `created_at` TIMESTAMPTZ DEFAULT now()

Indexes:
- `idx_messages_conversation_id` (conversation_id)

### notifications
Stores notifications for users.

Columns:
- `id` UUID PRIMARY KEY DEFAULT gen_random_uuid()
- `profile_id` UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL
- `type` TEXT NOT NULL
- `payload` JSONB DEFAULT '{}'::jsonb
- `read_at` TIMESTAMPTZ
- `created_at` TIMESTAMPTZ DEFAULT now()

Indexes:
- `idx_notifications_profile_id` (profile_id)
- `idx_notifications_read_at` (read_at)

### cart_items
Stores cart items for authenticated users.

Columns:
- `id` UUID PRIMARY KEY DEFAULT gen_random_uuid()
- `profile_id` UUID REFERENCES profiles(id) ON DELETE CASCADE NOT NULL
- `product_id` UUID REFERENCES products(id) ON DELETE CASCADE NOT NULL
- `quantity` INTEGER NOT NULL CHECK (quantity > 0)
- `created_at` TIMESTAMPTZ DEFAULT now()
- `updated_at` TIMESTAMPTZ DEFAULT now()

Constraints:
- UNIQUE (profile_id, product_id)

Indexes:
- `idx_cart_items_profile_id` (profile_id)

## Row Level Security Policies

RLS is enabled on all application tables. Policies are defined in migrations. Key policies:

- `profiles`: Users can select their own profile. Admins can select all. Users can update their own profile.
- `user_roles`: Users can select their own roles. Admins can manage all.
- `seller_applications`: Users can insert their own application and select their own. Admins can select and update all.
- `products`: Published products are selectable by all. Sellers can insert, update, and delete their own products. Admins can manage all.
- `orders`: Buyers can select their own orders. Sellers can select orders containing their products. Admins can select all. Buyers can insert orders.
- `order_items`: Accessible to the order owner, the seller of the product, and admins.
- `payments`: Accessible to the order owner and admins.
- `ratings`: Selectable by all. Insertable by buyers who have purchased the product.
- `conversations`: Selectable by the buyer, seller, and admins. Insertable by buyers and sellers.
- `messages`: Selectable by conversation participants. Insertable by conversation participants.
- `notifications`: Selectable and updatable by the owner.
- `cart_items`: Selectable, insertable, updatable, and deletable by the owner.

## Migrations and Seeding

- Sequelize migrations are used to create and evolve the schema.
- Migrations are stored in `src/infrastructure/persistence/migrations`.
- Seeders populate initial data: roles, categories, and an admin user.
- Migrations run automatically on deployment.
- Testcontainers runs migrations in integration tests.

## JSONB Usage

The `attributes` column in `products` stores semi-structured data such as:
- Color, size, weight, dimensions
- Custom fields defined by the seller
- Variant metadata

JSONB allows flexible product attributes without altering the schema. Indexes on JSONB columns use GIN for efficient querying.

## References
- ADR-002: Database
- ADR-003: Authentication Provider
- ADR-005: Backend Architecture