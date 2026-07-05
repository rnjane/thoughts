---
title: "Apex Signals Design System"
date: 2026-07-05
author: [Robert]
status: draft
type: design_system
tags: [design-system, apex-signals, trading-signals, market-intelligence]
prd: thoughts/Robert/prds/2026-07-05-apex-signals.md
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# Apex Signals Design System

## Purpose

This design system defines the product language, interface foundations, and reusable patterns for Apex Signals v1. It translates the PRD into a focused trading interface where retail traders can scan watched markets, judge signal quality, inspect risk, and respond to in-app alerts without feeling pushed toward unsupported brokerage execution.

The system should feel precise, calm, and decision-oriented. Apex Signals is not a social trading app, a brokerage, or a general charting playground. It is a compact market-intelligence workspace for identifying selective, high-confluence setups.

## Product Principles

### Signal First

The interface should make the current recommendation state the first thing a trader can understand: Buy, Sell, Hold, or Expired. Supporting information should clarify confidence, freshness, price, and risk without burying the recommendation.

### Calm Under Pressure

Trading products can create emotional urgency. Apex Signals should use restrained color, clear hierarchy, and explicit freshness states so the user can make a sober decision rather than react impulsively.

### Explain the Why

Every actionable signal needs a visible rationale that connects the recommendation to indicators, timeframes, confluence, and conflicts. The design should make AI judgment auditable instead of mysterious.

### Risk Before Action

Because v1 gives actionable guidance without execution, risk context must be present wherever users review a Buy or Sell setup. Entry, stop loss, take-profit levels, risk/reward, timestamps, and freshness should appear together.

### Selectivity Over Noise

The product should visually prioritize high-confluence actionable signals and prevent Hold, delayed, or expired states from competing for attention. Alerts should be useful, categorized, and easy to dismiss or follow.

## Visual Foundations

### Color Roles

Use color semantically and consistently. Avoid making the whole product red/green; trading state colors should be clear accents inside a neutral, data-dense interface.

| Role | Suggested Color | Usage |
|---|---:|---|
| Canvas | `#F7F8FA` | App background |
| Surface | `#FFFFFF` | Tables, panels, drawers, dialogs |
| Surface Muted | `#EEF1F4` | Toolbar bands, empty states, disabled rows |
| Text Primary | `#161A1D` | Main labels and values |
| Text Secondary | `#5E6974` | Metadata, timestamps, helper text |
| Border | `#D8DEE5` | Dividers, row borders, input borders |
| Buy | `#0A8F5A` | Buy signal state, positive price path |
| Sell | `#C24135` | Sell signal state, negative price path |
| Hold | `#667085` | Neutral signal state |
| Expired | `#8A5A00` | Expired signal state and stale warnings |
| Delayed | `#B54708` | Polling delay or stale data |
| Info | `#2563EB` | Links, selected filters, informational alerts |

Color must never be the only signal-state indicator. Pair it with text labels, icons, or badges.

### Typography

Use a system sans-serif stack for speed and clarity: `Inter`, `SF Pro`, `Segoe UI`, `Roboto`, `Helvetica Neue`, `Arial`, sans-serif.

| Token | Size | Weight | Usage |
|---|---:|---:|---|
| Display | 32 | 700 | Rare page-level headings only |
| Heading 1 | 24 | 700 | Main workspace title |
| Heading 2 | 18 | 650 | Panel titles and detail sections |
| Body | 14 | 400 | Tables, rationale, settings |
| Body Strong | 14 | 650 | Key labels and values |
| Caption | 12 | 500 | Timestamps, badges, secondary metadata |
| Numeric | 14 | 600 | Prices, confidence, trade levels |

Numeric values should use tabular numerals when available.

### Spacing

Use an 8px spacing scale: `4`, `8`, `12`, `16`, `24`, `32`, `40`.

Trading screens should be compact and scannable. Prefer organized rows, columns, and side panels over oversized marketing-style sections.

### Shape, Borders, and Elevation

- Default radius: `6px`.
- Compact controls: `4px`.
- Modals and large panels: `8px`.
- Use subtle borders before shadows.
- Reserve stronger elevation for alerts menus, dialogs, and focused detail drawers.

## Layout System

### App Shell

The primary workspace uses:

- Left navigation for Dashboard, Signals, Alerts, Watchlist, and Settings.
- Top utility bar with global search, refresh status, and alert entry point.
- Main content area optimized for tables and detail inspection.
- Optional right-side detail drawer for selected signals on desktop.

