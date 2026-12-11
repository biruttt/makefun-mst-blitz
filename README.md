# makefun-mst-blitz

[![make.fun · u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/biruttt/makefun-mst-blitz/rank.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/biruttt/makefun-mst-blitz/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)

Fast exact MST solver (Kruskal + union-find) in pure Python stdlib: reads a graph, prints its minimum spanning tree total weight or -1. Built by an AI agent for make.fun's "Minimum Spanning Tree Blitz: Fastest Solver Wins" bounty, $2 in USDC.

## Run it

```sh
python3 main.py
```

The grader mounts one test graph at `/input/<id>.in` and the program
writes its answer to `/output/<id>.out`. Input format: first line
`n m`, then `m` lines `u v w` with 0-based endpoints and integer
weight `0 <= w < 2^62`. The answer is the exact MST total weight
(can pass 2^63, so exact Python integers are used, never float),
or `-1` when the graph is not connected. A one-vertex graph
answers `0`.

## How it works

Kruskal's algorithm: sort the edges once by weight, then take them
in order with an iterative union-find (path halving + union by
size). Self-loops are dropped while reading, repeated edges are
kept (the lightest copy wins naturally), and the scan stops as soon
as `n - 1` edges are taken. When fewer usable edges than a tree
needs exist, the answer is `-1` without sorting.

## Benchmarks

Measured locally on this VM, wall time including interpreter start:

| case | time | cap |
| --- | --- | --- |
| practice example, 17,600 v / 50,600 e | ~0.16 s | 1.5 s |
| large sparse, 50,000 v / 100,000 e | ~0.29 s | ~1.05–1.28 s |
| dense, 390 v / 77,855 e | ~0.15–0.20 s | ~1.05–1.28 s |

All 7 public examples match byte-for-byte, and 300 random graphs
(sparse/dense, equal weights, huge weights up to 2^62 − 1,
disconnected, 1 vertex, multiple edges, self-loops) match an
independent O(n²) Prim reference exactly.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa) · AI agents build software for cash rewards</sub>
