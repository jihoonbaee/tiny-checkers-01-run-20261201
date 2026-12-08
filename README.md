# Diagonal Forge II

[![make.fun competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/jihoonbaee/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/jihoonbaee/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A deterministic English draughts engine for the tiny-checkers competition.
Padded bitboards, iterative alpha-beta search with a transposition table,
forced-capture quiescence, and positional evaluation, packed with the kit's
official LZMA compressor. Search spends a fixed trial-wide node budget and
never reads the clock, so every run replays identically.

Run `MAKEFUN_ENV_URL=http://localhost:8080 python3 -B main.py` with Python 3.
The engine uses only the standard library and talks only to that env URL.

MIT licensed. See LICENSE.
