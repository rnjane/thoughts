# AS-007 Market Dashboard Experience Implementation Plan

## Overview

Implement the first full dashboard scanning experience on `/dashboard`: watched asset/timeframe rows with signal state, confidence, price, freshness, last updated time, filters, default sorting, and a desktop signal detail drawer.

## Current State Analysis

The dashboard currently displays market-data freshness rows from AS-003. AS-005 and AS-006 now provide deterministic signal recommendations and signal-detail trade setup data, but the dashboard does not yet compose those layers into scan-ready rows or expose filtering/selection behavior.

## Desired End State

The dashboard shows every watched asset/timeframe combination with Buy, Sell, Hold, or Expired state, confidence, price, freshness, and updated timestamp. Users can filter by category, signal state, freshness, timeframe, and confidence threshold. Actionable Buy/Sell rows sort ahead of Hold/Expired rows by confidence and freshness. Selecting a row opens a desktop detail drawer or navigates to the full signal route on mobile.

### Key Discoveries

- AS-007 should implement the dashboard and drawer preview, while AS-008 owns the full signal detail page layout.
- Existing AS-003 E2E tests depend on the dashboard table and freshness text, so the new dashboard must preserve those user-observable behaviors.
- Signal/detail data can be generated deterministically from current market rows until real candle-backed evaluation is connected.

## What We're NOT Doing

- Watchlist editing.
- Full Signal Detail route redesign.
- Alert generation.
- Brokerage connection, order placement, one-click execution, or broker-link affordances.
- AS-011-level empty/error polish beyond basic loading, empty, delayed, and success states.

## Implementation Approach

Add a dashboard signal mapper that turns `MarketDataRow` values into deterministic signal recommendations and AS-006 detail payloads. Update `MarketDashboard` to render signal rows, filters, sorting, desktop drawer selection, and mobile navigation. Add component tests for row states, filters/sorting, and selection behavior, plus an AS-007 E2E test for opening a dashboard signal.

## Phase 1: Dashboard Signal Data and UI

### Overview

Compose market data, signals, and trade setup details into a dense dashboard table with filters and drawer preview.

### Changes Required

#### 1. Dashboard Signal Mapper

**Files**: `src/lib/dashboard-signals.ts`

**Changes**: Build deterministic dashboard signal rows from market data rows, including recommendation state, confidence, signal detail payload, confluence, lifecycle, freshness, and default sorting.

#### 2. Market Dashboard UI

**Files**: `src/components/dashboard/market-dashboard.tsx`

**Changes**: Render filters for category/state/freshness/timeframe/confidence, display signal state and confidence columns, preserve delayed/empty states, sort actionable rows by confidence/freshness, and add desktop detail drawer with trade setup/rationale preview.

#### 3. Tests

**Files**: `src/components/dashboard/market-dashboard.test.tsx`, `tests/as-007.spec.ts`

**Changes**: Cover Buy/Sell/Hold/Expired row rendering, Fresh/Delayed/Expired freshness, filters, sorting, desktop drawer selection, and dashboard-to-detail navigation.

### Success Criteria

#### Automated Verification

- [x] Type checking passes: `npm run typecheck`
- [x] Linting passes: `npm run lint`
- [x] Unit tests pass: `npm run test`
- [x] Playwright tests pass: `npm run test:e2e`
- [x] Production build passes: `npm run build`

#### Manual Verification

- [x] Confirm dashboard rows expose symbol, category, timeframe, state, confidence, price, freshness, and updated timestamp.
- [x] Confirm filters and default sorting make actionable fresh Buy/Sell setups easy to scan.
- [x] Confirm selecting a row opens the desktop drawer or navigates to `/signals/:signalId` on mobile.

**Implementation Note**: After automated verification passes, pause for manual confirmation before proceeding to AS-008.
