# Tiny Checkers Engine

![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ayangg88/tiny-checkers-01/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ayangg88/tiny-checkers-01/reward.svg)

Referral code: `ye9vf8mj`

## The entry

`main.py` is a complete English draughts (8x8 checkers) engine in under
4,096 bytes, standard library only. It plays the house ladder through
the env at `MAKEFUN_ENV_URL`, one game after another, and exits when the
trial is over.

## How it plays

- **Bitboards** for the 32 dark squares, with precomputed step/jump
  tables; compulsory capture, multi-jump with the same piece, crowning
  ends the move, no flying kings.
- **Search**: alpha-beta negamax with a transposition table, killer
  moves and history heuristic, capture quiescence, and iterative
  deepening to a **fixed node budget per move** — never a clock, so a
  replay plays the same moves.
- **Evaluation**: material (man 100, king 175) plus piece-square terms
  (advancement, centre, back-rank guard, king centralisation) and a
  trade term that rewards the side ahead as pieces come off.
- **Deterministic**: no randomness, no wall clock in the search; the
  same position always gets the same move.

## The size rule

`main.py` is packed from the readable source with the kit's own
`makefun compress` (LZMA stub); the source is shipped beside the
sessions by `makefun bundle`. The packed entry is 3,553 bytes, the
whole repository under the 8,192-byte cap, MIT licensed.

## Grade it locally

From the unpacked dev kit:

    makefun grade-local --kit . --bot <your repository> --driver process --worktree
