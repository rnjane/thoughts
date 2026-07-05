---
title: "Apex Signals"
date: 2026-07-05
author: [Robert]
status: draft
type: prd
tags: [prd, product-requirements, apex-signals, trading-signals, market-intelligence]
last_updated: 2026-07-05
last_updated_by: [Robert]
---

# Apex Signals — Product Requirements Document

## Problem Statement

Normal retail traders often watch too many markets, timeframes, and indicators at once, which slows decision-making and increases emotional trading. Apex Signals solves this by turning near-real-time market data, multi-timeframe technical analysis, and AI confluence scoring into selective, actionable trading recommendations. The product matters because traders need clear setups with risk context, not just charts or raw indicator values. The first version should help users identify higher-quality opportunities faster while avoiding noisy, low-conviction alerts.

## Users

### Primary Users

Normal retail traders who actively monitor forex, crypto, and stock markets. They care about quickly finding high-confluence opportunities, understanding why a recommendation exists, and seeing practical trade levels such as entry, stop loss, take-profit targets, and risk/reward.

### Secondary Users

None for v1. Brokerages, analysts, administrators, community moderators, and portfolio managers are out of scope for the first version.

## Current State

Apex Signals is greenfield in this repository. The only product source material is `product.md`, which describes an AI-powered market intelligence platform using Finnhub-supported market data, technical indicators across multiple timeframes, and Buy/Sell/Hold outputs with confidence and plain-language rationale.

## Requirements

### Must Have

1. **Personalized Market Dashboard**: The system must provide a dashboard where users can scan watched forex, crypto, and stock assets with their latest signal state, confidence, current price, last updated time, and signal freshness.
   - Acceptance criteria: A user can open the dashboard and see each watched asset/timeframe combination with its current Buy, Sell, Hold, or Expired state; each row or card shows confidence, current price, and timestamp of the latest evaluation.

2. **Watchlist and Timeframe Customization**: The system must allow users to customize watched assets and timeframes within Finnhub-supported forex, crypto, and stock instruments.
   - Acceptance criteria: A user can add and remove Finnhub-supported assets from their watchlist, select one or more supported timeframes per asset, and save changes that persist across sessions.

3. **Near-Real-Time Polling**: The system must poll market data every 15 seconds for watched assets and timeframes.
   - Acceptance criteria: During normal operation, watched market data is refreshed on a 15-second polling cadence, and the dashboard displays the latest successful refresh time for each evaluated asset.

4. **Technical Analysis Engine**: The system must calculate technical indicators needed to evaluate trend, momentum, volatility, support/resistance, and price action across supported timeframes.
   - Acceptance criteria: For each watched asset/timeframe, the system computes moving averages, RSI, MACD, Bollinger Bands, volatility, momentum, trend strength, support/resistance, and price action pattern inputs used by the signal engine.

5. **Selective AI Signal Generation**: The system must produce Buy, Sell, or Hold recommendations using AI interpretation of indicator and timeframe confluence, with the system deciding whether confluence is strong enough for an actionable signal.
   - Acceptance criteria: The system promotes only high-confluence setups to actionable Buy or Sell recommendations; conflicting or low-confluence setups are downgraded to Hold or omitted from alerting.

6. **Trade Setup Details**: Each actionable Buy or Sell signal must include entry, stop loss, TP1, TP2, TP3, risk/reward, confidence, and plain-language rationale.
   - Acceptance criteria: Opening a signal detail view shows a recommended entry, stop loss, three take-profit targets, calculated risk/reward, confidence score, and a rationale explaining the major supporting indicators/timeframes.

7. **Signal Lifecycle States**: The system must clearly mark signals as active, changed, Hold, or expired.
   - Acceptance criteria: If a signal becomes stale, contradicted, invalidated, or no longer meets the system's confluence criteria, the dashboard and detail view mark it as Expired rather than silently removing it.

8. **In-App Alerts**: The system must provide in-app alerts for new actionable signals, material confidence changes, stop-loss hits, take-profit hits, and signal expiry.
   - Acceptance criteria: A user receives an in-app alert when any enabled watched asset has a new Buy/Sell signal, a material confidence change, a stop-loss hit, a TP1/TP2/TP3 hit, or an expired signal.

9. **Alert Preferences**: The system must let users choose which in-app alert types they receive.
   - Acceptance criteria: A user can enable or disable alert categories for new signals, confidence changes, stop-loss hits, take-profit hits, and expired signals; disabled categories do not generate visible in-app alerts.

10. **Risk Context and Non-Execution Boundary**: The system must make clear that recommendations are actionable trading guidance but do not execute trades or connect to brokerage accounts in v1.
   - Acceptance criteria: Signal detail pages display risk information, freshness, and recommendation context; the product contains no brokerage connection, order placement, or one-click execution flow.

