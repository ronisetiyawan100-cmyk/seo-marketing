# Technical SEO Audit Checklist

Run top to bottom; fix in order. Note date + evidence for every finding.

## Indexing

- [ ] `site:yourdomain.com` returns roughly the real page count
- [ ] robots.txt does not block money pages, CSS/JS needed to render
- [ ] XML sitemap exists, contains only canonical 200 URLs, submitted
      in Google Search Console
- [ ] Canonical tag on every page points to itself (or the true original)
- [ ] Noindex only where intended (thank-you pages, internal search)
- [ ] Search Console coverage: no spike in "Crawled — currently not
      indexed" on important pages

## Speed & mobile (Core Web Vitals)

- [ ] LCP < 2.5s on mobile: compress/resize hero image, preload it
- [ ] CLS < 0.1: width/height on images and embeds, no late banners
- [ ] INP < 200ms: cut heavy scripts, defer non-critical JS
- [ ] Text readable without zoom; tap targets ≥ 48px; no horizontal scroll

## Site structure

- [ ] Every money page reachable within 3 clicks from homepage
- [ ] No orphan pages (zero internal links in)
- [ ] Broken internal links fixed; redirect chains ≤ 1 hop
- [ ] One host canonical: www or non-www, http → https, all 301

## Duplication & thin content

- [ ] Unique title + meta description per indexable page
- [ ] Near-duplicate pages merged with 301 to the survivor
- [ ] Thin pages (<300 useful words, no unique value) expanded or cut
- [ ] Faceted/filter URLs canonicalized or blocked from indexing

## Structured data & trust

- [ ] Product schema only with real price/availability
- [ ] FAQ schema only for questions visible on the page
- [ ] LocalBusiness schema matches Google Business Profile exactly
- [ ] About + contact pages exist with real details

## Security & hygiene

- [ ] HTTPS everywhere, valid certificate, no mixed content
- [ ] Admin/login pages not indexable; backups running
- [ ] Analytics + Search Console installed and recording
