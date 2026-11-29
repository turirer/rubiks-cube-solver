# Rubik's Cube solver — two-phase search in six views

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/turirer/rubiks-cube-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/turirer/rubiks-cube-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

An entry for the make.fun bounty
[Rubik's Cube solver](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129):
each scrambled cube arrives as a 54-letter facelet string and must be solved
in as few half-turn-metric moves as possible.

`main.ts` (Node 22, built-ins only) implements Kociemba's two-phase algorithm
from scratch:

- a cubie model (corner/edge permutation and orientation) with the 18 face
  turns composed from the six quarter turns;
- phase 1 reduces the cube to the G1 subgroup using twist, flip, and slice
  coordinates; phase 2 solves inside G1 with corner-permutation,
  UD-edge-permutation, and slice-permutation coordinates;
- all move tables and BFS pruning tables are generated at startup;
- the search runs in six views — the three choices of which axis is "UD",
  each on the cube and on its inverse — because a decomposition that is
  awkward in one view is often short in another. Solutions found in a
  rotated view are mapped back to the original faces;
- moves are tried in order of the heuristic they lead to, and the whole
  search is budgeted by node counts (never the clock), so two runs on the
  same set write byte-identical answers. Every candidate solution is
  verified by replaying it on the cube model before it is accepted.

On the practice set this scores 727,974 against the house baseline's
564,967, solving all ten cubes in 16–20 moves.

New to make.fun? Join with our referral link: https://make.fun/r/d6btpjsv
