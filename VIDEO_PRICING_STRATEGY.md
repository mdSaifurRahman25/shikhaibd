# ShikhaiBD — Video Hosting & SaaS Pricing Strategy (Bunny Stream + Cloudinary)

> Saved as a persistent reference for reshuffling ShikhaiBD's 4-tier BDT SaaS pricing plans.

---

## 1. Media Storage & Video Stack Split

| Media Type | Provider | Why |
| :--- | :--- | :--- |
| **Course Thumbnails, User Avatars, Academy Logos/Banners** | **Cloudinary** (Free Tier: 25 credits/mo) | Auto-converts to WebP (`format: "webp"`, `quality: "auto:good"`), global CDN, zero cost for thousands of images. |
| **Course Videos — Free / Essential Plan** | **YouTube Unlisted** & **Vimeo Private** | ৳0 hosting cost for ShikhaiBD; renders cleanly inside responsive `<iframe>` player. |
| **Course Videos — Paid Plans (Complete / Growth / Scale)** | **Bunny Stream (`bunny.net`) — Volume Network** | Anti-piracy Domain-Lock HLS, FREE transcoding (360p/480p/720p/1080p), 14-day free trial, \$1/mo minimum spend. |

---

## 2. Official Bunny.net Pricing Reference (Volume Network vs Standard Asia)

- **Free Trial:** 14 days (no credit card required).
- **Minimum Monthly Spend:** \$1/month (~৳122).
- **Video Encoding (Standard 360p–1080p HLS):** \$0 (FREE).
- **Storage:** \$0.01 / GB / month (~৳1.22 / GB).
- **Bandwidth (CRITICAL — Always select Volume Network!):**
  - **Volume Network (Global Flat Rate):** **\$0.005 / GB** (~৳0.61 / GB) up to 500 TB.
  - **Standard Network (Asia & Oceania):** \$0.03 / GB (~৳3.66 / GB — 6× more expensive).

---

## 3. Real Course Cost Benchmark (10-Video HD Course)

Assumptions: 10 lessons × 20–30 min 720p HD (~200 MB per lesson = **2 GB** full course watch; **~3 GB** multi-resolution HLS storage). Exchange rate: `1 USD ≈ ৳122`.

| Usage Scenario | Total Bandwidth | Volume Network (\$0.005/GB) | Standard Asia (\$0.03/GB) | Cost per Student (Volume) |
| :--- | :--- | :--- | :--- | :--- |
| **Storage Only (0 views/mo)** | 0 GB | \$0.03/mo (~৳4; \$1 min) | \$0.03/mo (~৳4; \$1 min) | — |
| **100 Students watch all 10 videos** | 200 GB | **\$1.03 (~৳126)** | \$6.03 (~৳736) | **৳1.26** |
| **1,000 Students watch all 10 videos** | 2,000 GB (2 TB) | **\$10.03 (~৳1,224)** | \$60.03 (~৳7,324) | **৳1.22** |
| **5,000 Students watch all 10 videos** | 10,000 GB (10 TB) | **\$50.03 (~৳6,104)** | \$300.03 (~৳36,604) | **৳1.22** |

---

## 4. Recommended SaaS Plan Quotas & Add-On Margin

- **Free / Essential Plan:** YouTube Unlisted & Vimeo Private embed only (**৳0** video cost).
- **Complete Plan:** Bunny Stream included up to **250 GB/mo** (~৳155 cost to ShikhaiBD).
- **Growth Plan:** Bunny Stream included up to **500 GB/mo** (~৳310 cost to ShikhaiBD).
- **Scale Plan:** Bunny Stream included up to **2 TB/mo** (~৳1,224 cost to ShikhaiBD).
- **Extra Bandwidth Add-On:** Charge **৳1,500 – ৳2,000 per extra 1 TB** (actual Bunny cost ~৳610/TB → 60–70% healthy margin).
