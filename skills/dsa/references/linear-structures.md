# Linear Structures

## Stack

Last in, first out (LIFO). Insertion and removal happen only at the top. A
stack is an abstract data type: it can be built on an array or a linked list.

| Operation | Does | Time |
| --- | --- | --- |
| push | Add at the top | O(1) |
| pop | Remove and return the top | O(1) |
| peek | Return the top without removing | O(1) |
| isEmpty / isFull | Test the state | O(1) |

**Array implementation.** `top = -1` means empty. Full when
`top == MAX - 1`.

```c
#define MAX 100
typedef struct { int items[MAX]; int top; } Stack;

void init(Stack *s)          { s->top = -1; }
int  isEmpty(const Stack *s) { return s->top == -1; }
int  isFull(const Stack *s)  { return s->top == MAX - 1; }

int push(Stack *s, int x) {
    if (isFull(s)) return 0;          /* overflow */
    s->items[++s->top] = x;
    return 1;
}
int pop(Stack *s, int *out) {
    if (isEmpty(s)) return 0;         /* underflow */
    *out = s->items[s->top--];
    return 1;
}
```

**Overflow** is pushing onto a full stack; **underflow** is popping an empty
one.

**Dynamic array:** start small and double the capacity with `realloc` when
full. **Linked list:** the head is the top; push inserts at the head, pop
removes the head. No fixed capacity.

**Applications:** function calls and recursion, expression conversion and
evaluation, bracket matching, undo, browser back, reversing a sequence,
depth-first search.

## Expression notation

| Notation | Operator position | Example |
| --- | --- | --- |
| Infix | Between operands | `2 + 3 * 4` |
| Prefix (Polish) | Before operands | `+ 2 * 3 4` |
| Postfix (Reverse Polish) | After operands | `2 3 4 * +` |

Precedence, highest first: `^` (right-associative), then `* /`, then `+ -`
(left-associative). Postfix and prefix need no brackets.

### Infix to postfix

Scan left to right with an operator stack:

1. Operand: append to the output.
2. `(`: push.
3. `)`: pop to the output until `(`; discard the `(`.
4. Operator: while the stack top is an operator with higher precedence, or
   equal precedence and the new operator is left-associative, pop it to the
   output. Then push the new operator.
5. End of input: pop everything to the output.

Trace for `2 * 3 / (2 - 1) + 5 * 3`:

