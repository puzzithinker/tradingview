---
title: Moving Averages
tags: [indicator, ma, sma, ema, trend]
---

# Moving Averages

The foundational trend and smoothing indicator. A Moving Average (MA) calculates the average price over a lookback period to filter noise and reveal direction.

## Types
- **SMA (Simple)**: Equal weight to all periods in window. `ta.sma(close, length)`. Slower, smoother.
- **EMA (Exponential)**: More weight to recent prices. `ta.ema(close, length)`. More responsive.
- Others popular in Pine/TradingView: `ta.hma()` (Hull), `ta.wma()`, VWAP (volume weighted, session anchored often), etc.

## Common Periods (widely watched)
- **9 / 21** (short-term momentum — see dedicated [[EMA-9-21]] note for deep dive)
- 50 / 200 (institutional / golden/death cross)
- 20 (Bollinger basis often)
- 200 (major long-term support/resistance)

## How to Read / Trade
- **Trend filter**: Price > MA(200) → bullish bias. Price below → bearish.
- **Crossovers**:
  - Fast MA crosses above slow MA → potential bullish (golden cross on 50/200).
  - Fast below slow → bearish.
- **Dynamic support/resistance**: Price often bounces or rejects at key MAs.
- **Slope**: Rising MA = uptrend strength. Flat = consolidation. Falling = downtrend.
- Multiple MAs (ribbon) show trend strength and potential exhaustion when fanning out or contracting.

## In Pine Script
```pinescript
//@version=6
indicator("MA Example", overlay=true)

lenFast = input.int(9, "Fast MA")
lenSlow = input.int(21, "Slow MA")

fast = ta.ema(close, lenFast)
slow = ta.sma(close, lenSlow)

plot(fast, color=color.new(color.blue, 0), linewidth=2)
plot(slow, color=color.new(color.orange, 0), linewidth=2)

longCondition  = ta.crossover(fast, slow)
shortCondition = ta.crossunder(fast, slow)

// For strategies see [[Writing-Strategies-Backtesting]]
```

## Tips & Pitfalls
- Lag: All MAs are lagging. Best as filters, not standalone timing in chop.
- Whipsaws in ranging markets. Combine with ADX or higher TF confirmation.
- Different assets like different periods — test.
- **Anchored VWAP** is powerful for intraday (reset at session open or key events).
- Use MAs on higher timeframes for direction even when trading lower TF.

## Confluence
See [[Common-Indicator-Setups]] and [[RSI]], [[MACD]].

Related: [[Bollinger-Bands]] (uses SMA + std dev), [[Volume-and-VWAP]]
