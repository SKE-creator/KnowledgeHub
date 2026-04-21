---
type: reference
org: fsa
topic: source-playbook-onenote
status: active
source: internal
updated: 2026-04-21
tags: [playbook, onenote, ingestion]
---

# Source Playbook - OneNote

## Export Method

- Export by notebook/section to Word or PDF, then convert to markdown where possible.
- Prefer section-by-section batches for cleaner curation.

## Cleanup and Normalization

- Strip navigation clutter, page timestamps, and duplicate headers.
- Normalize headings into consistent markdown sections.
- Convert decision/action lists into bullet form.

## Sensitive Data Checks

- Remove personal data and confidential non-FSA content.
- Redact direct contact details if not needed for knowledge reuse.

## Destination Mapping

- Raw files to `00-Inbox/YYYY-MM-DD OneNote Batch`.
- Curated project content to `01-Projects`.
- Reusable methods to `03-References`.
- Meeting records to `04-Meetings`.
