# Skill 1 — Phase 4: Remediation Asset Generation

## Goal
Turn audit findings into deploy-ready assets. No placeholders.
Use actual site content to generate real, specific deliverables.

Ask before starting:
- A) Schema markup only
- B) Copy fixes only (title tags, meta, headings)
- C) Page rewrites (About, author bios, FAQ content)
- D) All of the above

Generate in critical priority order. Tell the user the order before starting.

---

## Delivery Format (for every asset)

```
ASSET: [type]
PAGE: [URL where this goes]
WHERE TO PASTE: [exact location in HTML/CMS]
──────────────────────────────────────────
[The asset — complete and paste-ready]
──────────────────────────────────────────
⚠️ NEEDS INPUT: [any fields requiring manual data, clearly flagged]
```

---

## Schema Assets

### Organization Schema
Use real crawl data. Mark missing fields with `// ⚠️ ADD:`.

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "[from site]",
  "url": "[root URL]",
  "logo": { "@type": "ImageObject", "url": "[logo URL or ⚠️ ADD]" },
  "description": "[write from About page content — 1–2 sentences]",
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "[from site or ⚠️ ADD]",
    "email": "[from site or ⚠️ ADD]",
    "contactType": "customer service"
  },
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "[from site or ⚠️ ADD]",
    "addressLocality": "[city or ⚠️ ADD]",
    "addressCountry": "[country or ⚠️ ADD]"
  },
  "sameAs": ["[LinkedIn or ⚠️ ADD]", "[Twitter or ⚠️ ADD]"]
}
```

### FAQPage Schema
One block per page with FAQ content. Minimum 5 Q&A pairs.
Write questions as real user searches ("How much does X cost?" not "Cost").
Each answer: 40–80 words, self-contained.

### Article Schema
Generate for each blog post or resource page crawled.
Use real title, author, date. Flag missing fields.

### HowTo Schema
Generate for any step-by-step content.
Each step: action verb + what to do + why it matters.

---

## Copy Fix Assets

### Title Tag Rewrites
```
PAGE: [URL]
CURRENT (chars): "[exact text]" ([n] chars)
ISSUE: [too short / missing keyword / generic / truncated]
FIX ([n] chars): "[new title — keyword-forward, brand at end, 50–60 chars]"
```

### Meta Description Rewrites
```
PAGE: [URL]
CURRENT (chars): "[exact text or ABSENT]"
ISSUE: [absent / generic / too short / no CTA]
FIX ([n] chars): "[new meta — 140–160 chars, keyword + soft CTA]"
```

### Question-Phrased Heading Rewrites
```
PAGE: [URL]
CURRENT H2: "[text]"
FIX: "[question-phrased version — how a user would actually search this]"
```

---

## Page Rewrite Assets

### About Page
Structure: Who + credential evidence → What makes them different → Proof points → Team → Contact nudge.
Length: 300–500 words. Dense with specifics, light on adjectives.
Write in existing brand voice (match from crawl).

### Author Bios
Per author found (or inferred from site). One bio each.
Format: Name + Title → expertise + years + credential → one human detail → link anchor.
Length: 3–4 sentences.

### FAQ Content (new)
If site lacks FAQ content: generate 10–15 Q&A pairs for the topic area.
Base questions on: common buyer searches, objections, comparisons, how-to queries.
Deliver: plain Q&A first (for the page) + FAQPage schema block underneath.

### Direct Answer Paragraphs
For pages missing opener format:
```
PAGE: [URL]
PRIMARY QUESTION THIS PAGE ANSWERS: [what]
DIRECT ANSWER OPENER (40–60 words):
[write — factual, specific, cites key number or named example]
```
