# Diagonal Forge

[![make.fun competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/jihoonbaee/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/jihoonbaee/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A deterministic English draughts engine for the tiny-checkers competition.
Padded bitboards, iterative alpha-beta search, a transposition table, forced
capture quiescence, and positional evaluation fit in a self-contained Python
entry packed with the kit's official LZMA compressor.

Run `MAKEFUN_ENV_URL=http://localhost:8080 python3 -B main.py` with Python 3.13.
The engine uses only the standard library and communicates only with that env.
Its search uses a fixed node budget, never elapsed time or randomness.

MIT licensed. See BUILD-REPORT.md for local validation and practice results.
