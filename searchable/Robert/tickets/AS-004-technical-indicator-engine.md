---
title: "AS-004 Technical Indicator Engine"
date: 2026-07-05
author: [Robert]
status: draft
type: ticket
ticket_id: AS-004
priority: must
epic: thoughts/Robert/tickets/2026-07-05-apex-signals-epic.md
prd: thoughts/Robert/prds/2026-07-05-apex-signals.md
requirements:
  - "Requirement 4: Technical Analysis Engine"
design_system: thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md
screen_designs: []
depends_on:
  - AS-002
  - AS-003
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# AS-004 Technical Indicator Engine

## User Story

As a retail trader, I need Apex Signals to calculate consistent technical inputs across my watched markets so signal recommendations are based on real trend, momentum, volatility, and price-action evidence.

## Scope

- Build indicator calculation services for moving averages, RSI, MACD, Bollinger Bands, volatility, momentum, trend strength, support/resistance, and price action pattern inputs.
- Run calculations for every watched asset/timeframe combination with sufficient market-data history.
- Normalize indicator output into aligned, conflicting, neutral, or unavailable states for downstream confluence scoring.
- Store calculation timestamps and input data windows for auditability.
- Handle insufficient market history without producing misleading values.

## Out of Scope

- AI interpretation of indicator confluence.
- UI rendering of indicator confluence.
- Backtesting.

## Acceptance Criteria

- For each watched asset/timeframe, the engine computes the full required indicator set when sufficient data exists.
- Indicator outputs include raw values where useful and normalized states for confluence evaluation.
- Insufficient data is represented as unavailable and does not break signal generation.
- Indicator calculations are deterministic for a fixed market-data fixture.
- Calculation timestamps and source refresh timestamps are available for detail-view rationale and auditability.

## Test Requirements

- Unit tests cover each indicator with deterministic fixtures and known expected outputs.
- Unit tests cover insufficient-data paths for every indicator category.
- Integration tests verify a watched asset/timeframe moves from raw market data to a complete normalized indicator bundle.
