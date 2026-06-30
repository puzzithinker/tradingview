---
title: Datafeed API
tags: [api, datafeed, charting-library]
---

# Datafeed API (for Charting Library)

When using the self-hosted Charting Library, you must implement a datafeed that fulfills the contract the library expects.

## Core Responsibilities
- Provide symbol metadata (resolveSymbol)
- Deliver historical bars in the requested resolution range (getBars)
- Stream or poll for updates on the current bar (subscribeBars)
- Handle search if symbol search UI is enabled

## Typical Backend
- Your market data source (your DB, exchange WS/REST, aggregator).
- Expose via a simple API or directly implement JS that fetches.
- There is a UDF (Universal Datafeed) adapter that simplifies if you can match a specific REST shape.

## Important Concepts
- Bars are returned as arrays of `{ time, open, high, low, close, volume }`
- Time in Unix seconds (UTC usually).
- Handle different resolutions (1, 5, 15, 60, D, W...).
- Realtime: either push via callback or poll.

See full spec in https://www.tradingview.com/charting-library-docs/latest/connecting_data/Datafeed-API/

For most users wanting automation + signals, webhooks + hosted TV charts are simpler than full self-hosted library.
```

Add Chart Types concept.