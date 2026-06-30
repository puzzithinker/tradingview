---
title: Trend Following
tags: [strategy, trend-following]
---

# Trend Following Strategies

Core idea: "The trend is your friend until it ends." Capture large moves, accept small losses.

## Typical Tools
- Higher TF MA filter (e.g., price > 200 SMA)
- Pullback entries on lower TF (to EMA 9/21 or Fibonacci)
- Momentum confirmation (MACD > 0 or histogram positive, RSI not extreme against)
- Trailing stops or swing structure exits

## Pine Implementation Skeleton
Use the strategy example in [[Writing-Strategies-Backtesting]] as base and add trend filter:

```pinescript
trendFilter = close > ta.sma(close, 200)
if longCond and trendFilter
    strategy.entry(...)
```

## Psychology & Risk
- Fewer but larger winning trades.
- Drawdowns during chop/range — use filters and position sizing.
- Pyramiding rules or anti-martingale sizing.

## TV Advantages
- Easy to visualize the filter MAs.
- Backtest quickly.
- Alerts on your custom logic.
```

Also create one on mean reversion.