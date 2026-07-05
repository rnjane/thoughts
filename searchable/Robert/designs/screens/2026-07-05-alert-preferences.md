---
title: "Alert Preferences"
date: 2026-07-05
author: [Robert]
status: draft
type: screen-design
tags: [screen-design, ui, ux, alerts, settings]
design_system: "thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md"
prd: "thoughts/Robert/prds/2026-07-05-apex-signals.md"
prd_workflow: "Requirement 9: Alert Preferences; Workflow 3: Receive and Review In-App Alert"
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# Alert Preferences

## Purpose

The user chooses which in-app alert categories Apex Signals should show: new actionable signals, material confidence changes, stop-loss hits, take-profit hits, and signal expiry. This maps to PRD Requirement 9 and supports Workflow 3 by controlling which events become visible alerts.

## URL and Route

- **Path**: `/settings/alerts`
- **Route parameters**: None
- **Authentication**: Authenticated

## Layout

Uses the standard App Shell. This screen is intentionally narrow and settings-focused: a page header, one grouped Alert Preferences Control, save/discard behavior, and a short explanation of how disabled categories behave.

The design keeps preferences separate from the Alerts Center. This makes it clear that these are persistent product settings, not temporary inbox filters.

## Wireframe

```text
+--------------------------------------------------------------------------------+
| Left Nav          | Top Utility: Search        Fresh 12s ago   Refresh  Alerts |
+-------------------+------------------------------------------------------------+
|                   |                                                            |
|                   | H1: Alert Preferences                                      |
|                   | Body: Choose which in-app signal events you want to see    |
|                   |                                                            |
|                   | +--------------------------------------------------------+ |
|                   | | H2: Alert categories                                  | |
|                   | |                                                        | |
|                   | | [On ] New actionable signals                          | |
|                   | |      Buy/Sell setups promoted by the signal engine     | |
|                   | |                                                        | |
|                   | | [On ] Material confidence changes                     | |
|                   | |      Meaningful confidence movement on watched assets  | |
|                   | |                                                        | |
|                   | | [On ] Stop-loss hits                                  | |
|                   | |      Alerts when price reaches the signal stop loss    | |
|                   | |                                                        | |
|                   | | [On ] Take-profit hits                                | |
|                   | |      Alerts when TP1, TP2, or TP3 is reached           | |
|                   | |                                                        | |
|                   | | [On ] Expired signals                                 | |
|                   | |      Signals invalidated, stale, or contradicted       | |
|                   | +--------------------------------------------------------+ |
|                   |                                                            |
|                   | Disabled categories do not create visible in-app alerts.  |
|                   |                                                            |
|                   | [Discard]                              [Save preferences] |
+--------------------------------------------------------------------------------+
```

## Content Hierarchy

| Element | Level | Content | Notes |
|---------|-------|---------|-------|
| H1 | 1 | Alert Preferences | One per page |
| Body | - | Choose which in-app signal events you want to see | Short orientation copy |
| H2 | 2 | Alert categories | Group heading |
| Body | - | Disabled categories do not create visible in-app alerts. | Important behavior note |
| CTA | - | Save preferences | Persists changed settings |
| CTA | - | Discard | Reverts unsaved changes |
| CTA | - | Back to Alerts | Optional navigation link |

## Components Used

| Component | Variant | Purpose |
|-----------|---------|---------|
| App Shell | Standard authenticated shell | Workspace layout |
| Alert Preferences Control | Toggle list | Enables/disables alert categories |
| Toggle | On/off | Represents each alert category |
| Toast Notification | Success/error | Confirms saved or failed preferences update |
| Error Banner | Inline | Shows failed load or save errors |

## Interaction States

### Default (Loaded)

The five alert categories are shown as toggles with concise descriptions. Current saved preferences are reflected in the toggle states. For first-time users, all categories default to enabled. The Save button is disabled until the user changes a setting.

### Loading

The preference group shows skeleton toggle rows. Save and Discard are disabled until current preferences load.

### Empty

N/A - this screen always has the same five categories. If preferences have never been saved, default to all enabled for v1.

### Error

If preferences fail to load, show an inline error banner with `Retry`. If saving fails, keep the changed toggle states visible, show `Could not save alert preferences`, and keep Save available.

### Success

Saving shows `Alert preferences saved.` Disabled categories immediately stop creating visible in-app alerts going forward. Existing alerts remain in the Alerts Center.

## Responsive Behavior

### Mobile (`< 768px`)

The screen becomes a single-column settings list. Toggles align to the right of each category row where possible; descriptions sit below labels. Save/discard actions stick to the bottom above mobile navigation if there are unsaved changes.

### Tablet (`768px-1199px`)

Use the same single-column settings layout with a comfortable max width. Keep descriptions visible; do not hide them behind tooltips.

### Desktop (`>= 1200px`)

Center the preferences content in the main workspace with a max width around `720px`. Avoid stretching toggle rows across the full app width.

## SEO

- **Title tag**: `Alert Preferences | Apex Signals`
- **Meta description**: N/A - authenticated screen
- **Canonical URL**: N/A - authenticated screen
- **Structured data**: None
- **Internal links**: Alerts Center, Dashboard, Watchlist Settings.

## Accessibility

- **Tab order**: Skip link, app navigation, global search, alert category toggles in visual order, Discard, Save preferences.
- **ARIA landmarks**: `banner`, `navigation`, `main`; alert categories grouped in a labeled `fieldset` or equivalent region.
- **Screen reader**: Each toggle must include the category and its current state, e.g. `Take-profit hits, enabled.` The disabled-category behavior note should be associated with the group as helper text.
- **Keyboard shortcuts**: Standard toggle keyboard behavior using Space. `Esc` can discard focus from any open confirmation or error popover if present.

## References

- Design system: `thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md`
- PRD workflow: Requirement 9: Alert Preferences; Workflow 3: Receive and Review In-App Alert
