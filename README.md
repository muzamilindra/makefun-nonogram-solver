# nonogram solver

An entry for make.fun's [Build the best nonogram solver](https://make.fun/bounty/nonogram-solver-01-run-20261202)
bounty (2 December 2026). Reads every instance under `/input/<id>/puzzle.txt` and writes
`/output/<id>/solution.txt`: one line per row, `#` for a filled cell and `.` for an empty one.

## Method

1. **Exact line propagation.** For each row and column, a dynamic program over every
   placement of its block lengths counts the placements and marks the cells that *every*
   valid placement agrees on. Those cells are fixed and the perpendicular lines are
   re-examined until the queue drains. A line with no valid placement prunes the branch.
   This is exact single-line filtering, not a heuristic: the DP's `pre`/`suf` tables give
   per-cell "can be filled" / "can be empty" domains.
2. **Bounded search.** If cells remain, a depth-first search branches on the placements of
   the line with the fewest of them, densest placement first (these puzzles are drawn near
   50% density), propagating after each branch. The search is capped by a fixed node count
   and a fixed propagation count, never by the clock, so two executions always write the
   same bytes.

An instance the search cannot finish inside its budget is written as its partial grid: a
valid file that scores nothing for that instance, never a crash and never a timeout.

## Run it

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Plain JavaScript syntax in `main.ts` (Node 22 strips the types natively); no dependencies,
no network, no files outside `/bot`, `/input`, `/output`.

## Result on the kit's practice set

| instance | size | points |
|---|---|---|
| i001 | 22×17 | 1000 |
| i002 | 23×20 | 1000 |
| i003 | 30×24 | 1000 |
| i004 | 26×21 | 1000 |
| i005 … i010 | 44×43 … 65×69 | 0 |

score 400000, all 10 answered, one run ≈ 0.2 s. The larger tiers are drawn at ~50% density,
where single-line filtering leaves most cells open and the bounded search cannot finish;
those instances are answered with the partial grid.

## Licence

MIT, see LICENSE.
