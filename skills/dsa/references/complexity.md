# Complexity Analysis

## Algorithms

An algorithm is a finite set of steps that solves a computational problem. A
good one is **correct** (right output for every valid input), **finite**
(always terminates), and **efficient** (uses time and memory well). Time and
space often trade against each other.

**Time complexity** counts basic operations as a function of input size n. It
ignores hardware, so it is not wall-clock time. Input size depends on the
problem: element count, vertices plus edges, or number of bits.

**Space complexity** is the memory used as a function of n. Auxiliary space
is the extra memory beyond the input (temporaries plus the recursion stack).
Say which one is meant.

## Asymptotic notation

| Notation | Meaning | Definition (for all n ≥ n₀) |
| --- | --- | --- |
| O(g) | Upper bound | 0 ≤ f(n) ≤ c·g(n) |
| Ω(g) | Lower bound | 0 ≤ c·g(n) ≤ f(n) |
| Θ(g) | Tight bound | c₁·g(n) ≤ f(n) ≤ c₂·g(n) |

Example: f(n) = 2n² + 3n + 1 is Θ(n²) with c₁ = 2, c₂ = 6, n₀ = 1.

Bounds and cases are separate ideas. Best, average, and worst are cases (which
input); O, Ω, Θ are bounds on a function. "Worst case is Θ(n²)" is a valid
statement.

## Simplification rules

- Drop constants: O(2n + 1) → O(n).
- Drop lower-order terms: O(n² + n + 1) → O(n²).
- Sequential steps add: a loop over a then a loop over b is O(a + b).
- Nested steps multiply: a loop over b inside a loop over a is O(a·b).
- Different inputs keep different variables; don't call both n.
- A loop that halves (or doubles) its variable each time is O(log n).
- A loop with a fixed number of iterations is O(1).

## Growth classes

| Class | Name | Typical source |
| --- | --- | --- |
| O(1) | Constant | Index access, push, pop, arithmetic |
| O(log n) | Logarithmic | Binary search, balanced tree operations |
| O(n) | Linear | One pass over the input |
| O(n log n) | Linearithmic | Merge sort, heap sort, sort then scan |
| O(n²) | Quadratic | Two nested loops over the input |
| O(2ⁿ) | Exponential | All subsets, naive recursive Fibonacci |
| O(n!) | Factorial | All permutations |

## What input size allows

Assume about 10^8 simple operations per second.

| n up to | Complexity that fits |
| --- | --- |
| 10–12 | O(n!) |
| 20–25 | O(2ⁿ) |
| 500 | O(n³) |
| 10^4 | O(n²) |
| 10^6 | O(n log n) |
| 10^8 | O(n) |
| 10^18 | O(log n) or O(1) |

## Worked analyses

- Sum of 1..n: closed form `n(n+1)/2` is O(1); a loop is O(n).
- Linear search: O(1) best, O(n) worst.
- Binary search: the range halves each step, so n/2^k = 1 gives k = log₂ n
  steps, O(log n).
- Merge sort: T(n) = 2T(n/2) + O(n), which solves to O(n log n).
- Naive recursive Fibonacci: T(n) = T(n−1) + T(n−2) + O(1), O(2ⁿ).

## Data structure operations

| Structure | Access | Search | Insert | Delete |
| --- | --- | --- | --- | --- |
| Array | O(1) | O(n) | O(n) | O(n) |
| Sorted array | O(1) | O(log n) | O(n) | O(n) |
| Singly linked list | O(n) | O(n) | O(1) at head, O(n) elsewhere | O(1) at head, O(n) elsewhere |
| Stack | O(n) | O(n) | O(1) push | O(1) pop |
| Queue | O(n) | O(n) | O(1) enqueue | O(1) dequeue |
| Hash table (average) | n/a | O(1) | O(1) | O(1) |
| Hash table (worst) | n/a | O(n) | O(n) | O(n) |
| BST (average) | O(log n) | O(log n) | O(log n) | O(log n) |
| BST (worst, skewed) | O(n) | O(n) | O(n) | O(n) |
| AVL, red-black tree | O(log n) | O(log n) | O(log n) | O(log n) |
| Binary heap | O(1) peek | O(n) | O(log n) | O(log n) extract |

Linked list insert and delete are O(1) only once the position is known;
reaching it is O(n).

Sorting complexities are in [searching-sorting.md](searching-sorting.md).
