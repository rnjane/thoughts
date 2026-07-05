---
title: "AS-005 AI Confluence Signal Engine and Lifecycle"
date: 2026-07-05
author: [Robert]
status: draft
type: ticket
ticket_id: AS-005
priority: must
epic: thoughts/Robert/tickets/2026-07-05-apex-signals-epic.md
prd: thoughts/Robert/prds/2026-07-05-apex-signals.md
requirements:
  - "Requirement 5: Selective AI Signal Generation"
  - "Requirement 7: Signal Lifecycle States"
  - "Requirement 11: Signal Rationale and Auditability"
  - "Error / Edge Case Scenarios: Signal Invalidated"
  - "Error / Edge Case Scenarios: Conflicting Indicators"
design_system: thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md
screen_designs:
  - thoughts/Robert/designs/screens/2026-07-05-signal-detail.md
depends_on:
  - AS-004
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# AS-005 AI Confluence Signal Engine and Lifecycle

## User Story

As a retail trader, I need Apex Signals to promote only high-confluence setups and explain weak or conflicting setups clearly so I am not flooded with noisy recommendations.

## Scope

- Implement the confluence scoring layer that interprets normalized indicator and timeframe inputs.
- Produce Buy, Sell, Hold, or Expired states for each watched asset/timeframe.
- Apply selectivity thresholds so low-confluence or conflicting setups become Hold or are omitted from alerting.
- Generate confidence scores and plain-language rationale inputs that identify supporting factors, conflicts, and timeframe alignment.
- Track lifecycle transitions: active, changed, Hold, expired, TP hit, and SL hit hooks for downstream tickets.
- Make the AI signal layer deterministic enough for repeatable acceptance tests.

## Out of Scope

- Trade-level calculation for entry, stop loss, and take-profit targets.
- Alert inbox UI.
- Brokerage execution or trade automation.

## Acceptance Criteria

- High-confluence setups can become actionable Buy or Sell signals with confidence scores.
- Conflicting or low-confluence setups become Hold or are suppressed from alerting.
- Signals become Expired when stale, contradicted, invalidated, or no longer qualifying.
- Rationale data identifies the primary thesis, supporting indicators, supporting timeframes, and conflicting factors.
- Signal lifecycle transitions are persisted with timestamps.
- The same fixed indicator inputs produce the same recommendation, confidence, and rationale structure in tests.

## Test Requirements

- Unit tests cover Buy, Sell, Hold, Expired, conflicting indicators, stale data, and material-confidence-change cases.
- Unit tests cover deterministic rationale structure for representative confluence scenarios.
- Integration tests verify lifecycle transitions from active to changed, Hold, and Expired.
