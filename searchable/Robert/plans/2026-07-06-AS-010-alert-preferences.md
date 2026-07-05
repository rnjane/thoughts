# AS-010 Alert Preferences Implementation Plan

## Overview

Implement persistent in-app alert preferences for the five AS-009 alert categories and enforce them during alert generation. The preferences screen should be accessible, settings-focused, and clear that disabled categories stop future visible alerts while existing alerts remain visible.

## Current State Analysis

AS-009 generates and renders in-app alerts, but all categories are always visible. `/settings/alerts` still shows scaffold copy instead of real toggles and persistence.

## Desired End State

First-time users default to all alert categories enabled. Users can toggle new actionable signals, confidence changes, stop-loss hits, take-profit hits, and expired signals. Preferences persist across sessions, save/discard behavior works, save is disabled until changes exist, and alert generation filters only newly generated alerts according to saved preferences.

### Key Discoveries

- Existing alerts should remain visible even after a category is disabled.
- AS-010 should not add off-platform channels or per-asset preferences.
- AS-009 alert filters remain temporary inbox filters and should stay separate from persistent settings.

## What We're NOT Doing

- Email, SMS, push, Telegram, Discord, or off-platform alerts.
- Per-asset or per-timeframe preferences.
- Alert delivery backend.

## Implementation Approach

Create an alert preferences domain module with defaults, persistence helpers, and category checks. Update alert generation to accept preferences and filter only new candidate alerts. Replace the settings scaffold with an accessible toggle-list component and wire Alerts Center to saved preferences.

## Phase 1: Preferences Domain, UI, and Alert Enforcement

### Changes Required

#### 1. Preference Model

**Files**: `src/lib/alert-preferences.ts`, `src/lib/in-app-alerts.ts`

**Changes**: Define default preferences, storage key, parse/serialize helpers, change detection, and alert-generation preference enforcement.

#### 2. Alert Preferences UI

**Files**: `src/components/settings/alert-preferences.tsx`, `src/app/settings/alerts/page.tsx`

**Changes**: Render five accessible toggles, helper text, save/discard/loading/error/success states, and localStorage persistence.

#### 3. Tests

**Files**: `src/lib/alert-preferences.test.ts`, `src/components/settings/alert-preferences.test.tsx`, `tests/as-010.spec.ts`

**Changes**: Cover defaults, persistence, generation filtering, toggles, save/discard behavior, and E2E disabled-category alert suppression with existing alerts preserved.

### Success Criteria

#### Automated Verification

- [x] Type checking passes: `npm run typecheck`
- [x] Linting passes: `npm run lint`
- [x] Unit tests pass: `npm run test`
- [x] Playwright tests pass: `npm run test:e2e`
- [x] Production build passes: `npm run build`

#### Manual Verification

- [x] Confirm all five categories are toggleable and default enabled.
- [x] Confirm saved disabled categories suppress future generated alerts while existing alerts stay visible.
- [x] Confirm save/discard/success/error states are accessible and clear.

**Implementation Note**: After automated verification passes, pause for manual confirmation before proceeding to AS-011.
