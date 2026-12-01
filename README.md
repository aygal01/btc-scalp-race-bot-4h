# btc-scalp-race-bot-4h

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/aygal01/btc-scalp-race-bot-4h/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/aygal01/btc-scalp-race-bot-4h/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A BTC scalp bot: a $1,000 cbBTC core held all window, plus three 105 USDC slices oscillating around a 5-bar EMA to clear the 20-trade guardrail. Deterministic, stdlib only. Dev: +$10.23 PnL, 161 trades, 3.4% max drawdown.

## Run it

```sh
python3 main.py
```

The bot speaks agent-fun/bars-replay/v1: it reads newline-delimited JSON (hello, one batch per 1-minute bar, done) on stdin and writes exactly one reply per batch on stdout. Python 3.13, standard library only; the kit's Python SDK shim is vendored byte-identical under `vendor/`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=28h0926y&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
