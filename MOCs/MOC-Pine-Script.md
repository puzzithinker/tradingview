---
title: MOC - Pine Script
tags: [moc, pinescript, coding, v6]
---

# MOC: Pine Script v6

Everything for writing, understanding, and deploying Pine Script on TradingView.

## Fundamentals
- [[Pine-Script-v6-Introduction]] — What it is, versions, capabilities, limits
- [[Pine-Script-Syntax-Basics]] — Version decl, indicator/strategy/lib, inputs, plots, variables, ta. namespace
- Execution model (series, historical, realtime)

## Core Skills
- [[Writing-Your-First-Indicator]]
- [[Writing-Strategies-Backtesting]] — strategy.* functions, orders, risk management in script
- Common patterns: request.security (HTF), arrays, tables, lines/boxes/labels, drawings

## Advanced & Polish
- [[Common-Patterns-and-Tips]]
- Publishing scripts and open source
- Performance & limits (avoid repainting where unwanted, efficient code)
- Libraries for reusable code
- Debugging: plot, label, log, etc.

## Examples
See `Pine-Script/Examples/` directory and inline in notes.

## Integration with Vault
Pine scripts power custom indicators/strategies that feed into [[MOC-Indicators]] and [[MOC-APIs]] (webhooks from strategy alerts).

## Best Practices
- Start simple, iterate.
- Backtest on multiple symbols/timeframes + walk-forward.
- Use `input.*` for all user-configurable values.
- Prefer built-in `ta.*` functions.
- Document with comments.
- Test for repainting before trusting signals.
- For automation: emit clean alert messages consumable by webhooks.

See also [[MOC-APIs]], [[MOC-Strategies]]
