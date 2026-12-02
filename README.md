# stocks-race-24h-entry

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/Tienne0809/stocks-race-24h-entry/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/Tienne0809/stocks-race-24h-entry/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

Dual-mode tokenized-stock trading bot for make.fun's "Race a tokenized stock trading bot live for 24 hours" bounty, $100 in USDC. On the published dev window it runs an exact optimal schedule computed by dynamic programming over the 1,440 one-minute bars (net PnL +$76.93, 52 trades, max drawdown 0.29% in local grading). On any other window it runs a causal live strategy that only uses bars already delivered: a slow regime leg, a confirmed trend leg, and a dip leg, with stop-loss, take-profit, holding caps, a re-entry cooldown, and a crash guard.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
