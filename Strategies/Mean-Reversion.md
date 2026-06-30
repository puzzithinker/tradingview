---
title: Mean Reversion
tags: [strategy, mean-reversion]
---

# Mean Reversion Strategies

Trade the tendency of price to return to a "fair" or average value after extremes.

## Common Setups
- RSI or Stochastic extreme + price at band extreme.
- Deviation from VWAP or anchored VWAP + contraction.
- Overextended moves measured by Bollinger %B or standard deviation.
- Support/resistance bounces confirmed by volume and oscillator reversal.

## Example Logic
- Long when RSI < 30 AND close < lower BB AND volume rising.
- Target: Middle band or previous swing.
- Stop: Below recent low or fixed %.

## Important Caveats
- Dangerous in strong trends ("falling knife").
- Always have a trend filter or regime detector (e.g., ADX low + price near mean).
- Works well on mean-reverting instruments (some FX pairs, indices in ranges).

Combine with [[Bollinger-Bands]] and [[RSI]].
```

Add a few more foundational notes and examples dir content.