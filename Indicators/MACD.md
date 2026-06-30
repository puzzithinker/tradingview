---
title: MACD
tags: [indicator, macd, momentum, trend]
---

# MACD (Moving Average Convergence Divergence)

Trend-following momentum indicator by Gerald Appel. Shows relationship between two EMAs and includes a signal line + histogram (added by Thomas Aspray).

## Components
- **MACD Line**: 12-period EMA − 26-period EMA (default)
- **Signal Line**: 9-period EMA of the MACD line
- **Histogram**: MACD Line − Signal Line (shows acceleration of momentum)

Plotted as lines + histogram around zero.

## How to Read & Trade
- **Zero line cross**: MACD > 0 → bullish bias (fast > slow EMA). MACD < 0 bearish.
- **Signal line cross**:
  - MACD crosses above signal → bullish momentum shift.
  - Below → bearish.
- **Histogram**: Rising bars = strengthening momentum in that direction. Shrinking or color flip signals potential reversal of momentum.
- **Divergence**: Price and MACD disagree (very useful near extremes).

From official:
- MACD above 0: fast > slow → average upward momentum.
- Histogram positive or MACD > signal: upward momentum increasing.

## Settings in TV
- Fast/Slow/Signal lengths
- MA types (EMA/SMA)
- Source
- Optional MTF

## Pine Script v6
```pinescript
//@version=6
indicator("MACD Custom", overlay=false)

fastLen   = input.int(12, "Fast")
slowLen   = input.int(26, "Slow")
signalLen = input.int(9, "Signal")

[macdLine, signalLine, hist] = ta.macd(close, fastLen, slowLen, signalLen)

plot(macdLine, color=color.blue, title="MACD")
plot(signalLine, color=color.orange, title="Signal")
plot(hist, color=hist >= 0 ? color.green : color.red, style=plot.style_histogram, title="Histogram")
hline(0, "Zero", color=color.gray)
```

## Usage Tips
- Best in trending markets. In ranges, lots of false crosses.
- Use zero line or histogram for confirmation of crossover.
- Combine with RSI for confluence (MACD trend + RSI extreme).
- Look for **histogram divergence** even when lines are not crossing yet.

## Confluence Example
Bullish setup: Price above 200 EMA + MACD bullish cross + histogram turning positive + RSI > 50 and rising.

See [[Common-Indicator-Setups]], [[RSI]], [[Moving-Averages]].
