# Skill 1 — Phase 2: Score & Analyse

## Scoring Scale
| Score | Label | Meaning |
|-------|-------|---------|
| 1–3 | Critical | Actively hurting visibility |
| 4–5 | Below Average | Missing fundamentals |
| 6–7 | Decent | Solid but specific gaps |
| 8–9 | Strong | Minor refinements only |
| 10 | Exemplary | Best-practice throughout |

---

## SEO Score (weight in overall: 35%)

### Sub-dimension 1: Technical On-Page (35% of SEO)
| Signal | Good | Deduct |
|--------|------|--------|
| Title tags | Unique, keyword-forward, 50–60 chars | −1 per missing/duplicate/truncated |
| Meta descriptions | Present, compelling, 140–160 chars | −1 per missing/generic |
| H1 | One clear H1 per page | −2 if missing or multiple |
| H2/H3 | Logical hierarchy, keyword-containing | −1 if flat or irrelevant |
| Canonical | Correctly implemented | −2 if missing sitewide |
| Image alt text | Descriptive on key images | −1 if significant images untagged |
| OG/Twitter cards | Present | −0.5 if absent |
| Internal links | Meaningful, descriptive anchors | −1 if thin or generic |

### Sub-dimension 2: Content Quality (35% of SEO)
| Signal | Good | Deduct |
|--------|------|--------|
| Word count | Key pages 800+ on competitive topics | −1 to −2 for thin pages |
| Keyword presence | Natural, not stuffed | −1 for absent or over-optimised |
| Freshness | Update signals present | −1 if no dates or stale content |
| Readability | Clear to target audience | −1 if jargon-heavy without explanation |
| Uniqueness | Clear point of view or data | −1 for pure commodity content |

### Sub-dimension 3: Structured Data (30% of SEO)
| Signal | Good | Deduct |
|--------|------|--------|
| Organization schema | Complete with contactPoint, logo | −3 if absent sitewide |
| Article/BlogPosting | Present on blog content | −2 if blog exists but no schema |
| FAQ schema | Present on FAQ content | −2 if FAQ exists but no schema |
| BreadcrumbList | Present | −0.5 if absent |
| No schema at all | — | Floor of 3 for this sub-dimension |

---

## GEO Score (weight in overall: 40%)

### Sub-dimension 1: E-E-A-T Signals (40% of GEO)
| Signal | Good | Deduct |
|--------|------|--------|
| Author attribution | Named authors with credentials on all content | −3 if absent sitewide |
| About page | Specific expertise, team, history, proof points | −2 if generic |
| Contact information | Phone, email, address visible | −1 if hidden or form-only |
| Trust signals | Testimonials, awards, certifications, press | +0.5 per type, up to +2 |
| Organization schema | Complete with sameAs social links | −2 if absent |

### Sub-dimension 2: Content for AI Synthesis (40% of GEO)
| Signal | Good | Deduct |
|--------|------|--------|
| Factual density | Specific numbers, named examples, cited data | −2 if vague throughout |
| Clear claims | Definitive, verifiable statements | −1 if everything is hedged |
| Comprehensiveness | Fully answers the target question | −1 if key angles are missing |
| Entity clarity | Obvious who, what, and who they serve | −2 if fuzzy |
| Originality | Unique angle, data, or perspective | −1 for commodity content |
| External citations | Links to authoritative sources | +0.5 if present |

### Sub-dimension 3: Technical GEO (20% of GEO)
| Signal | Good | Deduct |
|--------|------|--------|
| HTTPS | Secured | −3 immediately if HTTP |
| Sitemap | Present and accessible | −1 if absent |
| SpeakableSpecification | Present on any pages | +0.5 bonus |
| sameAs in Organization | Links to LinkedIn, social | −1 if absent |
| Clean robots.txt | No key content blocked | −2 if critical pages blocked |

---

## AEO Score (weight in overall: 25%)

### Sub-dimension 1: Featured Snippet Eligibility (35% of AEO)
| Signal | Good | Deduct |
|--------|------|--------|
| Direct answer paragraphs | 40–60 word answers at top of relevant pages | −3 if absent |
| Definition patterns | "X is a..." / "X refers to..." format | −1 if missing on definitional topics |
| List content | Numbered/bulleted lists answering questions | −1 if prose-only for list topics |
| Table content | Comparison or spec tables where relevant | −1 if absent where expected |

### Sub-dimension 2: Structured Answer Formats (40% of AEO)
| Signal | Good | Deduct |
|--------|------|--------|
| FAQ schema | Present with actual Q&A markup | −3 if FAQ exists but no schema |
| HowTo schema | Present on instructional content | −2 if how-to content has no schema |
| Question-phrased H2/H3 | At least 30% of H2s are question-format | −2 if none |
| SpeakableSpecification | Marks voice-friendly passages | +0.5 bonus |

### Sub-dimension 3: Voice & Conversational (25% of AEO)
| Signal | Good | Deduct |
|--------|------|--------|
| Conversational language | Matches how people speak | −1 if robotic/corporate throughout |
| Long-tail question coverage | How/what/why/is questions addressed | −1 if absent from FAQ/blog |
| Local signals | NAP data, LocalBusiness schema (if applicable) | −2 if local business and absent |

---

## Findings Object

Build this internally after scoring:

```
AUDIT FINDINGS
──────────────────────────────────────────
SCORES
  SEO:     [1–10] — [label]
  GEO:     [1–10] — [label]
  AEO:     [1–10] — [label]
  Overall: [average]

TOP GEO GAP (most impactful single fix):
  [specific finding with evidence]

CRITICAL ISSUES (score 1–3 on any sub-dimension)
  Each entry: [issue] | [page + evidence] | [recommended fix]

HIGH PRIORITY
  Each entry: [issue] | [page + evidence] | [recommended fix]

MEDIUM PRIORITY
  Each entry: [issue] | [recommended fix]

QUICK WINS (low effort, fast impact)
  Each entry: [action] | [effort: low] | [impact: medium/high]

STRENGTHS (genuine — cite specific evidence)
  Each entry: [strength] | [evidence]

EXTERNAL TOOLS NEEDED
  Each entry: [signal] | [tool]

COMPETITOR COMPARISON (if applicable)
  [subject site] vs [competitor 1] vs [competitor 2]
  Table: each sub-dimension score side by side
  Key gap: where competitor outperforms and why

VERDICT
  2–3 sentences. Honest. Specific. Actionable.
──────────────────────────────────────────
```

---

## Calibration Rules

- **Genuinely good sites get genuine praise.** Don't manufacture problems to fill space.
- **Weak sites get honest urgency.** Softening language that should be direct wastes the client's time.
- **GEO ≠ SEO.** A site can have excellent technical SEO and score 3 on GEO. Call this out explicitly if the gap is large.
- **Evidence is mandatory.** "Title tags could be improved" is not a finding. "The title tag on /services reads 'Services — [Brand]' at 24 characters and contains no primary keyword" is a finding.
- **Max 12 items in the priority matrix.** More than 12 dilutes the report. Be ruthless.
