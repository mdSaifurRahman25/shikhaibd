# Master Project Plan — Shikhai (`shikhai.com` / `shikhaibd.com`)

---

## Core Strategic Vision: Unified Dual-Purpose Build

We are building **one cohesive, production-grade platform** that achieves **two goals simultaneously**:

1. **100% Programming Hero Assessment Compliance** (Deadline: **24 December 2026, 11:59 PM BST**) — Meets every mandatory requirement cleanly, with modular, readable, interview-explainable code.
2. **Launch-Ready Multi-Tenant Subscription LMS SaaS** — Designed from day one so that immediately after submitting to Programming Hero, Shikhai is ready to market to Bangladeshi teachers, mentors, and coaching centers on a **SaaS subscription model** (each instructor gets their own branded academy storefront, creates & sells courses, manages students, and scales into custom website + mobile app tiers).

> **Architectural Balance Rule:** Every SaaS enhancement we include in Phase 1 (multi-tenant `academySlug`, subscription plan tiers, polished marketing landing page, BDT/USD currency support) must remain **clean, simple, and 100% explainable in a live technical interview** — zero unnecessary bloat or over-engineering.

---

## Phase 1: Immediate Priority — Assessment MVP + Market-Ready SaaS Foundation

**Goal:** Build, deploy, and submit a production-grade Full-Stack Multi-Tenant LMS using **`app.shikhaibd.com`** (Client) and **`api.shikhaibd.com`** (Server), plus record two 8–12 minute teaching videos — polished enough to begin marketing right after submission.

- **Deadline:** 24 December 2026, 11:59 PM (BST)
- **Submission Form:** https://forms.gle/TJHksQKY38cZ6DxW7
- **Strict Rules:**
  - Only the **first submission** counts (no multiple submissions).
  - Do **not** contact any Programming Hero team member for task help.
  - Candidate must be able to explain every file, function, and architectural decision in the interview.

---

### Task 1: Full-Stack Web App Checklist (`app.shikhaibd.com` + `api.shikhaibd.com`)

#### 1. Database & Multi-Tenant-Ready Models (`api.shikhaibd.com`)
- [ ] `users`: `name`, `email`, `phone`, `isPhoneVerified`, `passwordHash`, `googleId`, `role` (`student` | `instructor` | `admin`), `isBlocked`, `avatar`, `academyName`, `academySlug` (unique multi-tenant subdomain `<slug>.shikhaibd.com`), `customDomain` (optional white-label custom domain e.g. `jahangirkabir.com`, verified flag), `academyBrand` (logo, banner, bio, contact), `subscriptionPlan` (`free` | `essential` | `complete` | `growth` | `scale`), `subscriptionStatus` (`active` | `trial` | `expired`), `createdAt`
- [ ] `courses`: `title`, `slug`, `description`, `category`, `level` (`beginner` | `intermediate` | `advanced`), `price`, `currency` (`BDT`), `seatLimit`, `enrolledCount`, `instructorId`, `academySlug`, `thumbnail`, `modules` (`[{ title, lessons: [{ title, videoUrl, duration, isFreePreview }] }]`), `isPublished`, `createdAt`
- [ ] `enrollments`: `studentId`, `courseId`, `instructorId`, `amount`, `status` (`Pending` | `Paid` | `Approved` | `Completed` | `Cancelled`), `paymentTransactionId`, `createdAt`
- [ ] `payments`: `enrollmentId`, `studentId`, `courseId`, `paymentType` (`course_enrollment` | `saas_subscription`), `provider` (`sslcommerz` | `eps`), `transactionId`, `amount`, `currency`, `verified`, `paidAt`
- [ ] `supportTickets`: `userId`, `subject`, `message`, `status` (`Open` | `In Progress` | `Resolved`), `adminReply`, `createdAt`
- [ ] Seed script for realistic Bangladeshi + international demo courses, instructor academies (e.g., `jahangirkabir.shikhaibd.com`), and test accounts (`student`, `instructor`, `admin`).

#### 2. Public Marketing, Multi-Tenant Subdomain & Custom Domain Storefronts (`app.shikhaibd.com`)
- [ ] **Wildcard Subdomain & Custom Domain Routing (`middleware.ts`):**
  - Day 1: Instructor gets `<slug>.shikhaibd.com` (e.g., `jahangirkabir.shikhaibd.com`) — browser URL stays `https://jahangirkabir.shikhaibd.com`.
  - Day 15+: Instructor attaches their own custom domain (e.g., `jahangirkabir.com`) — Next.js uses `NextResponse.rewrite()` so browser URL stays `https://jahangirkabir.com` (100% white-label!).
  - Fallback path `/academy/[academySlug]` also renders the same tenant storefront for local/preview convenience.
