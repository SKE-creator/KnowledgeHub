---
type: admin-standard
org: fsa
topic: ingestion-batching
status: active
source: internal
updated: 2026-04-21
tags: [ingestion, batching, operations]
---

# Source Ingestion Batching

## Batch Rules

- Process one source system at a time.
- Use date-bounded batches (recommended: 2-4 weeks of material).
- Create one `source-import` summary note per batch.
- Complete curation before starting the next batch.

## Batch Lifecycle

1. Export source material.
2. Place raw files in `00-Inbox/YYYY-MM-DD <Source> Batch`.
3. Create source summary note.
4. Curate and split into canonical notes.
5. Link to relevant MOCs.
6. Log completion in `Ingestion Log`.
7. Commit with `ingest:` then `curate:` as needed.

## Batch Tracking Fields

- Source system
- Date range covered
- Approximate volume
- Scope exceptions
- Curation status
- Reviewer/owner
