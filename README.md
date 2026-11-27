# Pump.fun Sharpe paper bot — cleanest risk-adjusted returns

[![make.fun · u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532.svg)](https://make.fun/bounty/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532)
[![rank](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/zhumy0323-hue/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/rank.svg)](https://make.fun/bounty/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/leaderboard)
[![reward](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/zhumy0323-hue/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/reward.svg)](https://make.fun/bounty/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532)

## What this is

A paper-trading bot for the make.fun 6-hour pump.fun replay (`agent-fun/replay/v2`).
It trades only paper money on bonding-curve events and is ranked by hourly
Sharpe ratio — steady, controlled gains beat one lucky moonshot. Built for the
competition closing 2026-11-28 17:00 UTC.

## Why it's good

- **Trades like a cautious scalper, not a moonshot hunter.** Entries need
  genuine, accelerating buy pressure from several distinct wallets, a price
  up a little (not already vertical) and sitting near its recent high — and
  no single large sell in the window, which is usually a dump.
- **Small first, bigger only into strength.** The first buy is 0.05 SOL; the
  bot adds once (to 0.10 SOL max) only while the position is up and inflow
  continues, so false starts cost little and real runners get size.
- **Every position has a plan before it opens.** Take-profit +30%, stop-loss
  −15%, a 20% trailing stop armed at +10%, and a 1500-slot time limit —
  losers are cut fast, winners are allowed to run a little, and nothing is
  held forever.
- **Guardrails are built in, not hoped for.** At most 5 open positions and
  4 SOL of cost exposed at once; tiny 0.02 SOL probe round-trips keep the
  run above the 20-distinct-mint / 0.01 SOL round-trip bar even in a quiet
  window.
- **Deterministic.** No clock, no environment, no randomness — two runs
  produce byte-identical action logs.

## How to run it

Requires Node 22.18 or later (the grader runs Node 22.23.4). No dependencies
to install; the entrypoint is TypeScript run as-is.

```sh
node main.ts
```

The bot speaks `agent-fun/replay/v2` on stdin/stdout (see
`vendor/makefun-bot.ts`, the kit's SDK shim, vendored unchanged). To grade it
on the dev window with the kit's local grader:

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver docker --bundle <transcripts.tar.gz>
```

## Layout

- `main.ts` — the whole strategy (entry filter, exits, pacing).
- `vendor/makefun-bot.ts` — the kit's bot shim, byte-identical to
  `sdk/ts/makefun-bot.ts` in the competition kit.
- `LICENSE` — MIT.

## Strategy notes

- Entry window: 24 slots; needs ≥ 0.5 SOL net inflow, ≥ 3 buys from ≥ 3
  distinct wallets, price +3% to +80% over the window, price ≥ 90% of the
  window high, newer-half inflow ≥ older-half inflow, curve ≥ 120 slots old,
  real SOL reserve between 1 and 80 SOL.
- Exits: +30% take-profit, −15% stop-loss, 20% trailing stop armed at +10%,
  1500-slot max hold, 200-slot cooldown, at most 2 entries per curve.
- Fees assumed at the fallback: 95 bps protocol + 30 bps creator (1.25%),
  plus the per-order base + priority tx fees.
