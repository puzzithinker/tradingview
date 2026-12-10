---
title: Webhook Alerts
tags: [api, webhook, alerts, automation]
---

# Webhook Alerts

Webhooks let TradingView POST a message to any HTTPS endpoint you control when an alert triggers.

## Requirements
- Paid TradingView plan.
- 2FA enabled on your account.
- Secure HTTPS endpoint (ports 80/443 only; ~3s timeout).
- Allowlist TradingView IPs if your firewall is strict:
  - 52.89.214.238
  - 34.212.75.30
  - 54.218.53.128
  - 52.32.178.7

## How to Configure
1. Create your receiving endpoint (Flask, FastAPI, AWS Lambda, n8n, Make.com, etc.).
2. In TradingView: Create or edit Alert → enable "Webhook URL".
3. Paste your URL.
4. In "Message" box put plain text or (preferred) JSON.

Example message:
```json
{"action": "buy", "symbol": "{{ticker}}", "price": "{{close}}", "time": "{{time}}", "strategy": "RSI_MA_Cross"}
```

TradingView will send `Content-Type: application/json` if the body is valid JSON.

## Receiving Example (Python snippet)
```python
from flask import Flask, request
app = Flask(__name__)

@app.route('/tv-webhook', methods=['POST'])
def tv_hook():
    if request.is_json:
        data = request.get_json()
    else:
        data = request.get_data(as_text=True)
    print("Received:", data)
    # Validate passphrase if used
    # Execute logic: place order, notify Telegram, etc.
    return '', 200
```

Check `request.is_json` before parsing: in Flask 2.3 and later, accessing `request.json` on a non-JSON request raises HTTP 415, so an `or` fallback is never reached. This branch preserves JSON values such as `false` and `null`, while malformed JSON labelled `application/json` still returns HTTP 400. See the [Flask request API](https://flask.palletsprojects.com/en/stable/api/#flask.Request.get_json).

## Security
- Never put credentials in the message body.
- Use a secret passphrase in the JSON and validate server-side.
- Use HTTPS + auth (bearer tokens, HMAC if you control both sides).
- Log and monitor webhook deliveries in TV alert log.

## Common Patterns
- Trigger bots (buy/sell on exchange via their REST API).
- Notify via Telegram/Slack/Discord.
- Update a database or Google Sheet.
- Toggle state machines or risk parameters in a running system.
- Chain: TV → your server → broker.

See [[Building-Automation-with-Webhooks]] and [[Pine-Script]] notes for `alertcondition` usage.
```

Now Charting Library.