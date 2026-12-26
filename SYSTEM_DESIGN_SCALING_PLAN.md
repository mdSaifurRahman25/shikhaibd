# ShikhaiBD — System Design & Multi-Tenant Scaling Blueprint (1 → 500+ Companies)

This document defines the production scalability architecture for **ShikhaiBD** (`shikhaibd.com` / `app.shikhaibd.com` / `api.shikhaibd.com`) designed to smoothly scale from **1–50 academies** up to **500+ independent companies and 500,000+ enrolled learners** with **300–5,000+ concurrent active users** without server crashes or database bottlenecks.

---

## 1. High-Level Scalable Architecture

```mermaid
flowchart TD
    Users["500+ Academies & 500k+ Students"] --> CF["Cloudflare CDN + WAF + Edge Cache"]
    CF -->|"HLS Video Streaming (90% Bandwidth)"| VideoCDN["Video CDN (Bunny Stream / HLS)"]
    CF -->|"First-Party Images & PDFs ($0 Egress)"| R2["Cloudflare R2 Object Storage"]
    CF -->|"Storefronts & API Traffic"| LB["Load Balancer (Traefik / Nginx)"]

    LB --> Next1["Next.js App Replica 1"]
    LB --> Next2["Next.js App Replica 2"]
    LB --> Api1["Express API Replica 1 (Stateless)"]
    LB --> Api2["Express API Replica 2 (Stateless)"]

    Api1 & Api2 --> Redis["Redis (Storefront Cache + Distributed Rate Limit + BullMQ)"]
    Redis --> Worker["Background Workers (Emails, Bulk Notices, PDFs, AI)"]
    Api1 & Api2 --> MongoP["MongoDB Primary (Writes)"]
    Api1 & Api2 -.->|"Heavy Reads"| MongoR["MongoDB Read Replicas"]
```

---

## 2. Six Core Scalability Pillars

### Pillar 1 — Video Streaming Offload (90% of Total Load)
- **Rule:** Never stream course video files from the Express/Coolify VPS.
- **Solution:** Host videos on a dedicated **HLS Adaptive Bitrate Video CDN** (e.g., **Bunny Stream** at `bunny.net` — ~$0.01/GB storage, ~$0.005–$0.03/GB bandwidth, built-in piracy protection & signed URLs).
- **Result:** Whether 300 or 5,000 students watch a class simultaneously, the API only performs a ~10ms enrollment verification and issues a signed embed/playback token. **~0% load on API or MongoDB.**

### Pillar 2 — Stateless API + Load Balancing (Horizontal Scaling)
- `api.shikhaibd.com` uses **stateless JWT verification** (no server-side memory sessions).
- Multiple replicas of `api.shikhaibd.com` and `app.shikhaibd.com` can run concurrently behind Coolify's **Traefik Load Balancer** (or Nginx / Cloudflare Load Balancing) for **Zero-Downtime deployments** and automatic failover.

### Pillar 3 — Redis Caching & Distributed Rate Limiting
- **Storefront Caching:** Cache `GET /api/v1/cms/public/storefront` (`storefront:host:<host>` / `storefront:slug:<slug>`, TTL `120s`) in Redis.
  - **Cache Invalidation:** Automatically evict the tenant's cache keys whenever the academy owner updates settings, courses, blogs, docs, or pages.
  - **Impact:** Reduces MongoDB read load on public pages by **85–95%**.
- **Distributed Rate Limiting:** Public endpoints (e.g., `POST /api/v1/cms/public/leads`) use Redis `INCR` + `EXPIRE` counters across all API replicas (with graceful automatic fallback to in-memory `Map` if Redis is temporarily unavailable).

