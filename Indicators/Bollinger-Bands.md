---
title: Bollinger Bands
tags: [indicator, bollinger, volatility, bands]
---

# Bollinger Bands

Volatility indicator by John Bollinger. Uses a SMA + standard deviations to create dynamic bands around price.

## Formula (default)
- Middle Band: SMA(20)
- Upper: Middle + 2 * stdev(20)
- Lower: Middle - 2 * stdev(20)

## How to Read
- **Squeeze**: Bands contract (low volatility). Often precedes big moves (expansion).
- **Expansion**: Bands widen — high volatility, strong trend or reversal in progress.
- **Walking the bands**: Strong trend can ride the upper or lower band.
- **Mean reversion**: Price at upper band + overbought signals → potential pull to middle. Same for lower.
- Band "tags" alone are not signals; need confirmation.

## Key Patterns
- **Squeeze breakout**: Volatility contraction followed by expansion + close outside band.
- **Double bottom / W bottom** at lower band + RSI bullish divergence.
- **M top** at upper band.

## Pine Script
```pinescript
//@version=6
indicator("Bollinger Bands", overlay=true)

length = input.int(20, "Length")
mult   = input.float(2.0, "StdDev Mult")

[middle, upper, lower] = ta.bb(close, length, mult)

plot(middle, color=color.orange)
plot(upper, color=color.gray)
plot(lower, color=color.gray)
```

## TradingView Tips
- Combine with **Keltner Channels** for even better squeeze detection (Bollinger inside Keltner = extreme contraction).
- Use on multiple timeframes.
- Volume confirmation on band breakouts is powerful.
- Many community scripts enhance BB with RSI filter or volume.

## Pitfalls
- In strong trends, price can "walk" the band for extended periods. Don't fade blindly.
- Best as volatility context + with other tools (MA trend filter + momentum).

Related: [[Moving-Averages]] (basis), [[RSI]] (filter), [[Common-Indicator-Setups]]
