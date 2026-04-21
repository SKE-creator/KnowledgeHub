---
type: admin-standard
org: fsa
topic: taxonomy
status: active
source: internal
updated: 2026-04-21
tags: [taxonomy, standards, obsidian]
---

# Knowledge Taxonomy

## Note Types

- `project` - bounded initiative with outcomes and deliverables.
- `domain` - ongoing operational area of ownership.
- `reference` - reusable method, framework, or playbook.
- `decision` - decision record with context, options, and rationale.
- `meeting` - meeting notes with actions and decisions.
- `asset` - concrete artifact (query, dashboard, workbook logic, template).
- `source-import` - imported raw/curated content from external systems.
- `moc` - map of content that links a topic area.
- `admin-standard` - governance docs for this vault.

## Folder Rules

- `00-Inbox`: unprocessed captures and bulk imports only.
- `01-Projects`: one folder per major initiative where needed.
- `02-Domains`: persistent areas like Marketing Analytics, CRM, Paid Media, SEO.
- `03-References`: canonical frameworks and SOP-grade knowledge.
- `04-Meetings`: date-based meeting records.
- `05-Assets`: implementation artifacts and technical outputs.
- `99-Admin`: templates, standards, ingestion logs, and operations docs.

## Tag Rules

- Use short, stable tags.
- Prefer 2-5 tags per note.
- Tag namespaces:
  - Org/brand: `fsa`, `grease-monkey`
  - Function: `marketing-analytics`, `crm`, `paid-media`, `seo`, `ga4`
  - Tech: `snowflake`, `sql`, `excel`, `github`
  - Note purpose: `decision`, `framework`, `sop`, `moc`

## Linking Rules

- Always link to at least one parent context note (project, domain, or MOC).
- Use one canonical note per framework/decision, then reference it from project notes.
- Avoid duplicate notes for the same concept; update canonical notes instead.

## Naming Convention

- Default format: `YYYY-MM-DD Title` for meetings and logs.
- Default format: `Topic - Descriptor` for references and assets.
- Keep file names plain ASCII with words separated by spaces.
