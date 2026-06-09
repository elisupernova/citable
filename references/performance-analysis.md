# Skill 4 — Phase 2: Performance Analysis

## Goal
Turn raw data into insight. Identify what's working, what's stalled, and what needs action.

---

## Data Sources

Use whatever is available. Always note which sources were used in the report.

| Source | What It Shows | How to Access |
|--------|--------------|---------------|
| Google Search Console | Impressions, clicks, CTR, position | Export CSV or paste key metrics |
| Citation log (Phase 1) | LLM citation status and trends | From Phase 1 output |
| Manual site check | Schema validity, content freshness | Fetch pages directly |
| Rich Results Test | FAQ/HowTo schema working? | developers.google.com/search/docs/appearance/structured-data/search-gallery |

If GSC data is not available, note: "GSC data unavailable — analysis based on citation tracking only."

---

## GSC Data Analysis

If GSC data is provided (CSV or pasted metrics), analyse:

### Impressions & Clicks

```
URL: [page]
  Impressions: [n]  (vs last period: [+/-n])
  Clicks:      [n]  (vs last period: [+/-n])
  CTR:         [n]% (benchmark: 3–5% is healthy for informational)
  Avg position: [n] (target: <10 for primary keyword)
```

**Interpretation rules:**
- High impressions + low CTR = title tag or meta description problem → fix copy
- Low impressions + good position = low search volume topic → consider keyword pivot
- High position (1–3) + low CTR = rich result opportunity → add FAQ schema
- Declining impressions = competitor publishing newer content → refresh needed

### Position Trends

Flag:
- **Rising** (gaining ground): What changed? Reinforce it.
- **Stable** (holding): Maintain — no action needed unless CTR is low.
- **Declining** (losing position): When did it start? What changed? Likely causes.

### Query Performance

If query data is available:
- What queries is each page appearing for?
- Are there unexpected queries (new opportunities)?
- Are there high-impression/low-click queries (missed featured snippet opportunities)?

---

## Content Performance Tiers

Classify each tracked URL into one of four tiers:

```
TIER 1 — PERFORMING (cited + ranking + healthy CTR)
  Action: Maintain. Minor freshness updates every 3 months.

TIER 2 — GAINING (cited or ranking, improving trend)
  Action: Reinforce. Add internal links. Light update to add new data.

TIER 3 — STALLED (was performing, now flat or minor decline)
  Action: Diagnose. Check: freshness, competitor activity, schema validity.
  Likely fix: Add new section, update stats, add FAQ schema.

TIER 4 — UNDERPERFORMING (low citations, low rankings, declining)
  Action: Significant update or restructure.
  If still not performing after update: repurpose as a different format.
```

---

## Content Update Threshold

A piece needs a significant update when any of the following:
- Specific stats or data points are 12+ months old
- A competitor has published more comprehensive content in the last 3 months
- The page has not been cited in any LLM for 3+ consecutive checks
- The topic has materially changed (new regulations, new products, new standards)
- Google position has dropped 5+ places from its peak

A piece needs a light update (freshness signal) when:
- 3+ months since last update
- 1–2 new data points are available to add
- A new FAQ question has emerged from LLM "related questions"

---

## Schema Validation Check

For each tracked URL, verify:
- Article/BlogPosting schema: present and error-free
- FAQPage schema: present, all Q&A rendering correctly
- HowTo schema (if applicable): steps structured correctly

Check via: Google Rich Results Test → paste URL → note any errors.

Log:
```
[URL]: Schema status
  Article: [valid / errors / absent]
  FAQ: [valid / errors / absent — n questions detected]
  HowTo: [valid / errors / N/A]
  Action needed: [fix field X / add schema / no action]
```
