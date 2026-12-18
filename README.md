# DSA & LeetCode Solutions

A personal collection of Data Structures and Algorithms (DSA) and LeetCode problem solutions in **Java** by [Vignesh Maddur](https://github.com/maddurvignesh).

Solutions are logged day-by-day in the `DAY 1` – `DAY 9` files. Most files contain several problems, and several problems include brute-force / better / optimal variants side by side.

---

## At a glance

| | |
| :--- | :--- |
| **Language** | Java |
| **Daily files** | 9 (`DAY 1` … `DAY 9`) |
| **Unique problems** | 52 LeetCode + GeeksforGeeks problems (53 entries — one GeeksforGeeks problem is duplicated in `DAY 6`, see Notes) |
| **Solution snippets** | 61 (including brute / better / optimal variants of the same problem) |
| **Topics covered so far** | Arrays, Strings, Linked Lists, Stacks (incl. monotonic stack), Recursion & DP basics, Backtracking, Binary Trees, Graphs (DFS) |

## Topics by day

| Day | Focus | Problems |
| :---: | :--- | :---: |
| [DAY 1](./DAY%201) | Arrays — two pointers, sorting, rotation, prefix/suffix | 5 |
| [DAY 2](./DAY%202) | Arrays — Kadane's, hashing/sorting, two pointers | 6 |
| [DAY 3](./DAY%203) | Strings + Linked List basics (reverse, slow/fast pointers, Floyd's cycle detection) | 9 |
| [DAY 4](./DAY%204) | Linked Lists (dummy node patterns) + Stacks (monotonic stack) | 8 |
| [DAY 5](./DAY%205) | Stack applications — RPN, next greater element pattern | 2 |
| [DAY 6](./DAY%206) | Recursion & DP basics — Fibonacci-pattern recurrences | 8 unique (9 entries) |
| [DAY 7](./DAY%207) | Backtracking & recursion — subsets/combination sum, coin change, maze DFS | 5 |
| [DAY 8](./DAY%208) | Binary Trees — traversals & DFS, Diameter | 7 LeetCode + 1 GeeksforGeeks |
| [DAY 9](./DAY%209) | Graphs — DFS on adjacency matrix (connected components) | 1 |

---

## Problems Solved

Time/space below describe the **best variant present in this repo** for each problem, as coded. Where a file contains multiple variants, the others are noted in the last column. `h` = height of the tree (worst case `O(n)`).

### DAY 1 — Arrays

| # | Problem | Pattern / Topic | Time | Space | Variants in file |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 283 | [Move Zeroes](https://leetcode.com/problems/move-zeroes/) | Two Pointers / Array | `O(n)` | `O(1)` | Optimal (labelled in file) |
| 217 | [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) | Sorting / Array | `O(n log n)` | `O(1)` | Sort-based only (no HashSet variant) |
| 189 | [Rotate Array](https://leetcode.com/problems/rotate-array/) | Reversal / Array | `O(n)` | `O(1)` | — |
| 238 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | Prefix / Suffix | `O(n)` | `O(n)` | Brute `O(n²)` + prefix/suffix |
| 75 | [Sort Colors](https://leetcode.com/problems/sort-colors/) | Counting Sort / Array | `O(n)` | `O(1)` | Labelled "73 Sort colours" in `DAY 1` — `sortColors` (0/1/2) is LeetCode 75, not 73 |

Solution file: [DAY 1](./DAY%201)

### DAY 2 — Arrays Continued

| # | Problem | Pattern / Topic | Time | Space | Variants in file |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 53 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | Kadane's Algorithm | `O(n)` | `O(1)` | — |
| 169 | [Majority Element](https://leetcode.com/problems/majority-element/) | Boyer–Moore Voting | `O(n)` | `O(1)` | Sort-based `O(n log n)` + Boyer–Moore (optimal) |
| 268 | [Missing Number](https://leetcode.com/problems/missing-number/) | Array / Linear Search | `O(n²)` | `O(1)` | Brute force only (nested search) |
| 42 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) | Two Pointers | `O(n)` | `O(1)` | — |
| 128 | [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | HashSet | `O(n)` | `O(n)` | Brute + sort-based `O(n log n)` + HashSet (optimal) |
| 242 | [Valid Anagram](https://leetcode.com/problems/valid-anagram/) | Sorting / Strings | `O(n log n)` | `O(n)` | Sort char arrays |

Solution file: [DAY 2](./DAY%202)

### DAY 3 — Strings & Linked Lists

| # | Problem | Pattern / Topic | Time | Space | Variants in file |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 796 | [Rotate String](https://leetcode.com/problems/rotate-string/) | String Matching | `O(n)` | `O(n)` | Try-all-rotations `O(n²)` + `s + s` contains (optimal) |
| 392 | [Is Subsequence](https://leetcode.com/problems/is-subsequence/) | Two Pointers / Strings | `O(n)` | `O(1)` | — |
| 206 | [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | Iterative Reversal | `O(n)` | `O(1)` | — |
| 876 | [Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/) | Slow / Fast Pointers | `O(n)` | `O(1)` | — |
| 142 | [Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/) | Floyd's Algorithm | `O(n)` | `O(1)` | — |
| 141 | [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | Floyd's Algorithm | `O(n)` | `O(1)` | — |
| 2095 | [Delete the Middle Node of a Linked List](https://leetcode.com/problems/delete-the-middle-node-of-a-linked-list/) | Slow / Fast Pointers | `O(n)` | `O(1)` | — |
| 160 | [Intersection of Two Linked Lists](https://leetcode.com/problems/intersection-of-two-linked-lists/) | Two Pointers (switching lists) | `O(m + n)` | `O(1)` | — |
| 83 | [Remove Duplicates from Sorted List](https://leetcode.com/problems/remove-duplicates-from-sorted-list/) | Linked List | `O(n)` | `O(1)` | — |

Solution file: [DAY 3](./DAY%203)

### DAY 4 — Linked Lists & Stacks

| # | Problem | Pattern / Topic | Time | Space | Variants in file |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 19 | [Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | Dummy Node + Two Pointers | `O(n)` | `O(1)` | — |
| 21 | [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | Dummy Node / Iterative Merge | `O(m + n)` | `O(1)` | — |
| 92 | [Reverse Linked List II](https://leetcode.com/problems/reverse-linked-list-ii/) | Sublist Reversal | `O(n)` | `O(1)` | — |
| 82 | [Remove Duplicates from Sorted List II](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/) | Dummy Node | `O(n)` | `O(1)` | — |
| 20 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | Stack | `O(n)` | `O(n)` | — |
| — | Next Greater Element (GeeksforGeeks) | Monotonic Stack | `O(n)` | `O(n)` | Reverse traversal |
| 1047 | [Remove All Adjacent Duplicates In String](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string/) | Stack | `O(n)` | `O(n)` | — |
| 735 | [Asteroid Collision](https://leetcode.com/problems/asteroid-collision/) | Stack | `O(n)` | `O(n)` | — |

Solution file: [DAY 4](./DAY%204)

### DAY 5 — Stack Applications

| # | Problem | Pattern / Topic | Time | Space | Variants in file |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 150 | [Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | Stack | `O(n)` | `O(n)` | — |
| 739 | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | Monotonic Stack | `O(n)` | `O(n)` | — |

Solution file: [DAY 5](./DAY%205)

### DAY 6 — Recursion & DP Basics

Most solutions in this file are the naive recursive form of a recurrence (no memoisation / tabulation yet), except Climbing Stairs which also has an iterative optimal version.

| # | Problem | Pattern / Topic | Time | Space | Variants in file |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 509 | [Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) | Recursion | `O(2^n)` | `O(n)` | Naive recursion only |
| 70 | [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | DP / Iteration | `O(n)` | `O(1)` | Iterative (optimal, listed twice) + naive recursion |
| — | Consecutive 1's not allowed (GeeksforGeeks) | Recursion | `O(2^n)` | `O(n)` | Same recurrence as the next row — appears twice in `DAY 6` |
| — | Binary String without consecutive 1's (GeeksforGeeks) | Recursion | `O(2^n)` | `O(n)` | Duplicate of the row above |
| — | Tiling Problem — 4×N board with 1×4 / 4×1 tiles (GeeksforGeeks) | Recursion `T(n) = T(n-1) + T(n-4)` | Exponential | `O(n)` | Standalone `Main` class with `main()` |
| 1137 | [N-th Tribonacci Number](https://leetcode.com/problems/n-th-tribonacci-number/) | Recursion | `O(3^n)` | `O(n)` | Naive recursion only |
| — | Friends Pairing Problem (GeeksforGeeks) | Recursion `f(n) = f(n-1) + (n-1)·f(n-2)` | Exponential | `O(n)` | Naive recursion only |
| 746 | [Min Cost Climbing Stairs](https://leetcode.com/problems/min-cost-climbing-stairs/) | Recursive DP (no memo) | `O(2^n)` | `O(n)` | — |
| 198 | [House Robber](https://leetcode.com/problems/house-robber/) | Recursive DP — pick / not-pick (no memo) | `O(2^n)` | `O(n)` | — |

Solution file: [DAY 6](./DAY%206)

### DAY 7 — Backtracking & Recursion

| # | Problem | Pattern / Topic | Time | Space | Variants in file |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 78 | [Subsets](https://leetcode.com/problems/subsets/) | Backtracking / Recursion | `O(n · 2^n)` | `O(n)` (+ output) | — |
| 90 | [Subsets II](https://leetcode.com/problems/subsets-ii/) | Sorting + Backtracking (skip duplicates) | `O(n · 2^n)` | `O(n)` (+ output) | Sorts first, skips same-level duplicates |
| 322 | [Coin Change](https://leetcode.com/problems/coin-change/) | Recursion (unbounded choices, no memo) | Exponential | `O(amount)` | Labelled "TLE approach recursion" in file — no DP/memoised variant yet |
| 39 | [Combination Sum](https://leetcode.com/problems/combination-sum/) | Backtracking (pick same index / skip to next) | Exponential | `O(target)` | Pick reuses the same index (unlimited copies) |
| — | Rat in a Maze (GeeksforGeeks-style, boolean variant) | DFS / Recursion (right & down only) | Exponential | `O(n + m)` | Simplified True/False reachability, not the GFG all-paths version; `1` = blocked cell, standalone `Main` with example maze |

Solution file: [DAY 7](./DAY%207)

### DAY 8 — Binary Trees & Graphs

| # | Problem | Pattern / Topic | Time | Space | Variants in file |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 144 | [Binary Tree Preorder Traversal](https://leetcode.com/problems/binary-tree-preorder-traversal/) | DFS / Recursion | `O(n)` | `O(h)` | Recursive |
| 94 | [Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/) | DFS / Recursion | `O(n)` | `O(h)` | Recursive |
| 145 | [Binary Tree Postorder Traversal](https://leetcode.com/problems/binary-tree-postorder-traversal/) | DFS / Recursion | `O(n)` | `O(h)` | Recursive |
| 100 | [Same Tree](https://leetcode.com/problems/same-tree/) | DFS / Recursion | `O(n)` | `O(h)` | — |
| 101 | [Symmetric Tree](https://leetcode.com/problems/symmetric-tree/) | DFS / Recursion | `O(n)` | `O(h)` | — |
| 543 | [Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) | DFS (single pass) | `O(n)` | `O(h)` | Optimal single-pass + brute force `O(n²)` |
| 112 | [Path Sum](https://leetcode.com/problems/path-sum/) | DFS / Recursion | `O(n)` | `O(h)` | — |
| — | DFS of Graph (GeeksforGeeks) | Graph DFS (adjacency list) | `O(V + E)` | `O(V)` | Recursive |

Solution file: [DAY 8](./DAY%208)

### DAY 9 — Graphs

| # | Problem | Pattern / Topic | Time | Space | Variants in file |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 547 | [Number of Provinces](https://leetcode.com/problems/number-of-provinces/) | Graph DFS (adjacency matrix) | `O(n²)` | `O(n)` | `DAY 9` has no heading — identified from `findCircleNum(int[][] isConnected)` |

Solution file: [DAY 9](./DAY%209)

---

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/maddurvignesh/DSA-leetcode.git
cd DSA-leetcode
```

### Repository Structure

Solutions are grouped by practice day. Each `DAY n` file is plain Java source text (no extension) containing several `Solution` class snippets for that day's problems — copy a snippet into a `.java` file (or a fresh LeetCode submission) to compile/run it. Snippets in the same file cannot be compiled together as-is, since they redefine `class Solution` (and rely on LeetCode/GeeksforGeeks-provided imports and node definitions such as `ListNode` / `TreeNode`).

```text
DSA-leetcode/
├── README.md
├── DAY 1    # Arrays
├── DAY 2    # Arrays continued
├── DAY 3    # Strings & Linked Lists
├── DAY 4    # Linked Lists & Stacks
├── DAY 5    # Stack applications
├── DAY 6    # Recursion & DP basics
├── DAY 7    # Backtracking & Recursion
├── DAY 8    # Binary Trees & Graphs
└── DAY 9    # Graphs (DFS)
```

> **Tip:** Adding a `.java` extension (for example, `283_Move_Zeroes.java`) enables syntax highlighting on GitHub and lets you compile directly with `javac`.

---

## Notes

- **DAY 1 labelling:** the "73 Sort colours" entry uses `sortColors` on values 0/1/2, which is LeetCode 75 (Sort Colors). LeetCode 73 is Set Matrix Zeroes.
- **DAY 6 duplicates:** Climbing Stairs' iterative solution is pasted twice, and "Consecutive 1's not allowed" / "Binary String without consecutive 1's" are the same GeeksforGeeks recurrence (`countStrings(n) = countStrings(n-1) + countStrings(n-2)`) listed under two names.
- **DAY 7:** Coin Change (322) is the naive recursion labelled "TLE approach" in the file (no memoisation/DP yet). Rat in a Maze is a simplified boolean variant — right/down moves only, returns whether the end is reachable — not GeeksforGeeks' all-paths version.
- **DAY 9** contains only code with no problem heading; it is LeetCode 547 (Number of Provinces).
- Brute-force variants are kept in the files where they were written (e.g. Product Except Self, Longest Consecutive Sequence, Diameter of Binary Tree) — the tables above report the best variant present.

## Contributing / Notes

This repository tracks my ongoing DSA practice and optimal solutions on LeetCode.
