# Skill 4 — Phase 3: Report & Recommendations

## Report Output Options

Ask before generating:
- A) Full performance report — Word + PDF (client or internal)
- B) Summary briefing — key findings + action plan only
- C) Chat output — structured markdown, no files

---

## Full Report Structure

### Cover
- Domain
- Review period (e.g. "June 2026 Monthly Review")
- Review type (Citation / SEO / Full / Monthly)
- Prepared by: [Your Agency]

### Executive Summary (4–6 sentences, prose)
- Overall performance direction (improving / holding / declining)
- Biggest win this period
- Biggest risk or gap
- One-sentence action priority: "The single most impactful action this month is [X]."

### Citation Performance

**Summary table:**
| Page | Target Prompt | Claude | Perplexity | Gemini | Status | Trend |
|------|--------------|--------|------------|--------|--------|-------|

**Key findings (narrative, 2–3 paragraphs):**
- Which pages are being cited and in what context
- Which pages are not cited and likely why
- Competitor citation activity spotted

### SEO Performance (if GSC data available)

**Summary table:**
| Page | Impressions | Clicks | CTR | Avg Position | vs Last Period |
|------|------------|--------|-----|-------------|----------------|

**Key findings:**
- Top performers
- Declining pages + likely cause
- Missed featured snippet opportunities

### Content Tier Summary

| Page | Tier | Priority Action |
|------|------|----------------|
| [URL] | 1 — Performing | Maintain |
| [URL] | 3 — Stalled | Add FAQ schema + update stats |
| [URL] | 4 — Underperforming | Significant refresh or restructure |

### What's Working (and Why)

Not just "Page X performed well." Explain the mechanism:
"[Page URL] is being cited in Perplexity for '[prompt]' — most likely because it's
the only piece in this topic area with a direct answer paragraph in the first
100 words and a complete FAQPage schema. The citation appears in the context of
[how LLM presents it]."

### What Needs Attention

"[Page URL] has not been cited in 3 consecutive checks despite ranking position [n] in Google.
The likely cause: no FAQ schema, no author attribution, and the primary definition is buried
in paragraph 4. Recommended fix: move the direct answer to the opener, add author byline,
add FAQPage schema for the existing FAQ section."

### Schema Health

| Page | Article | FAQ | HowTo | Issues |
|------|---------|-----|-------|--------|

### Priority Action Plan

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ACTION PLAN — [Period]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔴 DO THIS WEEK (highest leverage)
  1. [Specific action] on [URL] — [why it's urgent]
  2. [Specific action] on [URL] — [impact expected]

🟠 DO THIS MONTH
  3. [Action] — [URL] — [what it fixes]
  4. [Action] — [URL] — [what it fixes]
  5. [Schema fix] on [URL] — [what's broken]

🟡 PLAN FOR NEXT CYCLE
  6. [New content brief needed] — [prompt] — [opportunity]
  7. [Content update] — [URL] — [what needs refreshing]

🟢 MONITOR
  8. [URL] — [what to watch for] — [check again: date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Next Cycle Recommendations

Feed forward into Skill 2 for the next planning cycle:

**New prompt opportunities spotted:**
- "[prompt]" — currently nothing strong cited — total gap
- "[prompt]" — weak content cited — quality gap

**Content to refresh:**
- [URL] — reason — suggested update

**Content to retire or repurpose:**
- [URL] — not performing after X months — suggest repurposing as [format]

---

## Chat Output Format

```
## Performance Report — [domain] — [date]

### Summary
[4–6 sentences]

### Citation Status
| Page | Prompts Checked | Cited | Not Cited |
|------|----------------|-------|-----------|

### Key Findings
[Bullet points — specific, evidence-based]

### 🔴 Priority Actions This Week
1. [action]
2. [action]

### 🟡 Next Cycle Opportunities
- [prompt gap]
- [content to refresh]
```

---

## Report Quality Check

Before delivering:
- [ ] Executive summary states a clear priority action — not just an overview
- [ ] Every finding about a non-cited page includes a specific likely reason
- [ ] Action plan items are specific (URL + action + reason) — not generic
- [ ] Next cycle recommendations feed back into Skill 2 with specific prompts
- [ ] No finding says "consider improving" — every item has a clear instruction
- [ ] Schema health table is complete
- [ ] Competitor citations are noted where spotted