Mobile should collapse navigation into a bottom tab bar or menu, with signal detail opening as a full-screen view.

### Dashboard Layout

The dashboard should support quick scanning:

- Header row: page title, last global refresh, manual refresh control, alert indicator.
- Filter bar: asset category, signal state, freshness, timeframe, confidence threshold.
- Signal table or compact list: one row per watched asset/timeframe evaluation.
- Detail drawer: opens from a selected actionable signal.

The dashboard should not hide delayed or expired states; it should keep the last known signal visible while clearly marking freshness.

### Detail Layout

Signal detail should group information in this order:

1. Signal summary: asset, timeframe, Buy/Sell/Hold/Expired, confidence, freshness.
2. Trade setup: entry, stop loss, TP1, TP2, TP3, risk/reward.
3. Rationale: supporting factors, conflicting factors, timeframe alignment.
4. Lifecycle and history: active, changed, Hold, expired, TP hit, SL hit.
5. Risk boundary: no brokerage execution in v1, recommendation timestamp, data freshness.

## Core Components

### Signal State Badge

Displays `Buy`, `Sell`, `Hold`, or `Expired`.

Required behavior:

- Buy uses Buy color, upward/trend icon, and text label.
- Sell uses Sell color, downward/trend icon, and text label.
- Hold uses neutral treatment.
- Expired uses warning treatment and remains visible until superseded or dismissed according to product rules.

### Confidence Meter

Shows confidence as a percentage and a compact visual indicator.

States:

- High: `80-100`
- Medium: `60-79`
- Low: below `60`

Actionable Buy/Sell signals should visually stand out only when confidence and confluence are high enough for promotion by the signal engine.

### Freshness Indicator

Shows whether market data is fresh, delayed, or expired.

Required fields:

- Last successful refresh time.
- Age of data.
- Freshness state label.

Suggested thresholds should be product-configurable, but v1 UI must clearly support a 15-second polling cadence.

### Asset-Timeframe Row

A reusable row for dashboard and watchlist views.

Required fields:

- Asset symbol and market category.
- Selected timeframe.
- Current price.
- Signal state.
- Confidence.
- Freshness.
- Last updated timestamp.

Interactions:

- Select row to open detail.
- Filter and sort by state, confidence, freshness, category, and timeframe.

### Trade Setup Panel

Displays the practical trade levels for actionable Buy/Sell signals.

Required fields:

- Entry.
- Stop loss.
- TP1, TP2, TP3.
- Risk/reward.
- Confidence.
- Signal timestamp.

This component must not include an order button, broker link, or one-click execution affordance.

### Rationale Panel

Explains the recommendation in retail-trader language.

Required sections:

- Primary thesis.
- Supporting indicators.
- Supporting timeframes.
- Conflicting or weakening factors.
- Why the setup is Buy, Sell, Hold, or Expired.

Use short paragraphs or bullet groups. Avoid vague AI language such as "the model thinks" without evidence.

### Indicator Confluence Summary

Summarizes technical factors used by the engine.

Supported categories:

- Moving averages.
- RSI.
- MACD.
- Bollinger Bands.
- Volatility.
- Momentum.
- Trend strength.
- Support/resistance.
- Price action patterns.

Each item can show aligned, conflicting, neutral, or unavailable.

### Alert Item

Represents an in-app alert.

Alert categories:

- New actionable signal.
- Material confidence change.
- Stop-loss hit.
- Take-profit hit.
- Signal expired.

Required fields:

- Asset and timeframe.
- Alert category.
- Signal state.
- Timestamp.
- Short reason.
- Read/unread state.

Primary interaction opens the relevant signal detail view.

### Alert Preferences Control

Lets users enable or disable alert categories.

Controls:

- Toggle for new signals.
- Toggle for confidence changes.
- Toggle for stop-loss hits.
- Toggle for take-profit hits.
- Toggle for expired signals.

Disabled alert categories must not create visible in-app alerts.

### Watchlist Asset Picker

Supports adding and removing Finnhub-supported forex, crypto, and stock instruments.

Required behavior:

- Search by symbol or name.
- Show market category.
- Show unsupported/unavailable message when an asset cannot be added.
- Support selected timeframes per asset.
- Persist saved changes across sessions.

### Timeframe Selector

Allows one or more supported timeframes per asset.

Supported v1 timeframes:

