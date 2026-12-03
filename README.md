# DSA LeetCode Practice

A structured, concise collection of solutions and brief approaches for LeetCode DSA problems — built around a **Core 50** curated roadmap plus **Extra** practice problems, organized by pattern.

## Progress

**Total Solved:** `15` (`Core 50: 11 / 50` | `Extra: 4`)
**Core 50 Breakdown:** Easy `11 / 45` | Medium `0 / 5`

| # | Topic | Core 50 | Extra |
| :-: | :--- | :-: | :-: |
| 01 | [Arrays](./01-arrays/) | `5 / 5` | `0` |
| 02 | [Strings](./02-strings/) | `4 / 5` | `0` |
| 03 | [Hashing](./03-hashing/) | `1 / 10` | `0` |
| 04 | [Two Pointers](./04-two-pointers/) | `0 / 5` | `1` |
| 05 | [Prefix Sum & Sliding Window](./05-prefix-sum-and-sliding-window/) | `0 / 5` | `2` |
| 06 | [Stack](./06-stack/) | `0 / 5` | `0` |
| 07 | [Binary Search](./07-binary-search/) | `1 / 5` | `0` |
| 08 | [Linked List](./08-linked-list/) | `0 / 5` | `0` |
| 09 | [Trees & Graphs (BFS/DFS)](./09-trees-and-graphs/) | `0 / 5` | `0` |
| — | [Extra (Other Topics)](./extra/) | — | `1` |

## Repository Structure

```text
dsa-leetcode-practice/
├── README.md
├── 01-arrays/
│   ├── README.md
│   └── 1480-running-sum-of-1d-array/   # Core 50 & extra topic problems live here
│       ├── solution.<ext>
│       └── README.md                   # Brief approach & complexity
├── 02-strings/
├── ...
├── 09-trees-and-graphs/
└── extra/                              # Extra problems outside the 9 core topics
    └── README.md                       # (e.g. DP, Heaps, Backtracking, Greedy, Math)
```

> **Adding extra problems:** If a problem fits one of the 9 core topics, place its `<id>-<slug>/` folder inside that topic directory and list it under **Extra Problems** in both that topic's `README.md` and the table at the bottom of this file. For other topics, place it inside [`extra/`](./extra/).

## Core 50 Problem Checklist

### 01. Arrays