- [ ] **Professional SaaS Homepage (`/`)**: Hero showcasing Shikhai LMS SaaS (for both instructors launching their own academy & students enrolling in courses), featured courses, how it works, SaaS subscription pricing section (Essential / Complete / Growth / Scale in BDT ৳ with 2-month money-back guarantee), embedded Bangla/English explainer video section, and CTA.
- [ ] **Course Marketplace (`/courses` & tenant `/courses`)**: Server-side Search, Filter (category, level, price range), Sort (newest, price, popular), and Pagination.
- [ ] **Course Details & Video Lesson Player (`/courses/[slug]` & `/learn/[slug]`)**: Full details, instructor academy badge, remaining seats indicator (`seatLimit - enrolledCount`), Enroll & Pay CTA, and gated Video Lesson Player unlocked only for `Paid`/`Approved` enrolled students.
- [ ] **SaaS Pricing Page (`/pricing`)**: Clear Biddaan-style 4-tier BDT subscription tiers (Essential, Complete, Growth, Scale — Website + LMS + Mobile App add-on) with **2-month money-back guarantee** and SSLCommerz / EPS checkout ready for BD market outreach.

#### 2. Authentication, Better Auth, JWT & RBAC
- [ ] Email + password registration & login (`bcryptjs` password hashing) + Forgot/Reset Password OTP.
- [ ] **Better Auth** (`better-auth` + `@better-auth/mongo-adapter` + `better-auth/react`) for Google OAuth identity verification (using isolated `better_auth_*` collections so zero conflict with Mongoose `users`), seamlessly bridged to our server-issued JWT.
- [ ] Server-issued JWT stored in **HttpOnly, Secure, SameSite Cookie** (documented with security reasoning in `README.md`) + Bearer token support for Expo mobile.
- [ ] `verifyToken` middleware on all private routes (also rejects blocked users).
- [ ] Role-checking middleware (`verifyRole("admin")`, `verifyRole("instructor")`, `verifyRole("moderator")`, `verifyRole("support")`, `verifyRole("student")`).
- [ ] Unified `/login` route for all roles + automatic redirect to role dashboard or `/login?redirect=<path>` return flow.

#### 3. CRUD, Listing & Validation
- [ ] **Courses CRUD**: Public browse/details; Instructor create/update/delete with strict server-side ownership check (`course.instructorId === req.user.id`); Admin view/manage all.
- [ ] **Enrollments CRUD**: Student create (via checkout) / view own / cancel pending; Instructor view students in own courses & update status (`Paid` -> `Approved` -> `Completed` / `Cancelled`); Admin view all.
- [ ] **Server-Side Course Listing API** (`GET /api/v1/courses`):
  - Search (`q` on title/description)
  - Filter (`category`, `level`, `minPrice`, `maxPrice`)
  - Sort (`price_asc`, `price_desc`, `newest`, `popular`)
  - Pagination (`page`, `limit`, `total`, `totalPages`)
- [ ] Input validation on both client and server (e.g., `zod`).

#### 4. Enrollment & Payment Flow (Sandbox)
- [ ] Full flow: Browse Courses -> Course Details -> Enroll / Checkout -> Online Payment (**SSLCommerz / EPS Sandbox**) -> Server-Side Payment Verification -> Save Verified Payment & Update Enrollment Status.
- [ ] **Mandatory Server-Side Business Rules:**
  1. **No Double Enrollment**: Reject if the student already has an active (`Pending`/`Paid`/`Approved`/`Completed`) enrollment for the same course.
  2. **Seat Limit Enforcement**: Reject if `course.enrolledCount >= course.seatLimit` (use atomic check/increment to prevent overselling).
- [ ] Student sees enrollment & payment history; Admin sees all payment records.

#### 5. Role-Based Dashboards (Real Database Data)
- [ ] **Student Dashboard** (`/dashboard/student`):
  - Stats overview (enrolled courses, total spent, completed courses).
  - My Enrollments table with status badges & payment history.
- [ ] **Instructor Dashboard** (`/dashboard/instructor`):
  - Stats overview (total courses, total enrolled students, total earnings).
  - Manage My Courses (Create, Edit, Delete).
  - Enrolled Students management (Approve / Complete / Cancel).
- [ ] **Admin Dashboard** (`/dashboard/admin`):
  - Stats overview (total users, courses, enrollments, total revenue + chart).
  - User Management (view all users, change role, block/unblock user).
  - All Courses, Enrollments, and Payments overview.

#### 6. UI, Deployment & Repo Standards
- [ ] Responsive layout across mobile, tablet, and desktop.
- [ ] Proper loading skeletons, empty states, and error states on all pages.
- [ ] Live deployment:
  - Client (`app.shikhaibd.com`) -> Vercel (or VPS)
  - Server (`api.shikhaibd.com`) -> Render / Railway / VPS
  - Database -> MongoDB Atlas
