---
type: admin-standard
org: fsa
topic: ingestion
status: active
source: internal
updated: 2026-04-21
tags: [sop, ingestion, curation]
---

# Ingestion SOP

## Objective

Convert external knowledge exports into searchable, linked, reusable FSA knowledge.

## Standard Workflow

1. Place raw files in `00-Inbox` under a dated subfolder.
2. Create a `source-import` summary note for the batch.
3. Remove out-of-scope content (personal/non-FSA unless it is reusable setup guidance).
4. Split large exports into targeted notes:
   - decisions
   - frameworks/methods
   - assets/implementations
   - assumptions and known gaps
5. Add backlinks to at least one project/domain MOC.
6. Record completion in `99-Admin/Ingestion Log.md`.
7. Commit changes with `ingest:` or `curate:` prefix.

## Quality Checklist

- Scope checked against FSA-only rule.
- Sensitive details reviewed and minimized.
- Metadata added for structured notes.
- At least one parent link and one related link added.
- Duplicate concepts merged into canonical notes.

## Curation Rules

- Preserve original meaning; rewrite for clarity only.
- Keep direct SQL or logic details in `05-Assets`.
- Keep strategic interpretations in `03-References` or project notes.
- Capture disputes/tradeoffs as separate decision notes.
