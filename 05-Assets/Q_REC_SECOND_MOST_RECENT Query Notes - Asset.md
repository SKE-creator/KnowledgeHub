---
type: asset
org: fsa
topic: q-rec-second-most-recent
status: active
source: claude-chat-project
updated: 2026-04-21
project: cinch-journey-suppression
brand: fsa
owner: sam-evans
tags: [asset, sql, snowflake, cinch]
---

# Q_REC_SECOND_MOST_RECENT Query Notes - Asset

## Purpose

Document the production query behavior for converter detection in Cinch Journey suppression.

## Core Logic

- Rank customer transactions by visit date at `CUSTOMER_REF_ID` level.
- Compare second-most-recent recommendation context with most-recent performed services.
- Apply L1/L2 service matching and compute conversion lag days.

## Output Fields

- `CUSTOMER_REF_ID`
- `recommended_service`
- `rec_visit_date`
- `conversion_visit_date`
- `days_to_conversion`

## Implementation Notes

- Snowflake `UNION ALL` subquery ordering constraints may require split CTEs.
- Maintain service code mapping updates, especially for multi-code categories.

## Related Notes

- [[Cinch CRM Journey Suppression - Project]]
- [[L1 L2 Service Matching Framework - Reference]]
