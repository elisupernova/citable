# Skill 1 — Phase 3: Report Generation

## Output Format Selection
Ask before generating:
- **A) Full report** — Word + PDF, all sections. Client-facing.
- **B) Executive brief** — Cover + summary + top 10 findings only.
- **C) Chat output** — Structured markdown, no files.

Default to C if user says "show me" or similar. Default to A if "send to client."

---

## Full Report Structure

### Cover Page
- Domain (large)
- Audit type (Quick / Full) + date
- Score summary with visual bars (●●●●●○○○○○)
- Prepared by: [Your Agency]

### Executive Summary (prose, 4–6 sentences)
- Overall health assessment
- Biggest single opportunity
- Most urgent risk
- One-sentence verdict: "This site is [X] — the priority is [Y]."

### Pages Audited
Table: URL | Type | Notable flags

### SEO Analysis
Three sub-sections with findings tables:
- Technical On-Page: Signal | Status (✅ ⚠️ ❌) | Finding | Fix
- Content Quality: Page | Depth | Issues | Fix
- Structured Data: Schema Type | Status | Gap

### GEO Analysis
- E-E-A-T Signals: Signal | Present? | Quality | Impact
- Content for AI Synthesis: narrative assessment (2–3 paragraphs, specific)
- Technical GEO: Signal | Status | Notes

### AEO Analysis
- Featured Snippet Eligibility: Page | Format | Opportunity
- Structured Formats: FAQ/HowTo schema status, question heading count
- Voice Readiness: brief narrative

### Priority Recommendations Matrix
Table: Priority 🔴🟠🟡🟢 | Recommendation | Dimension | Effort | Impact | Page(s)
Max 12 items. Sort: Critical → High → Quick Wins.

### Competitor Comparison (if applicable)
Score comparison table + narrative on key citation drivers.

### What's Working
Minimum 2 genuine strengths with specific evidence.

### External Tools Needed
Table: Signal | Tool | Why It Matters

### Glossary (Full audit only)
SEO, GEO, AEO, E-E-A-T, Schema, FAQ Schema, HowTo Schema,
Featured Snippet, Factual Density, Entity Clarity, sameAs

---

## Design Tokens
- Navy header: `1B2A4A`
- Accent blue: `2563EB`
- Score green (8–10): `16A34A`
- Score amber (5–7): `D97706`
- Score red (1–4): `DC2626`
- Table header fill: navy + white text
- Alternating rows: `F1F5F9`
- Body font: Arial 11pt
- Heading font: Arial bold

---

## Chat Output Format
```
## SEO / GEO / AEO Audit — [domain]
Date: [date] | Type: Quick/Full

### Scores
SEO: [X]/10 | GEO: [X]/10 | AEO: [X]/10

### Verdict
[2–3 sentences]

### 🔴 Critical Issues
1. [issue] — [evidence] → [fix]

### 🟢 Quick Wins
1. [action] → [how]

### What's Working
- [strength with evidence]
```

---

## Quality Check
- [ ] Every finding names a specific page and specific text/tag
- [ ] Score is justified by crawl evidence, not assumption
- [ ] Priority matrix has ≤ 12 items
- [ ] Verdict reaches a conclusion — not just a summary
- [ ] No generic phrases ("as you can see", "it's important to note")
- [ ] External tool gaps flagged honestly
