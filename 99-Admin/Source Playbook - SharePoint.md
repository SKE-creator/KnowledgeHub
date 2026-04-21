---
type: reference
org: fsa
topic: source-playbook-sharepoint
status: active
source: internal
updated: 2026-04-21
tags: [playbook, sharepoint, ingestion]
---

# Source Playbook - SharePoint

## Export Method

- Export key files by library and project domain.
- Keep source filenames and version timestamps where possible.

## Cleanup and Normalization

- Convert spreadsheets/docs to note summaries plus linked file references.
- Extract assumptions, formulas, business rules, and ownership notes.
- De-duplicate versions and keep one canonical representation.

## Sensitive Data Checks

- Remove financial or personnel detail that is not needed for reusable knowledge.
- Confirm only FSA/Grease Monkey business context is retained.

## Destination Mapping

- Raw files to `00-Inbox/YYYY-MM-DD SharePoint Batch`.
- Architecture/logic summaries to `03-References`.
- Execution artifacts to `05-Assets`.
- Active initiative details to `01-Projects`.
