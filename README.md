# token-radar-01

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Deepsea-zyj/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Deepsea-zyj/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token launch radar: ranks 198 pre-token protocols by implied value. The value model calibrates a market-cap/TVL multiple per category from the snapshot's own 128 live protocols (global median 0.2138, category multiples 0.0406–0.7464), then adjusts for 7-day TVL growth and protocol age. It covers the full 40-protocol watchlist. Every row carries a 7-step farm plan with costs and time. The dashboard adds a chain breakdown strip (top chains by implied value), CSV export of the filtered board, search, category and chain filters, a watchlist-only toggle, sortable columns, and a per-protocol detail view. The page makes no network calls.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=tqt2qvq1&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
