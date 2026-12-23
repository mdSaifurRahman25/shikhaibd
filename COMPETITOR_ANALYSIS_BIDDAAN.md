# Competitor Analysis & Inspiration Notes — Biddaan (`biddaan.com` & `biddaan.com/en`)

Scanned on: **2026-12-23**
Purpose: Reference blueprint for **Shikhai (`shikhai.com` / `shikhaibd.com`)** — adopting Biddaan's proven Bangladesh market dual-language structure, pricing architecture, and feature positioning while adding Shikhai's own strengths (including dedicated mobile app via Expo & modern Next.js multi-tenant SaaS).

---

## 1. Dual-Language Routing & SEO Architecture (Adopt for Shikhai!)

- **URL Pattern:**
  - Root domain (`/`, `/pricing`, `/features`, `/faq`, `/about`, `/contact`) = **Bangla (`<html lang="bn">`)**
  - `/en` prefix (`/en`, `/en/pricing`, `/en/features`, `/en/faq`, `/en/about`, `/en/contact`) = **English (`<html lang="en">`)**
- **Language Switcher:** Single pill button in top-right navbar: `বাং | EN`.
- **Technical SEO Highlights:**
  - Separate localized `<title>` and `<meta name="description">` per language.
  - Self-referencing `canonical` on each language version (`/` and `/en`).
  - Reciprocal `hreflang` tags on every page:
    - `bn-BD` -> `https://shikhaibd.com/`
    - `en` -> `https://shikhaibd.com/en`
    - `x-default` -> `https://shikhaibd.com/`
  - **4 JSON-LD Schema blocks on homepage:** `Organization`, `LocalBusiness`, `SoftwareApplication`, `WebSite`.

---

## 2. Homepage Section-by-Section Blueprint (17 Sections)

1. **Top Announcement Bar:** Highlighting new product/offer with CTA (`দেখুন →` / `See it →`).
2. **Sticky Pill Navbar:** Logo + dropdowns (`Product`, `Who it's for`, `Pricing`, `Clients`, `Resources`) + `বাং | EN` toggle + primary CTA (`ফ্রি ডেমো নিন` / `Get a free demo`).
3. **Dual-Track Hero Section:**
   - Segments offline institutions (**EMS**: School, Madrasa, Coaching) vs. online educators (**LMS**: Coaching, Teachers, Course Creators) right above the fold with two clear product cards.
4. **Numbers & Payment Trust Strip:** Active students, institutions, SMS sent + **Official bKash Payment Partner** badge.
5. **Interactive 4-Tab "Who It's For" Selector:**
   - Tab 1: **School** (Admission, attendance, guardian SMS, result cards, merit list, own website)
   - Tab 2: **Madrasa** (Hifz to Dakhil records, fees, guardian SMS, ID cards)
   - Tab 3: **Coaching Centre** (Batch-wise admission, attendance, dues/fees, exam marks & merit list, 1-click LMS upgrade)
   - Tab 4: **Online Coaching / Course Creator** (Live classes, recorded courses, online exams, sell courses directly via bKash, student analytics)
6. **Problem–Solution Matrix:** Side-by-side daily pain points for offline management vs. online teaching (uncollected dues, lost attendance registers, messy WhatsApp video/note groups, manual exam grading).
7. **EMS (Institution Management) Showcase — 6 Modules:**
   - Admission & student records
   - Fees & finance (counter + bKash/Nagad, receipts, income/expense)
   - Digital Attendance & Guardian SMS (QR / OTP / Face scan in 30 sec)
   - Exams & results (marks entry -> direct to student portal)
   - Smart routine, staff roles/permissions, leave & salary
   - Institution promotion (own website, lead management, SMS marketing)
   - *Highlights 3 portals: Admin, Teacher, and Free Student & Guardian Portal.*
