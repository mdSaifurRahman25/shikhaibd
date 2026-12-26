# AGENTS.md — Shikhai (shikhai.com / shikhaibd.com)

This file defines mandatory rules, context, and conventions for AI coding agents working in `E:\real-projects\shikhaibd`.

---

## 1. Strict Token & File Safety Rules

- **NEVER read, scan, grep, or traverse `node_modules/`** in any folder. Reading `node_modules` burns excessive tokens and exhausts usage limits.
- **NEVER read build/cache directories**: `.next/`, `dist/`, `.expo/`, or full `package-lock.json` files (only inspect small top-level snippets if strictly required).
- **NEVER commit or expose `.env` files or secrets** (MongoDB URI, JWT secrets, Stripe/SSLCommerz keys, Google OAuth secrets).

---

## 2. Project Identity & Scope

- **Brand / Domain**: Shikhai (`shikhai.com` / `shikhaibd.com`)
- **Product**: Full-Stack Learning Management System (LMS) SaaS for the Bangladeshi market.
- **Explicit Scope Boundary**: Strictly LMS (course creation, enrollment, student management, payments). **No IELTS module or branding.**
- **Language Strategy**:
  - **Software / Dashboard UI (`app.shikhaibd.com`)**: English (primary audience is educated instructors and learners).
  - **Public Website / Marketing / Blogs (`webfrontend.shikhaibd.com`)**: Hybrid English + Bengali (Bangla) — e.g., English UI/headings with Bangla blogs, localized copy, and embedded Bangla explainer videos.

---

## 3. Workspace & Multi-Repo Structure

Each subfolder is an independent Git repository (do **not** mix their git histories):

| Folder | Role | Tech Stack | Dev Port |
| --- | --- | --- | --- |
| `E:\real-projects\shikhaibd` (root) | Planning, Architecture, SEO, Agent Docs | Markdown | — |
| `api.shikhaibd.com` | Core LMS REST API | Node.js, Express 5, TypeScript (ESM `NodeNext`), MongoDB/Mongoose | `5000` |
| `app.shikhaibd.com` | Core LMS Web App (Student/Instructor/Admin) | Next.js 16 (App Router), React 19, Tailwind CSS v4, TypeScript | `3000` |
| `webbackend.shikhaibd.com` | Marketing/CMS & Tenant Pages Backend | Node.js, Express 5, TypeScript (ESM `NodeNext`), MongoDB/Mongoose | `5001` |
| `webfrontend.shikhaibd.com` | Public Marketing Website & Blog | Next.js 16 (App Router), React 19, Tailwind CSS v4, TypeScript | `3001` |
| `mobile.shikhaibd.com` | Mobile Companion App | Expo (React Native), Expo Router, TypeScript | Expo |

---

## 4. Coding Standards & Interview Readiness

> **Critical Rule (Programming Hero Assessment):** Every file, function, middleware, and architectural decision must be clean, modular, readable, and easy to explain line-by-line in a technical interview.

- **No over-engineering**: Prefer clear, idiomatic, well-typed code over clever abstractions.
- **Backend ESM Imports**: Both `api.shikhaibd.com` and `webbackend.shikhaibd.com` use `"type": "module"` with `"module": "NodeNext"`. Always include `.js` extensions on relative imports (e.g., `import app from "./app.js";`).
- **Modular Feature Folders & Shared Types**:
  - Organize backend code by domain under `src/modules/<feature>/` (`*.model.ts`, `*.service.ts`, `*.controller.ts`, `*.routes.ts`, `*.validation.ts`).
  - Maintain a dedicated **`src/types/`** folder across **all 5 projects** (`api`, `app`, `webbackend`, `webfrontend`, `mobile`) with domain-separated type files (e.g., `common.types.ts`, `auth.types.ts`, `course.types.ts`, `enrollment.types.ts`, `payment.types.ts`, `express.d.ts`).
- **UI Component Library**: Use **shadcn/ui** (`https://ui.shadcn.com/`) + Tailwind CSS v4 on both Next.js frontends (`app.shikhaibd.com` and `webfrontend.shikhaibd.com`) with our Option A Dark Indigo/Cyan theme.
- **Validation**: Validate all user inputs on **both** client and server.
- **Security & Business Rules (Enforced Server-Side)**:
  - Verify JWT on every private endpoint (`verifyToken`).
  - Enforce RBAC via role middleware (`verifyRole("admin")`, `verifyRole("instructor")`, etc.).
  - Enforce record ownership on update/delete (instructors can only modify their own courses).
  - Verify payments on the server before marking an enrollment as `Paid` / `Approved`.
  - Prevent double-enrollment for the same `(studentId, courseId)` and enforce `seatLimit` capacity.
