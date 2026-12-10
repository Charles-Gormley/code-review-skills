# C Foundations for DSA

## Classification of data structures

- **Primitive:** int, float, char, boolean, pointer.
- **Non-primitive, linear:** array, linked list, stack, queue. Elements form a
  sequence.
- **Non-primitive, non-linear:** tree, graph. An element can link to several
  others.

Basic operations: traversing (visit each element once), searching, inserting,
deleting, sorting, merging (combining two sorted lists into one).

Arrays are homogeneous: every element has the same type. A struct is the
heterogeneous aggregate.

## Pointers

- Each byte has an address. Typical sizes: `char` 1, `int` 4, `float` 4,
  `double` 8, pointer 8 on a 64-bit system. Use `sizeof`; sizes vary by
  platform.
- `&x` is the address of x. `int *p = &x;` stores it. `*p` reads or writes x.
- `*` in a declaration declares a pointer; elsewhere it dereferences.
- Pointer arithmetic moves by whole elements: `p + 1` advances by
  `sizeof(*p)` bytes. `arr[i]` is `*(arr + i)`.
- Pointer to pointer: `int **pp = &p;`. Needed when a function must change
  the caller's pointer (for example, a list head).
- C passes arguments by value. Passing a pointer copies the address, which
  lets the function modify the target.
- Initialise pointers. Use `NULL` for "points nowhere" and check before
  dereferencing.

Pitfalls: dereferencing an uninitialised or `NULL` pointer, going past the
end of an array, using memory after `free` (dangling pointer), returning the
address of a local variable.

## Static and dynamic memory

| | Static (stack) | Dynamic (heap) |
| --- | --- | --- |
| Size decided | At compile time | At run time |
| Lifetime | Until the function returns | Until `free` is called |
| Resizable | No | Yes, with `realloc` |
| Access | By name | Only through a pointer |
| Order | Last in, first out | Any order |

## Allocation functions (`<stdlib.h>`)

| Function | Does | Contents |
| --- | --- | --- |
| `malloc(size)` | Allocates `size` bytes | Indeterminate |
| `calloc(n, size)` | Allocates `n × size` bytes | Zeroed |
| `realloc(p, size)` | Resizes a block, may move it | Old data kept |
| `free(p)` | Releases the block | n/a |

```c
int *a = malloc(n * sizeof *a);
if (a == NULL) { /* handle failure */ }

int *tmp = realloc(a, 2 * n * sizeof *a);
if (tmp == NULL) { free(a); /* handle failure */ }
a = tmp;

free(a);
a = NULL;
```

- Always check for `NULL`.
- Never write `p = realloc(p, ...)`: on failure the original block leaks.
- `realloc(NULL, size)` behaves like `malloc(size)`.
- Passing `free` a pointer it did not allocate, or freeing twice, is
  undefined behaviour. `free(NULL)` is safe.
- A growable array doubles its capacity when full, which makes appends O(1)
  amortised.

How an allocator works inside: each block has a header (size, free flag,
links to neighbouring blocks). `malloc` finds a free block that fits, splits
it if it is much larger, or extends the heap. `free` marks the block free and
merges it with free neighbours.

## Structures and unions

```c
typedef struct {
    char name[20];
    int age;
} Person;

Person p;       p.age = 30;      /* dot for a variable */
Person *q = &p; q->age = 31;     /* arrow for a pointer */
```

- A struct groups members of different types; each has its own storage.
- Members cannot be initialised inside the definition.
- Structs nest (`a.b.c`) and form arrays (`Person people[5]`).
- A **self-referential structure** contains a pointer to its own type. It is
  the basis of linked lists and trees:
  `struct Node { int data; struct Node *next; };`
- **Padding:** the compiler aligns members, so `sizeof` a struct can exceed
  the sum of its members. `{int, double, short}` is typically 24 bytes;
  `{double, int, short}` is 16. Order members largest to smallest to minimise
  padding. C never reorders members itself.
- A **union** stores all members in one shared block the size of its largest
  member. Only the member last written is valid. Only the first member can be
  given in a plain initialiser.

## Arrays in memory

Elements are contiguous. With base address B and element size w bytes:

**One dimension**, lower bound LB:

    Address(A[i]) = B + (i − LB) × w

**Two dimensions**, R rows and C columns, lower bounds LBr and LBc:

    Row-major:    B + ((i − LBr) × C + (j − LBc)) × w
    Column-major: B + ((j − LBc) × R + (i − LBr)) × w

C uses row-major order with lower bounds of 0.

**Three dimensions** `A[D][R][C]`, row-major, zero-based:

    Address(A[i][j][k]) = B + (i × R × C + j × C + k) × w

Worked example: `A1(1:8, 7:14)`, base 100, 4-byte elements, row-major. Find
`A1(4, 12)`. Columns = 14 − 7 + 1 = 8.

    100 + ((4 − 1) × 8 + (12 − 7)) × 4 = 100 + 29 × 4 = 216

Worked example: `A[5][4]`, base 1024, 2-byte elements, row-major. Find
`A[2][1]`.

    1024 + (2 × 4 + 1) × 2 = 1042

Number of elements in a declared array: `sizeof(arr) / sizeof(arr[0])`. This
does not work on a pointer or an array passed to a function.

## Array operations

- **Traverse:** visit index 0 to n−1. O(n).
- **Insert at position p:** shift elements p..n−1 one place right, starting
  from the end; store the value; increment n. O(n). Check capacity first.
- **Delete at position p:** shift elements p+1..n−1 one place left; decrement
  n. O(n).
- **Search:** linear O(n); binary O(log n) if sorted.

A **sparse matrix** is mostly zeros. Store only the non-zero entries as
(row, column, value) triplets, or as linked lists per row, to save space.
