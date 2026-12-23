# TubersPlanet Influence Blueprint — Priority #1 Reference for Shikhai

Source Projects Inspected (excluding `node_modules`):
- `E:\real-projects\TubersPlanet-app`
- `E:\real-projects\Tubers-Planet-website`

**Rule:** Shikhai adopts **~90% of TubersPlanet's design system, UI components, business logic patterns, SEO engine, and E-E-A-T content architecture** (Priority #1), while replacing excluded items with **Biddaan's BD LMS pricing/audience/dual-language model** (Priority #2) and **Shikhai's Modular MVC Express backend + SSLCommerz/EPS payments**.

---

## 1. What We ADOPT from TubersPlanet (~90%)

### A. Visual Theme, Colors & UI Patterns
- **Color Scheme:** Dark Mode (`color-scheme: dark`, `#000000` background, `#ffffff` primary text, `zinc-300`/`zinc-400` secondary text).
- **Card & Surface Language:** Glassmorphic dark cards (`rounded-2xl border border-white/10 bg-white/[0.03]`), clean `overflow-x-auto` responsive tables.
- **Ambient Backdrop (`SoftBackdrop.tsx`):** Fixed pointer-events-none radial blur glow blobs behind content (`blur-3xl` / `blur-2xl`).
- **Animated CTA Gradient (`.move-gradient`) & Brand Accent (LOCKED — Option A):**
  - Keep TubersPlanet's exact Dark Mode (`#000000`), glassmorphism (`bg-white/[0.03]`, `border-white/10`), `SoftBackdrop` glows, and 5s `.move-gradient` motion — **but swap Pink (`#ec4899`) to Shikhai's EdTech Indigo → Violet → Cyan accent (`#6366f1` → `#818cf8` → `#06b6d4`)**.
- **Hosting & Auth Cookie Alignment:** Deployed on **Hostinger VPS via Coolify** (auto-deploy from GitHub) under `*.shikhaibd.com` (`app.shikhaibd.com` + `api.shikhaibd.com`), enabling `HttpOnly, Secure, SameSite=Lax, domain=.shikhaibd.com` JWT cookies + `Authorization: Bearer` support for Expo mobile.
- **UI Libraries & Motion:** Tailwind CSS v4, `lucide-react` / `react-icons`, `motion`, `recharts` (dashboard analytics), `react-hot-toast`, `LenisScroll` (smooth scrolling), `react-fast-marquee` (client logos / testimonials).
- **Mobile-First & Performance:** `next/image` with explicit `sizes` and `priority` on LCP, `dynamic()` imports for non-critical UI (e.g. `CookieConsentBanner`), clean responsive `MobileMenu` + `DesktopNavigation`.

### B. Business Logic & App Modules (from `TubersPlanet-app`)
- **Complete Auth Flow:** Login, Register, Google OAuth, Email Verification OTP, Forgot/Reset Password OTP, Referral Capture cookie, Account Deletion.
- **RBAC & Security:** Role guards (`require-role`), permission constants (`permissions.ts`), `super-admin`, session validation, Zod request validation (`src/lib/validations/*`).
- **Dashboard & Admin Shells:** `DashboardShell`, `DashboardSidebar`, `DashboardHeader`, `DashboardUserMenu`, `AdminSidebar`, `AdminTopbar`.
- **SaaS Operations Modules (Scalable Roadmap):**
  - Users & Deleted Accounts management
  - Coupons & Discounts
  - Affiliate Program (Referral link, commissions, withdrawals)
  - Manual Order Checkout & Admin Approval
  - Support Tickets & Audit Logs
  - Downloadable Invoices (`InvoiceActions.tsx`)
  - Transactional Emails (`nodemailer` templates: verification OTP, password reset OTP, purchase confirmation, manual order approved)
- **EPS Payment Integration:** Direct blueprint from `eps-payment-provider.ts`, `eps-callback.ts`, `EpsCheckoutClient.tsx`, `EpsPaymentStatusPoller.tsx`, and `eps-footer-desktop-dark.png` / `eps-footer-mobile-dark.png` badges!
- **Tracking & Analytics:** Server-Side GTM (`sgtm/` Docker + Nginx), `GtmScripts`, `CookieConsentBanner`, `TrackingPersistence`, `PurchaseTracking`.

### C. SEO, E-E-A-T & Content Engine (from `Tubers-Planet-website`)
- **Real Author E-E-A-T System (`/authors`, `/authors/[slug]`):**
  - Structured `AuthorProfile` data (`authors.ts`): `name`, `role`, `location`, `image`, `shortBio`, `fullBio[]`, `expertise[]`, `credentials[]`, verified `socials` (`sameAs` URLs).
  - Real authors already profiled: **Md Saifur Rahman** (Founder, Full-Stack MERN Developer & 10+ Year SEO Strategist), **Khalid Farhan** (Digital Growth Strategist), **Bonhishikha Majumder** (Media & Content Strategist).
  - `<AuthorBioCard />` rendered at the bottom of every blog article + `Person` JSON-LD on `/authors/[slug]`.
- **Legal & Trust Pages:** `/about`, `/contact`, `/privacy-policy` (GDPR + CCPA/CPRA), `/terms-and-conditions`, `/refund-policy`, `/content-policy`, `/faqs`.
- **Rich Blog Engine (`/blog`, `/blog/[slug]`):**
  - `BlogArticleRenderer.tsx` supporting structured blocks: `paragraph`, `list`, `table` (Comparison Table), `chart`, `stat cards`, `callout`, `checklist`, and `BlogImageSlot` (`next/image` + `aspect-video` + `figcaption`).
  - Category filter + search (`BlogFilterClient.tsx`), Table of Contents, Reading Time, `Article` + `FAQPage` + `BreadcrumbList` JSON-LD.
- **Strict Content Writing Protocol (TubersPlanet Phase 6.5):**
  - **70% Info Content / 30% Money Content** (Comparisons, Alternatives, Reviews, Case Studies).
  - **1,000+ words minimum** (1,500+ for Money/Comparison articles), zero fluff/padding.
  - **Pre-Writing SERP Analysis** + **100% Original Information Gain** (Copyscape safe).
  - **Keyword Placement:** Primary keyword in H1, first 100 words, and at least one H2 + natural NLP/LSI terms (zero stuffing).
  - **Zero Keyword Cannibalization:** `1 Search Intent = 1 Canonical URL`.
  - **Anchor Text Diversity:** 3–4 natural contextual internal links per post, never repeating the exact same anchor text across posts.
  - **GEO (Generative Engine Optimization):** Direct, quotable definition/answer right under every H2 with concrete numbers.
  - **IndexNow Instant Indexing:** `src/lib/seo/indexnow.ts` pinging search engines on publish.
  - **Dynamic `sitemap.ts`** auto-including static routes, published blog posts, docs, and author pages.
- **Product Docs / Knowledge Base (`/docs`, `/docs/[slug]`)** + **Free Tools Hub (`/tools/*`)** for organic lead generation (adapted to BD Coaching Loss Calculator, Online Course Income Calculator, Coaching Score Quiz).

---

## 2. What We EXCLUDE from TubersPlanet (Replaced by Biddaan / Shikhai Standards)

| Excluded from TubersPlanet | What Shikhai Uses Instead |
| --- | --- |
| Thumbnail Credit-Pack Pricing | **Biddaan-style 4-Tier BDT Subscription Pricing** (Essential, Complete, Growth, Scale) |
| Strict No-Refund Policy | **Biddaan-style 2-Month Money-Back Guarantee** on SaaS subscriptions |
| Kelviq & Stripe Payment Gateways | **SSLCommerz + EPS** (Bangladesh local gateways — both sandbox credentials ready) |
| Monolithic Next.js API routes (`src/app/api/*`) as main backend | **Dedicated Express 5 Modular MVC Backends** (`api.shikhaibd.com` & `webbackend.shikhaibd.com`) |
| English-only marketing website | **Biddaan-style Dual-Language Marketing Site** (`/` Bangla + `/en` English + `hreflang` in `webfrontend.shikhaibd.com`), while LMS software (`app.shikhaibd.com` & `api.shikhaibd.com`) stays **English ONLY** |
| YouTube/TikTok thumbnail niche features | **Multi-Tenant LMS/EMS features** (Courses, Batches, Seat Limits, Digital Attendance, Online Exams, Branded Academy Storefront, Mobile App) |