- 1-minute.
- 5-minute.
- 15-minute.
- 1-hour.
- 4-hour.
- Daily.
- Weekly.

### Empty Watchlist State

Shown when no assets are being watched.

Required action:

- Prompt the user to add forex, crypto, or stock instruments.
- Provide starter watchlist entry if the product chooses to implement default starter watchlists.

### Polling Failure State

Shown when market data refresh fails.

Required behavior:

- Preserve the last known signal.
- Mark freshness as delayed.
- Prevent the stale state from appearing as a new actionable alert.
- Provide retry or refresh affordance.

## Data States

### Signal Lifecycle

| State | Meaning | UI Treatment |
|---|---|---|
| Active | Current actionable Buy or Sell signal | Prominent badge, full trade setup visible |
| Changed | Signal changed materially since prior evaluation | Highlight changed fields and alert if enabled |
| Hold | Confluence is insufficient or conflicting | Neutral badge, rationale emphasizes conflict or caution |
| Expired | Signal is stale, invalidated, contradicted, or no longer qualifies | Warning badge, last known setup visible with expired label |

### Freshness States

| State | Meaning | UI Treatment |
|---|---|---|
| Fresh | Data refreshed on expected cadence | Normal display with last updated timestamp |
| Delayed | Polling failed or data is older than expected | Delayed label, keep last known data visible |
| Expired | Data or signal is too stale for active use | Expired label, remove active styling |

## Interaction Patterns

### Scanning

Users should be able to identify actionable setups in under 30 seconds. Prioritize:

- Sorting by confidence and freshness.
- Filtering to Buy/Sell only.
- Category filters for forex, crypto, and stocks.
- Clear row-level state labels.

### Reviewing

Opening a signal should preserve context. On desktop, use a detail drawer so the user can move between signals without leaving the dashboard. On mobile, use a full-screen detail page with a clear back action.

### Alert Following

Clicking an alert should open the relevant signal detail and mark the alert as read. The detail view should show the exact lifecycle event that generated the alert.

### Settings

Watchlist settings and alert preferences should be separate but reachable from the dashboard. Saving watchlist changes should make it clear when evaluation will begin on the next polling cycle.

## Accessibility

- Maintain at least WCAG AA contrast for text and controls.
- Do not rely on red/green alone for Buy/Sell.
- Provide visible focus states for keyboard users.
- Ensure tables have accessible row labels and sortable column names.
- Use precise timestamps alongside relative freshness labels.
- Keep alert and signal-state changes screen-reader announceable.

## Content Guidelines

### Voice

Use concise, direct language. The product should sound like a disciplined analyst: clear, specific, and careful with uncertainty.

### Recommendation Labels

Use:

- `Buy`
- `Sell`
- `Hold`
- `Expired`

Avoid:

- `Guaranteed`
- `Risk-free`
- `Auto-trade`
- `Execute now`
- `Profit locked`

### Risk Boundary Copy

Signal detail screens should include concise boundary language near the trade setup:

`Apex Signals provides market intelligence and trade setup guidance. It does not place trades or connect to brokerage accounts in v1.`

## Requirement Traceability

| PRD Requirement | Design System Coverage |
|---|---|
| Personalized Market Dashboard | App shell, dashboard layout, asset-timeframe row, signal state badge, confidence meter, freshness indicator |
| Watchlist and Timeframe Customization | Watchlist asset picker, timeframe selector, settings interaction pattern |
| Near-Real-Time Polling | Freshness indicator, freshness states, polling failure state |
| Technical Analysis Engine | Indicator confluence summary, rationale panel |
| Selective AI Signal Generation | Signal state badge, confidence meter, rationale panel, selectivity principle |
| Trade Setup Details | Signal detail layout, trade setup panel, risk boundary copy |
| Signal Lifecycle States | Signal lifecycle states, alert item, signal state badge |
| In-App Alerts | Alert item, alert following interaction pattern |
| Alert Preferences | Alert preferences control |
| Risk Context and Non-Execution Boundary | Risk before action principle, trade setup panel, risk boundary copy |
| Signal Rationale and Auditability | Explain the why principle, rationale panel, indicator confluence summary |

## Open Design Questions

- Should starter watchlists be included in the first screen for empty-state onboarding, or deferred as a Could Have?
- What exact confidence threshold promotes a setup from Hold to actionable Buy/Sell?
- What time age defines delayed versus expired beyond the 15-second polling target?
- Should signal history be visible in the v1 detail view or placed behind a secondary tab?
