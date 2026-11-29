# BTC scalp race (4h) — dip ladder + paced clips

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/redsparksz/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/redsparksz/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Bot for `btc-race-4h-20261129-1500`: trades cbBTC/USDC on 1-minute bars,
$1,000 paper, long only. Ranked by net PnL on a live 4-hour window, with a
guardrail of at least 20 trades and max drawdown <= 25%.

## Why this design

One-minute cbBTC is a near random walk (1-min return std ~5.7 bps, 31%
flat bars), so no signal pays for itself at this horizon after the ~15 bps
round-trip cost (4 bps fee + 2 bps slippage + ~2 bps impact each way).
What does pay is (a) buying real dips in size and holding them through the
recovery, and (b) paying the minimum possible for the 20-trade guardrail.

## Two engines

**Dip ladder (profit engine).** Buys $125 tranches at 20 bps steps below
the 90-bar high (levels 20..160 bps, up to 8 tranches, $1,000 max) and
exits each at +200 bps or -200 bps, so a tranche bought in a sell-off rides
the whole bounce. Skips buys while the 240-bar return is below -250 bps
(no buying into a deeper crash) and keeps $110 cash in reserve for clips.

**Clips (trade-count engine).** One $110 clip at a time, sold at +20 /
-15 bps or after 8 bars. Fires on small dips (>= 3 bps below the 60-bar
high) and, when the 240-bar block pace falls behind, on a plain schedule,
so every block reliably clears 22 trades. $110 (not $100) so a clip that
hits its stop is still worth >= $100 at the latest close and its sell is
never rejected for below-minimum notional.

**Rally chase (one shot).** If no tranche is open and the 60-bar return
reaches +80 bps with the 240-bar return >= +60 bps, buys $150 once
(target +100 / stop -80 bps) so a rally-only window is not missed.

## Local grade (kit driver, process)

Dev window (24h, 1,440 bars, 28 Nov 15:00Z – 29 Nov 15:00Z):

- Net PnL **+$6.94**, 140 trades (22/22/22/22/23/30 per 240-bar block),
  win rate 0.50 on round trips, max drawdown 1.82%, fees $6.45.
  Two separate `grade-local` runs give the identical result_sha256
  (`54034af6…`), L1 regrade reproduced byte for byte.
- House baselines on the same window: buy-and-hold +$6.39 (1 trade, fails
  the guardrail), momentum +$6.06 (1 trade), ema-cross -$91.37,
  rsi-bollinger -$41.12, adx-momentum -$43.26.
- Per-240-bar-window standalone (cold start, as the race will be):
  flat windows -$1.07..-$1.77 (23–24 trades), crash window -$9.65,
  rally window +$7.25 (28 trades). Expected race PnL is regime-dependent;
  the design minimises cost and drawdown rather than chasing a top rank.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, stdlib only plus the
  vendored shim). Deterministic: integer math only, no clock, no
  randomness, no network, no files.
- `vendor/makefun-bars.ts` — byte-for-byte copy of the kit SDK shim.

## License

MIT — see `LICENSE`.
