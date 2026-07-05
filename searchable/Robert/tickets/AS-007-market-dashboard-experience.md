---
title: "AS-007 Market Dashboard Experience"
date: 2026-07-05
author: [Robert]
status: draft
type: ticket
ticket_id: AS-007
priority: must
epic: thoughts/Robert/tickets/2026-07-05-apex-signals-epic.md
prd: thoughts/Robert/prds/2026-07-05-apex-signals.md
requirements:
  - "Requirement 1: Personalized Market Dashboard"
  - "Should Have: Asset Category Filters"
  - "Should Have: Freshness Indicators"
design_system: thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md
screen_designs:
  - thoughts/Robert/designs/screens/2026-07-05-market-dashboard.md
depends_on:
  - AS-002
  - AS-003
  - AS-005
  - AS-006
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# AS-007 Market Dashboard Experience

## User Story

As a retail trader, I need a compact dashboard of watched markets so I can scan signal state, confidence, current price, and freshness in under 30 seconds.

## Scope

- Implement `/dashboard` with the Market Dashboard screen design.
- Render one row or compact card per watched asset/timeframe evaluation.
- Show asset symbol, market category, timeframe, current price, signal state, confidence, freshness, and last updated timestamp.
- Implement filters for market category, signal state, freshness, timeframe, and confidence threshold.
- Sort actionable Buy/Sell signals by confidence and freshness by default.
- Open a right-side signal detail drawer on desktop and navigate to `/signals/:signalId` on mobile.
- Include loading, success, and basic error states that AS-011 can refine.

## Out of Scope

- Watchlist editing.
- Signal-generation internals.
- Alert preference management.

## Acceptance Criteria

- The dashboard shows every watched asset/timeframe combination with Buy, Sell, Hold, or Expired state.
- Each row/card includes confidence, current price, last updated time, and freshness.
- Users can filter by forex, crypto, stocks, signal state, freshness, timeframe, and confidence threshold.
- Selecting a row opens the relevant signal detail in a desktop drawer or mobile full-screen route.
- Hold and Expired rows remain visible but are visually less prominent than fresh actionable signals.
- The dashboard does not hide delayed or expired data without explaining its state.

## Test Requirements

- Component tests cover row rendering for Buy, Sell, Hold, Expired, Fresh, Delayed, and Expired freshness states.
- Integration tests cover filter combinations, sorting, row selection, and drawer/mobile navigation behavior.
- E2E tests verify a user can open the dashboard, identify an actionable setup, and open its detail view.
