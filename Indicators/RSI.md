---
title: RSI Indicator
tags: [indicator, rsi, momentum, oscillator]
---

# RSI (Relative Strength Index)

Momentum oscillator measuring the speed and magnitude of recent price changes. Developed by J. Welles Wilder. Default length 14.

## Calculation (conceptual)
RSI = 100 − (100 / (1 + RS))
Where RS = Average Gain / Average Loss over the period.

Plotted 0-100. Centerline 50.

## How to Read
- **> 70**: Overbought territory (potential reversal or continuation in strong trend).
- **< 30**: Oversold (potential bounce or continuation down).
- **> 50**: Bullish momentum bias.
- **< 50**: Bearish momentum bias.
- **Divergence** (most powerful use):
  - Bullish: Price makes lower low, RSI makes higher low → weakening sellers.
  - Bearish: Price higher high, RSI lower high.
- Failure swings, centerline crosses, hidden divergences.

## TradingView Usage
Add via Indicators → RSI. Has built-in alerts for overbought/oversold and divergences in some versions.

Supports multi-timeframe (MTF) via settings.

## Common Strategies
- **Mean reversion**: Buy oversold in uptrend (RSI<30 + price above key MA).
- **Momentum continuation**: RSI > 50 + pullback to 40-50 in strong trend.
- **Divergence + confirmation** (price action or volume or MACD).
- Combine with Bollinger Bands for "squeeze + RSI extreme".

## Pine Script Example
```pinescript
//@version=6
indicator("RSI with Alerts", overlay=false)

rsiLength = input.int(14, "RSI Length")
rsi = ta.rsi(close, rsiLength)

plot(rsi, "RSI", color=color.purple)
hline(70, "Overbought", color=color.red)
hline(30, "Oversold", color=color.green)
hline(50, "Center", color=color.gray)

// Simple conditions
oversold = rsi < 30
overbought = rsi > 70

plotshape(oversold, style=shape.triangleup, location=location.bottom, color=color.green, size=size.small)
plotshape(overbought, style=shape.triangledown, location=location.top, color=color.red, size=size.small)
```

For strategies and alertcondition():
```pinescript
alertcondition(ta.crossover(rsi, 30), title="RSI Cross 30 Up")
```

## Pitfalls
- Strong trends: RSI can stay overbought/oversold for long periods ("the trend is your friend").
- Use higher TF RSI as filter.
- Always confirm with price structure and volume.
- Different markets have different "natural" RSI ranges (crypto often stays >50 in bull runs).

## Links
- [[MACD]] (complements momentum view)
- [[Common-Indicator-Setups]]
- [[Writing-Strategies-Backtesting]]
