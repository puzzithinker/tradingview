---
title: Pine Script Syntax Basics
tags: [pinescript, syntax, basics, v6]
---

# Pine Script Syntax Basics (v6)

## Version Declaration (mandatory)
```pinescript
//@version=6
```

## Script Declaration
- `indicator(title, ...)` — for studies/visuals.
- `strategy(title, ...)` — for backtestable strategies (see dedicated note).
- `library(...)` — for reusable code.

Overlay mode: `overlay=true` plots on main price chart.

## Inputs (user configurable)
```pinescript
len = input.int(14, title="Length", minval=1)
src = input.source(close, "Source")
show = input.bool(true, "Show Plot")
```

Use `input.*` family extensively. v6 also supports enums for nice dropdowns.

## Core Data
- `open`, `high`, `low`, `close`, `volume`, `hl2`, `hlc3`, `ohlc4`
- All are **series** — values evolve bar-by-bar.

## Common Functions
- `ta.sma(src, len)`, `ta.ema`, `ta.rsi`, `ta.macd`, `ta.bb`, `ta.crossover`, `ta.crossunder`, `ta.valuewhen`, etc.
- Math: `math.abs`, `math.max`, etc.
- `request.security(symbol, tf, expression)` — pull data from other symbols/timeframes. Be careful with repainting.

## Plotting
```pinescript
plot(maValue, color=color.blue, linewidth=2, title="MA")
plotshape(condition, style=shape.triangleup, location=location.belowbar, color=color.green)
bgcolor(condition ? color.new(color.green, 80) : na)
```

## Variables & Assignment
Use `var` for persistent (once initialized).
Use `:=` for reassignment in series context.

## Execution Model (high level)
- Scripts execute on each bar from oldest to newest.
- `barstate.isconfirmed`, `barstate.islast`, `barstate.isrealtime` help control behavior.
- Strategies evaluate orders at bar close by default (configurable).

## Alerting
```pinescript
alertcondition(crossoverCondition, title="Buy Signal", message="Long on {{ticker}}")
```

Messages can be plain or JSON for webhooks.

## Style & Organization
- Generous comments.
- Group related calculations.
- Extract logic into functions (or libraries).
- Use meaningful variable names.

See [[Pine-Script-v6-Introduction]] for higher concepts and [[Writing-Your-First-Indicator]] for a complete minimal example.
```

Next, a first indicator example.