# 👑 King Open Trade — Binance Futures Terminal by King Saqib

**🌐 Live: [king-footprint-live.vercel.app/opentick.html](https://king-footprint-live.vercel.app/opentick.html)** · X: [@CryptoGambler0](https://x.com/CryptoGambler0)

Paper **$100** balance, real Binance USD-M Futures live data (mark price, funding, bid/ask) — kuch fake nahi. Maker 0.02% / taker 0.05% fees, initial + maintenance margin, liquidation price, break-even, funding settlement, Cross/Isolated, 1–20x leverage, Market/Limit/Stop orders, Post Only / Reduce Only, live Binance filters (step/min notional). Sath me footprint BUY/SPOOF/SELL, CVD, Bulls/Bears + WMR probability bar, order block, FVG, VPVR. Real account abhi connected nahi — paper pehle, API secret browser me kabhi nahi. Based on OpenTick (MIT) by @RitOnchain.

---

# 👣 King Trading Footprint Live — by King Saqib

**🌐 Live demo: [king-footprint-live.vercel.app](https://king-footprint-live.vercel.app)** — opens in browser, no install, no API key, no account.

![Live](https://img.shields.io/badge/live-king--footprint--live.vercel.app-green) ![No API key](https://img.shields.io/badge/API%20key-not%20needed-blue) ![License](https://img.shields.io/badge/License-MIT-green) ![Paper first](https://img.shields.io/badge/demo-first-orange)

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

## How it works

```mermaid
flowchart LR
    A[Binance public trades] --> B[Footprint candles: buy vs sell per price]
    A --> C[CVD + delta]
    D[Order book depth] --> E[BUY / SPOOF / SELL bar]
    B --> F{Verdict + Bulls/Bears agree?}
    C --> F
    E --> F
    F -->|85% confirmation| G[Sound: BUY / SELL]
    F -->|signal weakens| H[Sound: CLOSE TRADE]
    F -->|disagree| I[WAIT]
```

Signal, confirmation and alert are separate: the verdict never places an order, and sound is a signal, not a guarantee.

**Install in one message** — send this to your AI assistant / developer:

```
Open https://king-footprint-live.vercel.app (no install), or clone https://github.com/kingsaqib25-code/king-trading-footprint-live and open index.html in Chrome.
```

## How to read it
- Left red = aggressive selling, right green = aggressive buying. Bigger number = stronger side.
- **Verdict vs Bulls/Bears:** verdict is this candle, Bulls/Bears is the bigger trend. Buying strong while Bears strong = bounce inside downtrend, not reversal.
- **Spoof check:** wall vanishes + price goes opposite = spoof. Wall gets eaten + price moves that way = real pressure.
- Sound is a signal, not an order. Always use a stop loss. Demo first.

## Data
Binance Futures public trades (real volume) + XAUUSD spot quotes. No API key, no account, no orders from this page.

## FAQ

**Will it make money?**
No promise. This page shows real traded volume and waiting orders so you decide with eyes open; spoofing, slippage and fast reversals still happen. Demo first, always a stop loss.

**Does it place trades?**
No. No account, no API key, no orders from this page.

## Related project
[One Click Gold Trader](https://github.com/kingsaqib25-code/-one-click-gold-trader) — free MT5 gold Expert Advisor.

MIT License. Educational tool, not financial advice.
