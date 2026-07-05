# AS-006 Trade Setup, Risk Model, and Signal Detail Data Implementation Plan

## Overview

Implement the trade setup and signal-detail data layer that downstream dashboard, detail, and alert tickets can consume. This ticket turns actionable AS-005 recommendations into concrete entry, stop-loss, take-profit, risk/reward, freshness, rationale, confluence, lifecycle, and risk-boundary data without adding execution or brokerage concepts.

## Current State Analysis

AS-005 produces deterministic signal recommendations with confidence, rationale, lifecycle events, freshness timestamps, and alert eligibility. Market polling rows expose current price and freshness state. There is not yet a trade-level model, risk/reward calculation, last-known setup treatment for Hold/Expired signals, or composed signal-detail contract.

## Desired End State

Actionable Buy/Sell recommendations can produce entry, stop loss, TP1, TP2, TP3, and risk/reward from current market context. Hold and Expired recommendations expose muted unavailable setup state or a preserved last-known setup. A detail data contract includes summary, trade setup, rationale, confluence, lifecycle, timestamps, freshness, and the required v1 non-execution boundary copy.

### Key Discoveries

- AS-006 should not build the full Signal Detail UI; AS-008 owns rendering.
- The design requires last-known setup visibility for expired signals.
- Risk/reward must work consistently for both Buy and Sell directions.
- The data model must not expose broker connection, order placement, or execute-trade affordances.

## What We're NOT Doing

- Signal Detail page layout.
- Dashboard drawer rendering.
- Alert creation.
- Brokerage connection, order placement, one-click execution, or broker-link affordances.
- Historical performance reporting.

## Implementation Approach

Create `src/lib/trade-setup.ts` as a pure domain module. It will calculate direction-aware levels from a signal and market price, validate risk/reward, preserve last-known setup metadata, produce indicator confluence rows, and compose a signal-detail data contract with the required risk-boundary copy.

## Phase 1: Trade Setup and Detail Contract

### Overview

Add deterministic risk model helpers and a composed signal-detail payload for AS-007, AS-008, and AS-009.

### Changes Required

#### 1. Trade Setup Types and Risk Model

**Files**: `src/lib/trade-setup.ts`

**Changes**: Define trade setup types, risk/reward results, last-known state, level calculation defaults, and direction-aware validation for Buy/Sell setup levels.

#### 2. Signal Detail Contract

**Files**: `src/lib/trade-setup.ts`

**Changes**: Add a `buildSignalDetail` helper that combines signal recommendation data, market row freshness, rationale, confluence, lifecycle, timestamps, and required risk boundary copy.

#### 3. Tests

**Files**: `src/lib/trade-setup.test.ts`

**Changes**: Cover Buy/Sell risk-reward calculation, invalid/unavailable trade levels, actionable setup generation, Hold/Expired last-known handling, detail contract completeness, and absence of execution/brokerage API fields.

### Success Criteria

#### Automated Verification

- [x] Type checking passes: `npm run typecheck`
- [x] Linting passes: `npm run lint`
- [x] Unit tests pass: `npm run test`
- [x] Playwright tests pass: `npm run test:e2e`
- [x] Production build passes: `npm run build`

#### Manual Verification

- [x] Review representative Buy/Sell detail payloads and confirm entry, stop loss, TP1-TP3, and risk/reward are directionally correct.
- [x] Confirm Hold and Expired payloads mute unavailable setups or preserve last-known setup context.
- [x] Confirm the signal-detail contract contains the risk boundary copy and no execution/brokerage affordances.

**Implementation Note**: After automated verification passes, pause for manual confirmation before proceeding to AS-007.
