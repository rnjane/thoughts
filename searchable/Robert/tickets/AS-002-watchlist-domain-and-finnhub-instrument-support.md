---
title: "AS-002 Watchlist Domain and Finnhub Instrument Support"
date: 2026-07-05
author: [Robert]
status: draft
type: ticket
ticket_id: AS-002
priority: must
epic: thoughts/Robert/tickets/2026-07-05-apex-signals-epic.md
prd: thoughts/Robert/prds/2026-07-05-apex-signals.md
requirements:
  - "Requirement 2: Watchlist and Timeframe Customization"
  - "Error / Edge Case Scenarios: Unsupported Asset"
design_system: thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md
screen_designs:
  - thoughts/Robert/designs/screens/2026-07-05-watchlist-settings.md
  - thoughts/Robert/designs/screens/2026-07-05-unsupported-asset-search-state.md
depends_on:
  - AS-001
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# AS-002 Watchlist Domain and Finnhub Instrument Support

## User Story

As a retail trader, I need to choose Finnhub-supported forex, crypto, and stock instruments and select timeframes so Apex Signals evaluates the markets I care about.

## Scope

- Implement watchlist data models for asset symbol, asset name, market category, Finnhub identifier, selected timeframes, and persisted user ownership.
- Support the v1 timeframe set: 1-minute, 5-minute, 15-minute, 1-hour, 4-hour, Daily, and Weekly.
- Implement asset search for Finnhub-supported forex, crypto, and stock instruments.
- Support adding and removing assets and selecting one or more timeframes per asset.
- Persist watchlist changes across sessions.
- Distinguish unsupported exact matches, no-result searches, and search service errors.
- Keep room for the product.md curated 15-asset starter universe without requiring starter watchlists in v1.

## Out of Scope

- Alert preference settings.
- Market data polling.
- Technical indicator calculations.

## Acceptance Criteria

- A user can add a supported forex, crypto, or stock instrument to their watchlist.
- A user can remove a watched instrument.
- A user can select one or more supported timeframes per watched asset.
- Saved watchlist changes persist across sessions and are available to polling and dashboard flows.
- Unsupported instruments are not added and show a clear message that the asset is unavailable for Apex Signals v1.
- Search service failures show retry behavior and are not presented as unsupported assets.

## Test Requirements

- Unit tests cover watchlist validation, timeframe selection rules, unsupported asset handling, and persistence serialization.
- Integration tests cover add, remove, save, discard, reload, exact unsupported search, no-result search, and search failure states.
- E2E tests verify the `/watchlist` flow from search through saved watchlist display.
