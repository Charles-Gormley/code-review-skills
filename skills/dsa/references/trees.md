# Trees

A tree is a non-linear, hierarchical structure of nodes joined by edges, with
one root and no cycles. Exactly one path joins the root to any node.

## Terms

| Term | Meaning |
| --- | --- |
| Root | The top node; it has no parent |
| Parent, child, sibling | A node directly above; directly below; sharing a parent |
| Leaf | A node with no children |
| Internal node | A node with at least one child |
| Ancestor, descendant | Any node on the path up to the root; any node below |
| Subtree | A node together with all its descendants |
| Degree of a node | Its number of children |
| Degree of a tree | The largest node degree in it |
| Depth of a node | Edges from the root to the node |
| Level | Depth, when the root is level 0 |
| Height of a node | Edges on the longest path down to a leaf |
| Height of a tree | Height of the root |

Conventions differ. Some texts count height in nodes and start levels at 1.
State the convention in use; the formulas below use edges and level 0.

## Binary tree types

Each node has at most two children.

- **Full (strict):** every node has 0 or 2 children.
- **Complete:** every level is full except possibly the last, which fills
  from the left.
- **Perfect:** every internal node has two children and all leaves are on one
  level.
- **Balanced:** at every node the two subtree heights differ by at most 1.
- **Degenerate (skewed):** every parent has one child; it behaves like a
  linked list.

## Properties

- Edges = n − 1 for a tree with n nodes.
- Maximum nodes at level l: 2^l.
- Maximum nodes for height h: 2^(h+1) − 1 (a perfect tree).
- Minimum nodes for height h: h + 1 (a skewed tree).
- Minimum height for n nodes: ⌈log₂(n + 1)⌉ − 1.
- A tree with L leaves has at least ⌈log₂ L⌉ + 1 levels.
- In any non-empty binary tree, leaves = (nodes with two children) + 1.
- In a full binary tree with i internal nodes: leaves = i + 1 and
  n = 2i + 1.

## Traversals

For a node N with left subtree L and right subtree R:

| Traversal | Order | Use |
| --- | --- | --- |
| Inorder | L, N, R | Sorted output from a BST |
| Preorder | N, L, R | Copying a tree, prefix expressions |
| Postorder | L, R, N | Deleting a tree, postfix expressions |
| Level order | Level by level | Uses a queue (BFS) |

```c
void inorder(struct Node *r) {
    if (!r) return;
    inorder(r->left);
    printf("%d ", r->data);
    inorder(r->right);
}
```

All are O(n) time. Recursive ones use O(h) stack space; level order uses
O(w) for the widest level.

## Binary search tree (BST)

For every node, all keys in the left subtree are smaller and all keys in the
right subtree are larger.

- **Search:** compare with the node; go left if smaller, right if larger.
- **Insert:** search for the key; attach the new node where the search falls
  off.
- **Delete**, three cases:
  1. Leaf: remove it.
  2. One child: replace the node with its child.
  3. Two children: copy in the inorder successor (smallest key in the right
     subtree) or the inorder predecessor (largest in the left subtree), then
     delete that node from its subtree.

All three are O(h): O(log n) when balanced, O(n) when skewed. Inserting
sorted keys produces a skewed tree.

```c
struct Node *insert(struct Node *r, int key) {
    if (!r) return newNode(key);
    if (key < r->data) r->left = insert(r->left, key);
    else if (key > r->data) r->right = insert(r->right, key);
    return r;
}
```

## AVL tree

A BST that rebalances itself. For every node:

    balance factor = height(left) − height(right), kept in {−1, 0, +1}

After an insert or delete, walk back up from the changed node, update
heights, and rotate at the first node whose balance factor is ±2.

| Case | Where the new key went | Balance factors | Fix |
| --- | --- | --- | --- |
| LL | Left subtree of the left child | node +2, child ≥ 0 | Right rotation at the node |
| RR | Right subtree of the right child | node −2, child ≤ 0 | Left rotation at the node |
| LR | Right subtree of the left child | node +2, child < 0 | Left rotation at the child, then right rotation at the node |
| RL | Left subtree of the right child | node −2, child > 0 | Right rotation at the child, then left rotation at the node |

Examples: inserting 30, 20, 10 gives LL; 10, 20, 30 gives RR; 30, 10, 20
gives LR; 10, 30, 20 gives RL. Each ends with 20 as the root.

```c
struct Node *rotateRight(struct Node *y) {
    struct Node *x = y->left;
    y->left = x->right;
    x->right = y;
    update(y); update(x);        /* recompute heights, lower node first */
    return x;
}
```

A rotation is O(1) and keeps the BST order. Insertion needs at most one
single or double rotation; deletion may need one at each level. Height is at
most about 1.44 log₂ n, so search, insert, and delete are O(log n).

## Red-black tree

A BST in which each node is red or black:

1. Every node is red or black.
2. The root is black.
3. Every `NULL` leaf counts as black.
4. A red node has no red child.
5. Every path from a node down to a `NULL` leaf passes through the same
   number of black nodes.

These keep the longest path at most twice the shortest; height is at most
2 log₂(n + 1).

**Insertion.** Insert as in a BST and colour the new node red. If its parent
is black, done. If the parent is red, look at the uncle (the parent's
sibling):

- **Uncle red:** colour the parent and uncle black and the grandparent red.
  Repeat the check from the grandparent.
- **Uncle black, node on the inside (triangle):** rotate at the parent to
  move the node to the outside, then treat as the next case.
- **Uncle black, node on the outside (line):** rotate at the grandparent and
  swap the colours of the parent and grandparent.

Finally, colour the root black.

**Deletion** removes the node as in a BST. Removing a black node breaks
rule 5; it is repaired by cases on the sibling's colour and the sibling's
children, with recolouring and at most three rotations.

**AVL vs red-black**

| | AVL | Red-black |
| --- | --- | --- |
| Balance | Stricter | Looser |
| Height bound | ~1.44 log₂ n | 2 log₂(n + 1) |
| Lookups | Slightly faster | Slightly slower |
| Insert/delete | More rotations | Fewer rotations |
| Typical use | Read-heavy data | General-purpose maps and sets |

## Binary heap

A complete binary tree stored in an array. In a max-heap every parent is at
least as large as its children; a min-heap is the reverse.

For index i (zero-based): parent `(i − 1) / 2`, left child `2i + 1`, right
child `2i + 2`.

- **Insert:** append at the end, then sift up: swap with the parent while it
  is out of order. O(log n).
- **Extract root:** move the last element to the root, shrink the heap, then
  sift down: swap with the larger child (max-heap) while out of order.
  O(log n).
- **Peek:** the root. O(1).
- **Build heap:** sift down every node from index n/2 − 1 to 0. O(n).

A heap implements a priority queue and is the basis of heap sort.

## Other trees worth knowing

- **Trie:** a tree of characters for prefix lookup; O(length of key).
- **Segment tree, Fenwick tree:** range queries with updates in O(log n).
- **Disjoint set (union-find):** tracks connected groups; near O(1) per
  operation with path compression and union by rank.
