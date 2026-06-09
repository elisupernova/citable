# GEO / SEO / AEO Visibility System — Master SOP

**Version:** 2.0
**Owner:** [Your Agency / Brand]
**Scope:** All brand and client visibility work across traditional search, AI-powered engines, and voice/featured snippets

---

## 1. Purpose

This SOP governs the full workflow for building and maintaining search visibility across three dimensions:

| Dimension | Full Name | Where It Shows Up |
|-----------|-----------|-------------------|
| **SEO** | Search Engine Optimisation | Google, Bing — traditional organic |
| **GEO** | Generative Engine Optimisation | ChatGPT, Perplexity, Gemini, Claude |
| **AEO** | Answer Engine Optimisation | Featured snippets, voice, People Also Ask |

The system runs on four Claude skills. Each skill handles one stage of the workflow. They are designed to hand off to each other, and this SOP defines exactly when and how.

---

## 2. The Four Skills

| Skill | File | Purpose |
|-------|------|---------|
| **Skill 1 — Research & Audit** | `skill-1-audit.skill` | Crawl, score, report, fix |
| **Skill 2 — Content Research & Planning** | `skill-2-research.skill` | Prompt mapping, gap analysis, content briefs |
| **Skill 3 — Content Writing** | `skill-3-writing.skill` | Write GEO/SEO/AEO-optimised content |
| **Skill 4 — Performance & Reporting** | `skill-4-performance.skill` | Citation tracking, insights, recommendations |

---

## 3. Integrated Workflow

### 3.1 Standard Loop (New Client or New Topic)

```
STAGE 1 — DIAGNOSE
  Skill 1: Run Full Audit on client's site
  Skill 1: Run Quick Audit on top 1–2 competitors
  Output: Scored audit report + gap list + fix assets
  Gate: Audit report reviewed, fix assets deployed

STAGE 2 — PLAN
  Skill 2: Map prompt landscape for target topic
  Skill 2: Analyse what LLMs cite for each prompt
  Skill 2: Generate content briefs + calendar
  Output: Approved content brief for each piece
  Gate: Brief confirmed before any writing begins

STAGE 3 — CREATE
  Skill 3: Write each piece from the approved brief
  Skill 3: Generate schema, metadata, deploy checklist
  Output: Publish-ready article + all schema blocks
  Gate: Pre-publish Quick Audit (GEO score 7+) before going live

STAGE 4 — MEASURE
  Skill 4: Track citations across LLMs (2–4 weeks post-publish)
  Skill 4: Analyse performance data
  Skill 4: Generate report + recommendations
  Output: Performance report + prioritised next actions
  Gate: Monthly review cycle
```

### 3.2 Maintenance Loop (Ongoing)

```
Monthly:
  Skill 1: Quick Audit on own site — flag any score drops
  Skill 4: Citation check across top target prompts
  Skill 2: Identify new prompt opportunities
  Skill 3: Update or create 2–4 new pieces per cycle
```

### 3.3 New Business / Pitch Flow

```
Pre-call (15 minutes):
  Skill 1: Quick Audit on prospect's site
  Capture top 3 GEO gaps as conversation anchors

During call:
  Skill 2: Live prompt research for their topic
  Show what's cited, show the gap, show the opportunity

Post-call:
  Skill 1: Full Audit report as leave-behind
  Positions you as already doing the work
```

---

## 4. Quality Gates

Every stage has a gate. Do not proceed to the next stage without passing the gate.

### Gate 1 — Post-Audit
Before moving to planning, confirm:
- [ ] Audit report delivered (Word + PDF)
- [ ] Fix assets identified and handed off
- [ ] Critical schema gaps (Organisation, FAQ) addressed
- [ ] Competitor GEO signals documented

### Gate 2 — Post-Brief
Before writing begins, confirm:
- [ ] Target prompt is specific (not "passive house windows" but "best passive house windows for architects in Australia 2026")
- [ ] Brand angle is defined — what makes this piece different from what's cited
- [ ] Content format matches LLM-preferred format for this prompt type
- [ ] Required GEO signals listed in the brief
- [ ] Brief approved by relevant stakeholder

### Gate 3 — Pre-Publish
Before any piece goes live, confirm:
- [ ] Quick Audit score: GEO ≥ 7, AEO ≥ 6
- [ ] FAQ schema present and valid
- [ ] Article/Author schema present
- [ ] Title tag 50–60 chars, meta description 140–160 chars
- [ ] At least 3 internal links added
- [ ] At least 1 external link to authoritative source
- [ ] Direct answer paragraph in first 100 words
- [ ] Author name + bio visible on page

