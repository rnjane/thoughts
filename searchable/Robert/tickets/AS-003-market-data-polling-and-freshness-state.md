---
title: "AS-003 Market Data Polling and Freshness State"
date: 2026-07-05
author: [Robert]
status: draft
type: ticket
ticket_id: AS-003
priority: must
epic: thoughts/Robert/tickets/2026-07-05-apex-signals-epic.md
prd: thoughts/Robert/prds/2026-07-05-apex-signals.md
requirements:
  - "Requirement 3: Near-Real-Time Polling"
  - "Should Have: Freshness Indicators"
  - "Error / Edge Case Scenarios: Polling Failure"
design_system: thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md
screen_designs:
  - thoughts/Robert/designs/screens/2026-07-05-market-dashboard.md
  - thoughts/Robert/designs/screens/2026-07-05-signal-detail.md
  - thoughts/Robert/designs/screens/2026-07-05-polling-failure-delayed-data-state.md
depends_on:
  - AS-001
  - AS-002
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# AS-003 Market Data Polling and Freshness State

## User Story

As a retail trader, I need watched market data refreshed on a predictable near-real-time cadence so I can trust whether a signal is fresh, delayed, or expired.

## Scope

- Implement Finnhub market-data polling for watched asset/timeframe combinations.
- Poll watched markets every 15 seconds during normal operation.
- Persist last successful refresh timestamps and last known market values.
- Model freshness as Fresh, Delayed, or Expired using configurable thresholds.
- Provide manual retry/refresh behavior.
- Preserve last known values during polling failure.
- Prevent stale polling results from creating new actionable alerts.

## Out of Scope

- Indicator calculations beyond storing raw market data inputs.
- Signal recommendation logic.
- Visual implementation of every delayed-data state; AS-011 covers full edge-state UI polish.

## Acceptance Criteria

- Watched asset/timeframe market data refreshes on a 15-second polling cadence during normal operation.
- Dashboard and detail consumers can read the latest successful refresh time for every evaluated asset/timeframe.
- Polling failures keep last known data visible and mark affected data as Delayed.
- Data that exceeds the configured expiry threshold is marked Expired.
- Manual retry attempts refresh without clearing existing visible data.
- Stale or failed polling cycles do not generate new signal alerts.

## Test Requirements

- Unit tests cover polling scheduler timing, freshness state transitions, retry behavior, and stale-alert suppression.
- Integration tests use mocked Finnhub responses for success, partial failure, complete failure, and recovery.
- E2E tests verify dashboard freshness labels update after normal polling and delayed state appears after a simulated failure.
