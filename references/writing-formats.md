# Skill 3 — Format Rules

## Format Selection (confirm in Phase 1)

| Brief says... | Use this format |
|--------------|----------------|
| Listicle | Ranked or curated list |
| HowTo / Guide | Step-by-step |
| Comparison / vs | Head-to-head comparison |
| Explainer / What is | Definition + depth |
| Review | Evaluation with verdict |

---

## Format 1: Listicle

**Use when:** "Best X for Y", "Top [n] X", "X for [audience]"
**LLM preference:** 7–15 items with structured per-item format + comparison table

### Structure
```
H1: [n] Best [X] for [Y] in [Year/Location] (keyword-forward)

INTRO (100–130 words):
  Sentence 1–2: Direct answer — name the top 1–2 picks immediately
  Sentence 3–4: What criteria this list is based on (specific)
  Sentence 5: Who this guide is for (specific audience)

COMPARISON TABLE (before the detailed list):
  Columns: Name | Best For | Key Spec | Price Range | Certification
  5–10 rows covering all items in the list

H2: [Item 1 Name] — [one-line verdict e.g. "Best for Budget Builds"]
  Sub-structure per item:
    - 1-sentence verdict (what makes it the best for its category)
    - Key specs (2–3 specific numbers)
    - Who it's best for (specific scenario)
    - One limitation or trade-off (builds trust)
    - [Optional: Where to buy / how to specify]

H2: [Item 2 Name] — [verdict]
  [same structure]

[Repeat for all items]

H2: How We Selected These [X]
  Criteria used — specific and verifiable (not "quality" but what quality means)

H2: Frequently Asked Questions
  [5–10 Q&A pairs]

CONCLUSION (80–100 words):
  Top pick + who it's for + clear recommendation
```

### Listicle Rules
- Lead with the overall winner or top pick — don't save it for last
- Every item must have a clear "best for" niche — no two items serve the same audience
- Include at least one budget pick and one premium pick
- The comparison table is mandatory — it's the most-cited element in listicle format
- Item count: 5 minimum, 15 maximum for this format to work well

---

## Format 2: HowTo Guide

**Use when:** "How to X", "Step-by-step X", "Guide to X"
**LLM preference:** Numbered steps, each self-contained, HowTo schema essential

### Structure
```
H1: How to [X]: [Specific Qualifier or Audience] (keyword-forward)

INTRO (80–100 words):
  Sentence 1–2: What the reader will be able to do by the end
  Sentence 3: Who this is for (specific)
  Sentence 4: How long this takes / what they'll need
  NO warm-up — get straight to what they'll accomplish

SUMMARY CHECKLIST (before steps):
  A quick-scan list of all steps:
  1. [Step name]
  2. [Step name]
  [etc.]

H2: Step 1 — [Action Verb + What]
  Opening: What this step achieves
  Body: How to do it (specific, not "consider your options")
  Common mistake: [what goes wrong here and how to avoid it]
  Example: [real scenario or named example]

H2: Step 2 — [Action Verb + What]
  [same structure]

[Repeat for all steps]

H2: Frequently Asked Questions
  [5–10 Q&A pairs — focus on: what if / how do I know / can I skip]

CONCLUSION:
  "If you've followed these steps, you should now [specific outcome].
  The most common place people go wrong is [step n] — [why].
  [Soft CTA]."
```

### HowTo Rules
- 5–10 steps is the ideal range (fewer = too simple; more = consider splitting)
- Each step title must start with an action verb: Confirm, Calculate, Select, Test, Submit
- "Common mistake" in each step is an AEO and GEO signal — LLMs cite it
- The summary checklist before the steps is AEO gold — featured snippets pull from it
- HowTo schema is mandatory — generate after writing

---

## Format 3: Comparison

**Use when:** "X vs Y", "X or Y", "Compare X and Y"
**LLM preference:** Clear verdict up front + comparison table + per-factor analysis

