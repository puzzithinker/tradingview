---
title: Volume and VWAP
tags: [indicator, volume, vwap, profile]
---

# Volume and VWAP

Volume confirms or invalidates price moves. VWAP is a key intraday benchmark.

## Volume
- Rising volume on breakouts = conviction.
- Low volume moves often fail or are suspect.
- Volume spikes at key levels or news.
- On-balance volume (OBV), Accumulation/Distribution, etc. for cumulative pressure.

TradingView has excellent Volume Profile tools (Visible Range, Fixed Range, Session).

## VWAP (Volume Weighted Average Price)
- Typical session VWAP resets at regular session open.
- **Anchored VWAP**: Start calculation from any significant bar/event (earnings, news, swing high).
- Price above VWAP often bullish intraday bias; below bearish.
- Deviations + return to VWAP are common mean-reversion plays.

## In Pine
`ta.vwap(source)` or manual cumulative volume-weighted calc.

Many excellent community scripts for anchored VWAP + standard deviation bands.

## Usage in Confluence
- Breakout above previous day high + above VWAP + volume surge.
- Reversion trades when price stretches far from VWAP in low momentum (check RSI/MACD).

See [[Moving-Averages]], [[Bollinger-Bands]], screeners for high relative volume.
```

Now add a Common setups note and a strategy MOC stub.