11. **Signal Rationale and Auditability**: The system must explain why a signal exists in terms a retail trader can understand.
   - Acceptance criteria: Every actionable signal includes a rationale that identifies the most important supporting and conflicting factors, including relevant indicators and timeframe alignment.

### Should Have

1. **Signal History**: Users should be able to view recent prior states for a signal so they can understand how the recommendation changed over time.

2. **Asset Category Filters**: Users should be able to filter the dashboard by forex, crypto, and stocks.

3. **Freshness Indicators**: The dashboard should visually distinguish fresh, delayed, and expired data states.

### Could Have

1. **Default Starter Watchlists**: The system could provide starter watchlists for popular forex pairs, cryptocurrencies, and stocks to help new users onboard quickly.

2. **Confidence Trend Visualization**: The system could show whether confidence is rising, falling, or stable over recent evaluations.

3. **Basic Performance Summary**: The system could summarize how recently closed or expired signals performed, without becoming a full backtesting product.

### Won't Have (This Version)

- Brokerage integration or one-click trade execution
- Email, SMS, push, Telegram, Discord, or other off-platform alert channels
- Social/community features
- Full backtesting
- Portfolio tracking
- User-created custom indicators
- Full market-wide screener beyond Finnhub-supported forex, crypto, and stock instruments selected for the product

## User Workflows

### Workflow 1: Scan Dashboard for Opportunities

1. User opens the Apex Signals dashboard.
2. System displays the user's watched assets and timeframes with current signal state, confidence, price, and last updated time.
3. User filters or scans the dashboard for active Buy or Sell recommendations.
4. User opens a promising signal for details.
5. System displays entry, stop loss, TP1, TP2, TP3, risk/reward, confidence, rationale, and freshness.

### Workflow 2: Customize Watchlist

1. User opens watchlist settings.
2. User searches for Finnhub-supported forex, crypto, or stock instruments.
3. User adds or removes assets and selects preferred timeframes.
4. System saves the watchlist and begins evaluating the selected assets on the 15-second polling cycle.
5. Dashboard and alerts update based on the new watchlist.

### Workflow 3: Receive and Review In-App Alert

1. System detects a new actionable signal, material confidence change, stop-loss hit, take-profit hit, or signal expiry.
2. System creates an in-app alert based on the user's enabled alert preferences.
3. User opens the alert.
4. System takes the user to the relevant signal detail view.
5. User reviews the latest recommendation, trade levels, confidence, rationale, and state.

### Error / Edge Case Scenarios

- **Unsupported Asset**: If a user searches for an unsupported instrument, the system explains that the asset is unavailable and does not add it to the watchlist.
- **Empty Watchlist**: If a user has no watched assets, the dashboard prompts them to add forex, crypto, or stock instruments before signals can be generated.
- **Polling Failure**: If market data polling fails, the system keeps the last known signal visible, marks data freshness as delayed, and avoids generating new alerts from stale data.
- **Signal Invalidated**: If a previously actionable signal is contradicted or no longer meets confluence criteria, the system marks it as Expired and can generate an expiry alert.
- **Conflicting Indicators**: If indicators disagree materially, the system downgrades the setup to Hold or suppresses alerting rather than forcing a Buy or Sell recommendation.

## Technical Considerations

- Market data should come from Finnhub-supported forex, crypto, and stock instruments.
- The v1 freshness target is 15-second near-real-time polling, not true tick streaming.
- The recommendation engine must maintain enough signal state to detect new signals, material confidence changes, stop-loss hits, take-profit hits, and expiry.
- The AI signal layer should be deterministic enough to support repeatable acceptance testing around confluence, rationale generation, and lifecycle transitions.
- Signal detail must include timestamps and freshness indicators so users understand whether a recommendation is current.
- The product must avoid brokerage connectivity and execution flows in v1.
- Because the product provides actionable trading recommendations, the interface should consistently show risk context and avoid implying guaranteed outcomes.
- The repository currently has no application source code and no git `HEAD`, so implementation planning should start from a greenfield architecture.

## Success Metrics

- **Signal Accuracy**: A meaningful share of actionable Buy/Sell signals reach at least TP1 before stop loss, measured across closed or expired signals after launch.
- **Decision Speed**: Users can identify and open a current actionable setup from the dashboard in under 30 seconds during usability testing.
- **Signal Selectivity**: The system suppresses low-confluence setups so users receive a manageable number of high-quality in-app alerts rather than constant noise.
- **Alert Usefulness**: Users open a meaningful share of in-app alerts and review the associated signal detail view.

## Open Questions

None.

## References

- `product.md`
