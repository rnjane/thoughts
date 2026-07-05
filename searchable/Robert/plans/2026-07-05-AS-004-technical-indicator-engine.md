# AS-004 Technical Indicator Engine Implementation Plan

## Overview

Implement deterministic technical indicator calculations for watched asset/timeframe market history, producing raw values and normalized confluence-ready states for downstream signal generation.

## Current State Analysis

AS-003 provides current market-data polling rows but does not yet store or calculate historical technical inputs. AS-004 is a pure engine ticket with no UI rendering requirement. The engine should accept market history candles or price points, compute the required indicator set, and represent insufficient history as unavailable.

## Desired End State

For every watched asset/timeframe with sufficient history, Apex Signals can compute moving averages, RSI, MACD, Bollinger Bands, volatility, momentum, trend strength, support/resistance, and price action pattern inputs. Outputs include raw values, normalized states (`aligned`, `conflicting`, `neutral`, `unavailable`), calculation timestamp, source refresh timestamp, and input window metadata.

### Key Discoveries

- Required indicator categories are listed in the PRD and design system.
- The design system expects confluence items to normalize to aligned, conflicting, neutral, or unavailable.
- AS-005 will interpret confluence; AS-004 should not produce Buy/Sell/Hold recommendations.
- Deterministic fixture-based tests are required for acceptance.

## What We're NOT Doing

- AI interpretation or signal recommendation generation.
- UI rendering of confluence.
- Backtesting.
- Live historical-candle fetching from Finnhub.

## Implementation Approach

Create `src/lib/technical-indicators.ts` with strongly typed candle/history input models, pure calculation helpers, normalized indicator summaries, and a single `calculateTechnicalIndicators` entry point. Tests will cover each indicator category, insufficient-data handling, determinism, and integration from AS-003-style watched market identity plus candle history to a complete indicator bundle.

## Phase 1: Indicator Engine

### Overview

Add pure calculation services and tests for all AS-004 indicator categories.

### Changes Required

#### 1. Indicator Types and Helpers

**Files**: `src/lib/technical-indicators.ts`

**Changes**: Define candle input, indicator state, indicator bundle, unavailable result helpers, SMA/EMA/standard deviation utilities, and audit metadata.

#### 2. Indicator Calculations

**Files**: `src/lib/technical-indicators.ts`

**Changes**: Implement moving averages, RSI, MACD, Bollinger Bands, volatility, momentum, trend strength, support/resistance, and price action pattern classification.

#### 3. Test Fixtures and Coverage

**Files**: `src/lib/technical-indicators.test.ts`

**Changes**: Add deterministic candle fixtures, expected raw-value assertions, normalized-state assertions, insufficient-data tests, and watched-market integration coverage.

### Success Criteria

#### Automated Verification

- [x] Type checking passes: `npm run typecheck`
- [x] Linting passes: `npm run lint`
- [x] Unit tests pass: `npm run test`
- [x] Playwright tests pass: `npm run test:e2e`
- [x] Production build passes: `npm run build`

#### Manual Verification

- [x] Review indicator outputs in tests or local fixtures and confirm the categories match the AS-004 ticket.
- [x] Confirm insufficient history returns unavailable states rather than misleading values.

**Implementation Note**: After automated verification passes, pause for manual confirmation before proceeding to AS-005.
