---
type: admin-standard
org: fsa
topic: git-workflow
status: active
source: internal
updated: 2026-04-21
tags: [git, workflow, cursor, obsidian]
---

# Git and Cursor Workflow

## Daily Operating Loop

1. Capture or import notes in Obsidian (`00-Inbox` first).
2. Curate and restructure notes in Cursor.
3. Validate links, metadata, and scope rules.
4. Commit meaningful changes.

## Commit Prefixes

- `ingest:` new imported source material or source summaries.
- `curate:` restructuring, splitting, linking, metadata cleanup.
- `decisions:` taxonomy or governance changes that affect operating model.

## Suggested Cadence

- Commit after each completed ingestion batch.
- Commit after major curation/refactor sessions.
- Keep commits scoped to one intent where possible.

## Basic Commands

```bash
git status
git add .
git commit -m "ingest: add April source batch"
```

## Notes

- Do not commit personal non-FSA content into this vault.
- Keep Obsidian transient workspace/cache files out of Git via `.gitignore`.
