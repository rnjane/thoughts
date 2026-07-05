---
title: "Apex Signals Screen Index"
date: 2026-07-05
author: [Robert]
status: draft
type: screen-index
tags: [screen-index, ui, ux, apex-signals]
design_system: "thoughts/Robert/designs/2026-07-05-apex-signals-design-system.md"
prd: "thoughts/Robert/prds/2026-07-05-apex-signals.md"
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# Apex Signals — Screen Index

| Screen | URL | PRD Workflow | Auth | File |
|--------|-----|--------------|------|------|
| Market Dashboard | `/dashboard` | Workflow 1: Scan Dashboard for Opportunities | Authenticated | `thoughts/Robert/designs/screens/2026-07-05-market-dashboard.md` |
| Signal Detail | `/signals/:signalId` | Workflow 1: Scan Dashboard for Opportunities; Workflow 3: Receive and Review In-App Alert | Authenticated | `thoughts/Robert/designs/screens/2026-07-05-signal-detail.md` |
| Watchlist Settings | `/watchlist` | Workflow 2: Customize Watchlist | Authenticated | `thoughts/Robert/designs/screens/2026-07-05-watchlist-settings.md` |
| Alerts Center | `/alerts` | Workflow 3: Receive and Review In-App Alert | Authenticated | `thoughts/Robert/designs/screens/2026-07-05-alerts-center.md` |
| Alert Preferences | `/settings/alerts` | Requirement 9: Alert Preferences; Workflow 3: Receive and Review In-App Alert | Authenticated | `thoughts/Robert/designs/screens/2026-07-05-alert-preferences.md` |
| Empty Watchlist State | `/dashboard` | Error / Edge Case Scenarios: Empty Watchlist; Workflow 2: Customize Watchlist | Authenticated | `thoughts/Robert/designs/screens/2026-07-05-empty-watchlist-state.md` |
| Polling Failure / Delayed Data State | `/dashboard`, `/signals/:signalId` | Error / Edge Case Scenarios: Polling Failure; Workflow 1; Workflow 3 | Authenticated | `thoughts/Robert/designs/screens/2026-07-05-polling-failure-delayed-data-state.md` |
| Unsupported Asset Search State | `/watchlist` | Error / Edge Case Scenarios: Unsupported Asset; Workflow 2: Customize Watchlist | Authenticated | `thoughts/Robert/designs/screens/2026-07-05-unsupported-asset-search-state.md` |
