---
title: Smart Money Concepts (SMC)
tags: [concepts, smc, ict, order-blocks, fvg, liquidity, institutional]
---

# Smart Money Concepts (SMC)

**Smart Money Concepts (SMC)**, heavily influenced by the Inner Circle Trader (ICT) methodology, is a price-action framework focused on understanding how large institutions ("Smart Money") move markets. Instead of chasing retail signals, SMC traders look for footprints of institutional order flow: where big players accumulate/distribute, how they engineer liquidity, and where they leave imbalances.

SMC is **not** a holy grail or magic indicator. It is a lens for reading market structure, liquidity, and supply/demand imbalances with the goal of trading *with* institutional flow rather than against it.

## Core Pillars of SMC

### 1. Market Structure (See [[Market-Structure]])
- HH/HL vs LH/LL
- **BOS** (Break of Structure) — trend continuation
- **CHOCH / MSS** (Change of Character / Market Structure Shift) — potential reversal
- Always analyze top-down (higher TF first)

### 2. Order Blocks (OB)
- The **last opposing candle** (or small cluster) before a strong impulsive move (displacement).
  - Bullish OB: Last bearish candle before a strong up move. Acts as a demand zone.
  - Bearish OB: Last bullish candle before a strong down move. Acts as a supply zone.
- Why they matter: Institutions often leave unfilled orders here. Price frequently returns to "mitigate" (touch or wick into) the block before continuing.
- Validity: Fresh OBs (untested) are stronger. Old ones can still work if respected multiple times.
- Invalidation: Strong close through the block with displacement often means the block is mitigated.

### 3. Fair Value Gaps (FVG) / Imbalances
- Created during rapid, one-sided moves.
- Classic 3-candle pattern:
  - Bullish FVG: Candle 1 high < Candle 3 low (gap in between not "filled" by normal price action).
  - Bearish FVG: Candle 1 low > Candle 3 high.
- Price has a tendency to return to fill these inefficiencies before continuing the trend.
- Confluence: FVG + Order Block = high-probability zone.
- In Pine: Detectable with simple high/low comparisons.

### 4. Liquidity
- **Liquidity pools** sit above obvious highs or below obvious lows (stop-loss clusters of retail traders).
- **Liquidity sweep / raid**: Price spikes through the level to trigger stops, then reverses sharply (classic inducement).
- Smart Money needs this liquidity to fill their large positions efficiently.
- Equal highs/lows, previous day/week highs/lows, and obvious swing points are prime targets.
- **Buy-Side Liquidity (BSL)** above highs; **Sell-Side Liquidity (SSL)** below lows.

### 5. Inducement
- Fake moves designed to trap retail traders.
- Example: Fake breakout above a high (sweeps BSL), then strong reversal down.
- CHOCH often follows a liquidity sweep + inducement.

### Other Useful Concepts
- **Premium / Discount arrays**: Price above equilibrium (50% of range) is premium — look to sell. Below is discount — look to buy.
- **Killzones**: Specific high-probability times (London Open, NY Open, etc.) when institutions are most active.
- **Displacement**: Strong impulsive candles that show real institutional intent.

## How SMC Aids Trading in Detail

**Better Entry Zones with Tight Risk**:
- Instead of arbitrary support lines, you have logical zones (OB + FVG confluence) where institutions likely have orders.
- Stops can be placed just beyond the block or recent structure low with logical invalidation. This often gives excellent R:R (1:3 to 1:5+ is common when entering deep in a discount array after a sweep).

**Avoiding Retail Traps**:
- Recognizing liquidity sweeps prevents you from buying the top of a fakeout or selling the bottom.
- Understanding inducement teaches you to wait for confirmation (CHOCH + mitigation) instead of FOMOing into breakouts.

**Higher Probability Through Confluence**:
- Structure (BOS) + Liquidity sweep + Bullish OB retest + Bullish FVG + Alignment with EMA 9/21.
- Multi-timeframe: Higher TF CHOCH or BOS sets bias. Lower TF gives precise entry at the zone.

**Clear Trade Management**:
- Target opposing liquidity or the next unmitigated block/FVG.
- Trail using structure breaks or dynamic levels (EMA).
- If structure invalidates (CHOCH against you), exit — no emotional debate.

**Edge in Trending vs Ranging Markets**:
- In strong trends: Ride BOS pullbacks to OBs.
- After CHOCH: Look for reversal setups or wait for new structure to form.

