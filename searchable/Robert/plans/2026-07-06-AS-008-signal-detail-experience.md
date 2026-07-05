# AS-008 Signal Detail Experience Implementation Plan

## Overview

Implement the full `/signals/:signalId` analyst-brief view using the AS-006 signal-detail contract and AS-007 dashboard signal composition. The screen should explain state, confidence, freshness, price, trade setup, rationale, confluence, lifecycle, and the v1 non-execution boundary.

## Current State Analysis

The current signal detail route is an AS-003 placeholder that shows freshness scaffolding and ignores the requested `signalId` when selecting data. AS-006 provides trade setup and detail payloads, and AS-007 can compose watched market rows into signal rows with detail data.

## Desired End State

Opening `/signals/:signalId` resolves the matching watched signal and renders the required detail sections in order: summary, trade setup, confidence/freshness, rationale, indicator confluence, lifecycle, and risk boundary. Hold and Expired signals stay visible with muted or last-known setup treatment. Missing signals show a clear unavailable state with a back action.

### Key Discoveries

- Next route params may arrive URL-encoded, so the detail component must decode `signalId` before matching AS-007 row ids.
- The dashboard mobile flow currently depends on the detail route showing the selected route context.
- AS-008 should not add alert list implementation or execution controls.

## What We're NOT Doing

- Alert center/list implementation.
- New signal generation logic.
- Broker/order/execution controls.
- Full historical performance reporting.

## Implementation Approach

Refactor `SignalDetailFoundation` into the real detail experience. It will use polling rows, build dashboard signal rows, find the requested signal by decoded id, render delayed warnings and unavailable states, and display the AS-006 detail payload in accessible labeled sections.

## Phase 1: Full Signal Detail View

### Overview

Replace the placeholder with the real route content and add tests for states and accessibility-friendly section labels.

### Changes Required

#### 1. Signal Detail Component

**Files**: `src/components/signals/signal-detail-foundation.tsx`

**Changes**: Resolve matching signal detail data, render summary, trade setup, confidence/freshness, rationale, confluence, lifecycle, risk boundary, delayed warning, and unavailable state.

#### 2. Tests

**Files**: `src/components/signals/signal-detail-foundation.test.tsx`, `tests/as-008.spec.ts`

**Changes**: Cover active Buy/Sell detail rendering, Hold, Expired last-known setup, delayed state, unavailable signal, route navigation from dashboard, and absence of execution controls.

### Success Criteria

#### Automated Verification

- [x] Type checking passes: `npm run typecheck`
- [x] Linting passes: `npm run lint`
- [x] Unit tests pass: `npm run test`
- [x] Playwright tests pass: `npm run test:e2e`
- [x] Production build passes: `npm run build`

#### Manual Verification

- [x] Confirm signal detail shows summary, trade setup, confidence/freshness, rationale, confluence, lifecycle, and risk boundary in the required order.
- [x] Confirm Hold, Expired, delayed, and unavailable states are clear and non-actionable.
- [x] Confirm no execution-oriented controls are present.

**Implementation Note**: After automated verification passes, pause for manual confirmation before proceeding to AS-009.
