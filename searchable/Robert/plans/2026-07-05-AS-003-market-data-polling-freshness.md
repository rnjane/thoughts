# AS-003 Market Data Polling and Freshness Implementation Plan

## Overview

Implement near-real-time market-data polling and freshness states for watched asset/timeframe combinations using a provider abstraction, deterministic mock provider by default, and an env-ready Finnhub adapter stub.

## Current State Analysis

AS-001 established the app shell, routes, design tokens, and test harness. AS-002 added the supported instrument catalog, watchlist persistence, and `/watchlist` customization UI. `/dashboard` and `/signals/:signalId` still use static placeholder content and do not consume saved watchlist data or market-data freshness.

## Desired End State

Dashboard and signal detail consumers can read watched market rows, latest successful refresh timestamps, last known market prices, and freshness states. The system polls every 15 seconds during normal operation, supports manual retry, preserves last known data on polling failure, marks delayed/expired states using configurable thresholds, and does not create alerts from stale data.

### Key Discoveries

- AS-003 requires a 15-second polling cadence, retry behavior, and Fresh/Delayed/Expired modeling.
- No backend or Finnhub key exists yet, so live API use must be abstracted.
- The approved provider strategy is deterministic mock provider by default plus env-ready Finnhub adapter stub.
- AS-011 will polish every edge state later, but AS-003 must implement the core delayed-data banner and row freshness behavior.

## What We're NOT Doing

- Technical indicator calculations.
- Signal recommendation generation.
- Alert generation.
- Full AS-011 delayed/empty-state polish.
- Real Finnhub production rollout without API key/config.

## Implementation Approach

Create pure market-data domain helpers in `src/lib/market-data.ts`, expose a Next route handler at `src/app/api/market-data/route.ts`, and add client hooks/components that poll saved watchlist rows on a 15-second interval. The mock provider returns deterministic prices and supports success, partial failure, and complete failure modes for tests. The Finnhub adapter is present but selected only through server env configuration.

## Phase 1: Provider, Polling, Freshness, and UI Consumers

### Overview

Implement the market-data provider abstraction, polling hook, dashboard freshness table, signal detail freshness panel, and tests.

### Changes Required

#### 1. Market Data Domain

**Files**: `src/lib/market-data.ts`, `src/lib/market-data.test.ts`

**Changes**: Add watched market request/response types, polling cadence constant, freshness thresholds, freshness classifier, stale-alert suppression helper, deterministic mock provider, Finnhub adapter stub, and provider selection.

#### 2. API Route

**Files**: `src/app/api/market-data/route.ts`

**Changes**: Add a server route that accepts watched market requests, invokes the selected provider, and returns market data or failure responses while preserving provider abstraction.

#### 3. Polling Hook

**Files**: `src/hooks/use-market-data-polling.ts`

**Changes**: Load saved watchlist items, expand each selected timeframe into watched market requests, poll every 15 seconds, expose loading/refreshing/error/success state, preserve last successful rows on failure, and support manual retry.

#### 4. Dashboard and Signal Detail Consumers

**Files**: `src/components/dashboard/market-dashboard.tsx`, `src/components/signals/signal-detail-foundation.tsx`, `src/app/dashboard/page.tsx`, `src/app/signals/[signalId]/page.tsx`

**Changes**: Render market rows with current price, last successful refresh, freshness state, retry button, delayed-data banner, and signal-detail freshness summary.

#### 5. Verification

**Files**: `src/**/*.test.ts`, `src/**/*.test.tsx`, `tests/as-003.spec.ts`

**Changes**: Add unit tests for freshness transitions, retry behavior, provider modes, stale-alert suppression, API behavior, hook/component integration, and E2E checks for normal polling and delayed state after simulated failure.

### Success Criteria

#### Automated Verification

- [x] Type checking passes: `npm run typecheck`
- [x] Linting passes: `npm run lint`
- [x] Unit tests pass: `npm run test`
- [x] Playwright tests pass: `npm run test:e2e`
- [x] Production build passes: `npm run build`

#### Manual Verification

- [x] Save at least one watched asset/timeframe, open `/dashboard`, and confirm market rows show prices and Fresh state.
- [x] Trigger mock failure mode and confirm dashboard preserves last known rows with Delayed state.
- [x] Use Retry after failure mode is cleared and confirm freshness returns to Fresh.
- [x] Open `/signals/demo-signal` and confirm it shows market-data freshness context.

**Implementation Note**: After automated verification passes, pause for manual confirmation before proceeding to AS-004.
