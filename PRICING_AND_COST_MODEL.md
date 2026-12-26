# ShikhaiBD — Complete Infrastructure Cost & Profitable SaaS Pricing Model

> **Master Exchange Rate Baseline:** **`$1 USD = ৳134 BDT`** (includes USD purchase rate, bank/card fee, VAT & tax in Bangladesh).
> **Core Rule:** All margins below are calculated using **100% PAID infrastructure rates** (never assuming free tiers) so ShikhaiBD stays profitable at 10, 100, or 500+ academies.

---

## 1. Complete Paid Infrastructure & Variable Cost Ledger (`$1 = ৳134`)

### A. Fixed / Shared Platform Costs (Split Across All Active Academies)

| Service | Usage / Tier | USD Cost / Month | BDT Cost / Month (`@৳134`) | Notes |
| :--- | :--- | :---: | :---: | :--- |
| **VPS / Coolify (Phase 1: 1–50 Academies)** | 8–16 GB RAM (Next.js + Express + MongoDB + Redis) | `$20 – $40` | **৳2,680 – ৳5,360** | ~৳107/academy at 50 clients |
| **VPS + Dedicated DB (Phase 2: 50–200 Academies)** | App/API Replicas + MongoDB Replica + Redis | `$80 – $120` | **৳10,720 – ৳16,080** | ~৳80/academy at 200 clients |
| **Scaled Cluster (Phase 3: 200–500 Academies)** | 3–5 Nodes + MongoDB Primary/Replica + Workers | `$250 – $350` | **৳33,500 – ৳46,900** | ~৳94/academy at 500 clients |
| **Domain & Cloudflare DNS** | `shikhaibd.com` + Wildcard SSL | `~$1.25` (`$15/yr`) | **৳170** | Unlimited tenant subdomains free |
| **Transactional Email (SMTP / ZeptoMail / Brevo)** | ~50,000 emails/mo | `$10` | **৳1,340** | ~৳27 per 1,000 emails |
| **Bunny.net Account Minimum** | Minimum monthly fee if low usage | `$1` | **৳134** | Min top-up `$10` (৳1,340), never expires |

### B. Variable Per-Academy Costs (The Costs That Grow With Usage!)

| Service | Exact Paid Rate (USD) | Exact Paid Rate (BDT `@৳134`) | Hidden Trap to Watch Out For |
| :--- | :--- | :--- | :--- |
| **Cloudflare R2 Storage (Images/PDFs)** | `$0.0185 / GB / mo` *(2027 rate)* | **৳2.48 / GB / mo** | First 10 GB free; **Bandwidth/Egress is ৳0 (FREE)** |
| **Cloudflare R2 Class A (Uploads)** | `$4.50 / 1M ops` | **৳603 / 1M uploads** | Negligible (~৳0.60 per 1,000 image uploads) |
| **Cloudflare R2 Class B (Reads)** | `$0.36 / 1M ops` | **৳48.24 / 1M reads** | Negligible (~৳0.05 per 1,000 image views) |
| **Bunny Stream Storage (Frankfurt Main + Singapore SG)** | `$0.015 – $0.02 / GB / mo` | **৳2.01 – ৳2.68 / GB / mo** | **Trap:** HLS encoding (360p/720p/1080p) expands raw upload by ~2.5×! 10 GB raw video ≈ 25 GB stored (**~৳67/mo**) |
| **Bunny Stream Bandwidth — Asia Standard** | `$0.03 / GB` | **৳4.02 / GB** | **#1 Margin Killer if Unlimited!** 100 students × 10 hrs/mo (700 GB) = **৳2,814/mo**! |
| **Bunny Stream Bandwidth — Volume Network** | `$0.005 / GB` | **৳0.67 / GB** | **6× Cheaper!** Same 700 GB = only **৳469/mo**! Switch to Volume Network once video traffic grows. |
| **Bunny Standard Video Encoding** | `$0` | **৳0 (FREE)** | Keep Premium Encoding (`$0.025/min` = ৳3.35/min) OFF |
| **Bunny Multi-DRM (Widevine/FairPlay)** | `$99 / mo` | **৳13,266 / mo** | **NEVER include in standard plans!** Sell only as Enterprise Add-on (`৳18,000+/mo`) |
| **OpenRouter AI Tutor — Text (DeepSeek Chat)** | `~$0.0008 / Q&A` | **~৳0.11 / message** | 1,000 text Q&A ≈ **৳110** |
| **OpenRouter AI Tutor — Photo (Gemini 2.0 Flash)** | `~$0.002 / photo Q&A` | **~৳0.27 / photo** | 500 photo Q&A ≈ **৳135** |
| **SSLCommerz / EPS Gateway Fee** | `2.0% – 2.5%` per payment | `2.0% – 2.5%` | Never absorb out of your subscription profit; deduct from course settlement or pass to buyer |

---

## 2. Golden Rules to Never Lose Money

1. **NEVER offer "Unlimited Video Bandwidth" or "Unlimited AI Messages"** on low-tier plans — always set clear monthly quotas with affordable top-up packs.
2. **Charge a One-Time Setup & Onboarding Fee (`৳5,000 – ৳15,000`)** — covers your time for custom domain, logo, payment setup, and training, giving immediate upfront cashflow from Day 1.
3. **Separate YouTube/Vimeo Embed Tier from Anti-Piracy Video Tier** — budget teachers pay ৳1,490/mo using YouTube/Vimeo (৳0 video cost to you); serious academies pay ৳3,490–৳6,990+/mo for built-in Bunny Anti-Piracy HLS streaming.
4. **Use Bunny Volume Network (`৳0.67/GB`)** for high-traffic academies instead of Standard (`৳4.02/GB`) to protect 70%+ margins.

