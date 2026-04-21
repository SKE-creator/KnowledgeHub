---
type: reference
org: fsa
topic: service-matching
status: active
source: claude-chat-project
updated: 2026-04-21
project: cinch-journey-suppression
brand: fsa
owner: sam-evans
tags: [reference, framework, cinch, sql]
---

# L1 L2 Service Matching Framework - Reference

## Purpose

Match recommended services from journey recommendation context to performed services in transaction data with confidence layering.

## Framework

- L1: exact `ITEM_TYPE` match between recommended and performed service.
- L2: `REGEXP_LIKE` fallback on item description when L1 does not match.
- Evaluation order: always run L1 first, then L2 fallback.

## Usage Guidance

- Use in converter detection, suppression logic, and recommendation effectiveness analysis.
- Keep mapping exceptions documented (for example FSC family variants).
- Label match type in outputs when auditability is required.

## Known Limits

- Some recommendations may map imperfectly to performed codes due to coding variance.
- Near-zero match rates can indicate mapping/data quality issues rather than true behavior.

## Related Notes

- [[Cinch CRM Journey Suppression - Project]]
- [[Q_REC_SECOND_MOST_RECENT Query Notes - Asset]]
