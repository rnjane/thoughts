---
title: "Apex Signals Tickets"
date: 2026-07-05
author: [Robert]
status: draft
type: epic
tags: [tickets, epic, apex-signals, trading-signals, market-intelligence]
prd: thoughts/Robert/prds/2026-07-05-apex-signals.md
design_system: thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md
screen_index: thoughts/Robert/designs/2026-07-05-screen-index.md
total_tickets: 12
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# Apex Signals Tickets

## Purpose

This epic breaks the Apex Signals PRD, design system, and screen index into implementation tickets for the v1 market-intelligence product. The ticket set assumes a greenfield repository and covers data ingestion, analysis, signal generation, authenticated workspace UI, alerting, settings, and required error states.

## Ticket Index

| Ticket | Title | Priority | Depends On | File |
|---|---|---|---|---|
| AS-001 | Greenfield App Foundation and Authenticated Shell | Must | None | `thoughts/Robert/tickets/AS-001-greenfield-app-foundation-and-authenticated-shell.md` |
| AS-002 | Watchlist Domain and Finnhub Instrument Support | Must | AS-001 | `thoughts/Robert/tickets/AS-002-watchlist-domain-and-finnhub-instrument-support.md` |
| AS-003 | Market Data Polling and Freshness State | Must | AS-001, AS-002 | `thoughts/Robert/tickets/AS-003-market-data-polling-and-freshness-state.md` |
| AS-004 | Technical Indicator Engine | Must | AS-002, AS-003 | `thoughts/Robert/tickets/AS-004-technical-indicator-engine.md` |
| AS-005 | AI Confluence Signal Engine and Lifecycle | Must | AS-004 | `thoughts/Robert/tickets/AS-005-ai-confluence-signal-engine-and-lifecycle.md` |
| AS-006 | Trade Setup, Risk Model, and Signal Detail Data | Must | AS-005 | `thoughts/Robert/tickets/AS-006-trade-setup-risk-model-and-signal-detail-data.md` |
| AS-007 | Market Dashboard Experience | Must | AS-002, AS-003, AS-005, AS-006 | `thoughts/Robert/tickets/AS-007-market-dashboard-experience.md` |
| AS-008 | Signal Detail Experience | Must | AS-006, AS-007 | `thoughts/Robert/tickets/AS-008-signal-detail-experience.md` |
| AS-009 | In-App Alert Generation and Alerts Center | Must | AS-005, AS-006 | `thoughts/Robert/tickets/AS-009-in-app-alert-generation-and-alerts-center.md` |
| AS-010 | Alert Preferences | Must | AS-009 | `thoughts/Robert/tickets/AS-010-alert-preferences.md` |
| AS-011 | Empty, Unsupported, and Delayed Data States | Must | AS-002, AS-003, AS-007, AS-008 | `thoughts/Robert/tickets/AS-011-empty-unsupported-and-delayed-data-states.md` |
| AS-012 | Signal History, Confidence Trends, and Outcome Summary | Should | AS-005, AS-006, AS-009 | `thoughts/Robert/tickets/AS-012-signal-history-confidence-trends-and-outcome-summary.md` |

## Requirement Coverage

| PRD Requirement | Tickets |
|---|---|
| 1. Personalized Market Dashboard | AS-001, AS-007, AS-011 |
| 2. Watchlist and Timeframe Customization | AS-002, AS-011 |
| 3. Near-Real-Time Polling | AS-003, AS-011 |
| 4. Technical Analysis Engine | AS-004 |
| 5. Selective AI Signal Generation | AS-005 |
| 6. Trade Setup Details | AS-006, AS-008 |
| 7. Signal Lifecycle States | AS-005, AS-008, AS-009, AS-011 |
| 8. In-App Alerts | AS-009 |
| 9. Alert Preferences | AS-010 |
| 10. Risk Context and Non-Execution Boundary | AS-006, AS-008 |
| 11. Signal Rationale and Auditability | AS-005, AS-006, AS-008 |
| Should: Signal History | AS-012 |
| Should: Asset Category Filters | AS-007 |
| Should: Freshness Indicators | AS-003, AS-007, AS-011 |
| Could: Confidence Trend Visualization | AS-012 |
| Could: Basic Performance Summary | AS-012 |

## Screen Coverage

| Screen | Tickets |
|---|---|
| Market Dashboard | AS-001, AS-007, AS-011 |
| Signal Detail | AS-008, AS-011, AS-012 |
| Watchlist Settings | AS-002, AS-011 |
| Alerts Center | AS-009, AS-012 |
| Alert Preferences | AS-010 |
| Empty Watchlist State | AS-011 |
| Polling Failure / Delayed Data State | AS-003, AS-011 |
| Unsupported Asset Search State | AS-002, AS-011 |

## Sequencing Notes

Build the foundation, watchlist, polling, indicator, and signal engine tickets before the user-facing dashboard and detail tickets. Alert generation depends on signal lifecycle events and trade setup levels. Edge-state polish should be implemented after the core flows exist so it can be verified against real dashboard, detail, and watchlist states.
