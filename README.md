# aoc-2026-eucalypt

Advent of Code 2026 solutions in [eucalypt](https://github.com/curvelogic/eucalypt).

## Setup

Everything here needs eucalypt 0.16.0 or later. Install the latest as per
[eucalypt README](https://github.com/curvelogic/eucalypt#installation).

```sh
brew install curvelogic/homebrew-tap/eucalypt
# or
curl -sSf https://raw.githubusercontent.com/curvelogic/eucalypt/master/install.sh | sh
```

Everything here is a plain `eu` command, run from the repository root.

## Daily workflow

```sh
eu -I aoc.eu -t new -- 5 # to create day05/ from the template

# then paste the puzzle's example into day05/example.txt and input into day05/input.txt

eu test day05/day05.eu # to test examples, add --open for report in browser

eu day05/day05.eu -t part-1 # run part 1 against input

eu day05/day05.eu -t part-2 -S # with time, ticks, allocations and stack depth

eu test day* # run all days tests

eu check --strict lib/*.eu day*/*.eu   # type check without running
```


`eu` has no time limit of its own: wrap a run in `timeout 600 eu …` if
it might not finish. 

## Pre-prepped helpers

A pre-prepped set of utility functions based on previous years
requirements in `lib/`. Some may qualify for prelude one day.

Import modules as namespaces file, e.g.
`import: ["grid=../lib/grid.eu", "search=../lib/search.eu"]`.

| Module | Functions |
|--------|-----------|
| `parse.eu` | common text -> integer parsing requirements etc. |
| `grid.eu` | common functions for working with character grids |
| `search.eu` | BFS, Dijkstra, A* |
| `cycle.eu` | finding and exploiting cycles using dict cache |

Positions are `[row, col]` lists. Search nodes and cycle states can be any
dict key: numbers, strings, symbols, or lists of those. Each function's
documentation is in its source.
