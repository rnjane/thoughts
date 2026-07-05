# AS-002 Watchlist Domain and Finnhub Instrument Support Implementation Plan

## Overview

Implement watchlist customization for Finnhub-supported forex, crypto, and stock instruments using the product-scoped 15-asset universe, seven v1 timeframes, local persistence, and the Watchlist Settings UI.

## Current State Analysis

AS-001 created the Next.js authenticated shell, route placeholders, design tokens, route helpers, unit tests, and E2E setup. `/watchlist` currently renders static placeholder panels. AS-002 needs to replace that placeholder with real watchlist behavior while staying within v1 scope: no market polling, no technical indicators, and no alert preferences.

## Desired End State

Users can search supported instruments, filter by forex/crypto/stocks, add instruments, choose one or more timeframes, remove instruments, save or discard changes, and reload the page with saved watchlist data intact. Unsupported exact symbol searches, no-result searches, and search failures are distinct states.

### Key Discoveries

- Product source defines a curated universe of 15 high-liquidity assets: top 5 forex pairs, top 5 cryptocurrencies, and top 5 stocks.
- The PRD requires customization within Finnhub-supported forex, crypto, and stock instruments.
- The design system requires seven timeframes: 1-minute, 5-minute, 15-minute, 1-hour, 4-hour, Daily, Weekly.
- The screen design expects search, category filters, result rows, current watchlist groups, add/remove, timeframe controls, save/discard, and retryable search failures.

## What We're NOT Doing

- Live Finnhub API calls.
- Market data polling.
- Technical indicator calculations.
- Alert preference settings.
- Starter watchlist bulk-add behavior.
- Server-side user accounts or auth-provider persistence.

## Implementation Approach

Model the v1 Finnhub-supported universe locally in `src/lib/instruments.ts`, with stable Finnhub identifiers for future adapters. Add pure watchlist validation and persistence helpers in `src/lib/watchlist.ts`, then build a client-side Watchlist Settings component that uses localStorage as the AS-001 authenticated-session stub persistence layer.

## Phase 1: Watchlist Domain, Persistence, Search, and UI

### Overview

Replace the `/watchlist` placeholder with functional watchlist customization backed by pure domain helpers and browser persistence.

### Changes Required

#### 1. Instrument Catalog

**Files**: `src/lib/instruments.ts`, `src/lib/instruments.test.ts`

**Changes**: Define asset categories, supported instrument records, category filters, supported search, unsupported exact match handling, no-result handling, and simulated search-service failure behavior for deterministic tests.

#### 2. Watchlist Domain and Persistence

**Files**: `src/lib/watchlist.ts`, `src/lib/watchlist.test.ts`

**Changes**: Define timeframe metadata, watchlist item model, validation, add/remove/toggle timeframe helpers, serialization/deserialization, and localStorage adapter helpers.

#### 3. Watchlist Settings UI

**Files**: `src/components/watchlist/watchlist-settings.tsx`, `src/app/watchlist/page.tsx`

**Changes**: Implement search input, category segmented controls, result states, Add buttons, selected watchlist grouped by category, timeframe checkboxes/chips, Remove buttons, unsaved changes bar, Save/Discard, persisted reload behavior, and accessible live-region messaging.

#### 4. Verification

**Files**: `src/**/*.test.ts`, `src/**/*.test.tsx`, `tests/as-002.spec.ts`

**Changes**: Add unit tests for domain/search/persistence and E2E tests for adding, saving, reloading, removing, unsupported asset, no results, and retryable search failure.

### Success Criteria

#### Automated Verification

- [x] Type checking passes: `npm run typecheck`
- [x] Linting passes: `npm run lint`
- [x] Unit tests pass: `npm run test`
- [x] Playwright tests pass: `npm run test:e2e`
- [x] Production build passes: `npm run build`

#### Manual Verification

- [x] Search `/watchlist` for `EUR/USD`, add it, select timeframes, save, and reload to confirm persistence.
- [x] Remove a watched asset, save, and reload to confirm removal persists.
- [x] Search for unsupported exact symbol `TSLAW` and confirm the unsupported state appears with no Add button.
- [x] Search for a no-match phrase and confirm it is distinct from unsupported exact symbol state.
- [x] Search for `network-error` and confirm retryable search failure appears.

**Implementation Note**: After automated verification passes, pause for manual confirmation before proceeding to AS-003.
