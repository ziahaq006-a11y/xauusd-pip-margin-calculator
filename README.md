# XAUUSD Pip & Margin Calculator

A free browser-based XAUUSD (gold) pip value, position value, margin and stop-loss risk calculator. Open `index.html` in any browser — no build step, no signup, no server. All calculations happen locally in your browser.

Live version: https://elitegrouptrading.online/gold-pip-margin-calculator

## Who it is for

Beginners learning XAUUSD calculations — lot size, pip value, leverage and stop-loss risk — before practising on a demo account. Educational tool, not financial advice.

## What it calculates

- **Pip value ($ per pip)** = lots × $1
- **Position value ($)** = lots × 100 troy ounces × gold price
- **Estimated margin ($)** = position value ÷ leverage
- **Estimated stop-loss risk ($)** = pip value × stop-loss pips

Example: 0.01 lot, gold $4,000, leverage 1:2000, stop loss 20 pips → pip value $0.01, position value $4,000, margin $2.00, dollar risk $0.20.

## Assumptions (read this first)

These are this calculator's stated XAUUSD assumptions, not universal broker specifications:

- 1 standard lot = 100 troy ounces
- 1 pip = $0.01 price movement (so 1 lot = $1 per pip)
- USD-denominated account

Other brokers may use different contract specifications — always check your broker's XAUUSD specification in MT5. Actual margin and loss can differ because of broker margin rules, account currency, spread, commission and slippage.

## How to open and test it locally

1. Download or clone this repository.
2. Open `index.html` in a browser (double-click it).
3. Try the examples above: 0.01 lot at $4,000, 1:2000, 20 pips should show $0.01 / $4,000 / $2.00 / $0.20.

No licence is granted with this publication — the source is shared for inspection and transparency. You may view it; reuse, modification and redistribution are not licensed.

## Version

- Version 1.0.0 — 5 December 2026
- Matches the live calculator on elitegrouptrading.online (Gold Pip Value & Margin Calculator, v65).

By Elite Gold — demo-first gold trading education for Pakistan.
