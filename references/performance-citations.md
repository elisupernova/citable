# Skill 4 — Phase 1: Citation Tracking

## Goal
Check whether tracked URLs are being cited by LLMs for their target prompts.
Build a citation log that shows gains, losses, and opportunities.

---

## Citation Check Protocol

For each URL in the tracking list:

### Step 1: Run the Target Prompts
Check each target prompt across at least two LLMs:
- Claude
- Perplexity
- Gemini

Optionally: ChatGPT Search, Google AI Overview

### Step 2: Record Citation Status

```
URL: [page URL]
TARGET PROMPTS:
  Prompt 1: "[exact query]"
    Claude:      [cited ✓ / not cited — / mentioned without cite ~]
    Perplexity:  [cited ✓ / not cited — / mentioned ~]
    Gemini:      [cited ✓ / not cited — / mentioned ~]
    Citation context: [what context — snippet / recommendation / list item]
    Position in response: [first cited / second / third / not primary]

  Prompt 2: "[exact query]"
    [same structure]

CITATION STATUS: [Cited / Partially cited / Not cited]
TREND: [New citation / Maintained / Lost / Unknown — first check]
```

---

## Citation Status Definitions

| Status | Meaning |
|--------|---------|
| **Cited ✓** | URL or brand is explicitly referenced with attribution |
| **Mentioned ~** | Brand or content referenced without URL citation |
| **Not cited —** | No reference in LLM response |
| **Competitor cited** | A competitor appears instead — note which one |

---

## Citation Log Format

Build a master log across all tracked URLs:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CITATION LOG — [Domain] — [Date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SUMMARY
  Total pages tracked:     [n]
  Pages cited:             [n] ([%])
  Pages not cited:         [n]
  New citations this cycle: [n]
  Lost citations:           [n]
  Competitor citations spotted: [n]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

CITED PAGES
  [URL] — [prompt] — [LLMs citing it] — [context]
  [URL] — [prompt] — [LLMs citing it] — [context]

NOT CITED (priority for attention)
  [URL] — [target prompt] — [last updated] — [suspected gap]

COMPETITOR CITATIONS SPOTTED
  [competitor URL] — [prompt] — [what they have that we don't]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Diagnosing Non-Citations

For every page that's not cited, run this quick diagnostic:

| Check | What to Look For |
|-------|-----------------|
| Direct answer present? | Is there a clear 40–60 word answer in the first 100 words? |
| FAQ schema present? | Validate using Google's Rich Results Test |
| Author attribution? | Is an author name + credentials visible? |
| Factual density? | Are there specific numbers and named examples? |
| Content freshness? | Is there a visible update date? |
| Competitor outranking? | What does the competitor have that this page doesn't? |

Flag the most likely cause per URL. This feeds directly into Phase 3 recommendations.

---

## New Prompt Opportunities

During citation checks, also note:
- Prompts where NO brand is cited consistently (total gap opportunity)
- Prompts where only weak content is cited (quality gap opportunity)
- New related prompts you encounter in LLM "related questions" sections

Log these as input for the next Skill 2 content planning cycle.
