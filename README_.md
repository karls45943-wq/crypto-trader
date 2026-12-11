# Crypto Trader – Crypto Trading Bot for Windows (Coinbase, Binance, Kraken, Bybit, OKX and Alpaca paper trading)

### 👉 [Buy it on Gumroad – $79](https://karlstorm10.gumroad.com/l/msoobg)

![Bot terminal showing a buy and sell](bot_buy_sell_terminal_en.gif)

▶️ [Watch the demo video](bot_reklame_live_en.mp4)

![Screenshot of the bot terminal](bot_buy_sell_terminal_en.png)

*Real trade from the bot's log: BTC bought at 44,511.46, sold by ATR trailing stop at 49,183.53, +10.50%*

Crypto Trader is a rule-based crypto bot that trades on Coinbase, Binance, Kraken, Bybit or OKX, or on Alpaca paper trading. You choose the exchange in the .env file. It is a ready-to-run Windows program (`cryptobot.exe`), so you do not need to install Python. It is built to buy dips inside the current price range and protect capital with ATR-based stops.

## What it does

- Trades BTC, ETH, SOL, XRP, LINK, AVAX, DOT and DOGE (editable list)
- Range buying: looks at the last 48 hours and buys only in the lower part of the range, after the price has turned up from the bottom
- Market trend filter: blocks new buys while BTC is below its 50-period average on the 4-hour chart
- Hard stop: based on ATR (2 × ATR, minimum 6 %, maximum 15 %)
- Trailing stop: activates at a set profit (default +10 %) and only ever moves up, never down
- Limit orders for lower fees (maker fee instead of taker fee)
- Buy limits: max coins per hour and a waiting time between buys of the same coin
- Test mode: log only, no real orders (`TEST_LOG_ONLY=true`)
- Read-only live dashboard (`dashboard.exe`) showing open positions, profit/loss, trailing stops and the latest trades. It only reads the bot's own files and never places, changes or cancels an order
- Demo accounts: on Binance, Bybit and OKX it can trade with fake money on the exchange's own demo account

## Easy to set up

- Every setting lives in one .env file, with a short comment explaining each line
- Runs in a visible PowerShell window on Windows, and you stop it safely by typing stop
- Windows 10/11. No Python installation needed
- Requires your Gumroad license key and your own API key from the exchange you use

## Important

This is a tool, not a promise of profit. Crypto is risky, and past results do not guarantee future results. Start in test mode and use money you can afford to lose.

---

This repository is only a product page. The program itself is sold on Gumroad (1 license key per purchase): [karlstorm10.gumroad.com/l/msoobg](https://karlstorm10.gumroad.com/l/msoobg)

Follow me on X for updates: [x.com/karlst45943](https://x.com/karlst45943)
