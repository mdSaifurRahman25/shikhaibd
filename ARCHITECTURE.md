# System Architecture — Shikhai (`shikhai.com` / `shikhaibd.com`)

## 1. High-Level Ecosystem Diagram

```mermaid
flowchart TB
  subgraph Clients
    WF["webfrontend.shikhaibd.com\n(Next.js Marketing & Blog)"]
    APP["app.shikhaibd.com\n(Next.js LMS Web App)"]
    MOB["mobile.shikhaibd.com\n(Expo React Native App)"]
  end

  subgraph Backends
    WB["webbackend.shikhaibd.com\n(Express CMS & Tenant Pages API :5001)"]
    API["api.shikhaibd.com\n(Express Core LMS API :5000)"]
  end

  subgraph External
    DB[("MongoDB Atlas")]
    PAY["Stripe / SSLCommerz\n(Sandbox -> Live)"]
    GOOGLE["Google OAuth 2.0"]
  end

  WF --> WB
  APP --> API
  MOB --> API
  WB --> DB
  API --> DB
  API --> PAY
  APP --> GOOGLE
  API --> GOOGLE
```

---

## 1.5 Multi-Tenant Subdomain & White-Label Custom Domain Architecture

- **Day 1 (Free Subdomain):** Teacher signs up → gets `https://<slug>.shikhaibd.com` (e.g., `https://jahangirkabir.shikhaibd.com`). Browser URL stays `https://jahangirkabir.shikhaibd.com`.
- **Day 15+ (White-Label Custom Domain):** Teacher buys `jahangirkabir.com`, points DNS `A`/`CNAME` to Coolify/VPS, and saves `customDomain: "jahangirkabir.com"` in their Instructor Dashboard.
- **How Routing Works (`NextResponse.rewrite()`):**
  - Next.js Middleware reads the `host` header:
    - `app.shikhaibd.com` → Main Shikhai Platform (Admin, Instructor Signup, Global Marketplace).
    - `<slug>.shikhaibd.com` OR `jahangirkabir.com` → Internally rewrites to `/tenant/[host]/...` while **keeping the browser URL 100% as `https://jahangirkabir.com/...`** (never exposes `shikhaibd.com`!).
  - **Custom-Domain Cookie Safety:** `/api/v1/*` requests can be proxied via Next.js `rewrites` to `api.shikhaibd.com/api/v1/*`, so `HttpOnly` JWT cookies work natively as first-party cookies on **any custom domain** (even Safari/iOS).

---

## 2. Core LMS API Structure (`api.shikhaibd.com`)

Base URL: `/api/v1`

| Module | Endpoint Prefix | Key Responsibilities |
| --- | --- | --- |
| `auth` | `/api/v1/auth` | Register, Login, Google Login, Logout, `GET /me` |
| `users` | `/api/v1/users` | Admin: list users, update role, block/unblock user |
| `courses` | `/api/v1/courses` | Public list (search/filter/sort/paginate), course details, Instructor CRUD (ownership enforced) |
| `enrollments` | `/api/v1/enrollments` | Student enroll & history, Instructor student list & status transitions, Admin all enrollments |
| `payments` | `/api/v1/payments` | Initiate Stripe/SSLCommerz session, server-side verify webhook/callback, Admin payment ledger |
| `dashboard` | `/api/v1/dashboard` | Role-specific aggregated stats (`student`, `instructor`, `admin`) |

---

## 3. Authentication & RBAC Flow

```mermaid
sequenceDiagram
  participant U as User (Next.js)
  participant A as api.shikhaibd.com
  participant DB as MongoDB

  U->>A: POST /api/v1/auth/login (email, password or Google token)
  A->>DB: Verify user & check isBlocked === false
  A-->>U: Set HttpOnly Cookie (JWT) + user profile
  U->>A: Protected Request (Cookie sent automatically)
  A->>A: verifyToken -> verifyRole -> checkOwnership
  A-->>U: 200 OK (or 401/403)
```

---

## 4. Enrollment & Payment Verification Flow

```mermaid
sequenceDiagram
  participant S as Student (Next.js)
  participant A as api.shikhaibd.com
  participant P as Stripe / SSLCommerz
  participant DB as MongoDB

  S->>A: POST /api/v1/enrollments/checkout (courseId)
  A->>DB: Check no duplicate active enrollment + enrolledCount < seatLimit
  A->>DB: Create Enrollment (status: Pending)
  A->>P: Create Checkout Session (Sandbox)
  A-->>S: Return Payment Gateway URL
  S->>P: Complete Sandbox Payment
  P-->>S: Redirect to /payment/success?session_id=...
  S->>A: POST /api/v1/payments/verify (session_id / val_id)
  A->>P: Server-to-server verification
  A->>DB: Save Payment (verified: true), update Enrollment -> Paid, increment enrolledCount
  A-->>S: Confirmed Enrollment & Receipt
```
