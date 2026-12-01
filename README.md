# Rubik's Cube solver — 29 November 2026

![Rubiks Cube Solver](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)
![Rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/eloyaa/rubiks-cube-solver-01-run-20261129/rank.svg)
![Reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/eloyaa/rubiks-cube-solver-01-run-20261129/reward.svg)

A Rubik's Cube solver in one program (`main.ts`, Node 22, no dependencies): Herbert Kociemba's
two-phase algorithm, with the move and pruning tables built at run time. It reads a set of ten
scrambled cubes (`/input/<id>/cube.txt`, 54 facelets each) and writes a solving move string for
each (`/output/<id>/solution.txt`) in the half-turn metric.

How it solves: phase 1 reaches the subgroup `<U, D, R2, F2, L2, B2>` (corners and edges
oriented, UD-slice edges in the slice), guided by the slice/twist and slice/flip pruning
tables; phase 2 solves inside the subgroup, guided by the slice/corner-permutation and
slice/edge-permutation tables. The driver first takes the first solution of at most 22 moves,
then keeps searching for shorter ones within a fixed node budget per cube (20,000,000 nodes),
so the answer is deterministic — the same input always yields the same bytes — and the run
stays well inside the 60-second wall for the whole set.

Practice set (kit): average solution length 19.6 moves, score **658,015**; the house baseline
(first two-phase solution of at most 22 moves) scores 564,967 on the same set.

Entry for the [make.fun](https://make.fun) bounty
[rubiks-cube-solver-01-run-20261129](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129).
