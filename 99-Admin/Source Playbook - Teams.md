---
type: reference
org: fsa
topic: source-playbook-teams
status: active
source: internal
updated: 2026-04-21
tags: [playbook, teams, ingestion]
---

# Source Playbook - Teams

## Export Method

- Export meeting transcripts/chats/files per channel or project thread.
- Pull only channels tied to FSA/Grease Monkey business workflows.

## Cleanup and Normalization

- Remove low-signal back-and-forth and reactions.
- Keep decisions, blockers, deadlines, and owner assignments.
- Convert transcript blocks into concise meeting summaries and action lists.

## Sensitive Data Checks

- Remove private or HR-sensitive content not relevant to knowledge goals.
- Redact personal contact data and non-business chat fragments.

## Destination Mapping

- Raw exports to `00-Inbox/YYYY-MM-DD Teams Batch`.
- Decisions to `01-Projects` or `03-References` decision notes.
- Meetings to `04-Meetings`.
- Technical implementation notes to `05-Assets`.
