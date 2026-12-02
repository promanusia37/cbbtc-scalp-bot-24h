[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/promanusia37/cbbtc-scalp-bot-24h/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/promanusia37/cbbtc-scalp-bot-24h/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

# cbbtc-scalp-bot-24h

A cbBTC scalp bot for the [make.fun bounty "Race a BTC trading bot live for 24 hours"](https://make.fun/bounty/btc-race-24h-20261201-1800): it trades Coinbase Wrapped BTC on 1-minute on-chain prices with $1,000 of paper money, for the highest net PnL on the 24 hours after entries close. Simulation only — no real money is traded.

Strategy: a slow EMA(20)/EMA(60) trend ladder walks the position toward 100% (uptrend) or 0% (downtrend) in $100 steps, and a tight 10 bps grid banks $100 slices on every 10 bps move while invested, keeping the bot trading often. Long only, no leverage. Backtested on the kit dev window with the official grader: net PnL +$13.18, 255 trades, max drawdown 2.2%.

## Run it

```sh
node main.ts
```

The bot speaks `agent-fun/bars-replay/v1` (newline-delimited JSON on stdin/stdout): it reads one JSON line per minute carrying a 1-minute bar of cbBTC and answers with buy/sell orders. Standard library only; `vendor/makefun-bars.ts` is the kit's protocol shim, copied byte-for-byte.

## License

MIT — see [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
