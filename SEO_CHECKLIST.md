# SEO Checklist — Shikhai (`shikhai.com` / `shikhaibd.com`)

Tailored for a Bangladesh-focused LMS SaaS with **English software UI** and **hybrid English + Bengali (Bangla) website/blog/video content**.

---

## 0. Pre-Launch Indexing Lock (CRITICAL — Update ALL 3 Layers Before Public Launch!)

> **WARNING:** Right now, search engine crawling and indexing are **100% BLOCKED** across the entire workspace.
> When the site is 100% ready for public launch, **do NOT only edit `robots.txt`** — you (or the AI agent) MUST update **ALL 3 layers** in each frontend app, otherwise Google will still refuse to index the site because of the `<meta name="robots">` tag or the `X-Robots-Tag` HTTP header!

### Exact Files Locked Right Now (To Be Unlocked on Launch)

#### A. `app.shikhaibd.com` (Core LMS App — Unlock public course pages, keep `/dashboard/*`, `/login`, `/checkout/*` blocked)
1. **Layer 1 (`robots.txt`)**: `app.shikhaibd.com/public/robots.txt`
   - Currently: `Disallow: /`
   - On launch: Replace with `src/app/robots.ts` (or update `public/robots.txt`) to allow public pages (`/`, `/courses/*`) and disallow private pages (`/dashboard/`, `/api/`, `/checkout/`, `/login`, `/register`).
2. **Layer 2 (HTML Meta Tags)**: `app.shikhaibd.com/src/app/layout.tsx`
   - Currently: `metadata.robots` sets `index: false, follow: false, nocache: true, googleBot: { index: false, follow: false, noimageindex: true }`.
   - On launch: Change to `index: true, follow: true` (and keep `noindex, nofollow` only on private/auth layouts).
3. **Layer 3 (HTTP Response Header)**: `app.shikhaibd.com/next.config.ts`
   - Currently: `headers()` sends `X-Robots-Tag: noindex, nofollow` on `/:path*`.
   - On launch: Remove the global `X-Robots-Tag: noindex, nofollow` header (or restrict it to `/dashboard/:path*`).

#### B. `webfrontend.shikhaibd.com` (Public Marketing Website & Blog — Fully Unlock on Launch)
1. **Layer 1 (`robots.txt`)**: `webfrontend.shikhaibd.com/public/robots.txt`
   - Currently: `Disallow: /`
   - On launch: Allow public crawling (`Allow: /`) and point to `Sitemap: https://shikhai.com/sitemap.xml`.
2. **Layer 2 (HTML Meta Tags)**: `webfrontend.shikhaibd.com/src/app/layout.tsx`
   - Currently: `metadata.robots` sets `index: false, follow: false, nocache: true, googleBot: { index: false, follow: false, noimageindex: true }`.
   - On launch: Change to `index: true, follow: true`.
3. **Layer 3 (HTTP Response Header)**: `webfrontend.shikhaibd.com/next.config.ts`
   - Currently: `headers()` sends `X-Robots-Tag: noindex, nofollow` on `/:path*`.
   - On launch: Remove the `X-Robots-Tag: noindex, nofollow` header completely.

#### C. Backend APIs & Mobile (Keep Blocked Even After Launch!)
- `api.shikhaibd.com/src/app.ts` (`GET /robots.txt` + `X-Robots-Tag: noindex, nofollow`) — **Keep blocked permanently** (REST APIs should not appear in Google Search).
- `webbackend.shikhaibd.com/src/app.ts` (`GET /robots.txt` + `X-Robots-Tag: noindex, nofollow`) — **Keep blocked permanently**.
- `mobile.shikhaibd.com/public/robots.txt` (`Disallow: /`) — Keep blocked unless launching an SEO-indexed web version of the mobile app.

---

## 1. Technical SEO (Next.js App Router)

- [ ] **Canonical URLs**: Set `metadataBase` in root `layout.tsx` (`https://shikhai.com` or `https://shikhaibd.com`) and explicit `alternates.canonical` on every public page to avoid duplicate content across domains/subdomains.
- [ ] **Dynamic `sitemap.xml`**: Implement `src/app/sitemap.ts` dynamically including static pages, published courses (`/courses/[slug]`), and blog posts (`/blog/[slug]`).
- [ ] **`robots.txt`**: Implement `src/app/robots.ts`:
  - Allow public marketing pages, course catalog, course detail pages, and blog.
  - Disallow private dashboards (`/dashboard/*`, `/api/*`, `/checkout/*`, `/login`, `/register`).
