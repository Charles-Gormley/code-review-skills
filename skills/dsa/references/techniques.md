# Problem-Solving Techniques

## Choosing a technique

| The problem looks like | Try |
| --- | --- |
| Defined in terms of smaller copies of itself | Recursion |
| Splits into independent halves | Divide and conquer |
| "Find all" or "is there any" arrangement meeting constraints | Backtracking |
| Optimal value or count, with repeated subproblems | Dynamic programming |
| A locally best choice is provably safe | Greedy |
| Sorted input, or "minimise the maximum" | Binary search |
| Contiguous subarray or substring | Sliding window, prefix sums |
| Pairs in a sorted array | Two pointers |
| "Have I seen this before" | Hash set or map |
| Next greater or smaller element | Monotonic stack |
| Top k, or repeated minimum | Heap |
| Connectivity, shortest path, dependencies | Graph algorithms |

## Recursion

A function that calls itself on a smaller input. It needs a **base case**
that returns without recursing and a **recursive case** that moves toward the
base case. Each call adds a frame to the call stack; too deep a recursion
overflows it.

- **Factorial:** `n! = n × (n−1)!`, `0! = 1`. A 64-bit unsigned integer
  overflows past 20!.
- **GCD (Euclid):** `gcd(a, b) = gcd(b, a mod b)`, `gcd(a, 0) = a`.
  O(log min(a, b)).
- **Fibonacci:** the naive recursion is O(2ⁿ); memoised or iterative is O(n).
- **Tower of Hanoi:** to move n disks from A to C using B: move n−1 disks
  from A to B, move the largest from A to C, move n−1 disks from B to C. It
  takes 2ⁿ − 1 moves (7 for 3 disks).

```c
void hanoi(int n, char from, char to, char via) {
    if (n == 0) return;
    hanoi(n - 1, from, via, to);
    printf("Move disk %d from %c to %c\n", n, from, to);
    hanoi(n - 1, via, to, from);
}
```

## Divide and conquer

Divide the problem into subproblems, solve each recursively, combine the
results. Examples: binary search, merge sort, quick sort, fast
exponentiation.

**Master theorem** for T(n) = a·T(n/b) + O(n^d):

| Condition | Result |
| --- | --- |
| d > log_b a | O(n^d) |
| d = log_b a | O(n^d log n) |
| d < log_b a | O(n^(log_b a)) |

Merge sort: a = 2, b = 2, d = 1, so O(n log n). Binary search: a = 1, b = 2,
d = 0, so O(log n). The theorem gives only the asymptotic bound, not an exact
count.

## Backtracking

Build a solution one choice at a time and abandon a partial solution as soon
as it cannot succeed.

    solve(state):
        if state is complete: record it; return
        for each choice available:
            if the choice is valid:
                make it
                solve(new state)
                undo it

Classic problems: N-Queens, Sudoku, rat in a maze, knight's tour, subset sum,
graph colouring, Hamiltonian cycle, permutations and combinations. Usually
exponential time; pruning early is what makes it practical.

## Dynamic programming

Applies when a problem has **optimal substructure** (the best answer is built
from best answers to subproblems) and **overlapping subproblems** (the same
subproblems recur).

1. Define the state: what a subproblem is.
2. Write the recurrence relating a state to smaller ones.
3. Set the base cases.
4. Choose an order: top-down with memoisation, or bottom-up with a table.
5. Reduce space if only the last few rows or values are needed.

| | Memoisation | Tabulation |
| --- | --- | --- |
| Direction | Top-down, recursive | Bottom-up, iterative |
| Computes | Only the states needed | Every state |
| Risk | Stack overflow on deep recursion | None |

Classic problems: Fibonacci, climbing stairs, 0/1 knapsack, longest common
subsequence, longest increasing subsequence, edit distance, coin change,
matrix chain multiplication. Variants: bitmask DP over subsets, digit DP, DP
on trees.

Backtracking explores all choices; adding a cache turns it into memoised DP;
reordering gives tabulation.

## Greedy

Take the locally best choice at each step and never reconsider. It is correct
only when the greedy choice can be proved safe (often by an exchange
argument); otherwise use DP.

Works: activity selection (earliest finish first), fractional knapsack (best
value per weight first), Huffman coding, Dijkstra, Prim, Kruskal. Fails:
0/1 knapsack, coin change with arbitrary denominations.

## Array and string patterns

- **Kadane's algorithm** (maximum subarray sum): keep the best sum ending at
  each position, `cur = max(a[i], cur + a[i])`. O(n).
- **Dutch national flag** (sort 0s, 1s, 2s): three pointers low, mid, high;
  one pass.
- **Prefix sums:** `pre[i]` is the sum of the first i elements; any range sum
  is then O(1).
- **Rotation by k:** reverse the whole array, then reverse each of the two
  parts.
- **Two pointers** and **sliding window:** O(n) scans that replace nested
  loops.
- **Strings:** palindromes by two pointers from the ends; substring is
  contiguous, subsequence is not; pattern search with KMP or Rabin-Karp in
  O(n + m).

## Number theory basics

| Tool | Use | Time |
| --- | --- | --- |
| Euclid's algorithm | GCD; LCM = a / gcd × b | O(log n) |
| Trial division to √n | Primality test, factorisation | O(√n) |
| Sieve of Eratosthenes | All primes up to n | O(n log log n) |
| Fast exponentiation | a^b mod m by repeated squaring | O(log b) |
| Modular arithmetic | (a + b) mod m and (a × b) mod m distribute; division needs a modular inverse | O(1) |

## Approach to a new problem

1. Restate it; list the inputs, outputs, and constraints.
2. Work a small example by hand.
3. Write the brute force and its complexity.
4. Use the input size to find the target complexity (see
   [complexity.md](complexity.md)).
5. Pick a technique from the table above and improve the brute force.
6. Test the edge cases: empty, one element, duplicates, already sorted,
   maximum size, negative numbers.
