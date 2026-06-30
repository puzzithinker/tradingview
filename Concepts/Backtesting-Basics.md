---
title: Backtesting Basics
tags: [concepts, backtest, strategy]
---

# Backtesting Basics

Backtesting evaluates how a strategy would have performed on historical data.

## In TradingView
- Use `strategy()` scripts.
- View "Strategy Tester" tab (bottom).
- Metrics: Profit factor, win rate, max DD, expectancy, etc.

## Good Practices
- Sufficient data (multiple market regimes).
- Realistic costs (commission, slippage, spread).
- No look-ahead bias / repainting.
- Out-of-sample testing.
- Robustness checks (parameter sensitivity, different symbols).
- Monte Carlo or walk-forward if possible (external tools help).

## Common Biases
- Overfitting.
- Survivorship.
- Ignoring liquidity / slippage on real fills.
- Curve fitting parameters to past only.

## Workflow
1. Idea from observation on chart.
2. Simple Pine strategy.
3. Backtest + review equity curve.
4. Refine or discard.
5. Paper trade forward.
6. Small live size.

See [[Writing-Strategies-Backtesting]] and external tools (Python backtesters, etc.) for advanced validation.
```

Create an Examples folder file.