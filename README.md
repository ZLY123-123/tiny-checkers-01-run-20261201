# tiny-checkers-01-run-20261201

A 4 KB English draughts engine for the [make.fun checkers contest](https://make.fun/bounty/tiny-checkers-01-run-20261201). This branch is a development candidate, not a contest submission.

## Engine

36-bit ghost-square bitboards, iterative deepening with PVS, LMR and IIR, a transposition table, and capture-only quiescence. The evaluation uses back-rank defense, a self-play-derived piece-square table, and a taper near the 40-ply no-capture draw. Deterministic node allocation caps each move at 50,000 nodes and each trial at 30 million.

The packed `main.py` is **3,820 bytes**. Run it with Python 3.13 in the contest harness, which supplies `MAKEFUN_ENV_URL`.

## Local results

Two seeded local runs with the official referee scored **1442** and **1380** Elo (mean **1411**), with zero timeouts across 48 games. The longest trial used 239.875 seconds of thinking (360-second limit), and the slowest move took 1.132 seconds (10-second limit). These are local results, not a leaderboard rating. Full-trial exact replay checks for this candidate are still pending.
