---
name: seo-marketing
description: Plan and execute SEO marketing for a website, online shop, or local business — keyword research by search intent, content briefs, on-page optimization, technical audit checklist, internal linking, and a 30/60/90-day measurement plan. Use when the user asks for SEO, keyword research, ranking on Google, organic traffic, content briefs, meta titles/descriptions, or says "bikin SEO", "riset keyword", "naikkan ranking", or similar.
---

# SEO Marketing

Turn a business goal into an SEO plan that produces pages people actually
search for, then measure honestly. No ranking guarantees, no invented
search volumes, no fake reviews or traffic claims.

## 1. Brief — ask only what is missing

Ask in one batch, not one by one. Skip anything the user already gave.
If the user says "just make it", proceed with bracketed placeholders and
list what you assumed at the end.

1. **Business** — what is sold, to whom, in which country/language?
2. **Goal** — sales, leads, bookings, sign-ups, or traffic? One primary.
3. **Site** — URL if it exists; new site or existing? Platform (WordPress,
   Shopify, custom, marketplace shop)?
4. **Offer pages** — the products/services that must make money first.
5. **Competitors** — 2–3 sites that already rank for the money keywords.
6. **Assets** — existing content, Search Console / Analytics access,
   reviews, photos, local presence (Google Business Profile)?
7. **Capacity** — how many pages/articles per month can realistically ship?
8. **Constraints** — budget, brand voice, claims that must not be made.

## 2. Keyword research by intent

Group keywords by what the searcher wants, not by volume alone.
Full method: `guides/keyword-research.md`. Short version:

| Intent | Signal words | Page type |
|---|---|---|
| Transactional | buy, price, near me, order, jasa, harga, beli | Product / service / landing |
| Commercial | best, review, vs, top, terbaik, rekomendasi | Comparison / listicle |
| Informational | how, what, why, cara, apa itu, panduan | Guide / article / FAQ |
| Navigational | brand name, login, official | Homepage / brand page |

Rules:

- One primary keyword per page. Two pages chasing the same keyword
  cannibalize each other — merge or differentiate by intent.
- Prefer specific long-tail phrases a small site can win ("personalized
  cat mug with name") over head terms owned by giants ("cat mug").
- Never invent search volume or difficulty numbers. If a tool gave the
  numbers, cite the tool and date; if not, label estimates as estimates.
- Match language to the buyer: keywords in the language customers type,
  not the language the owner speaks.
- Record everything in `templates/keyword-map.csv` format:
  keyword, intent, target page, funnel stage, priority, status.

## 3. Content briefs

Every page starts as a brief before writing. Template:
`templates/content-brief.md`. A usable brief contains:

- Primary keyword + 3–5 supporting phrases, search intent in one line.
- The one question the page must answer in the first screen.
- Outline (H2/H3) covering what top-ranking pages cover — plus one thing
  they miss (original data, real photos, local detail, clearer price).
- Internal links in and out (see section 5).
- Call to action matched to intent: buy/book for transactional,
  subscribe/compare for informational.
- Proof required: real photos, real prices, real reviews only.
  Never fabricate testimonials, ratings, or "sold" counts.

## 4. On-page optimization

Checklist per page (`templates/on-page-checklist.md`):

- Title tag: primary keyword early, under ~60 characters, written for a
  human deciding to click — no keyword stuffing.
- Meta description: benefit + differentiator + soft CTA, ~150 characters.
- One H1 that matches the title's promise; H2/H3 in reading order.
- First 100 words answer the query directly; details after.
- URL short, lowercase, keyword-bearing, no dates unless news.
- Images: descriptive file names, alt text that describes the image,
  compressed, width/height set to avoid layout shift.
- Structured data where it fits truthfully: Product (real price/stock),
  FAQ (questions actually on the page), LocalBusiness, Article.
  Markup that lies about price, rating, or availability is spam.
- E-E-A-T signals: named author/owner, about page, contact details,
  sources for factual claims, date updated when content changes.

## 5. Internal linking

- Hub-and-spoke: one pillar page per topic cluster, spokes link up to
  the pillar, pillar links down to every spoke.
- Anchor text describes the destination ("personalized cat pillow"),
  never "click here" or the bare URL.
- Money pages get links from relevant articles, not from unrelated ones.
- Orphan pages (no internal links in) are invisible — audit monthly.
- Fix broken internal links and redirect chains; keep redirects 1 hop.

## 6. Technical audit

Run `guides/technical-audit.md` before blaming content. Minimum checks:

- Indexing: `site:` search sanity check, robots.txt not blocking money
  pages, sitemap submitted in Search Console, canonical tags correct.
- Speed: Core Web Vitals on mobile; compress hero images first — it is
  usually the biggest win.
- Mobile: tap targets, readable text, no horizontal scroll, sticky CTA
  not covering content.
- HTTPS everywhere, no mixed content, www/non-www one canonical host.
- Duplicate titles/descriptions across pages; thin pages merged or cut.

## 7. Local SEO (when customers are nearby)

- Google Business Profile: correct category, hours, photos, service area;
  answer every review, ask happy customers honestly — never buy reviews.
- Name/address/phone identical everywhere (site, profile, directories).
- Location pages only where the business genuinely serves; doorway pages
  for cities never visited are spam and get penalized.

## 8. Measurement — 30/60/90 days

Template: `templates/measurement-plan.md`.

- Baseline first: impressions, clicks, average position (Search Console),
  organic sessions and conversions (Analytics). Record the date.
- Leading indicators (weeks): pages indexed, impressions rising,
  positions 11–30 moving up. Lagging: clicks, sales, leads.
- Review at 30/60/90 days against baseline. Report numbers as they are;
  "traffic up, sales flat" is a finding, not a failure to hide.
- Iterate: pages stuck at position 5–15 get better content/links first —
  they are closest to paying off. Pages with zero impressions after
  90 days get merged, rewritten, or deleted.

## 9. What never to do

- Buy backlinks, link farms, PBNs, or "guaranteed #1" services.
- Keyword stuffing, hidden text, cloaking, doorway pages.
- Fake reviews, fake ratings in schema, invented statistics.
- Copy competitor content; match their coverage, beat their usefulness.
- Promise rankings or traffic numbers. Promise the work and the
  measurement; results follow the market.

## Output format

Deliver, in order: (1) brief summary + assumptions, (2) keyword map,
(3) page/content plan with priorities, (4) briefs for the first batch,
(5) technical fixes list, (6) 30/60/90 measurement plan. Keep each part
scannable: tables over paragraphs, priorities marked P1/P2/P3.
