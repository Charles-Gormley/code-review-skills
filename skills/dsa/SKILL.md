---
name: dsa
description: Teach, implement, trace, and choose data structures and algorithms - complexity analysis, arrays, pointers and memory in C, stacks, queues, linked lists, trees (BST, AVL, red-black, heap), graphs (BFS, DFS), hashing, searching, sorting, recursion, and problem-solving techniques. Use for "explain this data structure", "implement a stack/queue/linked list/BST", "what's the time complexity", "which data structure should I use", "trace this sort", "convert infix to postfix", "calculate the array address", DSA exam or interview questions, and LeetCode-style problems.
---

# DSA

Data structures and algorithms, organised as a course: foundations first, then
linear structures, trees, graphs, hashing, searching and sorting, and
problem-solving techniques. The detail lives in the reference files; read the
one that matches the task.

## Reference files

| Task involves | Read |
| --- | --- |
| Big-O, best/average/worst case, input-size limits | [references/complexity.md](references/complexity.md) |
| Pointers, malloc/free, struct, union, array address formulas | [references/c-foundations.md](references/c-foundations.md) |
| Stack, queue, circular queue, deque, linked lists, infix/postfix/prefix | [references/linear-structures.md](references/linear-structures.md) |
| Tree terms and formulas, traversals, BST, AVL, red-black, heap | [references/trees.md](references/trees.md) |
| Graph representations, BFS, DFS, shortest paths, spanning trees | [references/graphs.md](references/graphs.md) |
| Hash functions, collision resolution, load factor | [references/hashing.md](references/hashing.md) |
| Linear, binary, interpolation search; all sorting algorithms | [references/searching-sorting.md](references/searching-sorting.md) |
| Recursion, divide and conquer, backtracking, DP, greedy, number theory | [references/techniques.md](references/techniques.md) |

## What kind of request is it

**Explain a concept.** Give the definition in one or two sentences, a small
concrete example, the operations with their complexities, and where it is
used. Draw small structures as ASCII diagrams. Compare with the nearest
alternative (array vs linked list, stack vs queue, AVL vs red-black) when
that is what makes the idea clear.

**Implement something.** Write complete, compilable code in the user's
language. Default to C when no language is given, since that is the language
of the course. Follow the code rules below.

**Trace an algorithm.** Show the state after every step in a table: the pass
number and array for a sort, the stack and output for an expression
conversion, the queue and visited set for BFS. Do the arithmetic for real;
never guess a trace.

**Analyse complexity.** State time and space, name the case (best, average,
worst), and show the reasoning: the loop counts or the recurrence.

**Choose a structure or algorithm.** Ask what operations dominate, then use
the table below. State the trade-off, not just the pick.

**Answer an exam question.** Define, explain, give the algorithm as numbered
steps, add a worked example, state the complexity. Match length to the marks:
one line for a definition, a full trace for "apply the algorithm to".

**Solve a problem (LeetCode style).** Restate the problem, note the input
size and what complexity it allows, start from the brute force, then improve
it. Name the technique used. Test on a small case and the edge cases.

## Choosing a structure

| Need | Use | Why |
| --- | --- | --- |
| Index access, fixed size | Array | O(1) access, contiguous memory |
| Frequent insert/delete at the ends or middle, unknown size | Linked list | O(1) relink once at the node, no shifting |
| Last in, first out: undo, call stack, expression evaluation | Stack | O(1) push and pop |
| First in, first out: scheduling, buffers, BFS | Queue (circular if array-backed) | O(1) enqueue and dequeue |
| Insert and remove at both ends | Deque | O(1) at both ends |
| Always take the smallest or largest | Heap (priority queue) | O(log n) insert and extract |
| Lookup by key, order irrelevant | Hash table | O(1) average |
| Lookup by key, sorted order or range queries | Balanced BST (AVL, red-black) | O(log n) guaranteed |
| Relationships, networks, routes | Graph | Adjacency list for sparse, matrix for dense |

## Code rules

These apply to all code; the C items fix gaps that are common in teaching
code.

- Check every `malloc`, `calloc`, and `realloc` result for `NULL`.
- Free everything allocated. Assign `realloc` to a temporary pointer first,
  so the original block is not leaked on failure.
- Check full before inserting into a fixed-size structure and empty before
  removing. Report overflow and underflow; never read or write out of bounds.
- Functions that change the head of a list take `struct Node **head`.
- Signal "not found" or "empty" with a clear sentinel (`-1`, `NULL`) or a
  status return, and say which.
- Compute a midpoint as `low + (high - low) / 2` to avoid integer overflow.
- Prefer a struct that holds the structure's state over global variables.
- Include a `main` with a small demonstration and show the expected output.
- Comment the non-obvious steps, not every line.

## Accuracy rules

- Θ is a tight bound, not "average case". Best, average, and worst are cases;
  O, Ω, and Θ are bounds. Any bound can describe any case.
- Say which convention is in use when it changes the answer: height counted
  in edges or nodes, levels starting from 0 or 1, array lower bound 0 or 1.
- Bubble sort is O(n) in the best case only with an early-exit flag.
- A BST is O(log n) only when balanced; the worst case is O(n).
- A modern machine runs roughly 10^8 simple operations per second. Use that
  to judge whether a complexity fits a time limit.
- C passes everything by value. Passing a pointer copies the address.
