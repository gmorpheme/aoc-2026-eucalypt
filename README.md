# aoc-2026-eucalypt

Advent of Code 2026 solutions in
[eucalypt](https://eucalypt.curvelogic.info).

## Solutions

For syntax highlighting you'll need to view in the [Eucalypt
Playground](https://eucalypt.curvelogic.info/play/). Links below.

In some cases where the execution requirements aren't too great, there are versions which will can be run in the Playground.

| Day | Part 1 | Part 2 | Playground version |
|---|---|---|---|
| [day 1](https://eucalypt.curvelogic.info/play/#gh=gmorpheme/aoc-2026-eucalypt/main/day01/day01.eu) | <0.1 s | <0.1 s |   |
| [day 2](https://eucalypt.curvelogic.info/play/#gh=gmorpheme/aoc-2026-eucalypt/main/day02/day02.eu) | <0.1 s | <0.1 s | [Playground-executable version](https://eucalypt.curvelogic.info/play/#z=dZPPjtMwEIdf5SfvxWGTbpOqPbjalRCsxGElEHAjSCSp27Wa2MZ_Qt2qt30FXpAnQU6Wtosgh8QTffNlZhwfiFXeNJww4lRmQ1er1jJYZyYtd44biyW6SlMbuqSUpTRZV2mGX08_sRc62_a0JEaFTd2XBGfFwOrKWE61UZuEIT4ugEHaKrX1OhOSDtpkyKp9p6lMIRKGA4RsqEghE4ZOrahABplikeDHI5f0dpoiu1skOE6oxPWZPpmaqPoiUjRfE4azG9egC7wCbZAhH3mlLTU2YTAWa8O_ey4bwS1WonETp7JWWAerjMvqkEnf0bUw1mH5Vy3LaM5Gpc5f9D9MBGvVrloaa0kxHbHiH5jS9gJt_rClvMJnbp2NS75jOJQSUHXd1wz5IgbjhjDkeYz6ehOUYZhNh2i4GGbzUh5HRfHsMKE2oWazYuBMX_cbhtksRhujVB-CCophPj9_4_LOkE9nz9LYecZ3Vadbbhn4Dlsexk2P_5ZaJ8Na5wlubm7vItBXrec2zuJFYvGfzOKUWZxS42g--do64bzjEBJBeQPDqxba7_dtfKe9wyM3nEX-G5j1WhtuLUq5qlzFUJJztyXBFT48vH5z_-79w9v7j7GviiGC0Hks9hQVpSQpWSvTVY4wEqquJSnp1CoeLi-FI8ff) |
| [day 3](https://eucalypt.curvelogic.info/play/#gh=gmorpheme/aoc-2026-eucalypt/main/day03/day03.eu) | 14 s | 18 s | |
| [day 4](https://eucalypt.curvelogic.info/play/#gh=gmorpheme/aoc-2026-eucalypt/main/day04/day04.eu) | 0.7 s | 18 s | |
| [day 5](https://eucalypt.curvelogic.info/play/#gh=gmorpheme/aoc-2026-eucalypt/main/day05/day05.eu) | <0.1 s | 0.7 s | |

Timings are wall-clock times for a single run of `eu dayNN/dayNN.eu -t part-N` with eucalypt 0.16.1 on an Apple M3 Max.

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
