# ShikhaiBD — Multi-Tenant Website CMS, SEO Engine & Template Library (A-to-Z Blueprint)

> **Status:** Completed & Deployed (Phases 1–4 + Visual Block Builder)  
> **NEXT PRIORITY (Before Client Meeting):** Finalize **ShikhaiBD Pricing & Client Charging Model** (Profit-margin protected BDT pricing covering VPS/storage, AI token usage, payment gateway fees, setup fee, monthly/yearly SaaS tiers, and custom domain add-on).
> **Backend Location:** `api.shikhaibd.com` (`src/modules/cms/*` — Modular MVC)  
> **Frontend Location:** `app.shikhaibd.com` (Storefront Template Engine + Owner CMS Dashboard)  
> **Reference Standards:** `Tubers-Planet-website` (SEO, Rich Blog, Docs, Site Settings, IndexNow, JSON-LD) + `DESIGN_SYSTEM.md`

---

## 1. Multi-Tenant Database Architecture (Organized & Isolated)

ShikhaiBD uses the **Shared Database, Separate Domain Collections with `ownerId` Isolation** SaaS pattern (MongoDB/Mongoose).  
Why not put everything in one collection? Separating each domain into its own collection keeps queries fast, avoids MongoDB's 16MB document limit, allows clean compound indexes, and keeps **Software/LMS data** strictly separate from **Website/CMS data**.

### Layer A — Core LMS / Software Collections (Existing, Untouched)
- `users` — `{ email, tenantScope }` compound unique index
- `courses` — Courses, curriculum modules, video lessons, pricing
- `enrollments` — Student enrollments & progress
- `payments` — SSLCommerz & EPS transactions
- `certificates` — Issued PDF certificates
- `announcements` — Course announcements
- `ai_knowledge` — Per-academy AI Study Brain
- `support_tickets` — Platform & Student support tickets

### Layer B — Multi-Tenant Website & CMS Collections (New, Strictly Scoped by `ownerId`)

| Collection Name | Purpose | Key Indexes |
| :--- | :--- | :--- |
| **`tenant_site_settings`** | 1 doc per academy: selected `templateId`, `themeOverrides`, homepage hero/sections config (show/hide & order), Header nav links, Footer config, Global SEO defaults, **`allowIndexing` (default `false` — No-Index until ready) & `allowFollow` (default `false` — No-Follow toggle)**, GTM/Pixel IDs, Social/WhatsApp links, IndexNow key | `{ ownerId: 1 }` (unique) |
| **`tenant_blog_posts`** | Academy blog articles: `draft` / `scheduled` (`scheduledAt`) / `published`, category, author, reading time, `targetKeyword`, `keywords`, `seoTitle`, `seoDescription`, `canonicalUrl`, `noIndex`, `featuredImage` (`url`, `alt`), `keyTakeaways`, rich `sections` (paragraphs, lists, comparison tables, stat cards, callouts, checklists), `faqs` | `{ ownerId: 1, slug: 1 }` (unique), `{ ownerId: 1, status: 1, scheduledAt: 1 }` |
| **`tenant_doc_articles`** | Academy Knowledge Base / Help Docs: `draft` / `published`, category, `order`, `summary`, `sections`, SEO meta | `{ ownerId: 1, slug: 1 }` (unique), `{ ownerId: 1, category: 1, order: 1 }` |
| **`tenant_pages`** | Editable standard & custom pages (`about`, `contact`, `privacy-policy`, `terms`, `refund-policy`, + custom landing pages): `status`, structured blocks/content, SEO meta | `{ ownerId: 1, slug: 1 }` (unique) |
| **`tenant_leads`** | Storefront Contact Form messages + Newsletter subscribers (`type: "contact" | "newsletter"`, `status: "new" | "read" | "replied"`) | `{ ownerId: 1, type: 1, createdAt: -1 }` |
| **`tenant_redirects`** | 301 SEO redirects when an academy changes a blog/page slug (`fromPath` -> `toPath`, `statusCode: 301`) | `{ ownerId: 1, fromPath: 1 }` (unique) |

