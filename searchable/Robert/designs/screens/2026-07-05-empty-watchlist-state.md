---
title: "Empty Watchlist State"
date: 2026-07-05
author: [Robert]
status: draft
type: screen-design
tags: [screen-design, ui, ux, empty-state, watchlist]
design_system: "thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md"
prd: "thoughts/Robert/prds/2026-07-05-apex-signals.md"
prd_workflow: "Error / Edge Case Scenarios: Empty Watchlist; Workflow 2: Customize Watchlist"
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# Empty Watchlist State

## Purpose

The user has no watched assets yet, so the dashboard cannot generate signal evaluations. This state should help them start monitoring supported forex, crypto, or stock instruments without pretending there is market insight available. This maps to the Empty Watchlist edge case and supports Workflow 2.

## URL and Route

- **Path**: `/dashboard`
- **Route parameters**: None
- **Authentication**: Authenticated

## Layout

This is a dashboard state, not a separate marketing or onboarding page. It uses the standard App Shell and keeps the dashboard header, top utility bar, and navigation visible. The signal table area is replaced by a compact empty state panel using the design system's Empty Watchlist State.

The empty state should sit where signal rows would normally appear, so users understand that the dashboard is ready but lacks inputs. It should not introduce a new onboarding flow. Starter watchlists remain optional/deferred for v1.

## Wireframe

```text
+--------------------------------------------------------------------------------+
| Left Nav          | Top Utility: Search        No markets watched      Alerts  |
+-------------------+------------------------------------------------------------+
|                   |                                                            |
|                   | H1: Market Dashboard                                       |
|                   | Body: Watched markets with current AI signal states        |
|                   |                                                            |
|                   | +--------------------------------------------------------+ |
|                   | | Filters disabled until assets are added                 | |
|                   | +--------------------------------------------------------+ |
|                   |                                                            |
|                   | +--------------------------------------------------------+ |
|                   | | H2: No watched markets yet                             | |
|                   | | Add forex, crypto, or stock instruments to start       | |
|                   | | receiving signal evaluations.                          | |
|                   | |                                                        | |
|                   | | Primary CTA: Add assets                                | |
|                   | | Secondary: View supported markets                      | |
|                   | +--------------------------------------------------------+ |
+--------------------------------------------------------------------------------+
```

## Content Hierarchy

| Element | Level | Content | Notes |
|---------|-------|---------|-------|
| H1 | 1 | Market Dashboard | Same page title as dashboard |
| Body | - | Watched markets with current AI signal states | Same dashboard orientation |
| H2 | 2 | No watched markets yet | Empty table/state heading |
| Body | - | Add forex, crypto, or stock instruments to start receiving signal evaluations. | Clear reason and next step |
| CTA | - | Add assets | Links to `/watchlist` |
| CTA | - | View supported markets | Optional secondary action into watchlist search/help |

## Components Used

| Component | Variant | Purpose |
|-----------|---------|---------|
| App Shell | Standard authenticated shell | Keeps workspace context |
| Empty Watchlist State | Dashboard empty state | Explains why no signals are visible |
| Watchlist Asset Picker | Linked destination | User adds supported instruments after CTA |
| Filter Bar | Disabled state | Shows dashboard controls are unavailable until assets exist |
| Toast Notification | Not used | Avoid success messaging until an action occurs |

## Interaction States

### Default (Loaded)

Dashboard displays the empty watchlist message in place of the signal table. Filters are disabled or hidden with a clear reason. The top refresh status should not imply active polling for nonexistent assets; use `No markets watched`.

### Loading

While watchlist status is being checked, show dashboard skeleton rows briefly. Only show the empty state after the system confirms the user has no watched assets.

### Empty

This is the primary state. The page should have one strong action: `Add assets`. A secondary supported-markets link is acceptable if it leads into the Watchlist Asset Picker, not a public marketing page.

### Error

If watchlist loading fails, do not show the empty state. Show an error state instead: `Could not load watchlist` with `Retry`. This avoids accidentally implying the user has no assets.

### Success

After the user adds assets and returns to the dashboard, the empty state disappears. The dashboard may show loading rows until the next 15-second polling evaluation completes, followed by signal rows.

## Responsive Behavior

### Mobile (`< 768px`)

Empty state stacks naturally inside the dashboard. The `Add assets` CTA should be full-width or prominent enough for thumb access. Disabled filters can be hidden to reduce clutter, as long as the page still explains no assets are watched.

### Tablet (`768px-1199px`)

Empty state remains centered within the content area. If filters wrap, disabled filter controls should not dominate the state.

### Desktop (`>= 1200px`)

Empty state occupies the table region inside the full App Shell. Keep it compact; do not create a large hero.

## SEO

- **Title tag**: `Market Dashboard | Apex Signals`
- **Meta description**: N/A - authenticated screen
- **Canonical URL**: N/A - authenticated screen
- **Structured data**: None
- **Internal links**: Watchlist Settings.

## Accessibility

- **Tab order**: Skip link, app navigation, global search if enabled, alerts button, Add assets, View supported markets if present.
- **ARIA landmarks**: Same as dashboard: `banner`, `navigation`, `main`.
- **Screen reader**: The empty state heading should be announced when it replaces loading content. Disabled filters should expose why they are disabled or be removed from tab order.
- **Keyboard shortcuts**: `/` focuses global search if implemented. No empty-state-specific shortcut.

## References

- Design system: `thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md`
- PRD workflow: Error / Edge Case Scenarios: Empty Watchlist; Workflow 2: Customize Watchlist
