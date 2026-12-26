# ShikhaiBD Design System — Editorial Emerald & Warm Cream

> **Reference Inspiration**: Clean Dual-Contrast SaaS UI (`upgradeseoskills.com` evergreen layout — excluding seasonal decorations).
> **Scope**: Applied across `app.shikhaibd.com` (Super Admin, Academy Owner/Staff/Teacher, Student Portal, Profile, Support, and Auth screens).
> **Preserved Legacy Theme**: The previous **Option A Dark Indigo/Violet/Cyan** theme notes remain preserved in `AGENTS.md` and `PLAN.md` to be reused as **Storefront Template Variant #1** in the upcoming Multi-Tenant Storefront Template Library (50–100 themes).

---

## 1. Color Palette Tokens

| Role | Token / Hex | Usage |
| --- | --- | --- |
| **Sidebar Background** | `#16181D` | Deep soft charcoal left navigation rail |
| **Sidebar Surface / Box** | `#1F2229` | Workspace switcher pill, search box |
| **Sidebar Active Pill** | `#252A30` + `3px solid #22C55E` left bar | Active route indicator |
| **Sidebar Section Label** | `#71717A` | `10.5px` uppercase group headings |
| **Main Canvas Background** | `#F7F5F0` | Warm off-white / paper cream main screen |
| **Elevated Card / Modal** | `#FFFFFF` | Pure white cards, modals, dropdowns |
| **Card Border** | `#E8E4DC` | Warm stone hairline border |
| **Subtle Surface Tint** | `#FAF8F5` / `#F2EFE9` | Table headers, segmented tab tracks, subtle strips |
| **Primary Brand / CTA** | `#1B6B44` (Hover `#14532D`) | Forest Emerald buttons, active links, hover highlights |
| **Primary Soft Tint** | `#E7F3EC` (Text `#166534`) | Success badges, sage icon tiles |
| **Secondary Accent** | `#B8581E` (Soft `#FDF2E9`) | Pending/Action Needed badges, warm step pills |
| **Dark Feature Banner** | `#122019` → `#162A20` | High-contrast dark forest hero/URL highlight banners |
| **Text Primary** | `#16181D` | Headings, KPI values, primary copy |
| **Text Secondary** | `#57534E` | Descriptions, metadata, subtitles |
| **Text Muted** | `#78716C` | Timestamps, helper captions, placeholders |
| **Danger / Error** | `#DC2626` (Soft `#FEE2E2`) | Destructive buttons, blocked badges |

---

## 2. Typography (`next/font/google`)

- **Editorial Serif (`--font-serif` — `Newsreader`)**:
  - Page H1 Titles: `28px–32px`, `font-bold`, `tracking-tight`, `#16181D`
  - KPI Stat Values: `26px–30px`, `font-bold`, `tracking-tight`, `#16181D`
  - Section Headings (H2): `20px–22px`, `font-semibold`, `#16181D`
- **Clean UI Sans (`--font-sans` — `Plus Jakarta Sans`)**:
  - Body text: `14px`, `leading-relaxed`
  - Sidebar nav items: `13.5px`, `font-medium`
  - Table cells & metadata: `13px`
  - Uppercase section kickers: `10.5px–11px`, `font-semibold`, `tracking-wider`
- **Monospace (`--font-mono` — `Geist Mono`)**:
  - Transaction IDs, domain slugs, DNS records, API keys.

---

## 3. Interaction & UX Conventions

- **KPI Card Hover (`.kpi-card`)**:
  - Transitions smoothly (`200ms ease`) with gentle lift + slight zoom (`translateY(-2px) scale(1.01)`).
  - Background flips to Deep Forest Emerald (`linear-gradient(135deg, #1B6B44, #14532D)`), border `#166534`, and all nested text/icons flip to crisp `#FFFFFF`.
  - Clickable KPI cards always include `cursor-pointer`.
- **Sidebar Nav Hover**:
  - Subtle hover lift/scale (`hover:scale-[1.015]`) and crisp background highlight (`hover:bg-white/[0.06]`) so active cursor position is immediately clear.
  - No count or currency badges inside sidebar links.
- **Filters & Date Ranges**:
  - Always use crisp white dropdown menu buttons (`bg-white border-[#DDD8CE]`) — never inline button strips.
- **Toast Notifications**:
  - `react-hot-toast` positioned `bottom-right` in high-contrast `#16181D` charcoal with emerald/rose icons for zero layout shift.
