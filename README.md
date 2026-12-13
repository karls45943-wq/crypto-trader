# Crypto Trader – Crypto Trading Bot for Windows (Coinbase, Binance, Kraken, Bybit, OKX and Alpaca paper trading)

### 👉 [Buy it on Gumroad – $79](https://karlstorm10.gumroad.com/l/msoobg)

[![Watch the video](https://img.youtube.com/vi/hWwbaHhOQuc/maxresdefault.jpg)](https://youtu.be/hWwbaHhOQuc)

▶️ [Watch the demo on YouTube](https://youtu.be/hWwbaHhOQuc) · [Download the demo video (MP4)](reklame_utkast7.mp4)

![Bot terminal showing a buy and sell](bot_buy_sell_terminal_en.gif)

![Screenshot of the bot terminal](bot_buy_sell_terminal_en.png)

*Real trade from the bot's log: BTC bought at 44,511.46, sold by ATR trailing stop at 49,183.53, +10.50%*

Crypto Trader is a rule-based crypto bot that trades on Coinbase Advanced Trade, Binance, Kraken, Bybit or OKX, or on Alpaca paper trading (spot only). It is a ready-to-run Windows program, so you do not need to install Python and you do not need to edit any files. It is built to buy dips inside the current price range and protect capital with ATR-based stops.

## How it works (v1.0.2)

1. **Setup.exe** is a settings window. Paste your license key and your exchange API keys, choose your exchange and press **Save changes**.
2. **Crypto Trader.exe** is the program window with a live log and **Start** / **Stop** buttons.
3. **Test mode is on by default**: the bot only logs trades and sends no real orders until you switch it off.

## What it does

- Trades BTC, ETH, SOL, XRP, LINK, AVAX, DOT and DOGE (editable list)
- Exchanges: Coinbase Advanced Trade, Binance, Kraken, Bybit, OKX and Alpaca paper trading (spot only: no futures, no margin, no withdrawals)
- Range buying: looks at the last 48 hours and buys only in the lower part of the range, after the price has turned up from the bottom
- Market trend filter: blocks new buys while BTC is below its 50-period average on the 4-hour chart
- Hard stop: based on ATR (2 × ATR, minimum 6 %, maximum 15 %)
- Trailing stop: activates at a set profit (default +10 %) and only ever moves up, never down
- Limit orders for lower fees (maker fee instead of taker fee)
- Buy limits: max coins per hour and a waiting time between buys of the same coin
- Read-only live dashboard (`dashboard.exe`) showing open positions, profit/loss, trailing stops and the latest trades. It only reads the bot's own files and never places, changes or cancels an order
- Demo accounts: on Binance, Bybit and OKX it can trade with fake money on the exchange's own demo account
- The author runs it live on Coinbase

## Easy to set up

- Windows 10/11. No Python installation needed
- No file editing: everything is set in Setup.exe. Advanced users can still fine-tune 200+ options in the .env file
- Runs on your own PC, and your API keys stay on your PC
- Requires your Gumroad license key (1 personal license key per purchase) and your own API key from the exchange you use

## Important

This is a tool, not a promise of profit. Crypto is risky, and past results do not guarantee future results. Start in test mode and use money you can afford to lose.

---

This repository is only a product page. The program itself is sold on Gumroad (1 license key per purchase): [karlstorm10.gumroad.com/l/msoobg](https://karlstorm10.gumroad.com/l/msoobg)

Follow me on X for updates: [x.com/karlst45943](https://x.com/karlst45943)
