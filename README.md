# Tiny Checkers — a 4 KB checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/narraalsava-oss/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/narraalsava-oss/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A strong English draughts (8x8 checkers) engine in at most 4,096 bytes of
Python 3.13, standard library only, written for the
[make.fun tiny-checkers bounty](https://make.fun/c/tiny-checkers-01-run-20261201).

## How it plays

- Bitboard negamax with alpha-beta, fixed depth 9 via iterative deepening
  (5, 7, 9) under a 15,000-node budget per move — never a clock, so every
  trial replays byte-identically.
- Transposition table, TT-move / capture-count / killer / history ordering.
- Full capture quiescence: a leaf is never a position with a capture to make.
- Corrected evaluation: man 100, king ~135 (not 300), no per-rank bonus,
  plus back-rank and king-centralisation piece-square terms and a
  trade-when-ahead scaling.
- `main.py` is an LZMA-packed build of the readable source (packed with the
  kit's `makefun compress`); the readable source is kept beside the build
  sessions, not in this repository.

## The game

It plays the house ladder through the env at `MAKEFUN_ENV_URL`
(`POST /game`, `POST /move`), one trial of up to 24 games, 360 seconds of
thinking for the trial. Run it as the trial does:

    python3 -P -s /bot/main.py

## License

MIT — see [LICENSE](LICENSE).
