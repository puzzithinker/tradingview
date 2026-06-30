---
title: Writing Strategies & Backtesting
tags: [pinescript, strategy, backtest]
---

# Writing Strategies and Backtesting in Pine Script

Strategies allow order simulation and rich performance reporting directly in TradingView.

## Strategy Declaration
```pinescript
//@version=6
strategy("MA Cross Strategy v1", overlay=true,
     initial_capital=10000,
     default_qty_type=strategy.percent_of_equity,
     default_qty_value=10,
     commission_type=strategy.commission.percent,
     commission_value=0.05,
     slippage=1,
     pyramiding=0)
```

## Order Commands
- `strategy.entry(id, direction, ...)`
- `strategy.exit(...)` for TP/SL
- `strategy.close(id)`
- `strategy.order(...)` for more control

## Full Example: EMA Cross with SL/TP
```pinescript
//@version=6
strategy("EMA Cross w/ Risk Mgmt", overlay=true, 
     default_qty_type=strategy.percent_of_equity, default_qty_value=25)

fast = ta.ema(close, 9)
slow = ta.ema(close, 21)

longCond  = ta.crossover(fast, slow)
shortCond = ta.crossunder(fast, slow)

if longCond
    strategy.entry("Long", strategy.long)

if shortCond
    strategy.entry("Short", strategy.short)

// Exits - example using strategy.exit for bracket
strategy.exit("Exit Long", "Long", stop=strategy.position_avg_price * 0.98, 
              limit=strategy.position_avg_price * 1.04)

strategy.exit("Exit Short", "Short", stop=strategy.position_avg_price * 1.02, 
              limit=strategy.position_avg_price * 0.96)
```

## Best Practices for Reliable Backtests
- Prefer `barstate.isconfirmed` or default close logic.
- Avoid repainting indicators for entry signals (use `request.security` carefully or confirmed values).
- Include realistic commissions + slippage.
- Test across many symbols and regimes (bull, bear, sideways).
- Walk-forward and out-of-sample validation.
- Use `strategy.risk.*` or custom position sizing.
- Log trades with `strategy.comment` or plot arrows.

## Performance Report
TV generates excellent stats: Net profit, % profitable, profit factor, max drawdown, Sharpe-like metrics, etc. Use to compare variants.

## From Strategy to Live
1. Validate in Paper Trading.
2. Emit clean `alertcondition()` or use strategy alerts.
3. Send to webhook → your execution engine.
4. Monitor slippage vs backtest.

See [[Webhook-Alerts]] and [[Building-Automation-with-Webhooks]].
```

Add Common Patterns note quickly.