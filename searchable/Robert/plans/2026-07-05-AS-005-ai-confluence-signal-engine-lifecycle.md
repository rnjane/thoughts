# AS-005 AI Confluence Signal Engine and Lifecycle Implementation Plan

## Overview

Implement a deterministic confluence scoring layer that interprets AS-004 indicator states, promotes only high-confluence setups to actionable Buy/Sell signals, produces Hold/Expired outcomes for weak or stale inputs, and records lifecycle transitions.

## Current State Analysis

AS-004 added deterministic technical indicator bundles with raw values, normalized states, timestamps, and input-window metadata. There is not yet any recommendation engine, lifecycle event model, or rationale data contract. AS-005 should remain pure domain logic and avoid trade-level calculation, alert inbox UI, and execution features.

## Desired End State

The codebase can evaluate one or more indicator bundles into signal recommendations with deterministic confidence, rationale, confluence summaries, alert eligibility, and lifecycle events. High-confluence bullish inputs can become Buy; high-confluence bearish inputs can become Sell; weak/mixed inputs become Hold; stale or invalidated signals become Expired.

### Key Discoveries

- The design system defines confidence bands: High `80-100`, Medium `60-79`, Low below `60`.
- The product emphasizes selectivity over noise; Hold should be preferred for mixed/low-confluence inputs.
- The lifecycle vocabulary includes active, changed, Hold, expired, TP hit, and SL hit hooks.
- AS-006 will add trade setup details; AS-005 should not create entry/stop/target levels.

## What We're NOT Doing

- Trade setup level calculation.
- Alert center UI.
- Brokerage execution or order placement.
- Full LLM/AI integration; this is deterministic AI-interpretation scaffolding for repeatable tests.

## Implementation Approach

Create `src/lib/signal-engine.ts` as a pure deterministic engine. It will convert indicator states into bullish/bearish/neutral/unavailable weights, compute confidence from confluence strength, generate plain-language rationale, determine alert eligibility, and derive lifecycle events by comparing the current recommendation to an optional previous signal snapshot.

## Phase 1: Confluence Recommendation and Lifecycle Engine

### Overview

Implement confluence scoring, recommendation states, rationale generation, stale/expired handling, and lifecycle transition detection.

### Changes Required

#### 1. Signal Engine Types and Scoring

**Files**: `src/lib/signal-engine.ts`

**Changes**: Define signal recommendation types, lifecycle event types, rationale contract, scoring thresholds, indicator weighting, Buy/Sell/Hold/Expired decision logic, and alert eligibility helpers.

#### 2. Lifecycle Transitions

**Files**: `src/lib/signal-engine.ts`

**Changes**: Add comparison logic from previous signal snapshot to current signal that records created, changed, hold, expired, TP hit, and SL hit hooks for future tickets.

#### 3. Tests

**Files**: `src/lib/signal-engine.test.ts`

**Changes**: Cover Buy, Sell, Hold, Expired, conflicting indicators, stale data, deterministic rationale, material confidence changes, and lifecycle transitions.

### Success Criteria

#### Automated Verification

- [x] Type checking passes: `npm run typecheck`
- [x] Linting passes: `npm run lint`
- [x] Unit tests pass: `npm run test`
- [x] Playwright tests pass: `npm run test:e2e`
- [x] Production build passes: `npm run build`

#### Manual Verification

- [x] Review representative signal-engine fixtures and confirm Buy/Sell/Hold/Expired outcomes are selective.
- [x] Confirm rationale identifies primary thesis, supporting indicators, conflicts, and timeframe alignment.
- [x] Confirm lifecycle events include active, changed, Hold, expired, TP hit, and SL hit hooks for downstream tickets.

**Implementation Note**: After automated verification passes, pause for manual confirmation before proceeding to AS-006.