---

## 3. Ready-to-Pitch Client Pricing Plans (Bangladesh Market — BDT)

### One-Time White-Label Setup & Onboarding Fee
- **Standard Setup:** **৳5,000** *(Subdomain/Custom Domain, Branding, Starter Kit, SSLCommerz/EPS config, 1-hour training)*
- **Done-For-You Launch Package:** **৳10,000 – ৳15,000** *(Everything above + uploading first 1–2 courses, custom homepage copy, SEO setup)*
- *(Negotiation Trick: If a client pays **Yearly upfront**, waive 50% or 100% of the Setup Fee!)*

### Monthly / Yearly Subscription Tiers

| Feature | **Starter** (Solo Teacher) | **Growth** (Coaching / Academy — **Recommended**) | **Scale** (Large Institution / School) | **Enterprise** (EdTech Brand) |
| :--- | :---: | :---: | :---: | :---: |
| **Monthly Price** | **৳1,490 / mo** | **৳3,490 / mo** | **৳6,990 / mo** | **৳15,000+ / mo** |
| **Yearly Price (2 Months Free)** | **৳14,900 / yr** | **৳34,900 / yr** | **৳69,900 / yr** | **Custom** |
| **Domain** | `name.shikhaibd.com` | **Custom Domain** (`.com`) | **Custom Domain** (`.com`) | Custom + Dedicated SSL |
| **White-Label Website + 5 SEO Templates** | Yes | Yes + Homepage Builder | Yes + Priority Custom | Full Custom |
| **Active Students** | Up to **150** | Up to **500** | Up to **2,000** | **5,000+** |
| **Courses** | Up to **5** | Up to **20** | **Unlimited** | **Unlimited** |
| **Video Hosting** | YouTube / Vimeo Embed | **Anti-Piracy HLS** (`50 GB` storage + `300 GB/mo` BW) | **Anti-Piracy HLS** (`200 GB` storage + `1.5 TB/mo` BW) | Custom TB Pool + Optional Multi-DRM |
| **Images & PDFs (R2)** | 5 GB | 25 GB | 100 GB | 500 GB+ |
| **AI Study Tutor (Text + Photo)** | 300 msgs / mo | 1,500 msgs / mo | 5,000 msgs / mo | Custom Pool |
| **Team / Staff Accounts** | 1 (Owner) | 3 Staff | 10 Staff | Unlimited |
| **SEO Blog, Docs, Lead CRM & Custom SMTP** | Basic | **Full Suite** | **Full Suite** | **Full Suite** |
| **Platform Commission on Course Sales** | 0% (Own Gateway) / 1% Managed | 0% (Own Gateway) / 1% Managed | 0% (Own Gateway) / 1% Managed | 0% |
| **Your Est. Real Cost / Month** | ~**৳220** | ~**৳650 – ৳1,100** | ~**৳1,700 – ৳2,600** | ~**৳4,500+** |
| **Your Net Gross Profit / Month** | **~৳1,270 (85%)** | **~৳2,400 – ৳2,840 (70–81%)** | **~৳4,390 – ৳5,290 (63–75%)** | **~৳10,500+ (70%+)** |

---

## 4. Pay-As-You-Go Add-On Packs (Zero-Loss Overage Protection)

If any academy exceeds its monthly video or AI quota, sell clean add-on packs instead of absorbing the cost:

| Add-On Pack | Client Price (BDT) | Your Actual Cost (`@৳134`) | Profit Margin |
| :--- | :---: | :---: | :---: |
| **+100 GB Video Bandwidth** | **৳600** | ৳67 (Volume) / ৳402 (Standard) | **33% – 89%** |
| **+50 GB Video Storage / mo** | **৳350 / mo** | ~৳134 / mo | **62%** |
| **+1,000 AI Study Tutor Messages** | **৳400** | ~৳120 – ৳180 | **55% – 70%** |
| **+500 Extra Active Students / mo** | **৳1,000 / mo** | ~৳100 / mo | **90%** |
| **Hardware Multi-DRM Add-On** | **৳18,000 / mo** | ৳13,266 (`$99`) | **26%** |

---

## 5. Quick Pitch Script for Tomorrow's Client Meeting

- **Anchor the Value First:** *"আলাদা করে এরকম একটা হোয়াইট-লেবেল ওয়েবসাইট + ৫টা SEO টেমপ্লেট + স্টুডেন্ট পোর্টাল + bKash/Nagad অটো পেমেন্ট + AI Study Tutor + অ্যান্টি-পাইরেসি ভিডিও হোস্টিং বানাতে গেলে সফটওয়্যার ফার্মে **৳১.৫–২ লাখ টাকা** খরচ ও ২–৩ মাস সময় লাগে, আর প্রতি মাসে মেইনটেন্যান্সে আরও ৳১০,০০০+ যায়।"*
- **Present the Offer:** *"ShikhaiBD-তে আপনি আজই মাত্র **৳৫,০০০ ওয়ান-টাইম সেটআপ ফি** আর মাসে **৳৩,৪৯০ (Growth প্ল্যান)** দিয়ে নিজের `.com` ডোমেইনে পুরো সিস্টেম লাইভ করতে পারবেন — কোনো টেকনিক্যাল ঝামেলা ছাড়াই!"*
- **Close Yearly Deal:** *"আর আপনি যদি একসাথে বাৎসরিক (**৳৩৪,৯০০**) নেন, তাহলে ২ মাস ফ্রি পাবেন এবং আমি আপনার **৳৫,০০০ সেটআপ ফি-টা সম্পূর্ণ মওকুফ** করে দেব!"*
