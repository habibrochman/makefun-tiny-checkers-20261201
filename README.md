# Tiny checkers engine — make.fun bounty

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/habibrochman/makefun-tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/habibrochman/makefun-tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Python 3.13](https://img.shields.io/badge/python-3.13-blue)](https://www.python.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A checkers engine in at most 4,096 bytes of Python, built for the
[make.fun bounty "The strongest checkers engine in 4 KB of Python"](https://make.fun/bounty/tiny-checkers-01-run-20261201)
(`tiny-checkers-01-run-20261201`).

`main.py` is the whole engine: bitboard alpha-beta search with a
transposition table, capture quiescence and a fixed node budget per move
(never a clock, so replays match), plus a piece-square evaluation.
It talks to the env at `MAKEFUN_ENV_URL` only: `POST /game {}` serves
the game in play, `POST /move {"game": n, "move": "c3d4"}` plays a move,
and it exits when the env answers `{"status": "done"}`.

## The size rule

- `main.py` is at most 4,096 bytes as committed; the source is minified
  and compressed with the kit's makefun-compress/v1 LZMA stub
  (allowed by the rules).
- Python 3.13 standard library only. It reads no other file.
- The whole repository is at most 8,192 bytes, MIT licensed.

## Results

- Engine v2: bitboard alpha-beta search with a transposition table,
  killer/history move ordering, capture quiescence, and a fixed budget
  of 20,000 nodes per move (deterministic — never a clock).
- Practice trials (manual local replication of the kit's grade-local
  environment and scorer, not a grade-local result): trial-0 Elo 980,
  trial-1 Elo 974, mean ~977.
- `main.py` is 3,057 bytes, repacked with the kit's makefun-compress/v1
  LZMA stub.

## Grade it locally

From inside the competition kit:

    makefun grade-local --kit . --bot <this repository> --driver process
