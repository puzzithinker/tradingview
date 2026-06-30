---
title: Writing Your First Indicator
tags: [pinescript, indicator, tutorial]
---

# Writing Your First Indicator in Pine v6

## Minimal Complete Example
```pinescript
//@version=6
indicator("My First MA Ribbon", overlay=true, max_lines_count=500)

// === INPUTS ===
fastLen   = input.int(9,  "Fast EMA",   minval=1)
slowLen   = input.int(21, "Slow EMA",   minval=1)
ribbonLen = input.int(50, "Ribbon SMA", minval=1)

// === CALCULATIONS ===
fastEMA = ta.ema(close, fastLen)
slowEMA = ta.ema(close, slowLen)
ribbon  = ta.sma(close, ribbonLen)

// === PLOTS ===
plot(fastEMA, "Fast EMA", color=color.new(color.aqua, 0))
plot(slowEMA, "Slow EMA", color=color.new(color.orange, 0))
plot(ribbon,  "Ribbon",   color=color.new(color.gray, 40), linewidth=2)

// Background color for trend bias
bgcolor(close > ribbon ? color.new(color.green, 90) : color.new(color.red, 90))

// Simple alert example
bullCross = ta.crossover(fastEMA, slowEMA)
alertcondition(bullCross, "Fast crossed above Slow")
```

## Steps to Create
1. Open Pine Editor on any chart.
2. Delete default code.
3. Paste above or start from "Open" → "New blank indicator".
4. Click "Add to chart".
5. Tweak inputs via gear icon.
6. Save (your scripts live in cloud under your account).

## Next Improvements
- Add `ta.hma` or more lines.
- Add conditions for shapes/arrows.
- Make a version that uses `request.security` for HTF ribbon.
- Convert interesting logic into a strategy ([[Writing-Strategies-Backtesting]]).

## Debugging
- Use `plot()` liberally.
- `label.new()` for debug text on specific bars.
- The Pine console / compiler errors are your friends.

Iterate fast. Small scripts compound into powerful tools.
```

Now, one for strategies.