8. **LMS & Course Selling Showcase — 6 Modules:**
   - Live classes (Zoom-integrated, 1-click join)
   - Recorded courses (videos, notes, downloadable resources)
   - Online exams & quizzes (anti-cheat tab-switch detection, randomization, auto-marking)
   - Chapter-wise reusable question bank
   - Branded Course Storefront (EduShop) + Coupon campaigns + Direct bKash payouts
   - AI Exam generator
9. **Guardian & Student Experience Strip:** Attendance SMS + Unified portal login + Instant bKash/Nagad digital receipts.
10. **4-Tier Pricing Cards + 30-Second Interactive Pack Recommender** *(see Section 3 below)*.
11. **Free Lead-Magnet Interactive Tools:**
    - Coaching Loss Calculator (estimates monthly lost revenue from manual management)
    - Online Income Calculator (student count × course price)
    - 6-Question Coaching Score (score out of 100)
12. **Client Logos Marquee.**
13. **Playable Bangla Video Testimonials** (4 founders/directors/teachers).
14. **24-Hour Onboarding Timeline:** 30-min Demo -> Setup & Excel Data Import -> Staff Training (Bangla video guides) -> Go Live.
15. **Trust & Data Ownership Strip:** Bangla support (Phone/WhatsApp/Email), export data anytime, regular backups, RBAC + Growth Partner referral program.
16. **8-Question FAQ Accordion** + direct WhatsApp & phone escalation.
17. **Demo Booking Form + Footer** (Name, Phone, Email, Institution Name, Message + Dhaka office address & social links).

---

## 3. Exact Pricing Structure (BDT `৳`) — Reference for Shikhai Subscription Plans

| Plan Name | Positioning / Badge | Yearly Effective Monthly | Yearly Offer & Checkout | Monthly Rate | Limits | Key Included Features | Guarantee & CTA |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Essential** | Small institutions | **৳1,363 /mo** | 2 months free (`৳19,080` for 14 mo) | **৳1,590 /mo** | 150 students · 5 staff | Admission & records, Digital Attendance & SMS, Counter fees & receipts, Basic student portal | 2-mo money-back · **Buy now** (self-serve modal) |
| **Complete** | **Most Popular** | **৳2,918 /mo** | 4 months free (`৳46,680` for 16 mo) | **৳3,890 /mo** | 350 students · 15 staff | Everything in Essential + Finance/staff/salary, Routine, ID cards, certificates, bKash/Nagad fees & own website | 2-mo money-back · **Buy now** (self-serve modal) |
| **Growth** | Online classes & exams | **৳6,392 /mo** | 3 months free (`৳95,880` for 15 mo eff.) | **৳7,990 /mo** | Base EMS Complete + scalable add-ons | Everything in Complete + Live & scheduled classes, Online exams & question bank, Analytics | 2-mo money-back · **Buy now** (self-serve modal) |
| **Scale** | **Best for Earning** | **৳8,993 /mo** | 4 months free | **৳11,990 /mo** | Unlimited / custom scale | Everything in Growth + Course sales storefront, Coupon management, AI Exam | 2-mo money-back · **Book a demo** |

### Self-Serve Multi-Tenant Provisioning Flow (Great SaaS UX!)
- Clicking **Buy now** opens a modal asking for: Billing cycle (Yearly/Monthly), Institution Name, desired **custom subdomain** (`<slug>.shikhaibd.com`), institution type, and admin details -> routes straight to **bKash/SSLCommerz payment** -> auto-provisions tenant and sends login credentials via SMS/Email.

---

## 4. Shikhai's Competitive Advantages Over Biddaan

1. **Dedicated Mobile App (`mobile.shikhaibd.com`):** Biddaan relies on browser-only portals; Shikhai offers a real **Expo React Native Android/iOS companion app** (huge selling point for BD coaching centers & course creators).
2. **Modern SaaS Stack:** Next.js 16 App Router + Express 5 + MongoDB multi-tenant architecture with fast page loads and clean SEO.
3. **Future Expansion Ready:** Modular architecture ready to plug in specialized exam modules (e.g., future IELTS/Admission test modules when ready) without cluttering the core LMS brand today.
