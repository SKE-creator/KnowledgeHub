---
type: reference
org: fsa
topic: bdi-cdi
status: active
source: claude-chat-project
updated: 2026-04-21
project: fsa-marketing-analytics
brand: grease-monkey
owner: sam-evans
tags: [reference, grease-monkey, paid-media, bdi-cdi]
---

# Grease Monkey BDI CDI Framework - Reference

## Purpose

Prioritize paid media allocation at store level using business demand and category demand signals.

## Framework

- BDI: trailing demand indicator from store car count relative to network average.
- CDI: nonbrand impression share proxy relative to network average.
- Quadrants: Star, Investment, Development, Reduce.

## Usage Guidance

- Validate edge cases where CDI data is missing before classification.
- Apply seasonality checks before final reduction decisions.
- Keep ghost/unmapped store IDs excluded from production calculations.

## Known Limits

- CDI uses proxy behavior, not direct category demand measurement.
- Missing ad coverage markets may need defensible imputation methods.

## Related Notes

- [[FSA Marketing Analytics - Project]]
- [[FSA Attribution Architecture - Reference]]