- [ ] Verify reloading any private route on the live site works with zero 404s.
- [ ] Public GitHub repositories for Client and Server with clean, meaningful commit history.
- [ ] Comprehensive `README.md` with: Problem & Solution, Roles & Features, Tech Stack, Live Links, Demo Credentials (all 3 roles), Token Storage location & why, Key Architecture Decision & why.

#### 7. Optional Bonus Enhancements (Time Permitting)
- [ ] Downloadable payment receipt / invoice (PDF / printable).
- [ ] Course thumbnail image upload (Cloudinary / ImgBB).

---

### Task 2: Teaching & Code Demonstration Videos (8–12 min each)

- **Language:** Bengali (technical terms & code in English).
- **Recommended Topic:** **JWT Authentication & Role-Based Access Control (RBAC) in Shikhai LMS** *(Alternative: Server-Side Payment Verification & Double-Enrollment Prevention)*.
- **Video 1 (Theory — 8–12 min):**
  - What JWT & RBAC are and how they work (Header, Payload, Signature).
  - Real-life analogy (University ID card + Department Access Pass).
  - Why it matters in real-world SaaS apps.
  - How Shikhai uses `verifyToken` + `verifyRole` to protect Student, Instructor, and Admin routes.
- **Video 2 (Hands-on Coding — 8–12 min):**
  - Live walkthrough & implementation of JWT login cookie, `verifyToken`, `verifyRole`, and ownership checks in `api.shikhaibd.com` + protected route redirect in `app.shikhaibd.com`.
  - Common beginner mistakes (storing JWT carelessly, trusting client-sent `role` or `userId`, forgetting server-side ownership checks) and how to avoid them.
- **Upload:** Unlisted YouTube or Google Drive (open view access).

---

### Final Submission Checklist (Google Form)
- [ ] Live Client URL & Live Server URL
- [ ] Public GitHub Repository URLs (Client & Server)
- [ ] Test login credentials for Student, Instructor, and Admin
- [ ] One-line summary of the project topic and roles
- [ ] Video 1 link & Video 2 link (verified view access in incognito)

---

## Phase 2: Full SaaS Ecosystem Roadmap (`shikhai.com` / `shikhaibd.com`)

After completing the assessment submission, expand the remaining services into the full Bangladesh-focused LMS SaaS:

1. **Public Website & CMS (`webfrontend.shikhaibd.com` + `webbackend.shikhaibd.com`)**
   - **Dual-language routing**: Root domain (`/`) in **Bangla**, and `/en` in **English** (with reciprocal `hreflang` tags).
   - Marketing site + Bangla/English SEO blog (10 clustered pillar articles — see `KEYWORD_RESEARCH.md`) + embedded Bangla walkthrough videos.
   - Multi-tenant landing pages (`tenantSlug`) for instructors/academies.
   - Coaching Center feature showcase (digital attendance, online exams, batch management, seat limits, BDT subscription tiers).
   - Full SEO implementation (see `SEO_CHECKLIST.md`).
2. **Core LMS SaaS Upgrades (`app.shikhaibd.com` + `api.shikhaibd.com`)**
   - Multi-tenancy (custom subdomains like `academy.shikhaibd.com`).
   - Curriculum builder (Modules, Video Lessons, Quizzes, Assignments, Drip Content).
   - Live Bangladesh payment gateways (SSLCommerz Live, bKash, Nagad).
   - Automated certificates, coupon codes, affiliate/referral tracking, SMS/email notifications.
3. **Mobile App (`mobile.shikhaibd.com`)**
   - Expo React Native app for students (course video playback, push notifications, offline progress sync).
   - Secure token storage via `expo-secure-store`.
4. **Multi-Tenant Storefront Template Library (50–100 Switchable Themes — Planned Future Phase)**
   - **Problem Solved:** Prevents 1,000+ hosted academies from having identical-looking landing pages (Shopify/Teachable-style storefront differentiation).
   - **Template Marketplace / Selector inside Academy Workspace (`Templates` tab):**
     - Curated library of **50–100 distinct landing page templates** categorized by niche (Coaching Center, HSC/Admission Batch, Madrasa/Islamic Academy, Tech/Coding Bootcamp, Spoken English, Skill & Freelancing, Minimalist Personal Brand, etc.).
     - Each template defines its own **Hero layout, Color Palette / Theme Tokens, Typography pairing, Course Card style, Testimonials/FAQ/Instructor Bio sections, and Light/Dark mode variants**.
     - **1-Click Live Preview & Instant Switching:** Academy owners can preview any template with their real courses & branding, switch anytime without losing courses/students/data, and optionally customize primary accent colors, hero copy, and banner images.
     - **Tiered Access (Optional Monetization):** Starter templates included on Free/Essential plans, and premium niche templates unlocked on Growth/Scale plans.
   - **Architecture Note:** Store `academyBrand.templateId` + `academyBrand.themeConfig` (JSON overrides) in `User` model (`api.shikhaibd.com`), and render dynamically via a modular template registry in `app.shikhaibd.com` (`src/components/academy/templates/`).