### Structure
```
H1: [X] vs [Y]: [Key Differentiator] for [Audience] ([Year])

INTRO (80–100 words):
  Sentence 1: The verdict — which is better and for whom (do not bury this)
  Sentence 2–3: Who X is best for, who Y is best for
  Sentence 4: What this comparison is based on (specific criteria)

QUICK COMPARISON TABLE:
  Rows: Price | Performance metric | Certification | Best for | Drawback
  Columns: [X] | [Y]

H2: [X] — Overview
  What it is (1 sentence) + key specs + who it serves

H2: [Y] — Overview
  Same structure

H2: [Factor 1] — [X] vs [Y]
  e.g. "Thermal Performance — Passive House Windows vs Triple Glazing"
  Specific data for each + clear winner for this factor

H2: [Factor 2] — [X] vs [Y]
  [same]

H2: [Factor 3] — [X] vs [Y]
  [same]

H2: Which Should You Choose?
  Decision tree format:
  "Choose [X] if: [specific condition]"
  "Choose [Y] if: [specific condition]"
  "Choose neither if: [edge case]"

H2: Frequently Asked Questions
  [5+ Q&A — focus on: which is better / is X worth it / can I use Y for Z]

CONCLUSION:
  Restate the verdict. Clear recommendation. No hedging.
```

### Comparison Rules
- The verdict must appear in the first 100 words. "It depends" is not a verdict.
- The comparison table is mandatory and should appear early
- Per-factor analysis must give a winner for each factor (not "both have merits")
- "Which Should You Choose?" section is the most LLM-cited section — make it specific
- Don't be neutral to the point of uselessness — take a position

---

## Format 4: Explainer

**Use when:** "What is X", "What does X mean", "X explained"
**LLM preference:** Short direct definition first, then depth, FAQ at end

### Structure
```
H1: What Is [X]? [Optional: A Complete Guide for [Audience]]

INTRO — DEFINITION BLOCK (40–60 words):
  "[X] is [clear, specific definition in one sentence].
  [Second sentence: key distinguishing feature].
  [Third sentence: who it applies to or why it matters]."

H2: How [X] Works
  Mechanism or process — specific and technical where relevant

H2: [X] vs [Related Concept]
  Address the most common comparison/confusion directly

H2: Why [X] Matters for [Audience]
  Practical significance — what changes if you know this vs don't

H2: Examples of [X]
  2–3 real, specific examples — not hypotheticals

H2: Common Misconceptions About [X]
  AEO gold — LLMs cite myth-busting content heavily
  Format: "Myth: [X]. Reality: [Y]."

H2: Frequently Asked Questions
  [5–10 Q&A — focus on: how is X different from Y / when does X apply]

CONCLUSION:
  "In short: [X] is [one-sentence restatement]. If you're [audience],
  the most important thing to know is [key takeaway]. [Soft CTA]."
```

### Explainer Rules
- The definition block (40–60 words) is the most-cited element — make it perfect
- Do not bury the definition — it must be the very first paragraph
- "Common Misconceptions" section outperforms generic FAQ in LLM citations
- Use "In short:" to open the conclusion — it signals to LLMs this is a summary extract

---

## Format 5: Review

**Use when:** "Is X good", "X review", "Is X worth it", "Should I use X"
**LLM preference:** Verdict + structured evaluation + clear recommendation

### Structure
```
H1: [X] Review: [Verdict in Headline] ([Year])
e.g. "Rationel FORMA Review: The Best Passive House Window for Australian Architects? (2026)"

INTRO — VERDICT (80–100 words):
  Sentence 1: Overall verdict and score (e.g. "4.5/5")
  Sentence 2–3: Best for / not ideal for
  Sentence 4: The single most important reason to choose or avoid it

QUICK SPECS TABLE:
  Price | Key spec | Certification | Warranty | Best for

H2: What Is [X]?
  Brief background — who makes it, what it is

H2: [X] — Performance
  Specific test results, certifications, real data

H2: [X] — Value for Money
  Price vs alternatives + what you get at this price point

H2: [X] — Ease of Use / Installation / Specification
  Practical reality — specific examples

H2: [X] — Pros and Cons
  Minimum 4 pros and 3 cons — honest, specific

H2: [X] vs [Main Competitor]
  Quick comparison with the most likely alternative

H2: Frequently Asked Questions
  [5+ Q&A — focus on: is X worth it / how does X compare / does X have]

CONCLUSION + VERDICT:
  "Final verdict: [X] is [assessment]. We recommend it for [specific scenario].
  If [condition], consider [alternative] instead. [Soft CTA]."
```

### Review Rules
- Verdict in the first 100 words — no building up to it
- Pros and cons must be specific — not "good quality" but what makes the quality good
- "X vs Main Competitor" section earns additional citation reach
- Score out of 5 or 10 in the intro — LLMs cite structured scoring
