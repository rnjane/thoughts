---
title: "Signal Detail"
date: 2026-07-05
author: [Robert]
status: draft
type: screen-design
tags: [screen-design, ui, ux, signal-detail, trading-signals]
design_system: "thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md"
prd: "thoughts/Robert/prds/2026-07-05-apex-signals.md"
prd_workflow: "Workflow 1: Scan Dashboard for Opportunities; Workflow 3: Receive and Review In-App Alert"
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# Signal Detail

## Purpose

The user opens a signal to decide whether the setup is worth acting on outside Apex Signals. The screen explains the recommendation, trade levels, confidence, freshness, rationale, confluence, and lifecycle status without offering brokerage execution. This maps to Workflow 1 step 5 and Workflow 3 step 5.

## URL and Route

- **Path**: `/signals/:signalId`
- **Route parameters**: `signalId`
- **Authentication**: Authenticated

## Layout

Uses the design system's Detail Layout in this order: signal summary, trade setup, rationale, indicator confluence, lifecycle/history, and risk boundary. The desktop full page uses the App Shell with a centered detail workspace. The dashboard and alerts flows can use the same content inside a right-side drawer, with the full route available via `View full signal`.

The design should feel like an analyst brief: dense, ordered, and specific. Trade levels stay near the top for actionable Buy/Sell signals. Hold and Expired signals still show rationale and lifecycle information, but active styling is removed and the trade setup is either muted or clearly labeled as last known guidance.

## Wireframe

```text
+--------------------------------------------------------------------------------+
| Left Nav          | Top Utility: Search        Fresh 12s ago   Refresh  Alerts |
+-------------------+------------------------------------------------------------+
|                   | Back to Dashboard                                          |
|                   |                                                            |
|                   | H1: EUR/USD 15m Signal                                     |
|                   | [Buy badge]  Confidence 86%  Fresh 12s ago  Active         |
|                   | Price: 1.0842  Updated: 2026-07-05 11:42:15                |
|                   |                                                            |
|                   | +-----------------------+  +-----------------------------+ |
|                   | | Trade Setup           |  | Confidence + Freshness      | |
|                   | | Entry: 1.0845         |  | Meter: 86% High             | |
|                   | | Stop loss: 1.0810     |  | Data age: 12s               | |
|                   | | TP1: 1.0880           |  | Poll cadence: 15s           | |
|                   | | TP2: 1.0915           |  | State: Fresh                | |
|                   | | TP3: 1.0960           |  +-----------------------------+ |
|                   | | Risk/reward: 1:2.7    |                                  |
|                   | +-----------------------+                                  |
|                   |                                                            |
|                   | H2: Rationale                                             |
|                   | +--------------------------------------------------------+ |
|                   | | Primary thesis, supporting indicators, conflicts       | |
|                   | +--------------------------------------------------------+ |
|                   |                                                            |
|                   | H2: Indicator Confluence                                  |
|                   | +--------------------------------------------------------+ |
|                   | | MA aligned | RSI supportive | MACD aligned | etc.      | |
|                   | +--------------------------------------------------------+ |
|                   |                                                            |
|                   | H2: Lifecycle                                             |
|                   | +--------------------------------------------------------+ |
|                   | | Active now | Changed 4m ago | Created 18m ago          | |
|                   | +--------------------------------------------------------+ |
|                   |                                                            |
|                   | Risk boundary copy                                         |
+--------------------------------------------------------------------------------+
```

## Content Hierarchy

| Element | Level | Content | Notes |
|---------|-------|---------|-------|
| H1 | 1 | `[Asset] [Timeframe] Signal` | One per page, e.g. `EUR/USD 15m Signal` |
| Body | - | Current price, updated timestamp, freshness | Summary metadata |
| H2 | 2 | Trade Setup | Entry, stop loss, TP1-TP3, risk/reward |
| H2 | 2 | Rationale | Plain-language explanation |
| H2 | 2 | Indicator Confluence | Technical factor summary |
| H2 | 2 | Lifecycle | Active, changed, Hold, expired, TP/SL events |
| Body | - | Apex Signals provides market intelligence and trade setup guidance. It does not place trades or connect to brokerage accounts in v1. | Required risk boundary copy |
| CTA | - | Back to Dashboard | Navigation |
| CTA | - | View related alert | Optional when opened from an alert |

## Components Used

