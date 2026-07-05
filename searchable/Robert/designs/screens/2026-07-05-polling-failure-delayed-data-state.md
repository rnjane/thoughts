---
title: "Polling Failure / Delayed Data State"
date: 2026-07-05
author: [Robert]
status: draft
type: screen-design
tags: [screen-design, ui, ux, polling, delayed-data, error-state]
design_system: "thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md"
prd: "thoughts/Robert/prds/2026-07-05-apex-signals.md"
prd_workflow: "Error / Edge Case Scenarios: Polling Failure; Workflow 1: Scan Dashboard for Opportunities; Workflow 3: Receive and Review In-App Alert"
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# Polling Failure / Delayed Data State

## Purpose

The user needs to understand that market data refresh has failed or slowed, while still being able to inspect the last known signal safely. This maps to the Polling Failure edge case and supports Workflow 1 and Workflow 3.

## URL and Route

- **Path**: `/dashboard` and `/signals/:signalId`
- **Route parameters**: `signalId` when shown on detail
- **Authentication**: Authenticated

## Layout

This is a state layered onto Dashboard and Signal Detail, not a standalone page. It uses the design system's Polling Failure State, Freshness Indicator, and Signal Lifecycle treatments.

On the dashboard, show a compact delayed-data banner above the signal table. Keep last known rows visible, but mark affected rows as `Delayed` or `Expired`. On Signal Detail, show the same freshness warning near the signal summary and preserve the last known trade setup only with clear delayed/expired labeling.

## Wireframe

```text
+--------------------------------------------------------------------------------+
| Left Nav          | Top Utility: Search        Delayed 2m ago   Retry  Alerts |
+-------------------+------------------------------------------------------------+
|                   |                                                            |
|                   | H1: Market Dashboard                         Last poll 2m  |
|                   |                                                            |
|                   | +--------------------------------------------------------+ |
|                   | | Warning: Market data refresh is delayed. Last successful| |
|                   | | refresh: 2026-07-05 11:42:15. Last known signals shown. | |
|                   | |                                              [Retry]   | |
|                   | +--------------------------------------------------------+ |
|                   |                                                            |
|                   | +--------------------------------------------------------+ |
|                   | | Asset     TF   State   Conf. Price     Freshness        | |
|                   | | EUR/USD   15m  Buy     86%   1.0842    Delayed 2m       | |
|                   | | BTC/USD   1h   Hold    58%   62840.10  Delayed 2m       | |
|                   | | AAPL      1d   Sell    81%   192.40    Expired 18m      | |
|                   | +--------------------------------------------------------+ |
|                   |                                                            |
|                   | Detail summary, if selected:                              |
|                   | Buy | 86% | Delayed | Last known setup                  |
+--------------------------------------------------------------------------------+
```

## Content Hierarchy

| Element | Level | Content | Notes |
|---------|-------|---------|-------|
| H1 | 1 | Market Dashboard or `[Asset] [Timeframe] Signal` | Existing page title |
| Body | - | Market data refresh is delayed. Last known signals shown. | Warning banner copy |
| H2 | 2 | Signal table or Trade Setup | Existing content remains visible |
| Body | - | Last successful refresh: `[timestamp]` | Precise timestamp required |
| CTA | - | Retry | Attempts polling refresh |
| CTA | - | View details | Opens delayed signal detail |

## Components Used

| Component | Variant | Purpose |
|-----------|---------|---------|
| Polling Failure State | Banner + inline labels | Explains delayed refresh |
| Freshness Indicator | Delayed / Expired | Marks each affected row or detail |
| Signal State Badge | Muted active state | Keeps signal state visible without implying freshness |
| Asset-Timeframe Row | Delayed row | Shows last known values with freshness state |
| Trade Setup Panel | Last known guidance | Preserves levels with delayed/expired context |
| Toast Notification | Recovery / retry failure | Reports retry outcome |

## Interaction States

### Default (Loaded)

Last known dashboard rows remain visible. A warning banner says refresh is delayed and gives the last successful timestamp. Affected rows show `Delayed` with data age. Active Buy/Sell styling is muted enough to avoid implying a fresh recommendation.

### Loading

When the user clicks `Retry`, the banner changes to `Refreshing market data...`; rows stay visible with their previous delayed state. Avoid clearing the table.

### Empty

N/A for polling failure. If there is no prior data, show an error state instead: `Market data unavailable` with `Retry`, and do not render fake rows.

### Error

If retry fails, keep the delayed banner and add concise feedback: `Refresh failed. Last known signals are still shown.` Do not create alerts from stale evaluations.

### Success

On recovery, remove the warning banner, update freshness labels, and show a low-priority toast: `Market data refreshed.` If any signal changed during recovery, show changed lifecycle treatment and generate alerts only from fresh evaluations.

## Responsive Behavior

### Mobile (`< 768px`)

Banner becomes a compact full-width alert under the page header. Row cards show freshness near the signal badge. Retry should be easy to reach but not oversized. Signal Detail shows delayed/expired status directly below the H1.

### Tablet (`768px-1199px`)

Banner spans the content width. Table/list rows keep freshness visible even if secondary columns collapse.

### Desktop (`>= 1200px`)

Banner sits above table or detail content. The top utility bar also reflects delayed status so the user sees polling health from anywhere in the app.

## SEO

- **Title tag**: Existing screen title remains, e.g. `Market Dashboard | Apex Signals`
- **Meta description**: N/A - authenticated screen
- **Canonical URL**: N/A - authenticated screen
- **Structured data**: None
- **Internal links**: Dashboard, Signal Detail, Watchlist Settings if user wants to adjust watched assets.

## Accessibility

- **Tab order**: Existing page order, with warning banner content announced before table/detail controls and Retry available before affected rows.
- **ARIA landmarks**: Existing landmarks remain. Warning banner uses an accessible status/alert pattern appropriate to severity.
- **Screen reader**: Announce `Market data refresh is delayed` once when the state appears. Each row must include freshness in its accessible label, e.g. `EUR/USD, 15-minute, Buy, 86 percent confidence, delayed, last updated 2 minutes ago.`
- **Keyboard shortcuts**: `Esc` closes detail drawer if open. Retry is a normal button reachable by Tab.

## References

- Design system: `thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md`
- PRD workflow: Error / Edge Case Scenarios: Polling Failure; Workflow 1: Scan Dashboard for Opportunities; Workflow 3: Receive and Review In-App Alert