---

## 2. Value-Added Improvements Included (Missed Essentials)

1. **Live On-Page SEO Score & Checklist (Inside Blog Editor):** Guides non-technical academy owners in real time (1 H1, Primary Keyword in Title & first 100 words, 1,000+ word guidance, Meta Title/Desc length, Featured Image Alt Text, FAQ presence).
2. **Template Live Preview Before Publishing:** Owners can preview any template via `?previewTemplate=<id>` on their storefront before clicking **Activate**, so live students never see an unfinished switch.
3. **Homepage Section Controls (Show/Hide & Order):** Owners can toggle individual homepage sections (Hero, Stats, Featured Courses, Why Us, Testimonials, Blog Preview, FAQ, CTA) without changing code.
4. **Author E-E-A-T Profiles:** Blog posts automatically link to real academy instructors/authors with `Person` JSON-LD and author bio cards.
5. **301 Slug Redirects:** Prevents 404s and preserves Google ranking if a blog or page URL is ever edited.
6. **Zero-Cron Scheduled Publishing + IndexNow:** Posts with `status: "scheduled"` and `scheduledAt <= now` automatically go live at query time (and appear in `sitemap.xml`), plus one-click IndexNow ping on publish.

---

## 3. Initial 5 Templates (Phase 2) + Scalable Registry (50–100 Ready)

Every template registers in a central **Template Registry** (`app.shikhaibd.com/src/templates/registry.ts`) and consumes the exact same standardized `TenantStorefrontData` prop contract (SiteSettings, Courses, Blogs, Docs, Pages). Switching templates **never loses any data**.

### Launch Templates (Initial 5)

| # | Template ID | Display Name | Visual Style & Palette | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `editorial-emerald` | **Editorial Emerald** | Warm Cream (`#FAF9F5`), Forest Emerald (`#1B6B44`), Ink Charcoal (`#111827`), Editorial Serif/Sans typography (current ShikhaiBD design) | Academic, IELTS/English, structured learning portals |
| **2** | `indigo-horizon` | **Indigo Horizon** | Deep Midnight Slate (`#0B1120`), Electric Indigo (`#6366F1`) & Cyan (`#06B6D4`), sleek SaaS cards (original `DESIGN_SYSTEM.md` design) | Tech, Programming, Freelancing & Modern Skills academies |
| **3** | `creator-pulse` | **Creator Pulse** | Obsidian Black (`#050817`), Neon Pink (`#EC4899`) & Royal Purple (`#9333EA`) gradients, soft glow backdrops, high-conversion cards (`Tubers-Planet-website` style) | Solo Creators, YouTubers, Digital Marketing & High-Ticket Coaches |
| **4** | `classic-institution` | **Classic Institution** | Royal Navy (`#0F2544`), Heritage Gold (`#C89B3C`), Crisp Ivory (`#FCFBFA`), dignified academic seal & noticeboard layout | Schools, Colleges, Madrasas & Traditional Institutions |
| **5** | `coaching-hub` | **Coaching Hub** | Clean White (`#FFFFFF`), Electric Cobalt (`#1D4ED8`) & Energetic Amber (`#F59E0B`), batch/result/success-story conversion layout | Admission Coaching, BCS/Job Prep & Batch-Based Centers |

### Future Expansion Roadmap (Post-Phase 4)
- **Templates 6–100:** Drop-in modular folders under `src/templates/<template-id>/`

---

## 4. Non-Negotiable SEO Guardrails (Enforced Across ALL Templates)