| # | Problem | Difficulty | Status | Solution | Approach |
| :-: | :--- | :-: | :-: | :-: | :--- |
| 1480 | [Running Sum of 1d Array](https://leetcode.com/problems/running-sum-of-1d-array/) | Easy | Solved | [Python](./01-arrays/1480-running-sum-of-1d-array/solution.py) | [Prefix sum accumulation](./01-arrays/1480-running-sum-of-1d-array/README.md) |
| 1672 | [Richest Customer Wealth](https://leetcode.com/problems/richest-customer-wealth/) | Easy | Solved | [Python](./01-arrays/1672-richest-customer-wealth/solution.py) | [Row-wise sum maximum](./01-arrays/1672-richest-customer-wealth/README.md) |
| 1929 | [Concatenation of Array](https://leetcode.com/problems/concatenation-of-array/) | Easy | Solved | [Py 1](./01-arrays/1929-concatenation-of-array/solution_1.py) / [Py 2](./01-arrays/1929-concatenation-of-array/solution_2.py) | [List concat / manual copy](./01-arrays/1929-concatenation-of-array/README.md) |
| 485 | [Max Consecutive Ones](https://leetcode.com/problems/max-consecutive-ones/) | Easy | Solved | [Python](./01-arrays/485-max-consecutive-ones/solution.py) | [Single-pass streak counter](./01-arrays/485-max-consecutive-ones/README.md) |
| 1295 | [Find Numbers with Even Number of Digits](https://leetcode.com/problems/find-numbers-with-even-number-of-digits/) | Easy | Solved | [Python](./01-arrays/1295-find-numbers-with-even-number-of-digits/solution.py) | [String digit-count check](./01-arrays/1295-find-numbers-with-even-number-of-digits/README.md) |

### 02. Strings

| # | Problem | Difficulty | Status | Solution | Approach |
| :-: | :--- | :-: | :-: | :-: | :--- |
| 1768 | [Merge Strings Alternately](https://leetcode.com/problems/merge-strings-alternately/) | Easy | Solved | [Python](./02-strings/1768-merge-strings-alternately/solution.py) | [Index-wise alternating merge](./02-strings/1768-merge-strings-alternately/README.md) |
| 58 | [Length of Last Word](https://leetcode.com/problems/length-of-last-word/) | Easy | Solved | [Python](./02-strings/58-length-of-last-word/solution.py) | [Strip and right-split last token](./02-strings/58-length-of-last-word/README.md) |
| 14 | [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/) | Easy | Solved | [Python](./02-strings/14-longest-common-prefix/solution.py) | [Vertical character scanning](./02-strings/14-longest-common-prefix/README.md) |
| 125 | [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) | Easy | Solved | [Python](./02-strings/125-valid-palindrome/solution.py) | [Two pointers skipping non-alphanumerics](./02-strings/125-valid-palindrome/README.md) |
| 392 | [Is Subsequence](https://leetcode.com/problems/is-subsequence/) | Easy | Pending | — | — |

### 03. Hashing

| # | Problem | Difficulty | Status | Solution | Approach |
| :-: | :--- | :-: | :-: | :-: | :--- |
| 217 | [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) | Easy | Pending | — | — |
| 242 | [Valid Anagram](https://leetcode.com/problems/valid-anagram/) | Easy | Pending | — | — |
| 387 | [First Unique Character in a String](https://leetcode.com/problems/first-unique-character-in-a-string/) | Easy | Pending | — | — |
| 383 | [Ransom Note](https://leetcode.com/problems/ransom-note/) | Easy | Pending | — | — |
| 1 | [Two Sum](https://leetcode.com/problems/two-sum/) | Easy | Solved | [Python](./03-hashing/1-two-sum/solution.py) | [One-pass complement hash map](./03-hashing/1-two-sum/README.md) |
| 205 | [Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings/) | Easy | Pending | — | — |
| 290 | [Word Pattern](https://leetcode.com/problems/word-pattern/) | Easy | Pending | — | — |
| 349 | [Intersection of Two Arrays](https://leetcode.com/problems/intersection-of-two-arrays/) | Easy | Pending | — | — |
| 350 | [Intersection of Two Arrays II](https://leetcode.com/problems/intersection-of-two-arrays-ii/) | Easy | Pending | — | — |
| 49 | [Group Anagrams](https://leetcode.com/problems/group-anagrams/) | Medium | Pending | — | — |

### 04. Two Pointers

| # | Problem | Difficulty | Status | Solution | Approach |
| :-: | :--- | :-: | :-: | :-: | :--- |
| 283 | [Move Zeroes](https://leetcode.com/problems/move-zeroes/) | Easy | Pending | — | — |
| 27 | [Remove Element](https://leetcode.com/problems/remove-element/) | Easy | Pending | — | — |
| 26 | [Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | Easy | Pending | — | — |
| 977 | [Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/) | Easy | Pending | — | — |
| 167 | [Two Sum II - Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | Medium | Pending | — | — |

### 05. Prefix Sum & Sliding Window

| # | Problem | Difficulty | Status | Solution | Approach |
| :-: | :--- | :-: | :-: | :-: | :--- |
| 1732 | [Find the Highest Altitude](https://leetcode.com/problems/find-the-highest-altitude/) | Easy | Pending | — | — |
| 724 | [Find Pivot Index](https://leetcode.com/problems/find-pivot-index/) | Easy | Pending | — | — |
| 303 | [Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) | Easy | Pending | — | — |
| 643 | [Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/) | Easy | Pending | — | — |
| 121 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | Easy | Pending | — | — |

### 06. Stack

| # | Problem | Difficulty | Status | Solution | Approach |
| :-: | :--- | :-: | :-: | :-: | :--- |
| 682 | [Baseball Game](https://leetcode.com/problems/baseball-game/) | Easy | Pending | — | — |
| 20 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | Easy | Pending | — | — |
| 1047 | [Remove All Adjacent Duplicates In String](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string/) | Easy | Pending | — | — |
| 844 | [Backspace String Compare](https://leetcode.com/problems/backspace-string-compare/) | Easy | Pending | — | — |
| 739 | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | Medium | Pending | — | — |

### 07. Binary Search

| # | Problem | Difficulty | Status | Solution | Approach |
| :-: | :--- | :-: | :-: | :-: | :--- |
| 704 | [Binary Search](https://leetcode.com/problems/binary-search/) | Easy | Solved | [Python](./07-binary-search/704-binary-search/solution.py) | [Iterative binary search](./07-binary-search/704-binary-search/README.md) |
| 35 | [Search Insert Position](https://leetcode.com/problems/search-insert-position/) | Easy | Pending | — | — |
| 69 | [Sqrt(x)](https://leetcode.com/problems/sqrtx/) | Easy | Pending | — | — |
| 367 | [Valid Perfect Square](https://leetcode.com/problems/valid-perfect-square/) | Easy | Pending | — | — |
| 34 | [Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) | Medium | Pending | — | — |

### 08. Linked List

| # | Problem | Difficulty | Status | Solution | Approach |
| :-: | :--- | :-: | :-: | :-: | :--- |
| 876 | [Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/) | Easy | Pending | — | — |
| 83 | [Remove Duplicates from Sorted List](https://leetcode.com/problems/remove-duplicates-from-sorted-list/) | Easy | Pending | — | — |
| 206 | [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | Easy | Pending | — | — |
| 21 | [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | Easy | Pending | — | — |
| 141 | [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | Easy | Pending | — | — |

### 09. Trees & Graphs (BFS/DFS)

| # | Problem | Difficulty | Status | Solution | Approach |
| :-: | :--- | :-: | :-: | :-: | :--- |
| 104 | [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | Easy | Pending | — | — |
| 100 | [Same Tree](https://leetcode.com/problems/same-tree/) | Easy | Pending | — | — |
| 226 | [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) | Easy | Pending | — | — |
| 733 | [Flood Fill](https://leetcode.com/problems/flood-fill/) | Easy | Pending | — | — |
| 102 | [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | Medium | Pending | — | — |

## Extra Problems

Additional problems solved beyond the Core 50 roadmap (both within the 9 core topics and in [`extra/`](./extra/)).

| # | Problem | Topic | Difficulty | Solution | Approach |
| :-: | :--- | :--- | :-: | :-: | :--- |
| 7 | [Reverse Integer](https://leetcode.com/problems/reverse-integer/) | Math | Medium | [Python](./extra/7-reverse-integer/solution.py) | [Digit-by-digit reversal with 32-bit overflow check](./extra/7-reverse-integer/README.md) |
| 239 | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | Sliding Window | Hard | [Python](./05-prefix-sum-and-sliding-window/239-sliding-window-maximum/solution.py) | [Monotonic decreasing deque of indices](./05-prefix-sum-and-sliding-window/239-sliding-window-maximum/README.md) |
| 42 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) | Two Pointers | Hard | [Python](./04-two-pointers/42-trapping-rain-water/solution.py) | [Two pointers tracking running left/right max](./04-two-pointers/42-trapping-rain-water/README.md) |
| 76 | [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) | Sliding Window | Hard | [Python](./05-prefix-sum-and-sliding-window/76-minimum-window-substring/solution.py) | [Sliding window with frequency counts (`have == need`)](./05-prefix-sum-and-sliding-window/76-minimum-window-substring/README.md) |
