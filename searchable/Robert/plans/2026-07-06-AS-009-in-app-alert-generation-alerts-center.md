# AS-009 In-App Alert Generation and Alerts Center Implementation Plan

## Overview

Implement deterministic in-app alert generation and the `/alerts` inbox. Alerts should cover new actionable signals, material confidence changes, stop-loss hits, take-profit hits, and signal expiry, with read/unread state, filters, chronological ordering, and related signal review.

## Current State Analysis

The app shell has an Alerts route, but the page still renders scaffold copy. AS-005 provides signal lifecycle events, AS-006 provides trade setup data, and AS-007/AS-008 provide signal rows and detail contexts that alerts can reference.

## Desired End State

The system can generate alert records from signal rows and lifecycle events, suppress stale actionable alerts, deduplicate events, persist read state locally, and render an Alerts Center with category/unread/category filters. Selecting an alert opens a related signal preview drawer on desktop or navigates to the signal route on mobile, and only then marks the alert read.

### Key Discoveries

- AS-010 owns alert preferences, so AS-009 should not add preference toggles beyond the existing preferences link.
- Alerts must not create fresh actionable events from stale or failed polling states.
- The related signal drawer can be a compact preview; AS-008 owns the full detail route.

## What We're NOT Doing

- Email, SMS, push, Telegram, Discord, or off-platform notifications.
- Alert preference settings.
- Brokerage execution or order controls.
- Persistent backend storage.

## Implementation Approach

Create `src/lib/in-app-alerts.ts` for alert types, generation, deduplication, read-state helpers, filters, and sorting. Create an `AlertsCenter` client component that uses watched market polling plus dashboard signal rows, generates alerts, applies local read state, renders filters and inbox rows, and opens a desktop preview drawer or mobile signal route.

## Phase 1: Alert Domain and Inbox UI

### Overview

Add deterministic alert generation and a usable alerts inbox with read/unread behavior.

### Changes Required

#### 1. Alert Domain Model

**Files**: `src/lib/in-app-alerts.ts`

**Changes**: Define alert categories, alert records, generation rules for new signal, confidence change, TP hit, SL hit, expiry, stale suppression, deduplication, filtering, sorting, and read-state helpers.

#### 2. Alerts Center UI

**Files**: `src/components/alerts/alerts-center.tsx`, `src/app/alerts/page.tsx`

**Changes**: Render header, filters, unread count, chronological alert list, mark all read, selected alert drawer, mobile signal navigation, empty/filter-empty states, and alert preferences link.

#### 3. Tests

**Files**: `src/lib/in-app-alerts.test.ts`, `src/components/alerts/alerts-center.test.tsx`, `tests/as-009.spec.ts`

**Changes**: Cover all five alert categories, deduplication, read/unread transitions, stale suppression, filtering, drawer/read behavior, mark all read, and E2E alert-to-signal flow.

### Success Criteria

#### Automated Verification

- [x] Type checking passes: `npm run typecheck`
- [x] Linting passes: `npm run lint`
- [x] Unit tests pass: `npm run test`
- [x] Playwright tests pass: `npm run test:e2e`
- [x] Production build passes: `npm run build`

#### Manual Verification

- [x] Confirm Alerts Center lists newest alerts first with category, asset, timeframe, state, reason, timestamp, and read/unread state.
- [x] Confirm filters, mark-all-read, and selected alert preview work.
- [x] Confirm opening an alert marks it read only after preview/navigation succeeds and stale polling does not create new actionable alerts.

**Implementation Note**: After automated verification passes, pause for manual confirmation before proceeding to AS-010.
