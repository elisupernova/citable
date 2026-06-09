# Skill 2 — Phase 1: Prompt Landscape Research

## Goal
Before writing a word, understand what LLMs actually cite for the target topic.
Map the landscape: format, signals, gaps, and opportunity.

---

## Step 1: Prompt Decomposition

Take the broad topic and decompose into specific target prompts.

**Decomposition method:**
Think like a buyer at different stages of awareness:

| Stage | Prompt Pattern | Example |
|-------|---------------|---------|
| Unaware | "What is [X]" | "What is passive house construction" |
| Problem-aware | "Why does [problem] happen" | "Why are heating bills so high in new builds" |
| Solution-aware | "Best [X] for [Y]" | "Best insulation for passive house walls" |
| Product-aware | "[X] vs [Y]" | "Passive house windows vs triple glazing" |
| Decision | "How to [choose/buy/spec] [X]" | "How to specify passive house windows for a project" |
| Long-tail | Specific + audience | "Passive house windows for architects Australia" |

Generate 8–12 prompts across these stages. Then prioritise top 3–5 by:
- Search intent clarity
- Brand ability to rank (do they have the credentials/experience?)
- Gap size (how weak is what's currently cited?)

---

## Step 2: LLM Citation Check

For each priority prompt, check what LLMs currently cite:

```
PROMPT: "[exact query]"
──────────────────────────────────────────
Claude response:     [what's cited / what's said / which URLs]
Perplexity:          [what's cited]
Gemini:              [what's cited]
Google AI Overview:  [if visible in search results]
──────────────────────────────────────────
CITED DOMAINS: [list]
FORMAT CITED:  [listicle / how-to / explainer / comparison / review]
CONTENT DEPTH: [shallow / medium / comprehensive]
GEO SIGNALS:   [what makes cited content strong]
GAPS NOTED:    [what's missing or weak]
```

---

## Step 3: Format Mapping

Match each prompt to its LLM-preferred content format:

| Prompt Pattern | LLM-Preferred Format | Notes |
|----------------|---------------------|-------|
| "Best X for Y" | Listicle (7–15 items) | Use a comparison table |
| "How to X" | HowTo (numbered steps) | Schema essential |
| "What is X" | Explainer with direct definition | 40–60 word opener critical |
| "X vs Y" | Comparison with verdict | Table + clear recommendation |
| "X for [audience]" | Niche guide or listicle | Audience-specific angle wins |
| "Is X worth it" | Review with verdict | Must reach a clear conclusion |
| "X cost / price" | Transparent pricing guide | Actual numbers, not ranges |
| "X near me / in [place]" | Local guide | NAP data + LocalBusiness schema |

If the prompt is ambiguous — check what format the top cited results actually use.
LLMs tell you what they want. Trust the evidence over the assumption.

---

## Step 4: Opportunity Scoring

Score each prompt on three axes (1–5 each):

| Axis | What It Measures | Score Guide |
|------|-----------------|-------------|
| **Gap size** | How weak is what's currently cited? | 5 = nothing good cited; 1 = strong content exists |
| **Brand fit** | Does the brand have the expertise to own this? | 5 = clear authority; 1 = no credible angle |
| **Volume proxy** | How many related searches / questions exist? | 5 = high question volume; 1 = niche edge case |

Total score out of 15. Prioritise highest scorers.

---

## Research Output

Present before moving to Phase 2 or 3:

```
PROMPT LANDSCAPE: [topic area]
Brand: [company name]
──────────────────────────────────────────

TOP PROMPTS (ranked by opportunity score)

1. "[prompt]" — Score: [n]/15
   Format: [type]
   Currently cited: [domain(s) or "nothing strong"]
   Gap: [what's missing]
   Brand angle: [why they can own this]

2. "[prompt]" — Score: [n]/15
   [same structure]

3. [etc.]

──────────────────────────────────────────
RECOMMENDED STARTING POINT:
"[prompt 1]" — [one sentence on why this is the best first piece]
──────────────────────────────────────────
```

Ask: "Does this look right? Any prompts to add, remove, or reprioritise before I build the briefs?"