### Pillar 4 — MongoDB Multi-Tenant Optimization (500+ Companies, 500k+ Students)
- **Shared Database, Tenant-Scoped Collections:** One well-indexed MongoDB Replica Set easily serves 50M+ documents without the operational nightmare of managing 500 separate databases.
- **Tenant-First Compound Indexes (ESR Rule):** Every hot collection starts compound indexes with `ownerId` or `instructorId`:
  - `courses`: `{ instructorId: 1, isPublished: 1, createdAt: -1 }`, `{ instructorId: 1, category: 1 }`
  - `enrollments`: `{ instructorId: 1, status: 1, createdAt: -1 }`, `{ studentId: 1, courseId: 1 }` (unique)
  - `payments`: `{ instructorId: 1, status: 1, createdAt: -1 }`, `{ transactionId: 1 }` (unique)
  - `users`: `{ email: 1, tenantScope: 1 }` (unique), `{ tenantInstructorId: 1, role: 1 }`
  - `tenant_blog_posts`, `tenant_doc_articles`, `tenant_pages`, `tenant_leads`: `{ ownerId: 1, status: 1, ... }`
- **Connection Pooling:** `maxPoolSize: 50`, `minPoolSize: 5`, `serverSelectionTimeoutMS: 5000`, `socketTimeoutMS: 45000`.
- **Read Replicas & Future Sharding:** Route heavy analytics/storefront reads to Secondary Read Replicas; shard by `{ ownerId: 1, _id: 1 }` when scaling beyond 1,000+ large academies.

### Pillar 5 — Background Job Queue (BullMQ + Redis)
- Move slow/burst tasks out of HTTP request-response cycles into asynchronous **BullMQ** queues:
  - Transactional SMTP emails (Welcome, Payment Receipts, Lead Replies)
  - Bulk Course Announcements to 1,000+ enrolled students
  - PDF Certificate generation & IndexNow pings
- Prevents HTTP timeouts during high-traffic batch launches.

### Pillar 6 — White-Label First-Party Object Storage (Cloudflare R2)
- Local VPS disk (`storage/cms-media`) only works on a single container.
- **Cloudflare R2** (`S3-compatible`, **$0 egress bandwidth fees**) ensures all uploaded logos, favicons, course covers, and blog images are shared across unlimited Load-Balanced API replicas while served under ShikhaiBD's own white-label URLs (`/media/<filename>` or `https://media.shikhaibd.com/<filename>`).

---

## 3. Phased Growth Roadmap (Cost-Effective for Bangladesh SaaS)

| Phase | Scale | Infrastructure & Implementation |
| :--- | :--- | :--- |
| **Phase 1 (Current — MVP to 50 Academies)** | 1–50 Companies, ~20k Students | Single Strong Coolify VPS (8–16GB RAM) + Cloudflare Edge + **MongoDB Compound Indexes & Pooling** + **Redis Cache** + **Cloudflare R2 Media Adapter** + **Bunny Stream** for paid video hosting. |
| **Phase 2 (Growth — 50 to 200 Academies)** | 50–200 Companies, ~150k Students | Dedicated MongoDB Replica Set Server + Dedicated Redis + **BullMQ Background Workers** + **2–3 API & App Replicas** behind Traefik Load Balancer + Automated Daily Off-Site Backups. |
| **Phase 3 (Enterprise — 200 to 500+ Academies)** | 500+ Companies, 500k+ Students | Multi-node Auto-Scaling Containers (3–5+ nodes) + MongoDB Primary/Read Replicas (or Sharded Cluster) + Dedicated Worker Nodes + Prometheus/Grafana/Sentry Monitoring. |

---

## 4. Environment Variables Reference (`api.shikhaibd.com`)

```env
# Phase 1: Redis Caching & Distributed Rate Limiting (Optional — graceful fallback if omitted)
REDIS_URL=redis://default:<password>@<coolify-redis-host>:6379

# Phase 1: Cloudflare R2 First-Party Object Storage (Optional — falls back to local disk if omitted)
R2_ACCOUNT_ID=<cloudflare-account-id>
R2_ACCESS_KEY_ID=<r2-api-access-key>
R2_SECRET_ACCESS_KEY=<r2-api-secret-key>
R2_BUCKET_NAME=shikhaibd-media
# Optional custom white-label CDN domain mapped to R2 bucket (e.g. https://media.shikhaibd.com)
R2_PUBLIC_URL=https://media.shikhaibd.com
```
