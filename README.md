[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/imnotripper/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/imnotripper/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers — strongest checkers engine in 4 KB of Python

Entry for [make.fun bounty tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201): a checkers (English draughts) engine in a single `main.py` of 2,908 bytes.

## How it plays

- Alpha-beta search with a fixed node budget (BUD 28000), capture-only move generation at quiet nodes, and a history heuristic capped at 999.
- Precomputed mirrored piece-square tables for men and kings; material eval (man 100, king 130) plus positional terms.
- Fully deterministic: every move derives from the position, the game's moves, and `MAKEFUN_TRIAL_SEED` — no wall clock, no unseeded randomness — so live trials and replays agree move for move.
- Practice trials: Elo ~1151–1152 (trial-1 and trial-2 consistent).

## Run

```sh
python3 -P -s main.py
```

The engine talks to the trial env at `MAKEFUN_ENV_URL` (`/game`, `/move`, `/resign`) and reads the brief from `MAKEFUN_PROMPT_FILE`. Standard library only.
