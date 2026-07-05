# AS-001 Greenfield App Foundation Implementation Plan

## Overview

Implement the Apex Signals greenfield application foundation using Next.js, TypeScript, Tailwind, Vitest, and Playwright. This plan covers the authenticated shell, v1 route structure, design tokens, reusable route/state helpers, and verification harness required before AS-002 can begin.

## Current State Analysis

The repository currently contains product/specification documents and generated ticket files, but no application source code. AS-001 depends on the PRD, design system, and five authenticated screen designs. The confirmed stack is Next.js + TypeScript + Tailwind + Vitest + Playwright.

## Desired End State

The repo has a runnable Next.js application with the Apex Signals authenticated shell, routes for all v1 screens, shared semantic design tokens, route configuration helpers, and automated tests proving AS-001 acceptance criteria.

### Key Discoveries

- AS-001 requires `/dashboard`, `/signals/:signalId`, `/watchlist`, `/alerts`, and `/settings/alerts`.
- The design system requires a left nav, top utility bar, compact main workspace, and mobile bottom navigation.
- The top utility bar must expose global search, refresh status, manual refresh, and alerts entry.
- No UI should include brokerage connection, order placement, one-click execution, or external trade execution affordances.

## What We're NOT Doing

- Real market data polling.
- Real authentication provider integration.
- Watchlist persistence.
- Signal generation.
- Alert generation.
- Brokerage integration or execution flows.

## Implementation Approach

Create a compact but production-shaped Next.js App Router project. Keep domain-independent shell primitives in `src/components`, route metadata and state helpers in `src/lib`, and route placeholders in `src/app`. Use Tailwind CSS variables for design tokens so future tickets can build real product screens without reworking the foundation.

## Phase 1: App Foundation and Authenticated Shell

### Overview

Build the project scaffold, shell, route placeholders, token system, unit tests, and Playwright navigation checks required by AS-001.

### Changes Required

#### 1. Project and Tooling

**Files**: `package.json`, `tsconfig.json`, `next.config.ts`, `postcss.config.mjs`, `tailwind.config.ts`, `vitest.config.ts`, `playwright.config.ts`

**Changes**: Add Next.js, TypeScript, Tailwind, Vitest, Testing Library, and Playwright scripts/configuration.

#### 2. App Router Structure

**Files**: `src/app/layout.tsx`, `src/app/page.tsx`, `src/app/dashboard/page.tsx`, `src/app/signals/[signalId]/page.tsx`, `src/app/watchlist/page.tsx`, `src/app/alerts/page.tsx`, `src/app/settings/alerts/page.tsx`

**Changes**: Add all v1 authenticated routes and redirect `/` to `/dashboard`.

#### 3. Authenticated Shell

**Files**: `src/components/app-shell.tsx`, `src/components/ui/*`

**Changes**: Implement left navigation, top utility bar, global search placeholder, refresh status, manual refresh button, alert entry, mobile bottom nav, and accessible landmarks.

#### 4. Tokens and Helpers

**Files**: `src/app/globals.css`, `src/lib/navigation.ts`, `src/lib/status.ts`, `src/lib/page-content.ts`

**Changes**: Add design-system tokens, nav config, semantic signal/freshness states, route metadata, and page placeholder content.

#### 5. Verification

**Files**: `src/**/*.test.ts`, `src/**/*.test.tsx`, `tests/as-001.spec.ts`

**Changes**: Add unit tests for route config, shell rendering, active navigation, and token/state helpers. Add Playwright checks for route navigation and mobile nav visibility.

### Success Criteria

#### Automated Verification

- [x] Dependencies install cleanly: `npm install`
- [x] Type checking passes: `npm run typecheck`
- [x] Linting passes: `npm run lint`
- [x] Unit tests pass: `npm run test`
- [x] Playwright tests pass: `npm run test:e2e`

#### Manual Verification

- [x] Open `/dashboard` and confirm the authenticated shell renders.
- [x] Navigate to Dashboard, Signals, Alerts, Watchlist, and Settings routes.
- [x] Resize below 768px and confirm bottom navigation is usable.
- [x] Confirm there are no brokerage, order placement, one-click execution, or broker-link controls.

**Implementation Note**: AS-001 has one phase. After automated verification passes, AS-001 can be considered ready for manual review before AS-002 begins.