- **Frontend UX, Mobile-First & Performance (NON-NEGOTIABLE)**:
  - **100% Mobile-Friendly (Mobile-First)** across every web page, dashboard, modal, and table (mobile, tablet, desktop) — no exceptions.
  - **Fast-Loading & Core Web Vitals Optimized**: Use `next/image` with proper `sizes`, `next/font/google`, dynamic imports for heavy client widgets, minimal client JS, and fast API queries — no exceptions.
  - Always handle **loading**, **empty**, and **error** states.
  - **Skeleton Loaders Only (NO Page/Tab Spinners)**: For every page, dashboard tab, panel, table, or data-fetching view, ALWAYS render layout-matching shimmer skeletons (`src/components/ui/Skeleton.tsx` — `Skeleton`, `WorkspaceSkeleton`, `DashboardContentSkeleton`, `TableSkeleton`) while loading data. **NEVER use a centered spinning loader (`Loader2` / spinner + "Loading...") as a page or tab loading state** (reserve small button spinners strictly for in-flight form submit/save actions).
  - **Toast Notifications (`bottom-right`, Zero Layout-Shift)**: Always provide clear `toast.success(...)` and `toast.error(...)` feedback (`react-hot-toast`, positioned `bottom-right`) on every meaningful user interaction (login, logout, signup, OTP sent/verified, password reset, CRUD actions, approvals, settings saves, support tickets). **Do NOT render duplicate inline red/green alert banners above forms** that cause layout shift / vertical shaking — reserve inline UI feedback strictly for field-level validation (e.g., always-visible password strength checklist or red input borders).
  - **White-Label Infrastructure Privacy**: Never expose third-party backend/infrastructure vendor names (e.g., `Cloudinary`, `Bunny.net`, `Bunny Stream`, `MongoDB`, `Nodemailer`, `Coolify`) in user-facing UI labels, helper text, or API error messages. Always present everything cleanly under **ShikhaiBD** branding.
  - Private routes must redirect unauthenticated users to `/login?redirect=<intended-path>` and return them after login.
  - Reloading any private route in production must never return a 404.
- **Backend Architecture & Payments (STRICT)**:
  - Strictly follow **Modular MVC Architecture** (`model`, `controller`, `routes`, `service`/`validation`) in both `api.shikhaibd.com` and `webbackend.shikhaibd.com`.
  - **Payment Gateways**: Integrate **SSLCommerz** and **EPS** ONLY (Bangladesh local market). **Do NOT integrate Stripe or Kelviq.**
- **Design & Reference Priority Hierarchy**:
  - **Priority #1 (90%) — `TubersPlanet-app` & `Tubers-Planet-website`**: Visual theme, dark UI, layout structure, business logic modules (auth, RBAC, affiliate, coupons, support, audit logs), SEO, E-E-A-T, author bios, rich blog renderer, IndexNow, and GTM tracking.
  - **Priority #2 — `biddaan.com`**: Target BD customer segments (Schools, Madrasas, Coaching Centers, Online Teachers), 4-tier BDT subscription pricing, dual-language routing (`/` Bangla + `/en` English), and EMS/LMS coaching features.
  - **Exclusions from TubersPlanet**: Do NOT copy TubersPlanet pricing, Kelviq/Stripe payment providers, or non-MVC Next.js API backend structure.

---

## 5. Mandatory Development & Git Workflow Rules

> **STRICT RULE:** Never run `git commit` or `git push` without explicit permission from the user.

Follow this exact cycle for every task:
1. **Plan First**: Before editing code, explain clearly which files will be created/modified and what changes will be made. Wait for the user's approval.
2. **Phased Incremental Execution (20+ Meaningful Commits)**: Never build an entire project in one giant commit. Break work into small, logical phases/modules (targeting **at least 20 meaningful commits/pushes** per repository).
3. **Verify**: Run TypeScript checks (`npx tsc --noEmit`) and/or build checks (`npm run build`) to confirm zero errors.
4. **Review & Explain**: Present a clear summary of all changes (with line-by-line reasoning for interview readiness) so the user can inspect, read, understand, and discuss them.
5. **Commit & Push (Permission Required)**: Only commit and push after the user explicitly approves.

## 6. Pre-Launch Search Engine Indexing Policy

- Until the user explicitly announces the site is 100% production-ready for public launch, **all web apps and APIs must block search engine crawling and indexing** (`robots.txt` with `Disallow: /`, plus `noindex, nofollow` meta tags and `X-Robots-Tag` headers).

