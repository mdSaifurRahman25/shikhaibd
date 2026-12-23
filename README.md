# Shikhai (`shikhai.com` / `shikhaibd.com`) — Planning & Architecture Hub

Central planning, architecture, SEO, and AI-agent documentation repository for the **Shikhai** Full-Stack LMS SaaS ecosystem targeting the Bangladeshi market.

## Documentation Index

- **[PLAN.md](./PLAN.md)** — Master roadmap covering Phase 1 (Programming Hero Web Instructor Trainee Assessment MVP) and Phase 2 (Full Multi-Tenant LMS SaaS).
- **[COMMIT_ROADMAP.md](./COMMIT_ROADMAP.md)** — Detailed 20-Commit phased execution plan (`api.shikhaibd.com` Commits 01–10 + `app.shikhaibd.com` Commits 11–20) with interview learning focus per commit.
- **[ARCHITECTURE.md](./ARCHITECTURE.md)** — System architecture, service boundaries, API modules, and Auth/Payment sequence diagrams.
- **[SEO_CHECKLIST.md](./SEO_CHECKLIST.md)** — Technical, on-page, bilingual (English + Bangla), pre-launch indexing lock, and JSON-LD structured data SEO checklist.
- **[KEYWORD_RESEARCH.md](./KEYWORD_RESEARCH.md)** — Bangladesh local market bilingual (English, Bangla, Banglish) keyword research & clustered 10-article SEO plan for multi-tenant LMS SaaS.
- **[TUBERSPLANET_INFLUENCE_BLUEPRINT.md](./TUBERSPLANET_INFLUENCE_BLUEPRINT.md)** — Priority #1 reference blueprint extracted from `TubersPlanet-app` & `Tubers-Planet-website` (dark theme, UI patterns, business logic, EPS integration, SEO/E-E-A-T/GEO protocol, and explicit exclusions).
- **[COMPETITOR_ANALYSIS_BIDDAAN.md](./COMPETITOR_ANALYSIS_BIDDAAN.md)** — Priority #2 reference teardown of `biddaan.com` & `biddaan.com/en` (dual-language routing, 17-section homepage blueprint, BDT pricing tiers, and Shikhai's mobile app advantage).
- **[AGENTS.md](./AGENTS.md)** — Workspace conventions, strict token-safety rules (`node_modules` exclusion), mandatory plan-first/permission-gated Git workflow, and coding standards.

## Service Repositories (Managed Independently)

Each service subfolder in this workspace is tracked and pushed in its own Git repository (ignored by this root repo's `.gitignore`):

1. `api.shikhaibd.com` — Core LMS Backend API (Node.js, Express 5, TypeScript, MongoDB)
2. `app.shikhaibd.com` — Core LMS Web App (Next.js 16, React 19, Tailwind CSS v4)
3. `webbackend.shikhaibd.com` — Public Website / CMS Backend (Express 5, TypeScript, MongoDB)
4. `webfrontend.shikhaibd.com` — Public Marketing Website & Blog (Next.js 16, React 19, Tailwind CSS v4)
5. `mobile.shikhaibd.com` — Student Mobile App (Expo / React Native)
