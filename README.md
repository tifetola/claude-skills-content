# Claude Code Skills — Content Writing Pipeline

14 Claude Code custom skills for a complete SEO content production pipeline. One keyword in, publication-ready article out.

**Quality bar:** publishable in Forbes, The Verge, or the New York Times without a senior editor requiring cuts or rewrites.

---

## Pipeline

```
/write-content <keyword>
       │
       ├── Phase 1: Intelligence (parallel)
       │       ├── /search-intent      → decode what the searcher actually wants
       │       └── /serp-intelligence  → reverse-engineer what Google rewards
       │
       ├── Phase 2: Strategy
       │       └── /content-strategy   → pick the right format and angle
       │
       ├── Phase 3: Knowledge Building (parallel)
       │       ├── /subject-matter-brief   → verified product facts from live sources
       │       └── /research-synthesis     → consensus, contradictions, missing angles
       │
       ├── Phase 4: Structure
       │       └── /information-architecture → full H1/H2/H3 outline (approval pause)
       │
       ├── Phase 5: Draft Writing
       │
       ├── Phase 6: Quality Control (sequential)
       │       ├── /editorial-qc        → loop until zero issues remain
       │       ├── /fact-check          → verify every claim against primary sources
       │       ├── /on-page-seo         → titles, headings, schema, FAQs, meta
       │       └── /conversion-writing  → CTAs, objection handling, trust signals
       │
       └── Phase 7: Final Output → save to file
               └── /duda-publish        → optional: publish draft to Duda CMS
```

---

## Skills

| Phase | Skill | Command | What it does |
|---|---|---|---|
| **Master** | Write Content | `/write-content <keyword>` | Runs all phases in sequence. One keyword in, publication-ready article out. |
| Phase 1 | Search Intent | `/search-intent <keyword>` | Decodes searcher psychology: primary intent, funnel stage, what makes them bounce, what makes this the definitive resource. |
| Phase 1 | SERP Intelligence | `/serp-intelligence <keyword>` | Reads top 5 results. Extracts the format Google rewards, structural consensus, content gaps, entity patterns. |
| Phase 2 | Content Strategy | `/content-strategy <keyword>` | Format decision, differentiated angle, scope boundaries, target depth. Wrong format = weak outcome regardless of writing quality. |
| Phase 3 | Subject Matter Brief | `/subject-matter-brief <product>` | Live product facts — exact feature names, current pricing, verified integrations, known limitations. Flags `[VERIFY]` for anything unconfirmable. |
| Phase 3 | Research Synthesis | `/research-synthesis <topic>` | Reads 4–6 practitioner sources. Extracts consensus, contradictions, missing angles, the stronger perspective most content hedges. |
| Phase 4 | Information Architecture | `/information-architecture <topic>` | Full H1 → H2 → H3 outline with section descriptions and word count budgets. Pauses for approval before writing begins. |
| Phase 6 | Editorial QC | `/editorial-qc` | Anti-slop pass. Removes filler, repetition, vague claims, AI affectation, structural bloat. Loops until zero issues remain. |
| Phase 6 | Fact Check | `/fact-check` | Every verifiable claim checked against its primary source. Corrects false/outdated information, inserts `[VERIFY]` for anything unconfirmable. |
| Phase 6 | On-Page SEO | `/on-page-seo` | 3 title tag options, H1, heading review, featured snippet optimisation, entity coverage check, FAQ section, meta description. |
| Phase 6 | Conversion Writing | `/conversion-writing` | Primary CTA + mid-article CTA (1500w+), objection sequencing, product mentions integrated naturally — not bolted on. |
| Phase 7 | Duda Publish | `/duda-publish` | Publishes finished article as a draft to Duda CMS via MCP. Saves as draft only — never auto-publishes. |
| Standalone | Keyword Research | `/keyword-research <domain>` | Deep-dive keyword session. ~100 prioritised keywords, no cannibalization, split across five bottom-funnel content categories. |
| Standalone | SEO Content Audit | `/seo-content-audit <url>` | Full content audit: thin pages, cannibalization, coverage gaps, update priorities, ranked action list. |

---

## Installation

```bash
# Clone alongside the topic research skills repo
git clone https://github.com/tifetola/claude-skills-content.git ~/claude-skills-content

# Symlink each skill into your Claude skills directory
cd ~/claude-skills-content
for skill in */; do
  ln -sf "$(pwd)/${skill%/}" ~/.claude/skills/
done
```

Skills are automatically detected by Claude Code from `~/.claude/skills/`. Invoke any skill by typing `/skill-name` in a Claude Code session.

> **Note:** Claude Code scans `~/.claude/skills/` one level deep. Symlinks are used so these repos can live in their own directories while still being discovered by Claude Code.

---

## Quick Start

```
/write-content langsmith alternatives
/write-content best prompt management tools
/write-content how to version control prompts
```

**Run a single phase:**
```
/search-intent b2b saas content marketing
/serp-intelligence prompt versioning
/editorial-qc
```

---

## Part of a two-repo set

This repo covers content writing. For the topic research pipeline (account intelligence → keyword research → prioritized roadmap), see:

→ [claude-skills-research](https://github.com/tifetola/claude-skills-research)
