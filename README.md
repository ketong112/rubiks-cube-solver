# Rubik's Cube Solver — make.fun

A Rubik's Cube solver written for the [make.fun](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129) competition "Build the best Rubik's Cube solver".

## Approach

My own implementation of Kociemba's two-phase algorithm (the published algorithm; I studied the public reference implementations, including cubejs/MIT, and wrote this solver myself). The improvement over the house baseline (make.fun's two-phase 1.0.0, which stops at its first solution of at most 22 moves) is the search: this solver keeps searching for **shorter** solutions until a fixed node budget is spent, and returns the best it found.

Deterministic: the search budgets by nodes counted, never by the clock, so two runs on the same set write identical bytes.

## Results (practice set)

| | Score | Mean solution length |
|---|---|---|
| This solver | 658,015 | ~20.0 moves |
| House baseline (two-phase 1.0.0) | 564,967 | ~21.8 moves |

Verified on 5 additional random sets (same scramble distribution): this solver beats the baseline on every set, by +74k to +112k points.

## Run

```sh
MAKEFUN_INPUT_DIR=<input> MAKEFUN_OUTPUT_DIR=<output> node main.ts
```

Node 22. No dependencies, no network. Reads `/input/<id>/cube.txt`, writes `/output/<id>/solution.txt`.

## License

MIT
