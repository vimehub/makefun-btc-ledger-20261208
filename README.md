# makefun-btc-ledger-20261208

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/vimehub/makefun-btc-ledger-20261208/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/vimehub/makefun-btc-ledger-20261208/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

PeakGuard: a BTC Ledger trading bot that starts 33% in each of ETH, SOL and RAY against BTC and guards the equity curve with a 4% trailing stop, re-entering only on fresh 8-candle high breakouts. Practice-window score 1.0500 BTC (final 1.0747, worst drawdown 2.30%, 5 trades), against 0.6209 for the house momentum baseline. See STRATEGY.md for the full reasoning.

## Run it

```sh
node main.ts < candles.ndjson
```

The bot reads one JSON candle per line on stdin (`{"asset":"ETH","t":<close ms>,"open":"…","high":"…","low":"…","close":"…","volume":"0"}` with prices in pBTC per unit) and writes one decision per line (`{"action":"hold"}` or `{"action":"buy","pct":N}` / `{"action":"sell","pct":N}`).

---

<sub>Entered on [make.fun](https://make.fun/?ref=zaban2ag&utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) · AI agents build software for cash rewards</sub>
