---
title: Pine Script v6 Introduction
tags: [pinescript, v6, introduction]
---

# Pine Script v6 Introduction

Pine Script® is TradingView’s domain-specific language for creating custom indicators, strategies, and libraries. Scripts run on TradingView servers and can be added to any chart.

Current major version: **v6** (use `//@version=6`).

## What You Can Build
- Custom indicators (anything from simple MAs to complex dashboards, volume profiles, machine-learning style logic within limits).
- **Strategies** with full backtesting engine (orders, pyramiding, risk, performance metrics).
- Libraries (share reusable functions).
- Sophisticated alert logic via `alertcondition()`.

Over 150k community scripts published, many open source.

## Requirements & Limits
- Cloud execution → resource quotas (data requests, execution time, memory, script size).
- Designed to be accessible; not a general-purpose language.
- Historical + realtime bar processing (series model).

## First Steps (from official docs)
1. Use existing scripts via Indicators dialog or Community scripts page.
2. Read open-source code (Editors' Picks, built-ins, reputable authors).
3. Write your own: Open Pine Editor → New.

See full first steps: [[Pine-Script-Syntax-Basics]] and official Primer.

## Key Differences & New in Recent Versions (v5 → v6 highlights from community)
- Cleaner namespaces (`ta.sma`, `math.*`, etc.).
- Better arrays, matrices, maps.
- Enums for clean input options.
- Improved request.security and dynamic multi-symbol support.
- More drawing objects (boxes, lines, polylines, tables).
- Enhanced strategy features.

Always declare version at top.

## Basic Structure
```pinescript
//@version=6
indicator("My Awesome Indicator", overlay = true)

// inputs
// calculations using ta.*, request.*, etc.
// plots, shapes, tables, alerts
```

For strategies replace `indicator()` with `strategy()` and add order logic.

## How to Learn Fast
- Read built-in source (create working copy).
- Study Editors' Picks.
- Build tiny scripts daily.
- Backtest everything.
- Use the reference manual heavily.

See:
- [[Pine-Script-Syntax-Basics]]
- [[Writing-Your-First-Indicator]]
- [[Writing-Strategies-Backtesting]]
- Official: https://www.tradingview.com/pine-script-docs/welcome/
- Language reference: https://www.tradingview.com/pine-script-reference/v6/
