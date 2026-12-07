# NEXUS AI

NEXUS AI is a trading research and automation project. This repository contains the broader application and the MT5 Expert Advisor workstream.

## MT5 Expert Advisor: NEXUS Fibonacci

The current downloadable EA source is **NEXUS Fibonacci EA v1.02**. It includes multi-symbol scanning (XAUUSD and EURUSD), confirmed swing structure, Fibonacci 0.500–0.618 retracement, candle confirmation, automatic execution, configurable five-position cap, daily loss controls, and chart overlays.

> **Status:** v1.02 is generated source, not yet verified by MetaEditor compilation or Strategy Tester. Do not use it on a live account.

## Planned chart-analysis work

See [MT5 EA roadmap](docs/mt5-ea-roadmap.md) for the requested S/R, BOS, CHOCH, liquidity sweep, FVG, risk/reward boxes, historical markers, and signal scoring specifications.

## Safety and validation

- Demo-test before any live use.
- Include spread, commission, swap and slippage in testing.
- Validate each symbol and timeframe separately.
- Five simultaneous positions at 1% risk each can create approximately 5% aggregate stop risk if all stops are hit.
- No performance or profitability is guaranteed.

The v1.02 .mq5 source is currently supplied separately in the ChatGPT conversation. Compile in MetaEditor and review before treating it as a working release.
