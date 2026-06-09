# Skill 3 — Phase 3: Schema, Metadata & Quality Gate

## Schema Generation

Generate all applicable blocks after the article is written.
Present with: type label + where to paste + the block.
Mark any fields needing manual input with `// ⚠️ INSERT:`.

---

### Article / BlogPosting Schema

```json
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "[Exact H1 title]",
  "description": "[Meta description — 140–160 chars]",
  "author": {
    "@type": "Person",
    "name": "[Author name from brief]",
    "jobTitle": "[Author title]",
    "url": "// ⚠️ INSERT: author bio page URL"
  },
  "publisher": {
    "@type": "Organization",
    "name": "[Brand name]",
    "logo": { "@type": "ImageObject", "url": "// ⚠️ INSERT: logo URL" }
  },
  "datePublished": "// ⚠️ INSERT: YYYY-MM-DD",
  "dateModified": "// ⚠️ INSERT: YYYY-MM-DD",
  "url": "// ⚠️ INSERT: full page URL",
  "mainEntityOfPage": { "@type": "WebPage", "@id": "// ⚠️ INSERT: full page URL" }
}
```

Where to paste: `<script type="application/ld+json">` in the `<head>` of this page.

---

### FAQPage Schema

Generate from the FAQ section of the article. One question per entry.

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "[Question 1 — exact text from article]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[Answer 1 — complete answer, 40–80 words]"
      }
    },
    {
      "@type": "Question",
      "name": "[Question 2]",
      "acceptedAnswer": { "@type": "Answer", "text": "[Answer 2]" }
    }
    // [Continue for all Q&A pairs]
  ]
}
```

Where to paste: `<head>` of the same page. Separate `<script>` tag from Article schema.

---

### HowTo Schema (if applicable)

Generate only for HowTo format articles.

```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "[How to + task from H1]",
  "description": "[1-sentence overview from intro]",
  "step": [
    {
      "@type": "HowToStep",
      "name": "[Step 1 H2 title — action verb]",
      "text": "[Step 1 description — 2–3 sentences, specific]",
      "position": 1
    },
    {
      "@type": "HowToStep",
      "name": "[Step 2 title]",
      "text": "[Step 2 description]",
      "position": 2
    }
    // [Continue for all steps]
  ]
}
```

---

## Metadata

Present after schema blocks:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
METADATA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

TITLE TAG ([n] chars):
[Exact title — keyword first, brand at end, 50–60 chars]

META DESCRIPTION ([n] chars):
[Exact meta — keyword + value prop + soft CTA, 140–160 chars]

URL SLUG:
/[short-keyword-slug-no-dates]/

CANONICAL:
https://[domain]/[slug]/

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Count characters carefully. Title over 60 truncates in SERPs. Meta over 160 truncates.

---

## Pre-Publish Checklist

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PRE-PUBLISH CHECKLIST
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

CONTENT
[ ] Direct answer paragraph in first 100 words
[ ] All H2s are question-phrased or keyword-forward
[ ] Minimum 3 specific data points with numbers/names/citations
[ ] FAQ section present with minimum 5 Q&A pairs
[ ] Conclusion reaches a verdict — not just a summary
[ ] Author name and credentials in byline

SCHEMA
[ ] Article/BlogPosting schema in <head>
[ ] FAQPage schema in <head>
[ ] HowTo schema (if applicable)
[ ] All schema fields complete (no ⚠️ INSERT remaining)

METADATA
[ ] Title tag set (50–60 chars — counted)
[ ] Meta description set (140–160 chars — counted)
[ ] URL slug is short and keyword-containing
[ ] Canonical tag set

LINKS
[ ] Minimum 3 internal links added to relevant existing pages
[ ] Minimum 1 external link to authoritative source
[ ] No broken links

IMAGES
[ ] All images have descriptive alt text
[ ] Feature image is present and optimised

INDEXING
[ ] Page submitted to Google Search Console after publish
[ ] URL added to sitemap.xml

CITATION MONITORING
[ ] Add to Skill 4 tracking list: [page URL] + [target prompts]
[ ] First citation check: 2–4 weeks after publish
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Internal Quality Gate

Run before delivering the finished piece. Fix any failure before presenting.

```
QUALITY GATE
[ ] First paragraph directly answers the primary target prompt — no warm-up
[ ] No H2 is generic ("Overview", "Summary", "Key Points", "More Information")
[ ] Every paragraph that makes a claim has specific evidence
[ ] FAQ answers are self-contained (readable without the question)
[ ] No filler openers ("In today's...", "When it comes to...", "It is important...")
[ ] Conclusion makes a recommendation — does not just restate the article
[ ] Brand angle is visible in the content — does not read like generic AI output
[ ] Schema covers Article + FAQ (+ HowTo if applicable)
[ ] Title tag is 50–60 chars (counted)
[ ] Meta description is 140–160 chars (counted)
[ ] Any ⚠️ INSERT flags are surfaced to the user with context
```

If any item fails: fix it. Then re-check before delivering.
