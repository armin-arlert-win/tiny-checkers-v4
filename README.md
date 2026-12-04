# Tiny Checkers v4

[![competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/armin-arlert-win/tiny-checkers-v4/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/armin-arlert-win/tiny-checkers-v4/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A 4 KB Python checkers engine (English draughts, OpenSpiel dialect) that plays
the house ladder through the make.fun env.

## Engine

- Correct compulsory-capture move generation: every capture chain is recorded
  when it ends (crowning or not), verified against an independent naive
  generator (3,000 random positions, 0 mismatches) and perft 7/49/302/1469.
- PVS + transposition table + killer/history move ordering + LMR + reverse
  futility pruning + capture quiescence.
- Tapered evaluation (material, piece-square tables, endgame king
  centralisation and promotion race), re-distilled after the move-generation
  fix. Fixed node budget per move (never a clock), so live and replay agree.
- `main.py` is the kit `makefun compress` (LZMA) pack of `source.py`.

## Files

- `main.py` — the engine (2,999 bytes, packed)
- `source.py` — the readable source it was packed from
- `LICENSE` — MIT

<sub>Entered on [make.fun](https://make.fun/?ref=r8j1sy7t)</sub>
