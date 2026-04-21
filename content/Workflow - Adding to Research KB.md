---
title: "Workflow: Adding to Research KB"
tags: [research, workflow, meta]
created: 2026-04-19
---

# Workflow: Adding to Research KB

## Adding a New Paper

### Step 1: Save to Zotero
- Browse to the paper's abstract page (e.g., arxiv.org/abs/XXXX)
- Click the Zotero Connector icon in your browser
- The paper + PDF are saved to Zotero automatically

### Step 2: Create Obsidian Note
**Option A (via Zotero Integration plugin):**
- `Cmd + P` → "Zotero Integration: Paper Note"
- Search for the paper → click ✓
- Note created in `papers/` with metadata

**Option B (via Claude Code):**
- Ask Claude: "Add this paper to my research KB: [title or arxiv URL]"
- Claude will create the paper note, enrich it, link it to topics/concepts, and update the index

### Step 3: Enrich & Connect
After reading the paper, fill in:
- **Key Contributions** — what's new
- **Methodology** — how they did it
- **Gap Filled** — what was missing before
- **Connections** — [[wikilinks]] to related papers and concepts
- **Summary** — your own takeaway

### Step 4: Update the KB
- If the paper introduces a new concept → create a note in `concepts/`
- If it belongs to an existing topic → add it to the relevant `topics/` MOC
- Update `Research Index.md` if it falls under a new theme

---

## Adding Your Own Conclusions / Ideas

Create a note in `research/` (root level) with:
```
---
tags: [research, insight, {topic}]
date: YYYY-MM-DD
related: "[[paper1]], [[concept1]]"
---
# Your Insight Title

## Observation
What you noticed...

## Implication
Why it matters...

## Next Steps
What to try...
```

Link it from the relevant topic MOC and concept notes.

---

## Adding a New Concept

Create in `research/concepts/`:
```
---
tags: [research, concept, {area}]
created: YYYY-MM-DD
---
# Concept Name

## Definition
## Intuition
## Key Properties
## Variants & Extensions
## Used In (link to papers)
## Related Concepts (link to other concepts)
```

---

## Adding a New Research Topic

Create in `research/topics/`:
```
---
tags: [research, topic-moc, {area}]
created: YYYY-MM-DD
---
# Topic Name

## Overview
## Key Research Questions
## Paper Landscape
## Technical Evolution
## Your Research Angle
## Open Problems & Future Directions
```

Add it to `Research Index.md`.

---

## `/research-kb` Skill — Claude Code Integration

The `/research-kb` skill automates all KB operations from Claude Code. Just type the command.

### Commands

| Command | What it does |
|---------|-------------|
| `/research-kb` | Show KB stats: paper count, concepts, topics, last published |
| `/research-kb add <url>` | Add a paper from arXiv URL, DOI, or title. Creates note, enriches with contributions/methodology/gaps, adds wikilinks |
| `/research-kb sync` | Pull all new papers from Zotero that aren't in the KB yet. Bulk-creates and enriches using parallel agents |
| `/research-kb query <question>` | Search across all papers, concepts, and topics. Synthesizes an answer grounded in KB content with citations |
| `/research-kb concept <name>` | Create an atomic concept note with Definition, Intuition, Key Properties, Variants, Used In, Related Concepts |
| `/research-kb topic <name>` | Create a topic MOC with Overview, Research Questions, Paper Landscape, Technical Evolution, Open Problems |
| `/research-kb publish` | Resolve symlinks, build Quartz site, push to GitHub Pages at [weihaoqu.github.io/research-kb](https://weihaoqu.github.io/research-kb/) |
| `/research-kb lint` | Health check: find orphan notes, broken wikilinks, unenriched papers, missing index entries |

### Architecture

```
Obsidian Vault (single source of truth)
  ├── papers/           ← individual paper notes (31+)
  ├── research/
  │   ├── topics/       ← 5 topic MOCs (synthesis layer)
  │   ├── concepts/     ← 20+ atomic concept notes (reference layer)
  │   ├── Research Index.md  ← master entry point
  │   └── Workflow.md   ← this file
  │
  └── symlinked into → ~/Dropbox/research-kb/content/
                            ↓ /research-kb publish
                       GitHub Pages (Quartz)
                       weihaoqu.github.io/research-kb/
```

### Zotero Integration

The skill uses Zotero's local Better BibTeX API (`localhost:23119`) to:
- Pull all papers as structured JSON (title, authors, abstract, DOI, year)
- Compare against existing `papers/*.md` to find new additions
- Bulk-create enriched notes using parallel agents (~8 papers per agent)

**Requirement:** Zotero desktop must be running for `add` and `sync` commands.

### Publishing Flow

Obsidian vault content is symlinked into the Quartz repo. When you run `/research-kb publish`:
1. Symlinks are resolved to real files (GitHub Actions can't follow symlinks)
2. Quartz builds the static site locally to verify
3. Changes are committed and pushed
4. GitHub Actions deploys to Pages
5. Symlinks are restored for local editing

### Natural Language Alternatives

You can also just ask Claude naturally — the skill triggers automatically:

- *"Add this paper to my research KB: arxiv.org/abs/2304.12588"*
- *"What does my KB say about prophecy variables?"*
- *"Sync my new Zotero papers"*
- *"Create a concept note for Skolemization"*
- *"Publish my research KB"*
- *"What's missing in my KB on array verification?"*

### Maintenance Schedule

| Cadence | Action |
|---------|--------|
| **Daily** | Save papers via Zotero Connector (browser) |
| **Weekly** | `/research-kb sync` to import new papers; review Obsidian graph view |
| **Monthly** | `/research-kb lint` for health check; update topic MOCs |
| **Per project** | Create/update relevant topic MOC before writing |
| **When ready** | `/research-kb publish` to update the website |
