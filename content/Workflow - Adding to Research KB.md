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

## Quick Commands for Claude Code
- "Add paper [URL] to my research KB" — full pipeline
- "Create concept note for [X]" — atomic concept note
- "Update [topic] MOC with new papers" — refresh a topic
- "How does [paper] connect to my existing KB?" — find links
- "What gaps exist in my KB on [topic]?" — identify missing pieces
