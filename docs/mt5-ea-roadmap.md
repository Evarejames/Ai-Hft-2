# NEXUS Fibonacci EA — Chart Analysis Roadmap

## Requested v1.03 features

This document defines implementation and acceptance criteria. It does not claim these features are already implemented.

### 1. Automatic support and resistance zones
- Detect confirmed swing clusters using configurable ATR-based price tolerance.
- Merge nearby levels into zones.
- Track touches, age and broken status.
- Draw support/resistance rectangles with labels and optional strength score.
- Prevent look-ahead bias in historical zones.

### 2. BOS (Break of Structure)
- Bullish BOS: completed candle closes above latest confirmed structural swing high.
- Bearish BOS: completed candle closes below latest confirmed structural swing low.
- Require configurable close buffer; distinguish wick penetration from close-confirmed break.
- Mark break candle and broken level.

### 3. CHOCH (Change of Character)
- Track current structural direction.
- Bullish CHOCH: close breaks relevant protected lower high while structure was bearish.
- Bearish CHOCH: close breaks relevant protected higher low while structure was bullish.
- Require an established prior direction; do not label every swing break as CHOCH.

### 4. Liquidity sweeps
- Buy-side sweep: trade above confirmed swing high, then close back below it.
- Sell-side sweep: trade below confirmed swing low, then close back above it.
- Configure minimum wick penetration and pivot age.
- A sweep is context, not an automatic entry by itself.

### 5. Fair Value Gaps
- Bullish FVG: third candle low is above first candle high.
- Bearish FVG: third candle high is below first candle low.
- Draw and extend gap rectangles; track partial/full mitigation.
- Use completed candles only.

### 6. Entry / stop-loss / take-profit risk-reward boxes
- Draw entry-to-stop and entry-to-target rectangles.
- Label entry, stop, target, volume, cash risk, percentage risk and planned R multiple.
- Update actual fill price and retain historical boxes with configurable history limit.

### 7. Historical BUY/SELL markers
- Separate signal markers from executed-order markers.
- Use stable object names based on symbol, timeframe and bar timestamp to prevent duplicates after restart.
- Include decision reason and score in tooltips.

### 8. Signal-quality score and rejection reasons
- Score observable conditions, not probability of profit.
- Candidate components: structure, BOS/CHOCH, sweep/reclaim, FVG confluence, Fibonacci zone, candle confirmation, spread and reward/risk.
- Make weights and minimum threshold configurable.
- Show each component and total score in the chart panel.
- Explicit rejection reasons: no structure, no confirmed break, no sweep, no FVG, outside Fib zone, no candle confirmation, spread too wide, invalid stop, RR below minimum, daily limit, position cap, or volume below broker minimum.
- Missing data must not earn positive points.

## Engineering requirements
- Separate detection, execution and chart-rendering modules.
- Confirm signals on closed bars.
- Use deterministic object names and delete only objects owned by this EA.
- Never draw one symbol's prices on another symbol's chart.
- Respect broker tick size, volume step, stop levels and filling mode.
- Enforce portfolio-level risk and explicitly handle hedging/netting accounts.
- Add deterministic test fixtures for pivots, BOS, CHOCH, sweeps and FVGs.

## Release gates
1. MetaEditor compilation with zero errors and reviewed warnings.
2. Visual verification on XAUUSD and EURUSD.
3. Historical no-lookahead checks.
4. Backtest with realistic spread, commission, swap and slippage.
5. Out-of-sample validation.
6. Demo forward test.
7. Only then consider a live release.
