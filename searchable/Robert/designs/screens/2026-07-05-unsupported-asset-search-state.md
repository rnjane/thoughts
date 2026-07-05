---
title: "Unsupported Asset Search State"
date: 2026-07-05
author: [Robert]
status: draft
type: screen-design
tags: [screen-design, ui, ux, watchlist, unsupported-asset, error-state]
design_system: "thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md"
prd: "thoughts/Robert/prds/2026-07-05-apex-signals.md"
prd_workflow: "Error / Edge Case Scenarios: Unsupported Asset; Workflow 2: Customize Watchlist"
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# Unsupported Asset Search State

## Purpose

The user searches for an instrument that Apex Signals cannot add because it is unsupported, unavailable through Finnhub for this product, or outside the v1 market scope. The state should explain the issue clearly, prevent invalid watchlist additions, and help the user continue searching. This maps to the Unsupported Asset edge case in Workflow 2.

## URL and Route

- **Path**: `/watchlist`
- **Route parameters**: None
- **Authentication**: Authenticated

## Layout

This is a state inside Watchlist Settings, specifically in the Watchlist Asset Picker search result area. It should not block the rest of the page. The current watchlist remains visible, and the user can revise the search, switch category filters, or add a different supported result.

For exact matches that are unsupported, show the queried symbol/name, reason, and a clear `not added` status. For no results, show a simpler no-match message. Avoid vague wording that could imply temporary product failure when the instrument is actually out of scope.

## Wireframe

```text
+--------------------------------------------------------------------------------+
| Left Nav          | Top Utility: Search        Fresh 12s ago   Refresh  Alerts |
+-------------------+------------------------------------------------------------+
|                   |                                                            |
|                   | H1: Watchlist Settings                                     |
|                   |                                                            |
|                   | +------------------------------+ +-----------------------+ |
|                   | | H2: Find instruments         | | H2: Current watchlist | |
|                   | | Search: "TSLAW"              | | Forex                 | |
|                   | | Filters: Forex Crypto Stocks | | EUR/USD [1m 5m 15m]  | |
|                   | |                              | | Crypto                | |
|                   | | +--------------------------+ | | BTC/USD [15m 1h]     | |
|                   | | | Unsupported instrument   | | |                       | |
|                   | | | TSLAW is not available   | | | Stocks                | |
|                   | | | for Apex Signals v1.     | | | AAPL [1d 1w]         | |
|                   | | | Search Finnhub-supported | | |                       | |
|                   | | | forex, crypto, or stocks.| | |                       | |
|                   | | +--------------------------+ | |                       | |
|                   | +------------------------------+ +-----------------------+ |
+--------------------------------------------------------------------------------+
```

## Content Hierarchy

| Element | Level | Content | Notes |
|---------|-------|---------|-------|
| H1 | 1 | Watchlist Settings | Existing page title |
| H2 | 2 | Find instruments | Existing search section |
| H3 | 3 | Unsupported instrument | State heading in result area |
| Body | - | `[Query] is not available for Apex Signals v1.` | Exact unsupported match |
| Body | - | Search Finnhub-supported forex, crypto, or stock instruments. | Recovery guidance |
| CTA | - | Clear search | Optional helper action |
| CTA | - | View current watchlist | Optional mobile jump link |

## Components Used

| Component | Variant | Purpose |
|-----------|---------|---------|
| Watchlist Asset Picker | Unsupported result state | Shows unsupported or unavailable search result |
| Filter Bar | Category filters | Lets user adjust market category |
| Asset-Timeframe Row | Current watchlist | Remains visible and unchanged |
| Empty State | Search no-result state | Used when there is no exact unsupported result |
| Toast Notification | Not used | Avoid noisy failure toast for normal search misses |

## Interaction States

### Default (Loaded)

Search result area shows `Unsupported instrument` with the queried symbol/name and reason. No Add button is shown for the unsupported instrument. Existing watchlist is unaffected.

### Loading

After the user types, the search result area shows a small loading row or spinner. Do not clear current watchlist content.

### Empty

If no matching instrument exists, show `No supported instruments found` and suggest checking spelling or changing filters. This is distinct from an exact unsupported result.

### Error

If search service fails, show `Could not search instruments` with `Retry search`. Do not use the unsupported state for service errors.

### Success

When the user searches for a supported asset, show normal result rows with `Add`. After adding, show the selected asset in Current watchlist with timeframe controls ready for selection.

## Responsive Behavior

### Mobile (`< 768px`)

Unsupported state appears immediately below the search input. Keep message short and avoid pushing the current watchlist too far down. If the current watchlist is below, an optional `View current watchlist` jump link can help.

### Tablet (`768px-1199px`)

State stays inside the search panel. If using stacked layout, keep category filters close to the search input.

### Desktop (`>= 1200px`)

State appears in the left discovery column while the current watchlist remains visible on the right.

## SEO

- **Title tag**: `Watchlist Settings | Apex Signals`
- **Meta description**: N/A - authenticated screen
- **Canonical URL**: N/A - authenticated screen
- **Structured data**: None
- **Internal links**: Current page only; supported result additions update Dashboard after save.

## Accessibility

- **Tab order**: Asset search field, category filters, Clear search or Retry search if present, then current watchlist controls.
- **ARIA landmarks**: Existing Watchlist Settings landmarks remain. Search results area should have a live region for result updates.
- **Screen reader**: Announce unsupported result when it appears, e.g. `TSLAW is not available for Apex Signals v1. No asset was added.` No disabled Add button should be focusable for unsupported assets.
- **Keyboard shortcuts**: `Esc` clears suggestions or closes filter sheet. Standard search input keyboard behavior.

## References

- Design system: `thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md`
- PRD workflow: Error / Edge Case Scenarios: Unsupported Asset; Workflow 2: Customize Watchlist
