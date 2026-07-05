---
title: "AS-008 Signal Detail Experience"
date: 2026-07-05
author: [Robert]
status: draft
type: ticket
ticket_id: AS-008
priority: must
epic: thoughts/Robert/tickets/2026-07-05-apex-signals-epic.md
prd: thoughts/Robert/prds/2026-07-05-apex-signals.md
requirements:
  - "Requirement 6: Trade Setup Details"
  - "Requirement 7: Signal Lifecycle States"
  - "Requirement 10: Risk Context and Non-Execution Boundary"
  - "Requirement 11: Signal Rationale and Auditability"
design_system: thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md
screen_designs:
  - thoughts/Robert/designs/screens/2026-07-05-signal-detail.md
  - thoughts/Robert/designs/screens/2026-07-05-polling-failure-delayed-data-state.md
depends_on:
  - AS-006
  - AS-007
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# AS-008 Signal Detail Experience

## User Story

As a retail trader, I need a signal detail view that explains the recommendation, trade levels, confidence, freshness, rationale, confluence, lifecycle, and risk boundary before I act outside the product.

## Scope

- Implement `/signals/:signalId` using the Signal Detail screen design.
- Support the same content as a desktop drawer from dashboard and alerts.
- Render summary, trade setup, confidence/freshness, rationale, indicator confluence, lifecycle, and risk boundary sections in the required order.
- Show active, changed, Hold, and Expired treatments.
- Support delayed-data banners and last-known setup treatment when polling is delayed.
- Mark changed fields when a signal updates while the user is viewing it.

## Out of Scope

- Alert list implementation.
- New signal generation logic.
- Brokerage execution, order forms, or broker links.

## Acceptance Criteria

- Opening a signal shows asset, timeframe, state, confidence, freshness, price, and updated timestamp.
- Actionable Buy/Sell signals show entry, stop loss, TP1, TP2, TP3, and risk/reward.
- Rationale identifies the primary thesis, supporting indicators, supporting timeframes, and conflicts.
- Indicator confluence includes all required categories from the design system.
- Lifecycle shows current status and recent events such as created, changed, TP hit, SL hit, or expired when present.
- The non-execution risk boundary copy is visible near the trade setup/detail content.
- No execution-oriented controls are present.

## Test Requirements

- Component tests cover active Buy/Sell, Hold, Expired, delayed, unavailable signal, and update-highlight states.
- Integration tests cover dashboard drawer, full route navigation, alert-context navigation, and back behavior.
- Accessibility tests verify section labels, live-region update announcements, and non-color-only state labels.
