---
title: "AS-006 Trade Setup, Risk Model, and Signal Detail Data"
date: 2026-07-05
author: [Robert]
status: draft
type: ticket
ticket_id: AS-006
priority: must
epic: thoughts/Robert/tickets/2026-07-05-apex-signals-epic.md
prd: thoughts/Robert/prds/2026-07-05-apex-signals.md
requirements:
  - "Requirement 6: Trade Setup Details"
  - "Requirement 10: Risk Context and Non-Execution Boundary"
  - "Requirement 11: Signal Rationale and Auditability"
design_system: thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md
screen_designs:
  - thoughts/Robert/designs/screens/2026-07-05-signal-detail.md
depends_on:
  - AS-005
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# AS-006 Trade Setup, Risk Model, and Signal Detail Data

## User Story

As a retail trader, I need each actionable signal to include concrete trade levels, risk/reward, confidence, timestamps, and rationale so I can evaluate the setup outside Apex Signals.

## Scope

- Calculate and persist recommended entry, stop loss, TP1, TP2, TP3, risk/reward, confidence, signal timestamp, and freshness context for actionable Buy/Sell signals.
- Provide muted or last-known trade setup handling for Hold and Expired signals.
- Create a signal-detail data contract that includes summary, trade setup, rationale, confluence, lifecycle, and risk boundary fields.
- Ensure the required non-execution boundary copy is available to the UI.
- Explicitly exclude brokerage connection, order placement, one-click execution, and broker-link affordances from the data model and UI contracts.

## Out of Scope

- Full Signal Detail page layout.
- Historical performance reporting.
- Portfolio tracking.

## Acceptance Criteria

- Opening any actionable Buy/Sell signal can retrieve entry, stop loss, TP1, TP2, TP3, calculated risk/reward, confidence, and rationale.
- Risk/reward is calculated consistently from the signal direction and trade levels.
- Expired signals keep last known setup data visible with expired/last-known context.
- The data contract includes risk boundary copy: `Apex Signals provides market intelligence and trade setup guidance. It does not place trades or connect to brokerage accounts in v1.`
- No data contract or component API exposes a broker connection, order placement, or execute-trade action.

## Test Requirements

- Unit tests cover risk/reward calculations for Buy and Sell setups.
- Unit tests cover unavailable or invalid trade-level handling.
- Integration tests verify signal detail data includes summary, setup, rationale, confluence, lifecycle, timestamps, freshness, and risk boundary fields.
