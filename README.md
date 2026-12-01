# Tiny Checkers — Iron Dam

![Competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/juliocafefs/tiny-checkers/rank.svg)
![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/juliocafefs/tiny-checkers/reward.svg)

A complete English draughts (checkers) engine in at most 4 KB of Python 3,
written for the make.fun competition
[tiny-checkers-01-run-20261201](https://make.fun/competitions/tiny-checkers-01-run-20261201).

## How it plays

- 32-square bitboards with precomputed step/jump tables; move generation is a
  recursive capture walk, so forced multi-jumps come out as single moves.
- Negamax alpha-beta search with a transposition table, quiescence over
  capture sequences, principal-variation search, killer moves and a history
  heuristic for quiet-move ordering.
- Deterministic iterative deepening on a fixed node budget per move (never
  the clock), scaled by how many nodes the trial has already spent, so a
  replay of any trial reproduces the same moves.
- Evaluation: material (man 100, king 300), piece-square tables for men and
  kings, mobility, back-rank guards, and draw-clock pressure that pushes for
  progress while ahead and steers for the 40-ply draw while behind.

`main.py` is the whole engine; it talks to the make.fun environment over the
HTTP protocol described in the competition rules (POST /game, POST /move).
It is packed from a readable source file with the kit's own
`makefun compress`, and the source ships beside the entry's transcripts.

Local verification: the engine was played through the kit's practice
environment against the calibrated house ladder (random play up to
125k-node searches with endgame odds), and its move generation was
cross-checked against the environment's legal-move lists with zero
mismatches.

## License

MIT — see [LICENSE](LICENSE).
