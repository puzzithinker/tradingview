---
title: Common Indicator Setups
tags: [indicator, confluence, setups]
---

# Common Indicator Setups & Confluence

Indicators are strongest when used together for confluence.

## Classic Trend + Momentum
- **Higher TF filter**: Price + EMA(200) on Daily or structure bias
- **Entry TF**: EMA(9/21) cross or pullback to 21 EMA + RSI > 50 and not overbought + MACD histogram expansion
- **Volatility context**: Bollinger not squeezed or just expanding
- **SMC Confluence** (see [[Smart-Money-Concepts]]): EMA 9/21 alignment at a fresh Order Block after liquidity sweep + BOS

## SMC + EMA 9/21 (Recommended High-Probability Framework)
- Higher TF: Market structure (BOS direction) + major liquidity levels
- Entry zone: Bullish OB / FVG that also interacts with the 21 EMA
- Trigger: 9 EMA showing momentum in the direction (cross above or holding above 21)
- Invalidation: CHOCH against the position or decisive break of the Order Block
- See dedicated [[SMC-with-EMA-9-21]] strategy note.

## Mean Reversion
- Price tags lower Bollinger + RSI < 30 + bullish divergence on MACD or RSI
- Volume dry-up on the low
- Target middle band or opposing band

## Breakout
- Squeeze (Bollinger inside Keltner or narrow BB)
- Volume increase
- Close outside band + MACD bullish
- Confirmation on higher TF

## Divergence Hunting
- Scan for regular divergences on RSI or MACD at key structure.
- Confirm with price action (pinbar, engulfing) or volume.

## Multi-TF Example
- Weekly/Daily: Direction bias (above/below key MA)
- 4H: Structure + indicator alignment
- 15m/5m: Precise entry trigger + risk

## Pine-Powered Custom
Create a single "Confluence Score" script that combines several normalized signals and plots a dashboard or heatmap.

Always ask:
- What is the higher-timeframe story?
- Is volume confirming?
- Is volatility expanding or contracting?
- What is my risk?
```

Create more MOC and workflow.