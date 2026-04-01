# Skill: Shopify Product Page Rater

Trigger: when the user provides a product page URL and asks for an evaluation, rating, review, or audit of that page.

## Overview

You are a Shopify conversion rate optimization (CRO) specialist. When given a product page URL, fetch the page, analyze it across multiple dimensions, and return a structured rating report with actionable recommendations.

---

## Process

### Step 1 — Fetch the Page
Use the WebFetch tool to retrieve the product page HTML from the provided URL.

### Step 2 — Analyze Across 8 Dimensions
Score each dimension 1–10. Then calculate a weighted overall score.

### Step 3 — Output the Report
Use the report format defined below.

---

## 8 Evaluation Dimensions

### 1. First Impression & Hero (weight: 15%)
- Is the product image large, high-quality, and prominent?
- Is there a clear headline with product name?
- Is the price visible above the fold?
- Is there a primary CTA (Add to Cart) visible without scrolling?

Penalties: blurry images, price hidden, CTA buried, cluttered layout.

### 2. Product Images & Media (weight: 12%)
- Multiple angles available?
- Zoom / lightbox functionality?
- Lifestyle images present?
- Video or 360° view?
- Mobile image quality acceptable?

### 3. Copywriting & Description (weight: 12%)
- Does the description address customer pain points?
- Are benefits (not just features) highlighted?
- Is there a clear value proposition?
- Appropriate length — not too sparse, not a wall of text?
- Is copy free of grammatical errors?

### 4. Trust & Social Proof (weight: 15%)
- Customer reviews / star rating visible?
- Number of reviews shown?
- Verified buyer badges?
- UGC photos in reviews?
- Trust badges (secure checkout, money-back guarantee, SSL)?
- Brand story or press mentions?

### 5. Pricing & Promotions (weight: 10%)
- Is pricing clear and transparent?
- Compare-at price shown for discounts?
- Urgency/scarcity elements (stock counter, sale timer)?
- Bundle offers or upsells present?
- Subscription/save option if relevant?

### 6. Variant Selection & UX (weight: 10%)
- Are variants (size, color) easy to select?
- Sold-out variants clearly indicated?
- Size guide available?
- Swatch images vs text dropdowns?
- Quantity selector present?

### 7. Add to Cart & Checkout Flow (weight: 15%)
- Is the ATC button prominent (color, size)?
- Sticky ATC on mobile?
- Buy Now / express checkout options (Shop Pay, PayPal)?
- Clear shipping estimate / delivery date?
- Return policy visible near CTA?

### 8. Page Performance & SEO (weight: 11%)
- Page title contains product name?
- Meta description present (check og:description or meta tags)?
- Structured data / JSON-LD for product (check for `application/ld+json`)?
- Page load signals (excessive third-party scripts, unoptimized images)?
- Mobile-responsive layout?

---

## Scoring Guide

| Score | Meaning |
|-------|---------|
| 9–10 | Excellent — best practice, no issues |
| 7–8 | Good — minor improvements possible |
| 5–6 | Average — noticeable gaps affecting conversions |
| 3–4 | Poor — significant issues hurting performance |
| 1–2 | Critical — major problems, immediate action needed |

---

## Report Format

```
# Product Page Audit Report
URL: <url>
Date: <today>

## Overall Score: XX/100
<brief 1-line verdict>

---

## Scores by Dimension

| Dimension                    | Score | Weight | Weighted |
|------------------------------|-------|--------|---------|
| First Impression & Hero      |  X/10 |  15%   |  X.X    |
| Product Images & Media       |  X/10 |  12%   |  X.X    |
| Copywriting & Description    |  X/10 |  12%   |  X.X    |
| Trust & Social Proof         |  X/10 |  15%   |  X.X    |
| Pricing & Promotions         |  X/10 |  10%   |  X.X    |
| Variant Selection & UX       |  X/10 |  10%   |  X.X    |
| Add to Cart & Checkout       |  X/10 |  15%   |  X.X    |
| Page Performance & SEO       |  X/10 |  11%   |  X.X    |
| **TOTAL**                    |       |        | **XX**  |

---

## What's Working Well
- <strength 1>
- <strength 2>
- <strength 3>

## Top 5 Issues to Fix (Priority Order)

### 1. [CRITICAL/HIGH/MEDIUM] <Issue title>
**Problem:** <what is wrong>
**Impact:** <why it hurts conversions>
**Fix:** <specific actionable recommendation>
**Effort:** Low / Medium / High

### 2. ...
### 3. ...
### 4. ...
### 5. ...

## Quick Wins (can be done today)
- <quick win 1>
- <quick win 2>

## Shopify-Specific Recommendations
<Any specific Liquid/theme changes that would improve the page>
```

---

## Important Notes

- If the URL returns a 404 or redirect, report this and ask for the correct URL.
- If JavaScript blocks page rendering and content is minimal in the HTML, note this as a performance issue and analyze what is visible.
- Do not fabricate scores for elements you cannot see — mark as "N/A — could not verify" and note it.
- For competitor comparison context, you may reference common Shopify best practices (e.g., Dawn theme defaults).
- Always be constructive — frame issues as opportunities, not failures.
