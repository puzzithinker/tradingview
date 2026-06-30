---
title: Charting Library Integration
tags: [api, charting-library, embed, js]
---

# Charting Library Integration

The **TradingView Charting Library** is a free (with approval), self-hosted JavaScript library that brings the full power of TradingView charts to your own application, using **your data**.

Distinction:
- **Widgets**: Simple hosted iframes (easy but limited control and data).
- **Charting Library**: Full control, self-hosted, connect your own datafeed.

## High-Level Steps
1. Apply for and download the library from TradingView (see https://www.tradingview.com/HTML5-stock-forex-bitcoin-charting-library/ or charting-library-docs).
2. Host the static files (JS, CSS, etc.) on your servers/CDN.
3. Implement a **Datafeed** object that responds to library calls:
   - `onReady`
   - `searchSymbols`
   - `resolveSymbol`
   - `getBars` (historical)
   - `subscribeBars` / `unsubscribeBars` (realtime)
4. Create widget instance passing your datafeed + options.
5. (Optional) Implement Broker module for order entry UI.

## Minimal Datafeed Skeleton (concept)
```js
const datafeed = {
  onReady: cb => cb({ supported_resolutions: ['1', '5', '15', '60', 'D'] }),
  resolveSymbol: (symbolName, onResolve, onError) => { /* return symbol info */ },
  getBars: (symbolInfo, resolution, from, to, onHistory, onError, first) => { /* fetch bars */ },
  subscribeBars: (symbolInfo, resolution, onTick, uid, onReset) => { /* realtime */ },
  unsubscribeBars: uid => { /* cleanup */ }
  // ... more methods
};

new TradingView.widget({
  container: 'chart-container',
  datafeed,
  interval: '60',
  symbol: 'YOUR:BTCUSD',
  // ... many other options
});
```

## Use Cases
- Custom trading terminals with proprietary data sources.
- Client portals showing your research with beautiful charts.
- Internal analytics apps.
- Mobile apps (via WebView + bridge).

## Resources
- Official docs: https://www.tradingview.com/charting-library-docs/
- Examples repo: https://github.com/tradingview/charting-library-examples
- UDF adapter available for simpler REST-based data sources.

See [[Datafeed-API]] note and [[TradingView-APIs-Overview]].
```

Add a couple more supporting notes.