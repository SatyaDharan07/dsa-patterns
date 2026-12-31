# DSA Patterns — Satya Dharan Kambhampati

Goal: master the interview patterns behind LeetCode Medium and Hard problems, pattern by pattern, in Java (primary) with notes on time/space complexity for every solution.

## The formula

There is no single official count, but the market lists converge:

- Blind 75 / NeetCode 150 group problems into about 18 topic patterns.
- Grokking-style pattern courses teach 16–28 patterns.
- A complete interview set, including advanced graph and design patterns, is **25 core patterns**.

**My formula: 25 patterns × 6 problems = 150 problems**
- Per pattern: 4 Medium + 2 Hard
- Pace options: 2/day = 75 days · 3/day = 50 days · 5/day = 30-day sprint
- Rule: never move to the next pattern until I can explain the template from memory and state when to use it.

## The 25 patterns

| # | Pattern | Recognize it when | Target |
|---|---------|-------------------|--------|
| 1 | Arrays & Hashing | duplicates, frequency, lookup | 4M + 2H |
| 2 | Two Pointers | sorted array, pair/triplet sum, palindrome | 4M + 2H |
| 3 | Sliding Window | longest/shortest subarray or substring | 4M + 2H |
| 4 | Prefix Sum | subarray sum queries, range sums | 4M + 2H |
| 5 | Binary Search | sorted, answer-space search, rotated array | 4M + 2H |
| 6 | Intervals | merge, overlap, meeting rooms | 4M + 2H |
| 7 | Stack & Monotonic Stack | next greater element, valid parentheses, histogram | 4M + 2H |
| 8 | Linked List | fast/slow pointers, reversal, cycle | 4M + 2H |
| 9 | Trees DFS/BFS | depth, path sum, level order, LCA | 4M + 2H |
| 10 | Trie | prefix search, word dictionary | 4M + 2H |
| 11 | Heap / Top K | kth largest, merge k lists, scheduling | 4M + 2H |
| 12 | Backtracking | subsets, permutations, combinations, N-Queens | 4M + 2H |
| 13 | Graphs BFS/DFS | islands, clone graph, flood fill | 4M + 2H |
| 14 | Topological Sort | course schedule, dependency order | 4M + 2H |
| 15 | Union Find | connected components, redundant connection | 4M + 2H |
| 16 | Shortest Path | Dijkstra, network delay, cheapest flights | 4M + 2H |
| 17 | DP 1D | climbing stairs, house robber, coin change | 4M + 2H |
| 18 | DP 2D / Knapsack | grid paths, LCS, edit distance, subset sum | 4M + 2H |
| 19 | Greedy | jump game, gas station, task scheduler | 4M + 2H |
| 20 | Bit Manipulation | single number, subsets via bits, XOR | 4M + 2H |
| 21 | Math & Geometry | primes, GCD, rotate matrix, pow(x,n) | 4M + 2H |
| 22 | Matrix Traversal | spiral, rotate, set zeroes, word search | 4M + 2H |
| 23 | String Matching | KMP, Rabin-Karp, anagram windows | 4M + 2H |
| 24 | Design Data Structures | LRU cache, min stack, randomized set | 4M + 2H |
| 25 | Advanced: MST, Segment Tree, Fenwick | min cost to connect, range sum queries | 4M + 2H |

## Daily routine

1. Pick the pattern. Read the template first.
2. Solve 2–3 LeetCode Medium/Hard problems from that pattern, timed 35 minutes each.
3. Write the solution in this repo under the pattern folder, with a short note: approach, template used, time/space complexity, mistake made.
4. Redo any failed problem after 3 days without looking.

## Repo structure

```
01-arrays-hashing/
02-two-pointers/
03-sliding-window/
...
25-advanced/
notes/            <- pattern templates and revision notes
```

## Progress

- [ ] Patterns completed: 0 / 25
- [ ] Problems solved: 0 / 150
