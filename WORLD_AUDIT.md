# Tivrin Global Markets (`tivrin.com/world`) — Product & UX Audit
**Prepared by:** Devansh Pandey | **Date:** 22 Dec 2026
**Live Redesign Preview:** https://devanshpandeyofficial6-bit.github.io/tivrin-world-redesign/
**Track:** Product, UX & AI Redesign (Day 1 Submission)

---

## Executive Summary
While testing `tivrin.com/world` across India, UAE, US, and UK signals (`Accept-Language` headers, URL parameters, and repeated fresh loads from the same Indian IP), the biggest problem is **not visual polish**. It is **fragmented market state**: the header market pill, URL query parameter, currency labels, and job feed do not read from a single source of truth. Fixing that state model—and preserving active search/filter selections during country switches—delivers the largest immediate gain in user trust.

> **Testing scope:** All observations below are based directly on live public responses from `tivrin.com/world` inspected on 22 Dec 2026. The redesign uses illustrative sample job cards (explicitly labeled on-page) so market switching, currency formatting, and mid-search filter persistence can be demoed cleanly without backend access.

---

## 1. Key Findings & Evidence

### P0 — Non-deterministic default country on the same IP
- On `/`, `/jobs`, `/pro`, and `/extension`, the header market switcher rendered **`IN` (India)**.
- On `/world` from the **exact same Indian IP**, the initial response flipped to **`US — United States market`**.
- Across four consecutive requests with different `Accept-Language` headers:
  - `en-IN` → header rendered **`US`**
  - `en-AE` → header rendered **`IN`**
  - `en-GB` → header rendered **`IN`**
  - `en-US` → header rendered **`IN`**
- **Fix:** Replace implicit detection with one deterministic priority order shared across header, URL, currency, and results:
  `1. Saved user selection` → `2. URL ?market=in|ae|us|gb` → `3. Geo-IP` → `4. Browser locale / timezone` → `5. Neutral "All markets" fallback`.

### P0 — URL parameter and header market switcher go out of sync
- Requesting `/world?country=GB` returned **`£` (GBP)** job listings, yet the header market chip stayed stuck on **`IN` (India)**.
- **Fix:** Bind the header pill, market tab rail, query param (`?market=...`), and feed currency to a single state object so no two parts of the page can disagree.

### P1 — Data quality & classification errors hurting trust
Observed verbatim in live `/world` listings:
1. **ATS vendor shown as company name:** Multiple roles display **`Workforcenow`** (truncated from ADP Workforce Now) as the employer.
2. **Misclassified role summary:** `RT Registered/RCP III Fulltime/Day/ 12 hr. Shifts` (Hemet, United States — a Respiratory Therapist hospital role) is summarized as *"Senior HR role at Workforcenow. Needs 3+ years and a degree."*
3. **India-specific education text leaking onto US jobs:** `M&R TECHNICIAN` (`Tamuning, Guam`) lists *"Needs Class 12."*
4. **Inconsistent currency rounding inside the same card:** `Seasonal Research Coordinator-Marine Ecology` displays badge **`USD 27–30/hour`** while the description reads **`Pays $27.26–$29.70/hr.`**
5. **Weak default relevance:** First visible result on `/world` for an Indian visitor was `Housekeeping Aid (Full-Time, 8 Hour-Days)` in Hemet, US.

### P1 — Error flash & regional UI inconsistencies
- **SSR error flash:** Initial HTML on one `/world` load contained **`"We couldn't load these jobs."`** with a **`Try again`** button prior to client hydration.
- **Mismatched country naming:** Header showed `US` while quick-pick chips in the first HTML led with `India · UAE · UK · Germany · Singapore` (without `US`). Dropdown uses `United Arab Emirates` in full while chips say `UAE`; vendor list renders `Adp` instead of `ADP`.
- **Category ordering:** `All job categories` opens with `Nursing & Clinical`, `Operations`, and `Technicians & Trades`, while `Data Science & AI` sits last.
- **Latency observation:** `/world?country=GB` returned `200` in **`0.38s`**, while rapid sequential automated requests to `/ae/jobs`, `/sa/jobs`, `/in/jobs`, `/us/jobs`, `/uk/jobs`, and some `/world?country=` URLs timed out at 10–15s (likely a mix of bot/rate throttling and route latency worth checking with real Chrome telemetry).

---

## 2. What the Redesign Fixes

Live preview: **https://devanshpandeyofficial6-bit.github.io/tivrin-world-redesign/**

1. **Single source of truth:** Header market button (`IN · INR`, `AE · AED`, `US · USD`, `GB · GBP`, `DE · EUR`, `SG · SGD`), horizontal market tab rail, currency formatting, and URL (`?market=...`) update together in one tap.
2. **Mid-search filter persistence (zero resets):** Type a query (`Software`, `Product`, `Data`), toggle **`Remote only`**, **`Visa sponsorship`**, **`Pay disclosed`**, or pick a category, then switch **India → UAE → US → UK**. Every filter stays locked, with a quiet confirmation toast + **Undo** button.
3. **Transparent auto-detection + built-in simulator:** Explains *why* a country was selected (e.g., `from browser timezone IST`), includes a **"How detection works"** drawer, and offers a **Simulate locale** selector (`en-IN`, `en-AE`, `en-US`, `en-GB`) to test detection directly without a VPN.
4. **Clean, credible job cards:** Separates real employer name from ATS portal (`Stripe · via Greenhouse`, `Careem · via Workable`, `Razorpay · via Greenhouse`, `Monzo · via Greenhouse`) with consistent local currency formatting and clear *"Illustrative sample data"* labeling.
5. **Responsive mobile + desktop UX:** Crisp ISO codes (no broken flag emojis on Windows Chrome), horizontal scrollable market rail on phones, and zero horizontal overflow.

---

## 3. Recommended Next Engineering Checks (for Tivrin Team)
- Run automated E2E Playwright tests across `en-IN`, `en-AE`, `en-US`, and `en-GB` locales verifying:
  1. Header chip === URL `?market=` === currency symbol on first paint and after hard refresh.
  2. Active search text and filter chips remain unchanged across market switches.
- Add an employer-name sanitizer so ATS domains (`Workforcenow`, `Greenhouse`, etc.) never populate the employer field.
- Guard prompt/template generation so region-specific credentials (`Class 12`, `LPA`, `CTC`) only render on matching markets.
- Add a clean skeleton loader instead of rendering `"We couldn't load these jobs."` during SSR/cold-start fetches.
