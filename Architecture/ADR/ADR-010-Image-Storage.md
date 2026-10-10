---
title: ADR-010-Image-Storage
---
# ADR-010: Image Storage

## Status
Accepted

## Date
2026-10-09

## Context
Qatu Marketplace requires storage for product images and user avatars. The frontend is Vanilla JavaScript with Bulma CSS. The backend is Node.js/Express with Onion Architecture. The database is PostgreSQL with Supabase Auth and Row Level Security. The team needs a storage solution that integrates with Supabase, supports image optimization, enforces access control, and works within the free tier. A spike (SP-10) was conducted to evaluate storage backends, image formats, upload flows, bucket organization, and RLS policies.

## Decision

### Storage Backend
The team adopts **Supabase Storage** as the image storage backend.

### Bucket Organization
Two public buckets:
- `avatars`: User profile avatars. File size limit: 2 MB. Allowed MIME types: `image/jpeg`, `image/png`, `image/webp`.
- `product-images`: Product images. File size limit: 5 MB. Allowed MIME types: `image/jpeg`, `image/png`, `image/webp`.

Folder structure:
- Avatars: `{user_id}/avatar.{ext}`
- Product images: `{product_id}/primary.{ext}` and `{product_id}/gallery-{n}.{ext}`

### Image Formats
- **Upload:** Accept JPEG, PNG, and WebP. Reject other formats.
- **Delivery:** Serve WebP by default via Supabase image transformation. Serve AVIF for supporting browsers.

### Upload Flow
Server-mediated upload:
1. Frontend sends `multipart/form-data` to the backend.
2. Backend validates file size and MIME type.
3. Backend uploads to Supabase Storage using the `SERVICE_ROLE_KEY`.
4. Backend stores the path in the database.
5. Backend returns the public URL to the frontend.

### Security
RLS policies on `storage.objects`:
- **Avatars:** Public read. Authenticated users can insert, update, and delete only their own avatar (`storage.foldername(name))[1] = auth.uid()`).
- **Product images:** Public read. Authenticated sellers can insert, update, and delete images only for their own products (verified via a `products` table lookup).

### Database Storage
- `profiles.avatar_path` (text): Path to the avatar.
- `products.primary_image_path` (text): Path to the primary product image.
- `product_images` table: `id`, `product_id`, `path`, `position`, `alt_text`, `created_at`.

The database stores paths, not full URLs. URLs are constructed on demand.

### Image Transformations
Use Supabase image transformation via URL parameters:
```
/storage/v1/render/image/public/product-images/{path}?width=600&format=webp&quality=80
```

Predefined variants:
- Catalog thumbnail: `width=300`
- Product detail: `width=1200`
- Cart thumbnail: `width=100`
- Avatar: `width=200&height=200&resize=cover`

## Consequences

### Positive
- **Native Supabase integration:** Supabase Storage works out of the box with Supabase Auth and RLS. Policies use `auth.uid()` and `auth.jwt()` directly.
- **Global CDN:** Assets are served from 285+ cities, improving delivery performance worldwide.
- **Image transformations:** Resize, crop, and format conversion on the fly without pre-generating variants. WebP and AVIF delivery reduces bandwidth by 30–50%.
- **Security:** RLS policies enforce ownership at the storage level. Signed URLs are available for private content if needed later.
- **Free tier sufficient:** 1 GB storage and 2 GB bandwidth cover the capstone project's needs.
- **Server-mediated upload:** The backend controls validation and naming conventions. The `SERVICE_ROLE_KEY` is never exposed to the client.
- **Path storage:** Storing paths instead of URLs allows changing CDN domains or transformation parameters without database updates.

### Negative
- **Server-mediated upload adds a round-trip:** Client → server → storage is slightly slower than direct upload. For small images (max 5 MB), this is acceptable.
- **Supabase transformation limits:** The free tier includes a limited number of transformations. For a capstone demo, this is sufficient.
- **Cache busting:** Transformed images are cached at the CDN. Updating an image requires either a new path or a query-string variation to bust the cache.
- **AVIF encoding:** Supabase handles AVIF encoding on delivery, which may add slight latency. WebP is the default fallback.

### Neutral
- The team must implement RLS policies for both buckets. This is consistent with the database RLS approach.
- The frontend must handle image uploads via `FormData` and display images using the Supabase public URL.
- Alt text is required for product images for accessibility and SEO.

## Alternatives Considered

### Filesystem Storage on Render
- **Pros:** Simple, no external service.
- **Cons:** Render instances are stateless; files are lost on redeploy. Not suitable for production or demo.
- **Decision:** Rejected.

### External Provider (Cloudinary, AWS S3, Cloudflare R2)
- **Pros:** Advanced features (Cloudinary), low cost (R2).
- **Cons:** Additional dependency, configuration, and cost. Supabase Storage already provides the needed features within the existing stack.
- **Decision:** Rejected.

### Direct Client-to-Storage Upload
- **Pros:** Faster upload (no server round-trip).
- **Cons:** Requires RLS-based validation, which is less flexible. Exposes storage SDK to the frontend. Harder to enforce naming conventions and database updates in the same request.
- **Decision:** Rejected in favor of server-mediated upload.

### Single Bucket with Folder Prefixes
- **Pros:** Simpler bucket management.
- **Cons:** Cannot have different size limits and MIME type restrictions per entity type. RLS policies become more complex.
- **Decision:** Rejected in favor of separate buckets.

### Uploading AVIF Directly
- **Pros:** Best compression.
- **Cons:** AVIF encoding is computationally expensive. Not all browsers support AVIF for upload. Supabase can transform to AVIF on delivery.
- **Decision:** Rejected. Upload JPEG/PNG/WebP; let Supabase transform to AVIF.

## References
- Spike SP-10: Image Storage
- Architecture/Data-Model
- Architecture/Security
- ADR-002: Database
- ADR-003: Authentication Provider
- Supabase Storage documentation: https://supabase.com/docs/guides/storage
- Supabase Storage Access Control: https://supabase.com/docs/guides/storage/security/access-control
- Supabase Image Transformations: https://supabase.com/docs/guides/storage/image-transformations