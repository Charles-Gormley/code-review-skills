# Hashing

A hash function maps a key to an index in a table of M slots, giving O(1)
average insert, search, and delete.

A good hash function is fast to compute, deterministic, and spreads keys
uniformly across the table.

## Hash function methods

| Method | Rule | Example |
| --- | --- | --- |
| Division | h(k) = k mod M | 1320 mod 11 = 0 |
| Mid-square | Square the key; take the middle r digits | k = 50: 50² = 2500, middle two digits give 50 |
| Folding | Split the key into parts; add them; drop any final carry | 54321: 54 + 32 + 1 = 87 |
| Multiplication | h(k) = ⌊M × (k·A mod 1)⌋, 0 < A < 1 | k = 1234, A = 0.35784, M = 100: 1234 × 0.35784 = 441.57456; 0.57456 × 100 gives 57 |

- **Division:** one operation, very fast. Sensitive to M: choose a prime not
  close to a power of 2. Consecutive keys land in consecutive slots.
- **Mid-square:** most digits of the key affect the result. Squares of large
  keys can overflow.
- **Folding:** handles long keys easily. Different arrangements of the same
  parts collide.
- **Multiplication:** works with any M, so M can be a power of 2 for speed.
  A ≈ 0.618 (the golden ratio's fractional part) is a common choice.

For strings, combine characters with a polynomial:
`h = (h × 31 + c) mod M` for each character c.

## Collisions

A collision occurs when two keys hash to the same slot. Collisions are
unavoidable when there are more possible keys than slots.

### Separate chaining

Each slot holds a linked list of the keys that hash to it. Insert at the head
of the list; search and delete walk the list. The table never fills, and
deletion is simple. Costs a pointer per entry.

### Open addressing

All keys live in the table itself. On a collision, probe further slots, with
i = 0, 1, 2, …:

| Technique | Probe sequence | Weakness |
| --- | --- | --- |
| Linear probing | (h(k) + i) mod M | Primary clustering: long runs of filled slots |
| Quadratic probing | (h(k) + c₁·i + c₂·i²) mod M | Secondary clustering; may not visit every slot |
| Double hashing | (h₁(k) + i·h₂(k)) mod M | Costs a second hash |

For double hashing, h₂ must never be 0. A common choice is
h₂(k) = R − (k mod R), with R a prime smaller than M.

Deleting in open addressing: mark the slot as deleted (a tombstone) rather
than empty, or later searches stop too early.

Worked example, M = 10, h(k) = k mod 10, linear probing, inserting
23, 43, 13, 27:

- 23 goes to slot 3.
- 43 hashes to 3 (taken), goes to slot 4.
- 13 hashes to 3, then 4 (taken), goes to slot 5.
- 27 goes to slot 7.

## Load factor

    α = n / M    (stored keys / table slots)

- Chaining: an average search costs O(1 + α); α may exceed 1.
- Open addressing: α must stay below 1, and performance drops sharply past
  about 0.7.
- **Rehashing:** when α passes a threshold, allocate a larger table (about
  double, ideally prime) and reinsert every key. O(n) for that operation,
  O(1) amortised per insert.

## Complexity

| | Average | Worst |
| --- | --- | --- |
| Insert, search, delete | O(1) | O(n) |
| Space | O(n) | O(n) |

The worst case arises when all keys collide. Hash tables keep no order; use a
balanced BST when sorted order or range queries are needed.
