---
type: project
org: fsa
topic: cinch-crm-journey-suppression
status: active
source: claude-chat-project
updated: 2026-04-21
project: cinch-journey-suppression
brand: fsa
owner: sam-evans
tags: [project, cinch, snowflake, sql, marketing-analytics]
---

# Cinch CRM Journey Suppression - Project

## Objective

Identify customers who converted on previously recommended services so they can be routed to the YES suppression path in Cinch Journey Wizard.

## Key Decisions

- Partition ranking by `CUSTOMER_REF_ID` (not `POSSESSION_ID`) to capture multi-vehicle customer behavior.
- Use L1/L2 matching (exact `ITEM_TYPE` first, regex on `ITEM_DESCR` second).
- Return converters (YES path) rather than non-converters.
- Remove oil-change-based exclusions for this suppression use case.
- Keep EMT as valid engine cleaner performed code.

## Frameworks and Methods

- CTE-based Snowflake query structure only (no nested subqueries by style standard).
- Ranked transaction model: second-most-recent recommended context vs most-recent conversion context.
- Output model: `CUSTOMER_REF_ID`, `recommended_service`, `rec_visit_date`, `conversion_visit_date`, `days_to_conversion`.

## Known Constraints

- No generic `SVC` wrapper `ITEM_TYPE` in this environment; service codes are direct.
- `ORDER BY` constraints inside `UNION ALL` subqueries require CTE restructuring in Snowflake.

## Related Notes

- [[L1 L2 Service Matching Framework - Reference]]
- [[Q_REC_SECOND_MOST_RECENT Query Notes - Asset]]
- [[Cinch and Snowflake Analytics - MOC]]
