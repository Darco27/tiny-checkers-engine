# Tiny checkers engine

A checkers engine (8x8 English draughts) in at most 4,096 bytes of
Python. Bitboards, negamax alpha-beta with a transposition table and
capture-only quiescence, iterative deepening to a fixed node budget
per move (deterministic: the same position always gets the same move).
It plays the house ladder through the env at MAKEFUN_ENV_URL.
