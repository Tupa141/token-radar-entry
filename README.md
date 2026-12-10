# token-radar-entry

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Tupa141/token-radar-entry/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Tupa141/token-radar-entry/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar (radar-2) — a pre-token protocol radar that reads a frozen DefiLlama snapshot, ranks every pre-token protocol by an implied value derived from its own TVL, 7-day growth, age with no token, category and chain count, and shows a concrete 8-step farm plan with cost and time for each protocol. The board covers all 40 watchlist protocols plus 186 early pre-token protocols below the $50M floor, ranked by implied value, with a live-token view set aside.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path-to>/snapshot.json
```

Then open `out/dashboard/index.html` in a browser. No network, no dependencies: Node 22 standard library only.

---

<sub>Entered on [make.fun](https://make.fun/?ref=npf2xj11&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
