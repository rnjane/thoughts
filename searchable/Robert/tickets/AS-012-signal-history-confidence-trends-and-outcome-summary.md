---
title: "AS-012 Signal History, Confidence Trends, and Outcome Summary"
date: 2026-07-05
author: [Robert]
status: draft
type: ticket
ticket_id: AS-012
priority: should
epic: thoughts/Robert/tickets/2026-07-05-apex-signals-epic.md
prd: thoughts/Robert/prds/2026-07-05-apex-signals.md
requirements:
  - "Should Have: Signal History"
  - "Could Have: Confidence Trend Visualization"
  - "Could Have: Basic Performance Summary"
design_system: thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md
screen_designs:
  - thoughts/Robert/designs/screens/2026-07-05-signal-detail.md
  - thoughts/Robert/designs/screens/2026-07-05-alerts-center.md
depends_on:
  - AS-005
  - AS-006
  - AS-009
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# AS-012 Signal History, Confidence Trends, and Outcome Summary

## User Story

As a retail trader, I want to see recent prior states, confidence movement, and basic outcomes so I can understand how a recommendation evolved without turning Apex Signals into a full backtesting tool.

## Scope

- Store recent signal state history for watched asset/timeframe combinations.
- Show prior states in the Signal Detail lifecycle/history area.
- Add a compact confidence trend indicator showing rising, falling, or stable confidence over recent evaluations.
- Record basic closed/expired signal outcomes such as TP1 reached before stop loss, stop loss hit, expired before target, and no clear result.
- Provide a basic performance summary for recent closed or expired signals.

## Out of Scope

- Full backtesting.
- Portfolio tracking.
- Profit/loss accounting.
- User-created custom indicators.

## Acceptance Criteria

- Signal Detail shows recent prior states with timestamps and lifecycle event labels.
- Confidence trend is visible as rising, falling, or stable when enough history exists.
- Outcome summary includes only recent closed or expired signals and avoids implying guaranteed results.
- Alerts can link to the exact lifecycle event that generated them when history is available.
- Missing history is handled gracefully without blocking current signal detail.

## Test Requirements

- Unit tests cover history storage, confidence trend classification, and outcome categorization.
- Integration tests verify Signal Detail displays recent lifecycle history and trend indicators.
- E2E tests verify an alert-generated lifecycle event appears in the related signal history.