| Token | Stack | Output |
| --- | --- | --- |
| 2 | | 2 |
| * | * | 2 |
| 3 | * | 2 3 |
| / | / | 2 3 * |
| ( | / ( | 2 3 * |
| 2 | / ( | 2 3 * 2 |
| - | / ( - | 2 3 * 2 |
| 1 | / ( - | 2 3 * 2 1 |
| ) | / | 2 3 * 2 1 - |
| + | + | 2 3 * 2 1 - / |
| 5 | + | 2 3 * 2 1 - / 5 |
| * | + * | 2 3 * 2 1 - / 5 |
| 3 | + * | 2 3 * 2 1 - / 5 3 |
| end | | 2 3 * 2 1 - / 5 3 * + |

### Infix to prefix

1. Reverse the infix string, swapping `(` and `)`.
2. Convert to postfix, but pop only operators of strictly higher precedence
   (for left-associative operators).
3. Reverse the result.

### Postfix evaluation

Scan left to right with an operand stack:

1. Operand: push.
2. Operator: pop the right operand, then the left; apply; push the result.
3. End: the single value left is the answer.

`2 3 * 2 1 - / 5 3 * +` evaluates to 6, 1, 6, 15, then 21.
`3 5 4 * +` evaluates to 23.

For prefix evaluation, scan right to left; the first value popped is the left
operand. Handle multi-digit operands by tokenising, and check for division by
zero.

## Queue

First in, first out (FIFO). Enqueue at the rear, dequeue from the front. All
operations are O(1).

**Linear array queue.** `front = rear = -1` when empty.

- Enqueue: if `rear == MAX - 1`, full. If empty, set `front = 0`. Increment
  `rear`, store.
- Dequeue: if empty, underflow. Take `items[front]`. If `front == rear`, reset
  both to −1; otherwise increment `front`.

Its weakness: slots freed at the front cannot be reused until the queue
empties.

**Circular queue.** Indices wrap round, so freed slots are reused.

- Empty: `front == -1`
- Full: `(rear + 1) % SIZE == front`
- Enqueue: if empty, `front = 0`; then `rear = (rear + 1) % SIZE`; store.
- Dequeue: take `items[front]`; if `front == rear`, reset both to −1;
  otherwise `front = (front + 1) % SIZE`.

```c
#define SIZE 5
typedef struct { int items[SIZE]; int front, rear; } CQueue;

int isFull(const CQueue *q)  { return (q->rear + 1) % SIZE == q->front; }
int isEmpty(const CQueue *q) { return q->front == -1; }

int enqueue(CQueue *q, int x) {
    if (isFull(q)) return 0;
    if (isEmpty(q)) q->front = 0;
    q->rear = (q->rear + 1) % SIZE;
    q->items[q->rear] = x;
    return 1;
}
int dequeue(CQueue *q, int *out) {
    if (isEmpty(q)) return 0;
    *out = q->items[q->front];
    if (q->front == q->rear) q->front = q->rear = -1;
    else q->front = (q->front + 1) % SIZE;
    return 1;
}
```

**Deque (double-ended queue).** Insert and remove at both ends, O(1) each
with a circular array or a doubly linked list. Input-restricted: insert at
one end only. Output-restricted: remove from one end only.

**Priority queue.** The highest-priority element leaves first; ties leave in
arrival order. Normally a binary heap: peek O(1), insert and extract
O(log n). See [trees.md](trees.md).

**Applications:** CPU and disk scheduling, I/O buffers, breadth-first search
(queue); round-robin scheduling, streaming buffers (circular queue);
Dijkstra's algorithm, Huffman coding (priority queue); sliding-window
problems, undo and redo (deque).

## Stack vs queue

| | Stack | Queue |
| --- | --- | --- |
| Order | LIFO | FIFO |
| Ends used | One (top) | Two (front, rear) |
| Operations | push, pop | enqueue, dequeue |
| Pointers | top | front, rear |

## Linked list

A chain of nodes allocated on the heap. Each node holds data and a pointer to
the next node. `head` points to the first node; the last node's `next` is
`NULL`.

```c
struct Node { int data; struct Node *next; };
```

| | Array | Linked list |
| --- | --- | --- |
| Memory | Contiguous, fixed size | Scattered, grows as needed |
| Access by index | O(1) | O(n) |
| Insert/delete at front | O(n) (shifting) | O(1) |
| Extra memory | None | One pointer per node |
| Cache behaviour | Good | Poor |

### Types

- **Singly:** one `next` pointer; one-way traversal.
- **Doubly:** `prev` and `next`; two-way traversal, and O(1) deletion given
  the node. Costs an extra pointer.
- **Circular:** the last node points back to the first. Traverse with a
  do-while loop that stops on returning to the start.
- **Circular doubly:** both.

### Operations (singly)

```c
int insertStart(struct Node **head, int x) {           /* O(1) */
    struct Node *n = malloc(sizeof *n);
    if (!n) return 0;
    n->data = x;
    n->next = *head;
    *head = n;
    return 1;
}

int insertEnd(struct Node **head, int x) {             /* O(n) */
    struct Node *n = malloc(sizeof *n);
    if (!n) return 0;
    n->data = x; n->next = NULL;
    if (!*head) { *head = n; return 1; }
    struct Node *t = *head;
    while (t->next) t = t->next;
    t->next = n;
    return 1;
}

int deleteKey(struct Node **head, int key) {           /* O(n) */
    struct Node *cur = *head, *prev = NULL;
    while (cur && cur->data != key) { prev = cur; cur = cur->next; }
    if (!cur) return 0;
    if (prev) prev->next = cur->next; else *head = cur->next;
    free(cur);
    return 1;
}

void reverse(struct Node **head) {                     /* O(n) */
    struct Node *prev = NULL, *cur = *head, *next;
    while (cur) { next = cur->next; cur->next = prev; prev = cur; cur = next; }
    *head = prev;
}
```

- **Insert after a node p:** set `n->next = p->next` first, then
  `p->next = n`. The order matters; reversing it loses the rest of the list.
- **Search:** walk from the head; O(n).
- **Free a list:** save `next` before freeing each node.
- **Reverse a doubly linked list:** swap `prev` and `next` in every node,
  then make the old tail the head.

Common techniques: a dummy head node to remove special cases, slow and fast
pointers to find the middle or detect a cycle, keeping a tail pointer for
O(1) insertion at the end.