### Gate 4 — Post-Performance Review
After measurement, confirm:
- [ ] Citation status checked in Claude, Perplexity, Gemini, ChatGPT
- [ ] Underperforming pieces flagged for update
- [ ] New prompt opportunities identified
- [ ] Next content cycle brief initiated

---

## 5. GEO Writing Standards

These standards apply to ALL content created by Skill 3. They are the minimum bar.

### 5.1 Structure Standards
- **Lead with the direct answer.** First 100 words must answer the primary target prompt. No warm-up.
- **H2s are question-phrased or keyword-forward.** Never generic ("Overview", "More Information").
- **FAQ section required on every piece.** Minimum 5 Q&A pairs. Each answer self-contained.
- **One direct answer paragraph per major section.** 40–60 words, structured for extraction.

### 5.2 Content Quality Standards
- **Specificity over generality.** Every paragraph making a claim must include a number, named example, or cited source.
- **Depth over breadth.** One topic covered comprehensively beats five topics covered shallowly.
- **Brand angle visible.** The piece must reflect unique experience, data, or perspective — not just aggregate existing information.
- **No filler.** If a sentence doesn't add information, cut it.

### 5.3 Schema Standards
- **Article or BlogPosting schema on every piece.**
- **FAQPage schema on every FAQ section.**
- **HowTo schema on any step-by-step content.**
- **Author schema with credentials on every piece.**
- **All schema validated before deploy.**

### 5.4 Metadata Standards
- **Title tag:** 50–60 characters, keyword-forward, brand name at end.
- **Meta description:** 140–160 characters, includes topic keyword and soft CTA.
- **URL slug:** Short, keyword-containing, no dates.
- **Canonical:** Self-referencing canonical on every page.

---

## 6. Scoring Reference

All audits use this scale:

| Score | Label | Meaning |
|-------|-------|---------|
| 1–3 | Critical | Actively hurting visibility |
| 4–5 | Below Average | Missing fundamentals |
| 6–7 | Decent | Solid but gaps remain |
| 8–9 | Strong | Minor refinements only |
| 10 | Exemplary | Best-practice throughout |

Minimum viable scores for published content:
- **SEO:** 6+ (fundamentals present)
- **GEO:** 7+ (E-E-A-T and factual density present)
- **AEO:** 6+ (FAQ schema and question headings present)

---

## 7. File Naming Conventions

| Output | Naming Format | Example |
|--------|--------------|---------|
| Audit report | `[domain]-audit-[YYYYMM].docx` | `[client]-audit-[YYYYMM].docx` |
| Content brief | `brief-[slug]-[YYYYMM].md` | `brief-passive-house-windows-202606.md` |
| Published article | `/[keyword-slug]/` | `/best-passive-house-windows-architects/` |
| Performance report | `[domain]-report-[YYYYMM].docx` | `[client]-report-[YYYYMM].docx` |

---

## 8. Monitoring Protocol

### LLM Citation Checks
Run manually every 2–4 weeks per target prompt:

1. Open Claude, Perplexity, Gemini, ChatGPT
2. Type the exact target prompt
3. Note: Is the brand cited? Which URL? What context?
4. Record in performance tracker (Skill 4 input)

### Google Search Console
Check monthly:
- Impressions and clicks on target URLs
- Average position for target keywords
- Any coverage errors or crawl issues

### Content Freshness
Every 3 months, review top 5 pieces:
- Are any stats or data points outdated?
- Has the topic evolved (new tools, new regulations)?
- Has a competitor published something more comprehensive?
- Update if yes to any of the above.

---

## 9. Roles

| Role | Responsibility |
|------|---------------|
| Strategy lead | Approves briefs at Gate 2, signs off on audit findings |
| Content lead | Runs Skills 2 and 3, passes Gate 3 QA |
| Analytics lead | Runs Skill 4, presents monthly performance report |
| Client | Provides access for GSC data, approves published URLs |

---

## 10. Skill Trigger Quick Reference

```
SKILL 1 — Research & Audit
"Audit [URL]"
"Quick Audit [URL] before we publish"
"Run a competitor audit on [URL]"
"Generate fix assets for [URL] based on audit"

SKILL 2 — Content Research & Planning
"Research the prompt landscape for [topic]"
"What's getting cited for [query]?"
"Build a content brief for [target prompt]"
"Plan a content calendar for [topic area]"

SKILL 3 — Content Writing
"Write the article from this brief: [paste brief]"
"Create a [listicle/how-to/comparison] for [prompt]"
"Generate schema for this article: [paste content]"
"Write an optimised [format] targeting [prompt]"

SKILL 4 — Performance & Reporting
"Run a performance report for [domain]"
"Check citation status for [URL list]"
"Analyse this GSC data and give recommendations"
"What should we update based on performance?"
```
