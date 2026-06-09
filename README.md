# GEO / SEO / AEO Visibility System

A Claude Skill for auditing, researching, writing, and measuring search visibility across three dimensions:

| Dimension | Full Name | Where It Shows Up |
|-----------|-----------|-------------------|
| **SEO** | Search Engine Optimisation | Google, Bing — traditional organic |
| **GEO** | Generative Engine Optimisation | ChatGPT, Perplexity, Gemini, Claude |
| **AEO** | Answer Engine Optimisation | Featured snippets, voice, People Also Ask |

---

## What It Does

One skill, four modes:

**AUDIT** — Crawl any website, score it 1–10 across SEO/GEO/AEO, deliver a report, and generate fix assets (schema markup, copy rewrites, FAQ content) ready to deploy.

**RESEARCH** — Map what LLMs currently cite for any topic, score content opportunities, produce structured content briefs and editorial calendars.

**WRITE** — Write fully optimised articles from approved briefs. Every piece includes schema markup, character-counted metadata, and a pre-publish checklist.

**REPORT** — Track LLM citation status, analyse Google Search Console data, generate performance reports, and produce a prioritised action plan.

---

## Installation

1. Download the latest release zip (`geo-seo-aeo-system.skill`)
2. Open Claude → click your name → **Customize**
3. Go to **Skills** → click **+**
4. Upload the `.skill` file
5. The skill is now active across your sessions

---

## Usage

The skill activates automatically from natural language. No slash commands needed.

### AUDIT mode
```
"Audit example.com for SEO"
"Quick audit example.com before we publish"
"Why isn't example.com ranking?"
"Run a competitor audit on example.com"
"Is this site citation-ready?"
"Generate fix assets for example.com"
```

### RESEARCH mode
```
"Research the prompt landscape for [topic]"
"What's getting cited for [query]?"
"Build a content brief for [target prompt]"
"Plan a content calendar for [topic area]"
"Map competitor content for [niche]"
```

### WRITE mode
```
"Write the article from this brief: [paste brief]"
"Create a listicle for [prompt]"
"Write a blog post that will rank for [topic]"
"I want to rank for [X] — write the content"
"Create citation-optimised content targeting [query]"
```

### REPORT mode
```
"Run a performance report for [domain]"
"Check citation status for these URLs: [list]"
"Analyse this GSC data and give recommendations"
"Monthly review for [domain]"
"Which content is underperforming?"
```

---

## The Workflow Loop

```
1. AUDIT your site         → find gaps, generate fix assets
2. AUDIT a competitor      → understand what makes them citable
3. RESEARCH target prompts → map opportunities, approve briefs
4. WRITE from briefs       → publish-ready content with schema
5. Quick AUDIT pre-publish → confirm GEO ≥ 7 before going live
6. REPORT monthly          → track citations, feed back into step 3
```

---

## Quality Gates

The skill enforces four gates between stages:

| Gate | When | What Must Be True |
|------|------|-------------------|
| **Gate 1** | Post-audit | Fix assets deployed before content work begins |
| **Gate 2** | Post-brief | Brief approved before writing begins |
| **Gate 3** | Pre-publish | GEO ≥ 7, AEO ≥ 6 on Quick Audit |
| **Gate 4** | Post-report | Action plan initiated before next content cycle |

---

## File Structure

```
├── SKILL.md                        # Skill orchestrator — routes by mode
└── references/
    ├── sop.md                      # Master workflow SOP + quality gates
    ├── audit-crawl.md              # Page crawl logic and signal capture
    ├── audit-scoring.md            # Weighted SEO/GEO/AEO scoring rubric
    ├── audit-report.md             # Report structure and design tokens
    ├── audit-remediation.md        # Fix asset generation (schema, copy, FAQ)
    ├── research-prompts.md         # Prompt landscape mapping + opportunity scoring
    ├── research-competitors.md     # Competitor content mapping and gap analysis
    ├── research-brief.md           # Content brief and calendar format
    ├── writing-guidelines.md       # Universal GEO writing rules + E-E-A-T
    ├── writing-formats.md          # Format-specific rules (listicle/how-to/etc.)
    ├── writing-schema.md           # Schema templates + metadata + quality gate
    ├── performance-citations.md    # LLM citation tracking protocol
    ├── performance-analysis.md     # GSC analysis and content tiering
    └── performance-report.md       # Report structure and action plan format
```

---

## Customisation

The skill works out of the box for any brand or agency. To tailor it:

**In `references/sop.md`:**
- Replace `[Your Agency / Brand]` with your agency name
- Adjust file naming conventions to match your folder structure
- Update the monitoring cadence to match your workflow

**In `references/audit-report.md` and `references/performance-report.md`:**
- Replace `[Your Agency]` in the "Prepared by" field with your name

**In `references/writing-guidelines.md`:**
- Adjust the default tone section to match your house style
- Add any client-specific vocabulary or style rules

---

## Why This Exists

Most SEO tools optimise for Google. But in 2026, visibility means showing up in three places — traditional search results, AI-generated answers, and featured snippets. Each rewards different content signals. This skill covers all three in one integrated workflow.

The approach is evidence-based: the skill checks what's actually cited before writing anything, enforces structured approval gates between stages, and generates specific actions rather than generic recommendations.

---

## Contributing

PRs welcome. If you improve a scoring rubric, find a better format rule, or add a new content type — open a pull request with a clear description of what changed and why.

---

## License

MIT — free to use, modify, and distribute. Attribution appreciated but not required.
