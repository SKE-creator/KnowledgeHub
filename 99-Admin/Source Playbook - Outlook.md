---
type: reference
org: fsa
topic: source-playbook-outlook
status: active
source: internal
updated: 2026-04-21
tags: [playbook, outlook, ingestion]
---

# Source Playbook - Outlook

## Export Method

- Export by folder or search criteria (project, stakeholder, date range).
- Prioritize threads containing decisions, approvals, or strategic direction.

## Cleanup and Normalization

- Collapse long threads into final-state summaries.
- Extract decisions, rationale, owners, and dates.
- Preserve links/attachments references when relevant.

## Sensitive Data Checks

- Remove personal, legal, HR, or irrelevant confidential content.
- Keep only business-critical context needed for institutional knowledge.

## Destination Mapping

- Raw email exports to `00-Inbox/YYYY-MM-DD Outlook Batch`.
- Decision summaries to project decision notes.
- Meeting outcomes to `04-Meetings`.
- Reusable policy/process guidance to `03-References`.
