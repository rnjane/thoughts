---
title: "Watchlist Settings"
date: 2026-07-05
author: [Robert]
status: draft
type: screen-design
tags: [screen-design, ui, ux, watchlist, settings]
design_system: "thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md"
prd: "thoughts/Robert/prds/2026-07-05-apex-signals.md"
prd_workflow: "Workflow 2: Customize Watchlist"
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# Watchlist Settings

## Purpose

The user manages which Finnhub-supported forex, crypto, and stock instruments Apex Signals evaluates, and selects one or more timeframes per asset. This maps to Workflow 2: Customize Watchlist.

## URL and Route

- **Path**: `/watchlist`
- **Route parameters**: None
- **Authentication**: Authenticated

## Layout

Uses the standard App Shell with left navigation and top utility bar. The main workspace is split into two practical zones: asset discovery on the left/top and the current watchlist on the right/below, depending on viewport. The screen should feel like a settings workspace, not an onboarding wizard.

Desktop uses a two-column layout: the left column contains search, category filters, and search results; the right column contains the saved watchlist grouped by category or asset. Each asset row includes a Timeframe Selector with the seven v1 timeframes. A sticky footer/action row appears only when there are unsaved changes.

## Wireframe

```text
+--------------------------------------------------------------------------------+
| Left Nav          | Top Utility: Search        Fresh 12s ago   Refresh  Alerts |
+-------------------+------------------------------------------------------------+
|                   |                                                            |
|                   | H1: Watchlist Settings                                     |
|                   | Body: Choose markets and timeframes for signal evaluation  |
|                   |                                                            |
|                   | +------------------------------+ +-----------------------+ |
|                   | | H2: Find instruments         | | H2: Current watchlist | |
|                   | | Search: symbol or name       | |                       | |
|                   | | Filters: Forex Crypto Stocks | | Forex                 | |
|                   | |                              | | EUR/USD [1m 5m 15m]  | |
|                   | | Results                      | | GBP/USD [1h 4h]      | |
|                   | | EUR/USD  Forex   Add         | |                       | |
|                   | | BTC/USD  Crypto  Add         | | Crypto                | |
|                   | | AAPL     Stock   Add         | | BTC/USD [15m 1h 4h]  | |
|                   | |                              | |                       | |
|                   | | Unsupported result message   | | Stocks                | |
|                   | | when relevant                | | AAPL [1d 1w] Remove  | |
|                   | +------------------------------+ +-----------------------+ |
|                   |                                                            |
|                   | [Unsaved changes bar: 3 changes] [Discard] [Save watchlist]|
+--------------------------------------------------------------------------------+
```

## Content Hierarchy

| Element | Level | Content | Notes |
|---------|-------|---------|-------|
| H1 | 1 | Watchlist Settings | One per page |
| Body | - | Choose markets and timeframes for signal evaluation | Short orientation copy |
| H2 | 2 | Find instruments | Search and result list |
| H2 | 2 | Current watchlist | Selected assets and timeframe controls |
| H3 | 3 | Forex / Crypto / Stocks | Category grouping in selected list |
| CTA | - | Add | Adds a supported asset |
| CTA | - | Remove | Removes selected asset |
| CTA | - | Save watchlist | Persists changes |
| CTA | - | Discard | Reverts unsaved changes |

## Components Used

| Component | Variant | Purpose |
|-----------|---------|---------|
| App Shell | Standard authenticated shell | Workspace layout |
| Watchlist Asset Picker | Search + categorized results | Finds Finnhub-supported instruments |
| Timeframe Selector | Multi-select segmented control or checkbox group | Selects one or more supported timeframes |
| Asset-Timeframe Row | Settings row | Shows selected asset, category, and selected timeframes |
| Filter Bar | Category filters | Narrows search to forex, crypto, or stocks |
| Empty Watchlist State | Inline state | Prompts first asset addition |
| Alert Preferences Control | Not used | Keep alert preferences on its own screen for clarity |
| Toast Notification | Success / error | Confirms saved changes or failed save |

## Interaction States

### Default (Loaded)

The screen shows search controls and the current saved watchlist. Search results are empty until the user searches or can show a curated default list of high-liquidity instruments if starter watchlists are included. Current watchlist rows display selected timeframes using the design system's supported v1 timeframe set: 1-minute, 5-minute, 15-minute, 1-hour, 4-hour, Daily, Weekly.

### Loading

Current watchlist loads as skeleton rows. Search results show a compact loading state only after the user types. The Save button is disabled until saved data and pending changes are known.

### Empty

If there are no watched assets, the Current watchlist panel shows the Empty Watchlist State with `Add forex, crypto, or stock instruments to start receiving signal evaluations.` The primary action focuses the search field. If starter lists are implemented, show a secondary `Add starter watchlist` action.

### Error

If asset search fails, show an inline error in the search results area with `Retry search`. If saving fails, keep unsaved changes intact and show an error toast plus inline save message. If an asset is unsupported, show the unsupported message in the result area and do not add it to the watchlist.

### Success

Saving shows a toast: `Watchlist saved. Signal evaluation will update on the next polling cycle.` The unsaved changes bar disappears. Dashboard and alerts update based on the new watchlist after polling resumes.

## Responsive Behavior

### Mobile (`< 768px`)

Layout becomes one column. Search appears first, followed by current watchlist. Category filters become a horizontal segmented control. Timeframes wrap into compact chips or checkboxes. The unsaved changes bar sticks to the bottom above the mobile nav. Long asset names must truncate with accessible full labels.

### Tablet (`768px-1199px`)

Use a stacked layout or two columns depending on available width. Current watchlist should remain easy to scan, with category groups collapsed only if the list is long.

### Desktop (`>= 1200px`)

Two-column layout is default. Search/discovery column is about 40% width; current watchlist is about 60%. The unsaved changes bar spans the content area, not the full viewport behind the left nav.

## SEO

- **Title tag**: `Watchlist Settings | Apex Signals`
- **Meta description**: N/A - authenticated screen
- **Canonical URL**: N/A - authenticated screen
- **Structured data**: None
- **Internal links**: Dashboard, Alert Preferences, Signal Detail only indirectly through dashboard updates.

## Accessibility

- **Tab order**: Skip link, app navigation, global search, asset search field, category filters, search results Add buttons, current watchlist rows, timeframe controls, Remove buttons, Discard, Save watchlist.
- **ARIA landmarks**: `banner`, `navigation`, `main`; labeled regions for Find instruments and Current watchlist.
- **Screen reader**: Search results announce result count. Unsupported assets announce the reason they cannot be added. Timeframe controls expose selected/unselected state and asset context, e.g. `EUR/USD, 15-minute timeframe, selected.`
- **Keyboard shortcuts**: `/` should focus global search only when focus is not inside the asset search field. `Esc` clears active search suggestions or closes any filter sheet.

## References

- Design system: `thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md`
- PRD workflow: Workflow 2: Customize Watchlist
