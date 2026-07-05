---
title: "Market Dashboard"
date: 2026-07-05
author: [Robert]
status: draft
type: screen-design
tags: [screen-design, ui, ux, dashboard, trading-signals]
design_system: "thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md"
prd: "thoughts/Robert/prds/2026-07-05-apex-signals.md"
prd_workflow: "Workflow 1: Scan Dashboard for Opportunities"
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# Market Dashboard

## Purpose

The user opens Apex Signals to scan watched forex, crypto, and stock assets, quickly identify fresh actionable Buy/Sell setups, and open a promising signal for deeper review. This maps to Workflow 1: Scan Dashboard for Opportunities.

## URL and Route

- **Path**: `/dashboard`
- **Route parameters**: None
- **Authentication**: Authenticated

## Layout

Uses the design system's App Shell: persistent left navigation, top utility bar, compact main workspace, and optional right-side detail drawer. The dashboard uses a dense table-first layout because the main job is comparison and scanning.

The left nav includes Dashboard, Signals, Alerts, Watchlist, and Settings. The top utility bar contains global search, global refresh status, manual refresh, and alert entry. The main area starts with a page header, then a filter bar, then the signal table. On desktop, selecting a row opens a right-side detail drawer without losing dashboard context. On mobile, selecting a row opens the full Signal Detail route at `/signals/:signalId`.

## Wireframe

```text
+--------------------------------------------------------------------------------+
| Left Nav          | Top Utility: Search        Fresh 12s ago   Refresh  Alerts |
| Dashboard         +------------------------------------------------------------+
| Signals           |                                                            |
| Alerts            | H1: Market Dashboard                         Last poll 12s |
| Watchlist         | Body: Watched markets with current AI signal states        |
| Settings          |                                                            |
|                   | +--------------------------------------------------------+ |
|                   | | Filters: Category | State | Freshness | TF | Confidence | |
|                   | +--------------------------------------------------------+ |
|                   |                                                            |
|                   | +--------------------------------------------------------+ |
|                   | | Signal Table                                            | |
|                   | | Asset     TF   State   Conf. Price     Fresh  Updated   | |
|                   | | EUR/USD   15m  Buy     86%   1.0842    Fresh  12s ago   | |
|                   | | BTC/USD   1h   Hold    58%   62840.10  Fresh  14s ago   | |
|                   | | AAPL      1d   Sell    81%   192.40    Delayed 2m ago   | |
|                   | | ETH/USD   4h   Expired 73%   3412.55   Expired 18m ago  | |
|                   | +--------------------------------------------------------+ |
|                   |                                                            |
|                   | [If row selected on desktop]                               |
|                   | +----------------------------------+                       |
|                   | | Detail Drawer: EUR/USD 15m       |                       |
|                   | | Buy | 86% | Fresh                |                       |
|                   | | Entry / SL / TP1 / TP2 / TP3     |                       |
|                   | | Rationale preview                |                       |
|                   | | Button: View full signal         |                       |
|                   | +----------------------------------+                       |
+--------------------------------------------------------------------------------+
```

## Content Hierarchy

| Element | Level | Content | Notes |
|---------|-------|---------|-------|
| H1 | 1 | Market Dashboard | One per page |
| Body | - | Watched markets with current AI signal states | Short orientation copy |
| H2 | 2 | Signal table | Visually hidden or table caption for accessibility |
| H2 | 2 | Selected signal | Drawer heading when a row is selected |
| CTA | - | Add assets | Shown in empty watchlist state |
| CTA | - | View full signal | Drawer button |
| CTA | - | Retry refresh | Shown during polling failure |

## Components Used

| Component | Variant | Purpose |
|-----------|---------|---------|
| App Shell | Left nav + top utility bar | Primary authenticated workspace layout |
| Signal State Badge | Buy / Sell / Hold / Expired | Makes recommendation state scannable |
| Confidence Meter | Compact percentage | Shows confidence in table rows and drawer |
| Freshness Indicator | Fresh / Delayed / Expired | Shows polling health and data age |
| Asset-Timeframe Row | Table row | Displays each watched asset/timeframe evaluation |
| Filter Bar | Compact controls | Filters category, state, freshness, timeframe, confidence |
| Alert Item Entry | Icon button with unread count | Opens alerts center or alert popover |
| Trade Setup Panel | Compact drawer preview | Shows entry, SL, TP levels for selected actionable signal |
| Rationale Panel | Preview | Summarizes why the selected signal exists |
| Empty Watchlist State | Inline workspace state | Guides users to add instruments |
| Polling Failure State | Banner + row freshness labels | Preserves last known data and explains delay |

## Interaction States

### Default (Loaded)

Dashboard shows the user's watched asset/timeframe rows sorted by actionable state and confidence by default. Buy/Sell rows are visually clear but restrained; Hold and Expired remain visible with lower emphasis. The top bar shows last successful global refresh.

### Loading

The page shell loads immediately. Header and filter bar appear first, then table rows use skeleton placeholders matching row height. The freshness area shows `Refreshing...`; no new alerts are generated while data is still loading.

### Empty

If no assets are watched, the table area is replaced by the Empty Watchlist State: `No watched markets yet.` The primary CTA is `Add assets`, linking to `/watchlist`. A secondary starter-watchlist option may be shown only if starter watchlists are included in scope.

### Error

If polling fails, a compact delayed-data banner appears above the table: `Market data refresh is delayed. Last successful refresh: [timestamp].` Existing rows remain visible. Each affected row shows `Delayed`, and the user gets a `Retry refresh` control. The UI must not present stale data as newly actionable.

### Success

After a manual refresh or polling recovery, the banner disappears, row freshness labels update, and a low-priority toast says `Market data refreshed.` If a new alert was created, the alert count updates and screen readers receive an announcement.

## Responsive Behavior

### Mobile (`< 768px`)

Left navigation collapses into a bottom tab bar or menu. The top utility bar keeps alert entry and refresh status, while global search can become an icon button. Filters become a horizontal scroll row or filter sheet. The table becomes a compact stacked list: asset, timeframe, state, confidence, price, and freshness. Selecting a row opens `/signals/:signalId` as a full-screen detail page.

### Tablet (`768px-1199px`)

Left nav can remain compact/icon-first. Table keeps core columns: asset, timeframe, state, confidence, price, freshness. Less critical timestamp detail can move into row secondary text. Detail may open as a modal or full-width panel depending on available width.

### Desktop (`>= 1200px`)

Full app shell, full table, and right-side detail drawer are available. Drawer width should be about `360-420px`, preserving enough table width for comparison.

## SEO

- **Title tag**: `Market Dashboard | Apex Signals`
- **Meta description**: N/A - authenticated screen
- **Canonical URL**: N/A - authenticated screen
- **Structured data**: None
- **Internal links**: Links to Signal Detail, Alerts Center, Watchlist Settings, and Alert Preferences.

## Accessibility

- **Tab order**: Skip link, left navigation, global search, refresh control, alerts button, page-level filters, table sort headers, table rows, selected signal drawer controls.
- **ARIA landmarks**: `banner` for top utility, `navigation` for left nav, `main` for dashboard content, complementary region for desktop detail drawer.
- **Screen reader**: Signal table should have a caption. Sortable columns announce sort direction. Freshness changes and new alert counts should use polite live regions. Signal state badges include text labels, not color alone.
- **Keyboard shortcuts**: `/` focuses global search if implemented. `Esc` closes the detail drawer or filter sheet. Arrow-key row navigation is optional but useful if implemented consistently.

## References

- Design system: `thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md`
- PRD workflow: Workflow 1: Scan Dashboard for Opportunities
