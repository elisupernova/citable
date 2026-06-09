# Skill 2 — Phase 2: Competitor Content Mapping

## Goal
Map what competitors have published in the topic area.
Identify what's ranking or cited, where they're weak, and where we outperform.

---

## Competitor Discovery

If competitor domains aren't provided, identify them:
1. Run the top 2–3 priority prompts in Google
2. Note which domains appear consistently in top 5
3. Cross-check with LLM citation check results
4. These are the content competitors (may differ from business competitors)

---

## Per-Competitor Content Map

For each competitor, build:

```
COMPETITOR: [domain]
──────────────────────────────────────────
CONTENT INVENTORY (topic-relevant pages only)

Page 1: [URL]
  Type: [listicle / how-to / comparison / explainer]
  Target prompt: [what query this targets]
  Word count: [short / medium / long]
  GEO signals present: [author / schema / factual density / FAQ]
  AEO signals present: [FAQ schema / question headings / direct answer]
  Quality: [strong / adequate / weak] — [why in 1 sentence]
  Getting cited: [yes / no / unknown]

Page 2: [URL]
  [same structure]

[repeat for all relevant pages found]

──────────────────────────────────────────
COMPETITOR SUMMARY
  Strengths: [what they do well]
  Weaknesses: [where they're thin, outdated, or missing signals]
  Citation drivers: [the 1–3 signals most likely making them citable]
  Content gaps they haven't covered: [list]
──────────────────────────────────────────
```

---

## Gap Analysis Matrix

After mapping all competitors, build this table:

| Prompt | Us | Competitor A | Competitor B | Gap Exists? |
|--------|----|-------------|-------------|-------------|
| [prompt 1] | [status] | [status] | [status] | Yes / No |
| [prompt 2] | — | ✓ weak | ✓ strong | Yes — strong gap |
| [prompt 3] | — | — | — | Yes — total gap |

Status options: `—` (no content), `✓ weak`, `✓ adequate`, `✓ strong`

---

## Content Quality Benchmarks

For each prompt where competitors have content, rate it:

**Weak content (opportunity to outrank):**
- Generic advice with no specific data
- No author attribution
- No FAQ schema on FAQ-type content
- Thin word count (<500 words) on complex topics
- Last updated 2+ years ago
- No direct answer paragraph

**Strong content (need to match or exceed):**
- Specific numbers and named examples throughout
- Author with visible credentials
- FAQ schema present with 5+ Q&A pairs
- Comprehensive coverage (1500+ words on complex topics)
- Recent update signal
- Direct answer in first 100 words
- Organisation schema present

---

## Output: Competitive Opportunity Summary

```
COMPETITIVE OPPORTUNITY SUMMARY
──────────────────────────────────────────
TOTAL GAPS IDENTIFIED: [n]

BIGGEST OPPORTUNITIES (uncontested or weak competition):
1. [prompt] — [why this is the best opportunity]
2. [prompt] — [reason]
3. [prompt] — [reason]

WHERE COMPETITOR [X] IS STRONGEST (match or exceed):
  [prompt] — they have [what] — we need [what] to compete

RECOMMENDED CONTENT ORDER:
1. [prompt] — total gap, brand angle is clear
2. [prompt] — weak competition, high question volume
3. [prompt] — strong competitor but our data can win
──────────────────────────────────────────
```
