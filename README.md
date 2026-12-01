# Tiny checkers engine — make.fun bounty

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
  and zlib-compressed with a small unpacker (allowed by the rules).
- Python 3.13 standard library only. It reads no other file.
- The whole repository is at most 8,192 bytes, MIT licensed.

## Grade it locally

From inside the competition kit:

    makefun grade-local --kit . --bot <this repository> --driver process