- **Server-Side Rendered (SSR)** storefront pages (no empty client-only shells).
- **Per-Tenant Dynamic `/sitemap.xml`** (auto-resolves tenant subdomain or custom domain; includes Home, Courses, Published Blogs, Published Docs, Published Pages; excludes `noIndex: true`).
- **Per-Tenant Dynamic `/robots.txt`** (respects global pre-launch guard & tenant `allowIndexing` toggle + points to tenant's own `Sitemap: https://<host>/sitemap.xml`).
- **Automated JSON-LD (`@graph`):** `Organization` (raster PNG/WebP logo + `sameAs` socials), `WebSite`, `Course` (on course pages), `Article` + `FAQPage` + `BreadcrumbList` (on blog posts), and `Person` (on author cards).
- **Strict Heading Hierarchy:** Exactly one `<h1>` per page, semantic `<header>`, `<main>`, `<article>`, `<nav>`, `<footer>`.
- **Core Web Vitals:** `next/image` with proper `sizes` & `priority` on above-the-fold hero, `next/font/google`, zero layout shift (`CLS = 0`), 100% Mobile-First.
- **White-Label Privacy:** Zero ShikhaiBD branding or third-party vendor names exposed on tenant storefronts.

---

## 5. Phased Implementation Plan (Incremental Commits)

### Phase 1: Backend CMS & SEO Foundation (`api.shikhaibd.com`)
- Create `src/modules/cms/` (Modular MVC):
  - Models: `tenantSiteSetting.model.ts`, `tenantBlogPost.model.ts`, `tenantDocArticle.model.ts`, `tenantPage.model.ts`, `tenantLead.model.ts`, `tenantRedirect.model.ts`
  - Validations (Zod): `cms.validation.ts`
  - Services: `cms.service.ts` (strict `ownerId` ownership checks, scheduled post auto-visibility, IndexNow helper)
  - Controllers & Routes:
    - Owner Private APIs (`/api/v1/cms/manage/*` — `verifyToken`, `verifyRole("instructor", "admin")`)
    - Public Storefront APIs (`/api/v1/cms/public/:academySlug/*` & `/api/v1/cms/public/domain/:host/*`)
- Verify with `npx tsc --noEmit`.

### Phase 2: Modular Template Engine & 3 SEO Templates (`app.shikhaibd.com`)
- Build `src/templates/types.ts` & `src/templates/registry.ts`
- Build shared SEO utilities: `src/lib/tenant-seo.ts` (JSON-LD builders, Metadata generator)
- Build dynamic per-tenant `/sitemap.xml` & `/robots.txt` routes aware of `Host` header
- Build the 3 complete templates (Navbar, Hero, Courses, Features, Testimonials, Blog Preview, Footer, Blog Detail, Docs Detail, Custom Page):
  1. `editorial-emerald`
  2. `indigo-horizon`
  3. `creator-pulse`
- Wire `app.shikhaibd.com/src/app/academy/[academySlug]/*` and `domain/[host]/*` to render the active template (with `?previewTemplate=` support).
- Verify with `npx tsc --noEmit` & `npm run build`.

### Phase 3: Academy Owner Dashboard — Template Library & Website Settings (`app.shikhaibd.com`)
- Add **Website & CMS** group to Academy Owner Sidebar (`app.shikhaibd.com/dashboard`):
  - **Templates** tab: Visual gallery of the 3 templates (with "Live Preview" & "Activate" 1-click switch + Brand Color overrides & Homepage Section toggles).
  - **Website Settings** tab: Header Nav builder, Footer builder (Quick/Resource links, copyright, description), Global SEO (Default Title, Title Template, Meta Desc, OG Image, Indexing Toggle), GTM/Pixel IDs, Social/WhatsApp links.
- Verify with `npx tsc --noEmit` & `npm run build`.

### Phase 4: Academy Owner Dashboard — Blog, Docs, Pages & Leads CMS (`app.shikhaibd.com`)
- **Blog Manager:** List + filter (`draft` / `scheduled` / `published`), Rich Block Editor (Paragraph, Heading, List, Table, Stat Cards, Callout, Checklist, FAQ), Featured Image upload + Alt text, **Live On-Page SEO Score Checklist**, Schedule picker, and IndexNow ping button.
- **Docs Manager:** Category + Order + Draft/Published editor.
- **Pages & Redirects Manager:** Edit About/Contact/Legal/Custom pages + 301 Redirects table.
- **Leads & Newsletter Inbox:** View/manage Contact form submissions & export Newsletter subscribers.
- Verify with `npx tsc --noEmit` & `npm run build`.
