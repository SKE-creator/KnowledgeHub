---
type: reference
org: fsa
topic: attribution-architecture
status: active
source: claude-chat-project
updated: 2026-04-21
project: fsa-marketing-analytics
brand: fsa
owner: sam-evans
tags: [reference, attribution, excel, marketing-analytics]
---

# FSA Attribution Architecture - Reference

## Purpose

Allocate and analyze marketing spend at store-month level across major channels while preserving auditable actuals.

## Framework

- One row per store per month (`tblAttrib` style model).
- Channel data as column groups for flexible `SUMIFS` style analysis.
- Single-source actualization from SharePoint budgeting/actual files.

## Usage Guidance

- Keep scenario modeling in planning copies, not historical source-of-truth files.
- Use named range controls (for example oil/services split levers) for scenario runs.
- Document assumptions and unresolved gaps in a dedicated assumptions log.

## Known Limits

- Some channel split assumptions may require periodic business validation.
- Participation-based allocations depend on current participation source files.

## Related Notes

- [[FSA Marketing Analytics - Project]]
- [[Grease Monkey BDI CDI Framework - Reference]]
