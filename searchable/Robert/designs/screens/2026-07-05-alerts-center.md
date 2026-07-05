---
title: "Alerts Center"
date: 2026-07-05
author: [Robert]
status: draft
type: screen-design
tags: [screen-design, ui, ux, alerts, trading-signals]
design_system: "thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md"
prd: "thoughts/Robert/prds/2026-07-05-apex-signals.md"
prd_workflow: "Workflow 3: Receive and Review In-App Alert"
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# Alerts Center

## Purpose

The user reviews in-app alerts for new actionable signals, material confidence changes, stop-loss hits, take-profit hits, and signal expiry, then opens the related signal detail to understand what changed. This maps to Workflow 3: Receive and Review In-App Alert.

## URL and Route

- **Path**: `/alerts`
- **Route parameters**: None
- **Authentication**: Authenticated

## Layout

Uses the standard App Shell. The main area is a compact alert inbox: header and preference shortcut at the top, filter controls below, then a chronological alert list. On desktop, selecting an alert can open the related Signal Detail in a right-side drawer, matching the dashboard review pattern. The alert item itself should be specific enough to scan without opening every row.

Alerts are not social notifications; they are trading event records. Unread state is visible but restrained. The strongest priority is the alert category and the resulting signal state, not decorative notification styling.

## Wireframe

```text
+--------------------------------------------------------------------------------+
| Left Nav          | Top Utility: Search        Fresh 12s ago   Refresh  Alerts |
+-------------------+------------------------------------------------------------+
|                   |                                                            |
|                   | H1: Alerts                                                 |
|                   | Body: Signal events from watched markets                   |
|                   |                                      [Alert Preferences]   |
|                   |                                                            |
|                   | +--------------------------------------------------------+ |
|                   | | Filters: All | Unread | New Signal | Confidence | TP/SL | |
|                   | |          Expired | Forex | Crypto | Stocks              | |
|                   | +--------------------------------------------------------+ |
|                   |                                                            |
|                   | +--------------------------------------------------------+ |
|                   | | H2: Recent alerts                                      | |
|                   | | Unread  EUR/USD 15m  New Buy signal     86%  12s ago   | |
|                   | | Read    AAPL 1d      Stop-loss hit      Sell 4m ago    | |
|                   | | Unread  BTC/USD 1h   Confidence changed Hold 8m ago    | |
|                   | | Read    ETH/USD 4h   Signal expired     Expired 18m ago| |
|                   | +--------------------------------------------------------+ |
|                   |                                                            |
|                   | [If alert selected on desktop]                             |
|                   | +----------------------------------+                       |
|                   | | Related Signal Detail Drawer     |                       |
|                   | | Event: New Buy signal            |                       |
|                   | | Signal summary + View full       |                       |
|                   | +----------------------------------+                       |
+--------------------------------------------------------------------------------+
```

## Content Hierarchy

| Element | Level | Content | Notes |
|---------|-------|---------|-------|
| H1 | 1 | Alerts | One per page |
| Body | - | Signal events from watched markets | Short orientation copy |
| H2 | 2 | Recent alerts | Alert list/table heading |
| H2 | 2 | Related signal | Drawer heading when an alert is selected |
| CTA | - | Alert Preferences | Link to preference settings |
| CTA | - | Mark all read | Optional bulk action |
| CTA | - | View signal | Opens related signal detail |

## Components Used

| Component | Variant | Purpose |
|-----------|---------|---------|
| App Shell | Standard authenticated shell | Workspace layout |
| Alert Item | Inbox row | Displays alert category, asset, timeframe, signal state, timestamp, reason, read state |
| Signal State Badge | Compact | Shows Buy/Sell/Hold/Expired on alert rows |
| Freshness Indicator | Compact | Shows whether the related signal is fresh/delayed/expired |
| Filter Bar | Alert category + market filters | Narrows alert list |
| Trade Setup Panel | Drawer preview | Shows relevant trade levels when selected alert points to an actionable signal |
| Rationale Panel | Drawer preview | Explains why the related signal/event occurred |
| Toast Notification | Success/error | Confirms mark-read actions |
| Empty State | Alert inbox empty | Explains that no alerts match current filters |

## Interaction States

### Default (Loaded)

Alerts are listed newest first. Unread alerts have a visible unread marker, stronger text weight, and are included in the top utility alert count. Each Alert Item shows asset, timeframe, category, state, timestamp, and a short reason. Opening an alert marks it read and opens the related Signal Detail.

### Loading

Header and filters load immediately. Alert rows show fixed-height skeletons. The alert count in the top utility bar should not flicker; preserve the last known count until fresh data arrives.

### Empty

If there are no alerts, show: `No alerts yet.` Supporting copy: `Apex Signals will show new signal, confidence, TP/SL, and expiry events here for your watched markets.` Provide a link to Watchlist Settings. If filters produce no results, show `No alerts match these filters` and a `Clear filters` action.

### Error

If alerts fail to load, show an inline error with `Retry`. If an alert's related signal cannot be opened, keep the alert visible and show `Related signal unavailable` with `Back to alerts`. Do not remove or silently mark the alert read if navigation fails.

### Success

Opening an alert marks it read, updates the unread count, and shows the selected signal. `Mark all read` shows a confirmation toast and removes unread emphasis from visible rows.

## Responsive Behavior

### Mobile (`< 768px`)

Alerts become a single-column list with bottom navigation. Filters collapse into a sheet or horizontal segmented controls. Selecting an alert navigates to `/signals/:signalId` full screen with event context at the top. Bulk actions move into an overflow menu.

### Tablet (`768px-1199px`)

Alert list remains primary. A selected alert can open a modal/full-width panel if a drawer would crowd the list. Filters may wrap to two rows.

### Desktop (`>= 1200px`)

Alert list and optional right-side signal drawer are available. The list should retain enough width for category, asset, timeframe, state, reason, and timestamp.

## SEO

- **Title tag**: `Alerts | Apex Signals`
- **Meta description**: N/A - authenticated screen
- **Canonical URL**: N/A - authenticated screen
- **Structured data**: None
- **Internal links**: Signal Detail, Alert Preferences, Watchlist Settings, Dashboard.

## Accessibility

- **Tab order**: Skip link, app navigation, global search, alert preferences link, filters, alert rows, mark-read controls, selected signal drawer controls.
- **ARIA landmarks**: `banner`, `navigation`, `main`; selected detail drawer as a labeled complementary region.
- **Screen reader**: New alert counts and read/unread changes use polite live regions. Alert rows include full text labels, e.g. `Unread, EUR/USD 15-minute, new Buy signal, confidence 86 percent, 12 seconds ago.`
- **Keyboard shortcuts**: `Esc` closes the selected signal drawer or filter sheet. `/` focuses global search if implemented.

## References

- Design system: `thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md`
- PRD workflow: Workflow 3: Receive and Review In-App Alert
