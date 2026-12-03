# Tiny checkers engine

Bitboard English draughts engine in Python 3.13 stdlib only.
`main.py` is the kit-packed (`makefun compress`) form of `src_engine.py`
in the working folder; the packed entry is 3,409 bytes (limit 4,096).

Design: 32-square bitboards, forced captures with multi-jumps, kings,
crowning ends the move. Alpha-beta with transposition table, killer +
history move ordering, capture-only quiescence, iterative deepening to a
fixed 20,000-node budget per move (never a clock, so replays match).
Eval: material (man 100, king 130) + house-style piece-square terms
(advance, centre, edge, back rank, king centralisation) + trade bonus.
Draw rules (40 quiet plies, 400 plies) are honoured in search.
The garbage collector is disabled and the transposition table is capped
at 500k entries: a collector pause once made a single move take 14.7 s
and cost a trial on time, which also broke replay determinism.

Local tests (2026-12-03, Python 3.13, kit `grade-local`, process driver):
- move-gen unit tests pass; 10/10 vs a random mover as Black.
- vs a checkers-lite-style depth-7 replica: 7/8 at a 12,000-node budget
  (king value 130; 175 and 300 scored lower in the same match).
- grade-local, 3 trials: Elo 1269, 1212, 1204 (mean ~1228; 2-trial run
  mean 1208, 90% interval 1183-1233). Every trial replayed byte for byte,
  no timeouts, no time losses. Thinking used 243-279 s of the 360 s trial
  clock; slowest single move 0.53 s (limit 10 s). About 55k nodes/s.
- For reference, the house ladder is depth-6 1087, depth-8 1235,
  nodes-32k 1285, nodes-125k 1385. The engine plays around the depth-8 /
  nodes-32k level and drew 6 of 9 games against nodes-125k in one trial.

No model calls, no other files read, no network except the env.