- [ ] **Clean URL Slugs**: Use readable, hyphenated lowercase slugs (e.g., `/courses/full-stack-web-development-bangla`, `/blog/how-to-sell-online-courses-in-bangladesh`).
- [ ] **HTTPS & Redirects**: Enforce HTTPS and 301 redirect `www` -> non-`www` (or vice versa) consistently.
- [ ] **Core Web Vitals**:
  - Use `next/image` with proper `width`, `height`, `sizes`, and `priority` on hero/LCP images.
  - Use `next/font/google` (e.g., `Inter` / `Plus_Jakarta_Sans` for English + `Hind_Siliguri` or `Noto_Sans_Bengali` for Bangla text) to prevent Cumulative Layout Shift (CLS).
  - Lazy-load embedded YouTube/Vimeo Bangla videos (facade pattern) so initial page load stays fast.

---

## 2. Bilingual & Bangladesh Market SEO

- [ ] **Dual-Language URL Routing (Biddaan-Inspired Pattern):**
  - Root domain (`/`, `/pricing`, `/blog/*`) = **Bangla (`<html lang="bn">`)**
  - `/en` prefix (`/en`, `/en/pricing`, `/en/blog/*`) = **English (`<html lang="en">`)**
  - Add reciprocal `hreflang` tags (`bn-BD`, `en`, `x-default`) on every public page so Google serves the right language version.
- [ ] **HTML `lang` Attribute**: Set `<html lang="bn">` on Bangla routes and `<html lang="en">` on `/en` routes so search engines and screen readers parse Bengali & English scripts accurately.
- [ ] **Keyword Strategy (English + Banglish + Bangla)**:
  - English: *"LMS software Bangladesh"*, *"sell online courses in Bangladesh"*, *"online course platform BD"*, *"coaching management software Bangladesh"*.
  - Bangla: *"অনলাইন কোর্স প্ল্যাটফর্ম"*, *"কোর্স সেলিং ওয়েবসাইট"*, *"এলএমএস সফটওয়্যার বাংলাদেশ"*.
- [ ] **Local Trust Signals**: Display BDT (৳) pricing options alongside USD, mention local payment methods (bKash, Nagad, SSLCommerz), and include Bangladesh contact/support details.

---

## 3. On-Page SEO

- [ ] **Unique Title Tags** (50–60 chars): `<Page Title> | Shikhai — Online Course & LMS Platform`
- [ ] **Compelling Meta Descriptions** (140–160 chars) with clear value proposition and CTA.
- [ ] **Heading Hierarchy**: Strictly one `<h1>` per page, followed by logical `<h2>` and `<h3>` structure.
- [ ] **Image Alt Text**: Descriptive `alt` attributes on all course thumbnails, instructor avatars, and UI screenshots.
- [ ] **Internal Linking**: Cross-link blog articles -> feature pages -> live course catalog -> instructor signup CTA.

---

## 4. Structured Data (JSON-LD Schema)

Add `<script type="application/ld+json">` on relevant public pages:

- [ ] **`Organization` & `WebSite`** (Homepage): Brand name, logo, domain, social profiles, `SearchAction`.
- [ ] **`SoftwareApplication`** (SaaS Landing Page): Name, category (`EducationalApplication`), pricing offers.
- [ ] **`Course`** (Course Detail Pages): Course name, description, provider (`Shikhai`), instructor, price/currency (`BDT`/`USD`).
- [ ] **`BlogPosting` / `Article`** (Blog Posts): Headline, author, `datePublished`, `dateModified`, `inLanguage` (`en` or `bn`), featured image.
- [ ] **`VideoObject`** (Pages with embedded Bangla explainer videos): Name, description, thumbnail URL, upload date, embed URL.
- [ ] **`FAQPage`** (Pricing / Landing Pages): Common instructor & student questions.
- [ ] **`BreadcrumbList`**: Home -> Courses -> Category -> Course Title.

---

## 5. Social Sharing (Open Graph & Twitter Cards)

- [ ] Configure `openGraph` (`title`, `description`, `url`, `siteName`, `images` 1200x630px, `type`) in Next.js `generateMetadata()`.
- [ ] Configure `twitter` (`card: "summary_large_image"`, `title`, `description`, `images`).
- [ ] Test shared links using Facebook Sharing Debugger (huge traffic source in Bangladesh) and LinkedIn Post Inspector.

---

## 6. Analytics, Indexing & Monitoring

- [ ] Verify domain in **Google Search Console** and submit `sitemap.xml`.
- [ ] Set up **Google Analytics 4 (GA4)** for conversion tracking (signups, course enrollments, demo requests).
- [ ] Set up **Meta Pixel** (for Bangladesh Facebook ad retargeting when launching SaaS marketing).
- [ ] Monitor 404s, crawl errors, and mobile usability monthly.

---

## 7. Video, Social & Community Marketing Plan

- [ ] Execute the 20 targeted Bangladesh creator/educator video & social post topics in [MARKETING_CONTENT_PLAN.md](./MARKETING_CONTENT_PLAN.md) (Reels/Shorts, YouTube demos, and targeted Facebook Group value posts).
