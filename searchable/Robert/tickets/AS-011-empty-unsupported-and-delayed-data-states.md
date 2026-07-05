---
title: "AS-011 Empty, Unsupported, and Delayed Data States"
date: 2026-07-05
author: [Robert]
status: draft
type: ticket
ticket_id: AS-011
priority: must
epic: thoughts/Robert/tickets/2026-07-05-apex-signals-epic.md
prd: thoughts/Robert/prds/2026-07-05-apex-signals.md
requirements:
  - "Error / Edge Case Scenarios: Empty Watchlist"
  - "Error / Edge Case Scenarios: Unsupported Asset"
  - "Error / Edge Case Scenarios: Polling Failure"
  - "Requirement 1: Personalized Market Dashboard"
  - "Requirement 2: Watchlist and Timeframe Customization"
  - "Requirement 3: Near-Real-Time Polling"
  - "Requirement 7: Signal Lifecycle States"
design_system: thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md
screen_designs:
  - thoughts/Robert/designs/screens/2026-07-05-empty-watchlist-state.md
  - thoughts/Robert/designs/screens/2026-07-05-unsupported-asset-search-state.md
  - thoughts/Robert/designs/screens/2026-07-05-polling-failure-delayed-data-state.md
  - thoughts/Robert/designs/screens/2026-07-05-market-dashboard.md
  - thoughts/Robert/designs/screens/2026-07-05-watchlist-settings.md
  - thoughts/Robert/designs/screens/2026-07-05-signal-detail.md
depends_on:
  - AS-002
  - AS-003
  - AS-007
  - AS-008
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# AS-011 Empty, Unsupported, and Delayed Data States

## User Story

As a retail trader, I need empty, unsupported, and delayed states to be explicit and safe so I understand why data or signals are missing, stale, or unavailable.

## Scope

- Implement the Empty Watchlist State inside `/dashboard`.
- Implement the Unsupported Asset Search State inside `/watchlist`.
- Implement the Polling Failure / Delayed Data State on `/dashboard` and `/signals/:signalId`.
- Ensure delayed states preserve last known signals and mark them as delayed or expired.
- Ensure empty watchlist state does not appear until watchlist loading confirms there are no assets.
- Ensure unsupported asset state never appears for search service failures.
- Add screen-reader announcements for state transitions.

## Out of Scope

- Core watchlist persistence.
- Core polling scheduler.
- Signal engine lifecycle logic.

## Acceptance Criteria

- Empty watchlist dashboard shows `No watched markets yet`, explains that forex, crypto, or stock instruments must be added, and links to `/watchlist`.
- Empty watchlist state does not imply active polling and uses `No markets watched` or equivalent refresh status.
- Unsupported exact search results show the queried symbol/name, a v1 availability reason, and no focusable Add button.
- Polling failure shows a delayed-data banner with the last successful refresh timestamp and Retry.
- Dashboard and detail views keep last known signals visible during polling failure while muting active styling.
- If no prior market data exists, polling failure shows `Market data unavailable` rather than fake rows.
- Stale data never appears as a newly actionable signal or alert.

## Test Requirements

- Component tests cover empty watchlist, unsupported exact match, no search results, search service failure, delayed dashboard, delayed detail, and no-prior-data states.
- Integration tests verify transitions from loading to empty, unsupported search to supported result, delayed to recovered, and delayed to expired.
- Accessibility tests verify live-region announcements and focus behavior for each edge state.
