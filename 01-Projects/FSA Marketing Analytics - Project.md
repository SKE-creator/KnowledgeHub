---
type: project
org: fsa
topic: marketing-analytics
status: active
source: claude-chat-project
updated: 2026-04-21
project: fsa-marketing-analytics
brand: fsa
owner: sam-evans
tags: [project, fsa, grease-monkey, attribution, bdi-cdi, seo, ga4]
---

# FSA Marketing Analytics - Project

## Objective

Create a reusable internal marketing analytics system that ties media and strategic decisions to store-level outcomes across FSA brands.

## Core Workstreams

- Attribution layer architecture (store-month grain across channels).
- Grease Monkey BDI/CDI optimization and quadrant strategy.
- Store service intelligence matrix and dashboard framing.
- SEO audit operating model and ownership patterns.
- Executive reporting and AI-assisted communication workflows.

## Key Decisions

- Use SharePoint budget/actual files as single source for attribution actuals.
- Keep scenario planning out of historical attribution source of truth.
- Use `OilPct` named range as scenario lever in planning copies.
- Treat store service matrix as observed demand, not capability.
- Exclude fleet via `ENTITY_GROUP` null/blank filtering with trim handling.
- Exclude ghost `LOCATION_ID`s in BDI queries.

## Operating Principles

- Prioritize versioned, reusable internal tools over vendor dependence.
- Keep architecture explainable for leadership review and analyst handoff.
- Separate historical truth from scenario modeling.

## Related Notes

- [[FSA Attribution Architecture - Reference]]
- [[Grease Monkey BDI CDI Framework - Reference]]
- [[Store Service Intelligence - Reference]]
- [[FSA Marketing Analytics - MOC]]
