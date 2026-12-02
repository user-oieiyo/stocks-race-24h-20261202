# stocks-race-24h-20261202

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/user-oieiyo/stocks-race-24h-20261202/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/user-oieiyo/stocks-race-24h-20261202/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A deterministic momentum + rotation bot for make.fun's "Race a tokenized stock trading bot live for 24 hours" bounty: a $243.75-per-symbol momentum core with a 3.5% trailing stop, plus a $25 hourly momentum-rotation sleeve that clears the race's 20-trade guardrail. It trades NVDAX, QQQX, SPYX and TSLAX on 1-minute bars from a $1,000 start.

## Run it

```sh
node main.ts
```

## Design

- **Core:** enters a symbol on 60-bar momentum ≥ +20 bps (buying strength, never a dip), $243.75 per symbol, 3.5% trailing stop below the peak, re-entry only on a fresh 120-bar momentum ≥ +50 bps after a stop-out.
- **Satellite:** a $25 sleeve rotating every 60 bars to the 120-bar momentum leader (or #2 when the leader is already held); sell on the rotation bar, buy the new leader the next bar once the proceeds have landed.
- **Deterministic:** every decision comes from the bar stream, the fills, and the account — no clock, no randomness. Satellite quantities are tracked exactly from fills, so a sell never exceeds what is held.

Verified on the frozen 24h dev window with the kit grader (see LEARNINGS.md in the build workspace): net PnL about +$4.7, ~50 trades, max drawdown ~1.4%.

---

<sub>Entered on [make.fun](https://make.fun/?ref=0t8gyphj&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
