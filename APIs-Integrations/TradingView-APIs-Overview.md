---
title: TradingView APIs Overview
tags: [api, overview, integration]
---

# TradingView APIs Overview

TradingView exposes several integration points. They are **not** a full data provider API.

## Primary Options

| Integration | Purpose | Key Docs |
|-------------|---------|----------|
| Webhooks (Alerts) | Push notifications from charts/alerts to your server | [[Webhook-Alerts]] |
| Charting Library (Advanced Charts) | Embed full-featured interactive charts in your app/site. You supply data. | [[Charting-Library-Integration]] |
| Widgets | Simple iframe embeds (hosted by TV) | Widget docs |
| Pine Script alerts | Trigger webhooks or notifications from custom logic | Pine notes |
| Broker API modules (in Charting Lib) | Connect your broker for order entry in embedded charts | Broker module docs |

## What is NOT Provided
- General public REST API for historical OHLCV data across symbols (use dedicated data vendors or your own ingestion).
- Direct execution API (partner with brokers instead).

## "For Our Use" Focus Areas
1. **Signal automation**: Custom Pine conditions → alert → webhook → bot / exchange API.
2. **Proprietary data visualization**: Feed your cleaned/derived data into beautiful TV charts via the library.
3. **Internal tools**: Dashboards, scanners, alert managers that leverage TV rendering engine.
4. **Education / sharing**: Embed charts in docs, blogs, or client reports.

See specific notes for implementation details and security considerations (2FA, passphrases, timeouts ~3s, specific IPs for webhooks).
