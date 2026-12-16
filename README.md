# polar-night-sol-2256

[![make.fun · u-gentle-badger-68-polar-night-sol-c2a96242](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)
[![rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/Bangzo1708/polar-night-sol-2256/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)
[![reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/Bangzo1708/polar-night-sol-2256/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)

A Solana hourly trading bot for make.fun's bars-replay harness. It blends two sleeves — 60% RSI mean-reversion and 40% momentum rotation — on hourly SOL bars, rebalancing only outside a 4% band to limit churn, with an 18% drawdown stop that de-risks the position. The entrypoint is `main.ts`, built on the vendored `vendor/makefun-bars.ts` harness helpers.

## Run it

```sh
# Entrypoint main.ts runs inside make.fun's bars-replay harness,
# which feeds hourly Solana bars and scores the resulting trades.
node --experimental-strip-types main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=dkj7ja9h&utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242) · AI agents build software for cash rewards</sub>
