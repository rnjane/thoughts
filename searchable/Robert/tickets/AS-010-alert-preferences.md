---
title: "AS-010 Alert Preferences"
date: 2026-07-05
author: [Robert]
status: draft
type: ticket
ticket_id: AS-010
priority: must
epic: thoughts/Robert/tickets/2026-07-05-apex-signals-epic.md
prd: thoughts/Robert/prds/2026-07-05-apex-signals.md
requirements:
  - "Requirement 9: Alert Preferences"
design_system: thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md
screen_designs:
  - thoughts/Robert/designs/screens/2026-07-05-alert-preferences.md
  - thoughts/Robert/designs/screens/2026-07-05-alerts-center.md
depends_on:
  - AS-009
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# AS-010 Alert Preferences

## User Story

As a retail trader, I need to choose which in-app signal event categories are visible so alerts stay useful and manageable.

## Scope

- Implement persistent alert preferences for new actionable signals, material confidence changes, stop-loss hits, take-profit hits, and expired signals.
- Default all categories to enabled for first-time users.
- Implement `/settings/alerts` using the Alert Preferences screen design.
- Add save, discard, loading, error, and success states.
- Enforce preferences during alert generation so disabled categories do not create visible in-app alerts going forward.
- Keep existing alerts visible after a category is disabled.

## Out of Scope

- Off-platform notification channels.
- Temporary alert list filters.
- Per-asset alert preferences.

## Acceptance Criteria

- Users can enable or disable each of the five alert categories.
- Preferences persist across sessions.
- Disabled categories do not generate visible in-app alerts after saving.
- Existing alerts remain visible in the Alerts Center after a category is disabled.
- Save is disabled until preferences change and failure keeps unsaved changes visible.
- The preferences screen exposes accessible toggle labels and helper text explaining disabled-category behavior.

## Test Requirements

- Unit tests cover preference defaults, persistence, and alert-generation filtering.
- Component tests cover toggle states, save/discard behavior, loading, error, and success states.
- E2E tests verify disabling a category prevents newly generated alerts for that category while existing alerts remain visible.
