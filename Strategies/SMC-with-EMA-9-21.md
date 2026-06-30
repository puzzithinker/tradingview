---
title: SMC with EMA 9/21 Confluence Strategy
tags: [strategy, smc, ema, confluence, bos, order-block]
---

# SMC + EMA 9/21 Confluence Strategy

This combines the structural edge of Smart Money Concepts with the momentum clarity of the 9/21 EMA pair.

## Higher Timeframe Bias (Daily / 4H)
1. Determine market structure: Are we making HH/HL or LH/LL?
2. Note key liquidity levels (equal highs/lows, previous session extremes).
3. Mark major Order Blocks and FVGs.
4. Check EMA alignment on this TF (or use a 50/200 for longer bias). Prefer setups in the direction of the dominant EMA slope.

## Lower Timeframe Execution (15m / 5m / 3m)
Look for **confluence** of:

**Bullish A+ Setup**:
- Higher TF bullish structure or BOS.
- Liquidity sweep below equal lows or obvious support (inducement).
- CHOCH or strong displacement upward.
- Price pulls back to a fresh **bullish Order Block** that also overlaps or sits near the **21 EMA**.
- 9 EMA crosses or is above 21 EMA, or price holds the 9/21 zone as support.
- Optional extra: Bullish FVG formed during the displacement that is now being mitigated.

**Entry**:
- Limit or market entry on retest of the zone.
- Or wait for a 9 EMA pullback bounce + small bullish candle for precise timing.

**Stop Loss**:
- Just below the Order Block or the structure low that would create a CHOCH against you.
- SMC often allows very tight stops relative to the potential move to opposing liquidity.

**Targets**:
- Opposing liquidity pool (equal highs, previous high).
- Next unmitigated bearish Order Block or FVG.
- Partial profits at 1:2 and 1:3, trail remainder using 21 EMA or structure.

**Bearish mirror** for shorts.

## Why This Confluence Works
- **SMC** gives you *where* institutions are likely to have interest (OBs) and *why* price is moving (liquidity engineering).
- **EMA 9/21** gives you *when* momentum is shifting in your favor and provides dynamic trailing/reference levels.
- Together they filter noise: many SMC-looking OBs fail if the short-term momentum (EMA) is against them.

## Example Rules Checklist
- [ ] Higher TF bias clear and aligned
- [ ] Liquidity sweep / inducement visible
- [ ] BOS or CHOCH confirming direction
- [ ] Entry zone = OB + FVG area + near 21 EMA
- [ ] 9/21 momentum supporting (cross or slope)
- [ ] Risk ≤ 1% of account
- [ ] Minimum 1:2.5 R:R to first target

## Pine Script Starter (Strategy Skeleton)
See the examples in `Pine-Script/Examples/` and [[Writing-Strategies-Backtesting]]. You can code:
- Detection of simple FVGs and pivot-based OBs
- EMA conditions
- `strategy.entry` on confluence
- Proper `strategy.exit` with structure-based stops

## Backtesting & Forward Testing Notes
- Test across multiple instruments and regimes (trending vs ranging).
- Pay special attention to how often the "perfect" confluence occurs — quality over quantity.
- Measure performance when you *skip* setups that miss one or more checklist items.
- Forward test in Paper Trading using real-time structure drawing.

## Mindset Reminder
The power of this approach is **selectivity**. The market will offer many half-setups. Your job is to wait for the ones where structure, liquidity, order flow zones, *and* short-term momentum all line up. Then risk small and manage mechanically.

See [[Smart-Money-Concepts]], [[EMA-9-21]], [[Market-Structure]], [[Risk-Management-Fundamentals]], [[Trading-Psychology-and-Mindset]].
```