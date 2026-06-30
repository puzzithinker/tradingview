---
title: Market Structure
tags: [concepts, market-structure, smc, price-action, bos, choch]
---

# Market Structure

Market structure is the backbone of price action analysis and **Smart Money Concepts (SMC)**. It describes how price creates highs and lows over time, revealing the current trend, potential reversals, and where "smart money" is likely accumulating or distributing.

## Basic Building Blocks
- **Higher High (HH) + Higher Low (HL)** = Bullish / Uptrend structure.
- **Lower High (LH) + Lower Low (LL)** = Bearish / Downtrend structure.
- **Equal Highs/Lows** = Consolidation / ranging. Often liquidity pools.

Structure tells you the **narrative** of the market: who is in control (buyers or sellers) and whether that control is intact.

## Key Structure Events (SMC Terminology)

### Break of Structure (BOS)
- Continuation signal.
- In an uptrend: Price breaks the most recent **Higher High** and closes above it → confirms buyers still in control.
- In a downtrend: Breaks the most recent **Lower Low**.
- Implication: Trend is healthy. Look for pullbacks (to Order Blocks or EMAs) in the direction of the BOS.

### Change of Character (CHOCH) or Market Structure Shift (MSS)
- **Reversal signal**.
- In an uptrend: Price breaks the most recent **Higher Low** to the downside → first sign of potential trend change.
- In a downtrend: Breaks the most recent **Lower High** to the upside.
- Often occurs after a liquidity sweep or inducement.
- Stronger when accompanied by displacement (strong impulsive candle) and a Fair Value Gap.

### Internal vs External Structure
- **Internal** (minor swings): Used for precise entries and invalidation.
- **External** (major swing points): Used for higher-timeframe bias and major targets.

## How to Mark Structure on TradingView
1. Start from the left (oldest visible data) and work right.
2. Identify significant swing highs/lows (wicks or bodies — be consistent).
3. Draw lines or use the "Trend Line" / "Horizontal Ray" tools.
4. Update as new BOS/CHOCH form.
5. Use higher TF for "major" structure and lower TF for "minor" structure.

Many traders use Pine Script to auto-plot BOS/CHOCH (community scripts exist; you can code simple versions with `ta.highest` / `ta.lowest` and pivots).

## How Market Structure Aids Trading

**Provides Context & Bias**:
- Never fight the higher-timeframe structure.
- BOS = "with the trend" setups have higher probability.
- CHOCH = potential reversal or deep pullback; wait for confirmation (e.g., retest of broken level as new support/resistance).

**Clear Invalidation**:
- If you are long and price makes a CHOCH, your thesis is likely broken. Exit or tighten dramatically.

**Entry Timing**:
- After a BOS, expect a pullback to a demand zone / bullish Order Block / EMA.
- After CHOCH, the market often targets the opposite liquidity before continuing in the new direction.

**Risk Management**:
- Place stops beyond the most recent swing that would invalidate the structure (e.g., below the HL in an uptrend for longs).

## Common Pitfalls
- Marking every tiny wiggle as structure (use only meaningful swings).
- Ignoring timeframe hierarchy.
- Entering on BOS itself (often late); better on the subsequent pullback.
- Not updating structure in real time.

## Confluence with EMA 9/21
- Bullish structure + price holding above 21 EMA + 9/21 bull cross on lower TF = very strong long bias.
- CHOCH to the downside + price breaking below 21 EMA = strong warning for longs.

See [[Smart-Money-Concepts]], [[EMA-9-21]], [[How-to-Read-Indicators]].

## Fundamental Knowledge
Market structure reflects the battle between supply and demand. Trends persist because one side (institutions with large orders) is still absorbing the other side's liquidity. Structure breaks when that absorption fails or smart money has finished their campaign.

**Mindset**:
- Structure is **descriptive**, not predictive by itself. Use it to frame probabilities.
- Respect the structure even when it feels "obvious" — retail often fades structure too early.
- Patience: Wait for structure to confirm your idea before committing capital.
- Structure + liquidity + order flow concepts beat random indicator signals.

Related MOCs and notes: [[MOC-Indicators]], [[MOC-Strategies]], [[Smart-Money-Concepts]]
```