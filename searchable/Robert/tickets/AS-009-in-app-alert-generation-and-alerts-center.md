---
title: "AS-009 In-App Alert Generation and Alerts Center"
date: 2026-07-05
author: [Robert]
status: draft
type: ticket
ticket_id: AS-009
priority: must
epic: thoughts/Robert/tickets/2026-07-05-apex-signals-epic.md
prd: thoughts/Robert/prds/2026-07-05-apex-signals.md
requirements:
  - "Requirement 8: In-App Alerts"
  - "Requirement 7: Signal Lifecycle States"
design_system: thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md
screen_designs:
  - thoughts/Robert/designs/screens/2026-07-05-alerts-center.md
  - thoughts/Robert/designs/screens/2026-07-05-signal-detail.md
depends_on:
  - AS-005
  - AS-006
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# AS-009 In-App Alert Generation and Alerts Center

## User Story

As a retail trader, I need in-app alerts for important signal events so I can review new actionable setups and lifecycle changes without scanning every watched market.

## Scope

- Generate in-app alerts for new actionable Buy/Sell signals, material confidence changes, stop-loss hits, take-profit hits, and signal expiry.
- Store alert category, asset, timeframe, signal state, timestamp, reason, read/unread state, and related signal reference.
- Implement `/alerts` using the Alerts Center screen design.
- Show chronological alert list, unread count, filters, mark-read behavior, and related signal detail drawer on desktop.
- Opening an alert marks it read only after successful navigation or drawer display.
- Ensure stale polling states do not create new actionable alerts.

## Out of Scope

- Email, SMS, push, Telegram, Discord, or off-platform channels.
- Alert category preferences; AS-010 covers settings.
- Brokerage execution.

## Acceptance Criteria

- The system creates in-app alerts for all five required alert categories.
- Alerts include asset, timeframe, category, signal state, timestamp, short reason, read/unread state, and related signal.
- The Alerts Center lists alerts newest first and supports filters for alert category, unread state, and market category.
- Selecting an alert opens the related signal detail and marks the alert read.
- If related signal navigation fails, the alert remains visible and is not silently marked read.
- Stale data and failed polling cycles do not generate fresh actionable alerts.

## Test Requirements

- Unit tests cover alert generation for each category, deduplication, read/unread transitions, and stale-alert suppression.
- Integration tests cover Alerts Center loading, filtering, selected-alert drawer, mark all read, and related-signal-unavailable state.
- E2E tests verify a generated alert can be opened and leads to the correct Signal Detail context.
