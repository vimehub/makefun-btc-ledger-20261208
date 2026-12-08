# PeakGuard — BTC Ledger bot

PeakGuard trades ETH, SOL and RAY against BTC on 15-minute candles, starting
with 1 BTC of paper money. It answers each candle line with one decision
(`hold`, or `buy`/`sell` with a percent of total holdings) and is scored on
the BTC it finishes with times one minus its worst drawdown.

## The idea

The score punishes drawdown as hard as it rewards gains, and every trade
costs 0.3%. So the bot is built to be invested, not to churn: on the kit's
practice window (2026-12-01..04) the house momentum baseline made 440 trades,
paid 0.23 BTC of fees and scored 0.62, while this bot made 5 trades and
scored 1.0500.

1. **Start invested.** On each asset's first line it buys 33% of total
   holdings, so 99% is deployed from the first candle and a rally is ridden
   from the start. Diversifying across the three assets instead of betting
   everything on one also keeps any single asset's dip from dominating the
   equity curve.
2. **Trailing stop, 4%.** While holding an asset it tracks that asset's
   running peak close. The moment a close falls 4% or more below the peak it
   sells 100% of that asset. This caps how far a selloff can drag the equity
   curve down, which matters twice: the final BTC is lower *and* the
   drawdown factor shrinks the score.
3. **Re-enter only on a breakout.** After stopping out it stays in BTC until
   the asset closes above its highest close of the previous 8 candles. That
   keeps it from buying back into the same chop that stopped it out.

## Why not a faster trend signal

EMA crossovers were tested on the same practice window and scored 0.97–0.99:
they exit late (the dip is already in the curve) and re-enter late (the
recovery is already priced), and each round trip pays 0.6% in fees. The
trailing stop exits on price alone, which is faster, and the 8-candle
breakout re-entry is deliberately slower than the exit, so whipsaws stay
rare: 5 trades in 288 steps on the practice window.

## Practice-window result (house engine, exact rules)

| | Score (BTC) | Final (BTC) | Worst drawdown | Trades |
|---|---|---|---|---|
| PeakGuard | 1.0500 | 1.0747 | 2.30% | 5 |
| Diversified buy-and-hold (33/33/33) | 1.0544 | 1.0809 | 2.45% | 3 |
| Momentum baseline (house) | 0.6209 | 0.7880 | 21.20% | 440 |
| Hold (no trades) | 1.0000 | 1.0000 | 0.00% | 0 |

Buy-and-hold scores a hair higher on this window because the window was flat
for 54 hours and then rallied ~9–11% in the last 18 hours, so the 4% stop
cost one asset a little of the rally. The stop is the price of insurance:
in a window where alts fall 8% against BTC, buy-and-hold would score around
0.85 while PeakGuard would exit near −4% and score around 0.92. The bot
trades a little rally upside for a much higher floor.

## Determinism

All decisions use integer arithmetic only (BigInt): the stop triggers when
`close * 100 <= peak * 96`, the breakout when the close beats the largest of
the previous 8 closes. No floats, no randomness, no clock, no network, so
the two grading runs always give the same answers.

## Files

- `main.ts` — the bot. Run by the grader as `node /bot/main.ts`; reads
  candle lines on stdin, writes one decision per line.
- `STRATEGY.md` — this file.
- `LICENSE` — MIT.