| Component | Variant | Purpose |
|-----------|---------|---------|
| App Shell | Standard authenticated shell | Full-page desktop layout |
| Signal State Badge | Buy / Sell / Hold / Expired | Communicates recommendation state |
| Confidence Meter | High / Medium / Low | Shows confidence percentage and strength |
| Freshness Indicator | Fresh / Delayed / Expired | Shows data age and polling status |
| Trade Setup Panel | Full detail | Displays entry, stop loss, TP1, TP2, TP3, risk/reward |
| Rationale Panel | Full detail | Explains the signal in retail-trader language |
| Indicator Confluence Summary | Full grid/list | Shows aligned, conflicting, neutral, unavailable factors |
| Lifecycle Timeline | Compact timeline | Shows created, changed, TP hit, SL hit, expired events |
| Alert Item | Context link | Shows the alert that brought the user here, if applicable |
| Polling Failure State | Inline banner | Marks delayed data while preserving last known signal |

## Interaction States

### Default (Loaded)

The signal summary appears first with asset, timeframe, state, confidence, freshness, price, and timestamp. Buy/Sell signals show the full Trade Setup Panel. Rationale and confluence explain why the setup exists, including conflicts. Lifecycle shows the signal's current state and recent changes.

### Loading

Header area shows skeleton lines for asset/state metadata. Trade setup uses fixed-size skeleton rows so layout does not jump. Rationale and confluence panels load below as skeleton blocks. If opened from dashboard, the drawer/page should retain the selected asset label as soon as available.

### Empty

A true empty state should be rare because detail requires a `signalId`. If the signal no longer exists, show: `Signal unavailable.` Provide `Back to Dashboard` and preserve any known alert context if available. Do not substitute a different signal.

### Error

If signal detail fails to load, show an inline error panel with `Retry` and `Back to Dashboard`. If only market polling failed, keep the last known signal visible, mark freshness as `Delayed`, and show the delayed-data banner. No fresh action styling should be applied to stale recommendations.

### Success

When a signal updates while the user is viewing it, changed fields briefly highlight using the design system's changed lifecycle treatment. A polite live-region announcement says: `Signal updated: confidence changed to [x]%` or `Signal expired.` Alert-triggered navigation marks the originating alert as read.

## Responsive Behavior

### Mobile (`< 768px`)

Signal Detail becomes a full-screen route. Summary, trade setup, rationale, confluence, lifecycle, and risk boundary stack in one column. Back navigation is fixed near the top. Trade levels use a two-column compact grid where possible, collapsing to one column on narrow widths. No right-side drawer on mobile.

### Tablet (`768px-1199px`)

Content remains in the App Shell with compact/icon navigation. Trade setup and confidence/freshness can sit in two columns if width allows; rationale and confluence span full width. Lifecycle remains below the analytical sections.

### Desktop (`>= 1200px`)

Full route uses a two-column top section: Trade Setup on the left, confidence/freshness summary on the right. Rationale, confluence, lifecycle, and risk boundary sit below. When shown as a dashboard drawer, content uses the same order but becomes single-column and may show rationale as a preview with `View full signal`.

## SEO

- **Title tag**: `[Asset] [Timeframe] Signal | Apex Signals`
- **Meta description**: N/A - authenticated screen
- **Canonical URL**: N/A - authenticated screen
- **Structured data**: None
- **Internal links**: Back to Dashboard, related alert if opened from Alerts Center, Watchlist Settings for watched asset management.

## Accessibility

- **Tab order**: Back navigation, refresh control if present, alert entry, signal summary controls, trade setup links/buttons if any, rationale content, confluence items, lifecycle events, related alert link.
- **ARIA landmarks**: `banner` for top utility, `navigation` for app nav, `main` for signal detail, `region` labels for Trade Setup, Rationale, Indicator Confluence, and Lifecycle.
- **Screen reader**: Signal state, confidence, and freshness should be read as text, e.g. `Buy signal, high confidence, 86 percent, fresh, updated 12 seconds ago.` Dynamic updates use polite live regions unless the signal expires, which should be more prominent but not disruptive.
- **Keyboard shortcuts**: `Esc` closes the drawer when opened from dashboard or alerts. `/` focuses global search if implemented. Browser back returns to the prior dashboard or alerts context.

## References

- Design system: `thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md`
- PRD workflow: Workflow 1: Scan Dashboard for Opportunities; Workflow 3: Receive and Review In-App Alert
