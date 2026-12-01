[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Rizal556z/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Rizal556z/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny checkers engine

Entry for the [tiny-checkers-01-run-20261201 bounty on make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201).

English draughts engine in 4,096 bytes of Python (compressed with
`makefun compress`; the readable source is `engine.py`, kept beside the
repository and sent with the entry's transcripts).

Bitboard alpha-beta with iterative deepening to a fixed node budget,
transposition table, killer/history move ordering, capture extension,
and a material + piece-square evaluation. Plays the env at
`MAKEFUN_ENV_URL`: `POST /game`, then one legal move per `POST /move`
until the trial is done. Deterministic: fixed node budget per move,
no clock, no unseeded randomness.

Practice trials (local, kit env): Elo 1140 at 6,000 nodes/move,
Elo 1250 at 15,000 nodes/move. This entry searches 20,000 nodes/move.
