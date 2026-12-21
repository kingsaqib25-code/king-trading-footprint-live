# 👣 King Trading Footprint Live — by King Saqib

**🌐 Live demo: [king-footprint-live.vercel.app](https://king-footprint-live.vercel.app)** — opens in browser, no install, no API key, no account.

Built to catch **short-term and long-term momentum in futures trading** — made for **Godzilla trades**: quick in, quick out. See inside the candle, follow **live whale movement status**, spot spoofing, and know who is really buying or selling before you enter.

![Footprint V2 adjustable](screenshots/footprint-v2-adjustable.png)

## Features
- **Footprint candles** — SELL (Bid) | candle | BUY (Ask) per price row, POC highlighted, MAX block tagged
- **Order-book bar** — green BUY waiting value %, orange SPOOF %, red SELL waiting value %, smoothed, updated every second
- **Adjustable window** — every section drag-resizable, layout saved as your default view (desktop)
- **Verdict + sound alerts** — BUYING STRONG / SELLING STRONG, beep + voice BUY/SELL at 85% confirmation, CLOSE TRADE when signal weakens, mobile vibration
- **Bulls vs Bears (EMA 13)**, **CVD**, **VPVR** with POC / Value Area / LVN, per-second bid/ask table
- **Absorption detector** — heavy selling at the low but price refuses to fall
- **Coin search** any Binance USDT futures symbol + Oversold/Overbought scanner
- Spot + futures price with diff for the selected coin, PKT + UTC clocks, light/dark themes, mobile friendly with sticky spoof bar

## How to read it
- Left red = aggressive selling, right green = aggressive buying. Bigger number = stronger side.
- **Verdict vs Bulls/Bears:** verdict is this candle, Bulls/Bears is the bigger trend. Buying strong while Bears strong = bounce inside downtrend, not reversal.
- **Spoof check:** wall vanishes + price goes opposite = spoof. Wall gets eaten + price moves that way = real pressure.
- Sound is a signal, not an order. Always use a stop loss. Demo first.

## Data
Binance Futures public trades (real volume) + XAUUSD spot quotes. No API key, no account, no orders from this page.

## Related project
[One Click Gold Trader](https://github.com/kingsaqib25-code/-one-click-gold-trader) — free MT5 gold Expert Advisor.

MIT License. Educational tool, not financial advice.
