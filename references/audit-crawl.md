# Skill 1 — Phase 1: Crawl & Collect

## Goal
Collect raw signal data. No scoring. Capture exactly what exists — not what should exist.

---

## Step 0: Homepage Discovery (always run first)

Before building the crawl list, fetch the root URL and extract the site skeleton:

```
HOMEPAGE DISCOVERY
  Full <title> tag:      [exact text]
  Meta description:      [exact text or ABSENT]
  H1:                    [exact text, count]
  H2s:                   [list all, up to 10]
  Navigation links:      [all hrefs in main nav — these are the priority pages]
  Internal links:        [all unique internal URLs on homepage]
  robots.txt:            [fetch /robots.txt — note any blocked paths]
  sitemap.xml:           [fetch /sitemap.xml — present? how many URLs?]
  JSON-LD schema blocks: [copy all verbatim]
  OG / Twitter cards:    [present / absent]
  HTTPS:                 [yes / no]
  Canonical:             [URL or ABSENT]
```

Use navigation links + sitemap to build the full crawl list.
Then proceed to prioritised page-by-page crawl below.

---

## Pre-Crawl: Site Fingerprint

Before crawling individual pages, build the site fingerprint:

```
SITE FINGERPRINT
Domain: [URL]
robots.txt: [fetch and summarise — any blocked paths?]
sitemap.xml: [present? how many URLs? categories?]
HTTPS: [yes/no]
Canonical strategy: [consistent/mixed/missing]
Schema present anywhere: [yes/no — list types spotted]
Total pages to crawl: [from sitemap or nav discovery]
```

---

## Crawl Priority Order

### Quick Audit (6 pages max)
1. Homepage
2. About / Team
3. Primary service or product page
4. Blog index or most recent post
5. FAQ page (if exists)
6. Contact page

### Full Audit
All discoverable pages from sitemap + navigation, excluding:
- Tag/category archives
- Paginated index pages (/page/2, etc.)
- Thank you / confirmation pages
- Login / account pages

---

## Per-Page Capture Template

For every page, record:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PAGE: [URL]
TYPE: [Homepage / About / Service / Blog Post / FAQ / Contact / Other]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

TECHNICAL
  Title tag:        [exact text] ([char count])
  Meta description: [exact text or ABSENT] ([char count])
  Canonical:        [URL or ABSENT]
  H1:               [exact text] (count: [n])
  H2s:              [list first 8]
  H3s:              [list first 5]
  Image alt text:   [present on key images / missing / partial]
  Internal links:   [count] — anchor text quality: [descriptive / generic / mixed]
  OG tags:          [present / absent]

CONTENT
  Word count:       [short <300 / medium 300–800 / long 800+]
  Specific data:    [yes — examples / no]
  Author credit:    [name + credentials / name only / absent]
  Date signals:     [published date / updated / none]
  Readability:      [clear to non-expert / technical / mixed]

SCHEMA
  Types present:    [list all @type values found in JSON-LD]
  FAQ schema:       [present with Q&A / HTML only / absent]
  HowTo schema:     [present / absent]
  Organization:     [complete / partial / absent]
  Author:           [present / absent]
  Article:          [present / absent]

GEO SIGNALS
  Author credentials visible:  [what exactly / absent]
  About page quality:          [specific + credible / generic / N/A]
  Contact info visible:        [phone + email + address / partial / absent]
  Trust signals:               [list: testimonials / awards / certifications / press]
  Factual claims with data:    [examples or none]
  Entity clarity:              [clear / vague — why]
  sameAs social links:         [list or absent]

AEO SIGNALS
  Direct answer paragraph:     [present in first 100 words / buried / absent]
  Question-phrased H2s/H3s:    [list examples or none]
  FAQ section:                 [yes + schema / yes HTML only / absent]
  HowTo formatting:            [numbered steps with schema / list only / absent]
  Long-tail question coverage: [examples or absent]

ISSUES SPOTTED
  [bullet quick flags for scoring phase]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Competitor Crawl

For competitor URLs, run the same template but focus on:
- GEO signals section (this is what drives citation)
- Schema types present
- FAQ and direct answer presence
- Author + About page quality

After all competitor pages:

```
COMPETITOR SUMMARY: [domain]
GEO strengths: [what they do well]
GEO gaps:      [what they're missing]
Citation drivers: [the 2–3 signals most likely making them citable]
```

---

## What Cannot Be Measured Here

Flag these in the report — do not guess:

| Signal | External Tool Required |
|--------|----------------------|
| Page speed / Core Web Vitals | Google PageSpeed Insights |
| Mobile rendering | Google Search Console |
| Backlink profile / DA | Ahrefs, Semrush, or Moz |
| Index coverage / crawl errors | Google Search Console |
| Actual keyword rankings | Semrush, Ahrefs, or Search Console |
| Click-through rate | Google Search Console |
