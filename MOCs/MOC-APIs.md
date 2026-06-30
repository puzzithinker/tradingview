---
title: MOC - APIs and Integrations
tags: [moc, api, webhook, charting-library, automation]
---

# MOC: TradingView APIs & Integrations

For developers and power users wanting to extend TradingView.

## Main Integration Points
- **Webhooks / Alerts**: Send HTTP POST from TradingView alerts to your server/bots. See [[Webhook-Alerts]]
- **Charting Library**: Free embeddable professional charts (host yourself + supply your datafeed). [[Charting-Library-Integration]]
- **Widgets**: Easy iframe embeds (less control).
- **Datafeed API** (for Charting Library): Implement JS callbacks to feed bars, realtime ticks.
- **Broker integrations**: Trade directly or via paper trading.
- **Pine Script as API surface**: Scripts can send alerts → webhooks.

## Key Use Cases ("for our use")
- Automated trading bots triggered by custom Pine conditions via webhooks.
- Custom dashboards / apps embedding high-quality TV charts with your proprietary data.
- Alert → Telegram / Slack / Discord / custom backend.
- Full trading terminal in your app using Advanced Charts + Broker module.
- Strategy signal export + risk management in external system.

## Limitations to Note
- TradingView does **not** provide a general public historical market data REST API for scraping (use your own sources or paid providers).
- Webhooks require paid plan + 2FA.
- Charting Library requires approval / download from TradingView.
- Rate limits, security (use passphrases in messages), IP allowlisting.

## Structure
- [[TradingView-APIs-Overview]]
- [[Webhook-Alerts]]
- [[Charting-Library-Integration]]
- [[Datafeed-API]]
- [[Building-Automation-with-Webhooks]]
- Broker / Paper Trading notes

See [[Pine-Script-v6-Introduction]] for alertcondition() and strategy alerts.
