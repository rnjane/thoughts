---
title: "AS-001 Greenfield App Foundation and Authenticated Shell"
date: 2026-07-05
author: [Robert]
status: draft
type: ticket
ticket_id: AS-001
priority: must
epic: thoughts/Robert/tickets/2026-07-05-apex-signals-epic.md
prd: thoughts/Robert/prds/2026-07-05-apex-signals.md
requirements:
  - "Technical Considerations: greenfield architecture"
  - "Requirement 1: Personalized Market Dashboard"
design_system: thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md
screen_designs:
  - thoughts/Robert/designs/screens/2026-07-05-market-dashboard.md
  - thoughts/Robert/designs/screens/2026-07-05-signal-detail.md
  - thoughts/Robert/designs/screens/2026-07-05-watchlist-settings.md
  - thoughts/Robert/designs/screens/2026-07-05-alerts-center.md
  - thoughts/Robert/designs/screens/2026-07-05-alert-preferences.md
depends_on: []
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# AS-001 Greenfield App Foundation and Authenticated Shell

## User Story

As a retail trader, I need a stable authenticated Apex Signals workspace so I can move between dashboard, signal detail, alerts, watchlist, and settings without losing context.

## Scope

- Establish the greenfield application architecture, routing, state/data-fetching conventions, and test setup.
- Implement the authenticated app shell described by the design system: left navigation, top utility bar, main content area, responsive mobile navigation, global search placeholder, refresh status area, and alert entry point.
- Create routes for `/dashboard`, `/signals/:signalId`, `/watchlist`, `/alerts`, and `/settings/alerts`.
- Add shared design tokens for color roles, typography, spacing, borders, radius, focus states, and semantic signal/freshness states.
- Create reusable shell primitives that later tickets can fill with real data.

## Out of Scope

- Real market data polling.
- Signal generation.
- Brokerage connection or order placement.
- Full authentication provider integration if the initial implementation uses a local authenticated-session stub.

## Acceptance Criteria

- The app can render all v1 authenticated routes with a consistent App Shell.
- Left navigation includes Dashboard, Signals, Alerts, Watchlist, and Settings destinations.
- Top utility bar includes global search, refresh status, manual refresh affordance, and alert entry point.
- Mobile layout collapses navigation into a bottom tab bar or menu and keeps route content usable below 768px.
- Design tokens match the design system's semantic color, type, spacing, radius, and border guidance.
- No UI contains brokerage connection, order placement, one-click execution, or external trade execution affordances.

## Test Requirements

- Unit tests cover route configuration, shell rendering, active navigation state, and token/state helpers.
- E2E or integration tests verify navigation among all v1 routes on desktop and mobile viewport widths.
- Accessibility checks verify landmarks for banner, navigation, and main content plus visible focus states.