**Realistic Expectations**:
- Not every OB is a winner. Some are mitigated quickly.
- The power comes from **selectivity** — only take A+ confluences and proper risk sizing.

## Pine Script Example: Basic FVG + EMA Filter Detector
```pinescript
//@version=6
indicator("Basic SMC Elements + EMA 9/21", overlay=true)

// EMAs for filter
ema9  = ta.ema(close, 9)
ema21 = ta.ema(close, 21)
plot(ema9, color=color.aqua)
plot(ema21, color=color.orange)

// Simple Bullish FVG detection (illustrative)
bullFVG = low[2] > high[0]   // basic condition; refine in real use
plotshape(bullFVG, style=shape.triangleup, location=location.belowbar, color=color.new(color.green, 0), size=size.tiny, title="Bull FVG")

// Example confluence alert
bullConfluence = bullFVG and close > ema21
alertcondition(bullConfluence, "Bullish FVG + EMA Filter", "Potential long zone on {{ticker}}")
```

For full Order Block / advanced structure scripts, explore community open-source or build your own using `ta.pivothigh`/`ta.pivotlow` + arrays.

## Combining EMA 9/21 + SMC (Powerful Synergy)

- Use higher TF market structure + EMA alignment for **bias**.
- On lower TF, wait for liquidity sweep + CHOCH or BOS.
- Enter on retest of OB **that also aligns with or is supported by the 21 EMA**.
- Use the 9 EMA for micro-timing or trailing inside the SMC zone.
- Example setup: Daily bullish structure + price above 200 EMA. 4H liquidity sweep of equal highs + CHOCH. 15m bullish OB retest while 9 EMA crosses above 21 EMA.

This filters out low-quality SMC trades and adds visual momentum confirmation.

## Fundamental Knowledge Required

**Institutional Reality**:
- Markets are not random walks for large players. They need liquidity and will engineer moves to obtain it (stop hunts, fakeouts).
- "Smart Money" accumulates in quiet zones (Order Blocks) and distributes into strength/weakness.
- Retail traders' collective stops and breakout entries provide the fuel.

**Supply & Demand**:
- Imbalances (FVGs) get filled because price seeks efficiency.
- Large orders cannot be filled instantly without moving price — hence the need for pullbacks to blocks.

**Time & Session Dynamics**:
- Different sessions (Asian range, London, NY) have different liquidity characteristics. Killzones concentrate institutional activity.

**Probabilistic Nature**:
- SMC gives you zones and narratives with edge, not certainties. One good setup does not guarantee the trade.

## Mindsets for Trading EMA 9/21 + SMC Successfully

1. **Process Over Outcome**: Focus on identifying high-confluence A+ setups (structure + liquidity + block/FVG + EMA filter) and executing the plan flawlessly. P&L is a byproduct.
2. **Patience & Selectivity**: Most of the day or week there is no trade. Waiting for the full model (sweep + mitigation + confirmation) is what separates consistent traders.
3. **Respect Risk Above All**: Never risk more than 0.5–1% per trade. SMC's tight stop potential is meaningless if you over-leverage.
4. **Top-Down Thinking**: Always start with higher-timeframe structure and bias before zooming in.
5. **Accept Manipulation as Normal**: Liquidity sweeps and inducements will happen. Plan for them instead of getting trapped.
6. **Probabilistic Thinking**: A 60-70% edge setup still loses 30-40% of the time. String of losers is normal.
7. **Emotional Detachment**: Do not revenge trade after a stopped-out "perfect" SMC setup. Review it objectively later.
8. **Continuous Review & Adaptation**: Journal every trade with screenshots marking structure, OBs, FVGs, EMAs, and outcome. Refine what actually works on *your* instruments.
9. **Avoid Over-Complication**: Start with clean structure + 1-2 confluences (e.g., OB + EMA 21). Add more layers only after mastery.
10. **Long-Term Survival**: Trading is a marathon. Capital preservation and consistency beat home-run trades.

See also:
- [[Risk-Management-Fundamentals]]
- [[Trading-Psychology-and-Mindset]]
- [[EMA-9-21]]
- [[Market-Structure]]
- [[How-to-Read-Indicators]]
- [[Common-Indicator-Setups]]
- [[Writing-Strategies-Backtesting]] (for automating elements of this)

This content is synthesized from core ICT/SMC principles and practical trading application. Always backtest and forward-test on your specific markets before risking capital.
