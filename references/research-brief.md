# Skill 2 — Phase 3: Brief & Calendar Generation

## Goal
Produce structured content briefs that Skill 3 can execute without ambiguity.
Every brief is a complete spec. No guesswork left for the writer.

---

## Single Content Brief Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CONTENT BRIEF
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

TITLE (H1 DRAFT):
[Compelling, keyword-forward title — 60–80 chars. Final version in Skill 3.]

TARGET PROMPT (PRIMARY):
"[exact query — as a user would type or speak it]"

SECONDARY PROMPTS TO COVER:
1. "[related query]"
2. "[related query]"
3. "[related query]"
4. "[related query — FAQ-style question]"

CONTENT TYPE: [Listicle / HowTo / Comparison / Explainer / Review]

FORMAT RATIONALE:
[1 sentence — why this format based on what LLMs cite for this prompt]

TARGET AUDIENCE:
[Specific — not "architects" but "structural engineers specifying passive house
builds on projects over $2M in Australia"]

ASSUMED KNOWLEDGE LEVEL: [Beginner / Intermediate / Expert]

BRAND ANGLE:
[What unique perspective, data, or experience the brand brings.
This is the E-E-A-T layer. Must be specific.]

COMPETITIVE EDGE:
[1 sentence — how this piece will outperform what's currently cited]

ESTIMATED LENGTH: ~[n] words

──────────────────────────────────────────
ARTICLE STRUCTURE
──────────────────────────────────────────

H1: [Title]

INTRO (80–120 words):
  Purpose: Direct answer paragraph — answer the primary prompt immediately.
  Include: Primary keyword + key stat or claim + what the article covers.

[H2 — question-phrased or keyword-forward]
  Content: [what this section covers — 2–3 sentences]
  Required signals: [any specific data, schema, or format needed here]

[H2 — next section]
  Content: [description]

[H2 — next section]
  Content: [description]

[Repeat as needed per content type format rules]

H2: Frequently Asked Questions
  Q1: [question — long-tail, as user would ask]
  Q2: [question]
  Q3: [question]
  Q4: [question]
  Q5: [question]
  [Add up to 10 total]

CONCLUSION (80–100 words):
  Purpose: Reach a verdict. One clear takeaway. Soft CTA.

──────────────────────────────────────────
REQUIRED GEO/AEO/SEO SIGNALS
──────────────────────────────────────────

E-E-A-T:
  [ ] Author name + credentials in byline
  [ ] Brand name referenced with context
  [ ] Minimum 3 specific data points (numbers, named examples, cited sources)

Structure:
  [ ] Direct answer paragraph in first 100 words
  [ ] All H2s are question-phrased or keyword-forward
  [ ] FAQ section with minimum 5 Q&A pairs

Schema (Skill 3 generates):
  [ ] Article or BlogPosting
  [ ] FAQPage
  [ ] HowTo (if applicable)
  [ ] Author

Metadata (Skill 3 generates):
  [ ] Title tag: 50–60 chars, keyword-forward, brand at end
  [ ] Meta description: 140–160 chars, keyword + soft CTA
  [ ] URL slug: short, keyword-containing, no dates

──────────────────────────────────────────
REFERENCES TO USE
──────────────────────────────────────────
[List any specific sources, data points, studies, or authoritative sites
the writer should cite or reference for credibility]

──────────────────────────────────────────
WHAT TO AVOID
──────────────────────────────────────────
[ ] Generic advice without specific data
[ ] Hedging language ("it depends", "it varies")
[ ] Mentioning competitors by name without a strategic reason
[ ] Keyword stuffing
[ ] Conclusions that just summarise instead of reaching a verdict

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
APPROVAL GATE
Confirm this brief before passing to Skill 3.
Changes after writing begins = rework. Get it right here.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Content Calendar Format

For `calendar` call type, generate 4–8 briefs mapped to a schedule.

```
CONTENT CALENDAR — [Brand] — [Month/Quarter]
──────────────────────────────────────────

WEEK 1
  Piece: [title draft]
  Prompt: "[target query]"
  Type: [format]
  Priority: [why this goes first]
  Est. length: [n] words
  Brief: [link or "attached"]

WEEK 2
  Piece: [title draft]
  Prompt: "[target query]"
  Type: [format]
  Priority: [reason]
  Est. length: [n] words

[Continue for each week]

──────────────────────────────────────────
CALENDAR LOGIC
  Week 1–2: [foundation pieces — high-gap, broad prompts]
  Week 3–4: [supporting pieces — secondary prompts, FAQ-heavy]
  Week 5–8: [depth pieces — niche audience, comparison, expert guides]

INTERLINKING PLAN
  [Which pieces link to each other and why — build topic cluster]
──────────────────────────────────────────
```

---

## Brief Quality Check

Before presenting any brief, verify:
- [ ] Target prompt is specific enough — a user would actually type this exactly
- [ ] Brand angle is specific — not "we have experience" but what experience and what it proves
- [ ] Content structure matches the LLM-preferred format for this prompt type
- [ ] FAQ questions are real user questions, not paraphrased headings
- [ ] "What to avoid" section is populated — not left as a template
- [ ] Required signals checklist is complete
- [ ] Competitive edge is stated — "this piece will outperform by doing X"
