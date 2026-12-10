# Graphs

A graph is a set of vertices V joined by edges E. Unlike a tree it has no
root, may contain cycles, and need not be connected. A tree is a connected
graph with no cycles.

Types: directed or undirected; weighted or unweighted; cyclic or acyclic
(a directed acyclic graph is a DAG); connected or disconnected; sparse (few
edges) or dense (E close to V²).

## Representations

| | Adjacency matrix | Adjacency list |
| --- | --- | --- |
| Storage | `adj[V][V]`, 1 or the weight if an edge exists | One list of neighbours per vertex |
| Space | O(V²) | O(V + E) |
| Is (u, v) an edge? | O(1) | O(degree of u) |
| Visit all neighbours of u | O(V) | O(degree of u) |
| Best for | Dense graphs | Sparse graphs |

For an undirected graph, add each edge in both directions.

```c
#define V 5
int adj[V][V];
void addEdge(int u, int v) { adj[u][v] = 1; adj[v][u] = 1; }
```

## Breadth-first search (BFS)

Visits vertices in order of distance from the start, using a queue.

1. Mark the start visited and enqueue it.
2. Dequeue a vertex and process it.
3. For each unvisited neighbour: mark it visited and enqueue it.
4. Repeat from step 2 until the queue is empty.

Mark a vertex when it is enqueued, not when it is dequeued, so nothing enters
the queue twice.

```c
void bfs(int start) {
    int visited[V] = {0}, queue[V], front = 0, rear = 0;
    visited[start] = 1;
    queue[rear++] = start;
    while (front < rear) {
        int u = queue[front++];
        printf("%d ", u);
        for (int v = 0; v < V; v++)
            if (adj[u][v] && !visited[v]) { visited[v] = 1; queue[rear++] = v; }
    }
}
```

On a binary tree, BFS is level-order traversal: enqueue the root; then
repeatedly dequeue a node, visit it, and enqueue its left and right children.

## Depth-first search (DFS)

Follows one path as far as it goes, then backtracks. Uses recursion or an
explicit stack.

1. Mark the current vertex visited and process it.
2. For each unvisited neighbour, recurse.
3. When no unvisited neighbours remain, return (backtrack).

```c
int visited[V];
void dfs(int u) {
    visited[u] = 1;
    printf("%d ", u);
    for (int v = 0; v < V; v++)
        if (adj[u][v] && !visited[v]) dfs(v);
}
```

Record each vertex's parent to rebuild the path afterwards. For a
disconnected graph, start a search from every unvisited vertex.

## BFS vs DFS

| | BFS | DFS |
| --- | --- | --- |
| Structure | Queue | Stack or recursion |
| Order | Level by level | One branch to the end |
| Time | O(V + E) list, O(V²) matrix | Same |
| Space | O(V), the widest frontier | O(V), the deepest path |
| Shortest path, unweighted | Yes | No |
| Typical uses | Shortest path in edges, level order, nearest match | Cycle detection, topological sort, connected components, backtracking |

## Other graph algorithms

| Problem | Algorithm | Time | Notes |
| --- | --- | --- | --- |
| Order tasks with dependencies | Topological sort (DFS, or Kahn's with in-degrees) | O(V + E) | DAG only |
| Shortest path, non-negative weights | Dijkstra with a min-heap | O((V + E) log V) | Fails with negative edges |
| Shortest path, negative weights | Bellman-Ford | O(V·E) | Detects negative cycles |
| All-pairs shortest paths | Floyd-Warshall | O(V³) | Dynamic programming |
| Minimum spanning tree | Kruskal (sort edges, union-find) | O(E log E) | Good for sparse graphs |
| Minimum spanning tree | Prim (grow from a vertex, min-heap) | O((V + E) log V) | Good for dense graphs |
| Cycle detection, undirected | DFS with parent, or union-find | O(V + E) | |
| Cycle detection, directed | DFS with three colours | O(V + E) | A back edge means a cycle |
| Strongly connected components | Kosaraju or Tarjan | O(V + E) | Directed graphs |
| Articulation points, bridges | Tarjan's low-link DFS | O(V + E) | |
