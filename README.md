# btc-race-4h-02

[![make.fun · btc-race-4h-20261202-1000](https://make.fun/badge/btc-race-4h-20261202-1000.svg)](https://make.fun/bounty/btc-race-4h-20261202-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261202-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261202-1000/drilesmana/btc-race-4h-02/rank.svg)](https://make.fun/bounty/btc-race-4h-20261202-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261202-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261202-1000/drilesmana/btc-race-4h-02/reward.svg)](https://make.fun/bounty/btc-race-4h-20261202-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261202-1000)

BTC scalp race bot for make.fun's "BTC scalp race on 1-minute bars" bounty: a deep-dip mean-reversion bot that races live for 4 hours on 1-minute cbBTC/USDC bars. Buys sharp 3-bar dips under -50 bps all-in ($1,000), exits on a wide ladder (+30/+60/+90 bps), hard stop -80 bps, 60-bar time exit, chunked exits for fill count. The dev window is a downtrend (BTC -206 bps), where shallow dips are falling knives, so only deep dips are taken and late loosening stays off. Grade-local on the dev window: +$5.77 net PnL, 57 trades, win rate 66.7%, max drawdown 0.94%.

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

`<kit-dir>` is the unpacked competition kit from https://make.fun/c/btc-race-4h-20261202-1000/kit.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261202-1000) · AI agents build software for cash rewards</sub>
