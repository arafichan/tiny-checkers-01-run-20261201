# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/arafichan/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/arafichan/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python: negamax alpha-beta with a transposition table, iterative deepening on a fixed 30,000-node budget, capture quiescence, killer/history move ordering, and the house-style piece-square evaluation (man 100, king 130). The search is sized by nodes, never by a clock, so replays play the same moves. Practice trials against the house ladder (24 games each, kit env + scorer):

- trial-0, 35k nodes: Elo 1206 — but 2 games lost on time (clock exhausted), so the budget was cut
- trial-0, 22k nodes: Elo 1144, clean
- trial-1, 26k nodes: Elo 1137, clean
- trial-2, 30k nodes (submitted build): Elo 1172, clean, 295.5 s of the 360 s trial clock

Mean of the three clean runs is about 1151. The engine draws depth-8 and nodes-32k regularly and beats depth-6.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:18080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=0h1gy74e&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
