# Graph Algorithms in Depth — Traversing and Optimizing Networks

> **Deep-dive 03 of Module 16 ([Algorithms](./01%20-%20Algorithms.md)).** Lesson 01 introduced BFS/DFS/Dijkstra; here we go deep on graph representations and the core algorithms — traversal, shortest paths, topological sort, MST, and union-find. Prerequisites: Module 16 lessons 01–02, Module 17 (queues, heaps, adjacency lists — studied alongside).

---

# 1. Definition

### What is a graph, and what are graph algorithms?

A **graph** is a set of **nodes (vertices)** connected by **edges** — a model for *anything with relationships*: maps (cities/roads), social networks (people/friendships), the web (pages/links), dependencies (tasks/prerequisites), and computer networks (Module 14). **Graph algorithms** traverse and analyze these structures to answer questions like "is there a path?", "what's the shortest route?", "what order can we do these tasks?".

> **Recall (lesson 01):** BFS finds shortest paths in *unweighted* graphs; DFS explores deeply (cycles, connectivity); Dijkstra finds shortest paths in *weighted* graphs using a heap (Module 17). This lesson opens the full toolkit.

> **New words:**
> - **Vertex/node** and **edge** (a connection). **Directed** (one-way, like web links) vs **undirected** (two-way, like friendships).
> - **Weighted** edges carry a cost (distance, time, price); **unweighted** edges just connect.
> - **Path** (a sequence of edges), **cycle** (a path back to the start), **connected** (a path exists between nodes).
> - **DAG (Directed Acyclic Graph):** directed with no cycles — models dependencies/ordering.

### Why do graph algorithms matter?

Graphs are the **universal model for relationships**, so an enormous range of real problems *are* graph problems:
```
   Maps/GPS → shortest path (Dijkstra).      Task scheduling/build systems → topological sort.
   Social networks → BFS (degrees of separation), connectivity, communities.
   The web → PageRank, crawling (BFS/DFS).   Networks (Module 14) → routing.
   Dependency resolution (package managers) → topological sort + cycle detection.
   Spanning a network at minimum cost (cabling) → minimum spanning tree.
```
Recognizing "this is a graph problem" and knowing the right algorithm is one of the most powerful and most-tested problem-solving skills.

> **Why a Software Engineer needs this:** graph algorithms power routing, scheduling, dependency management, recommendations, and network analysis — and they're a top interview category. Modeling a problem as a graph and picking BFS/DFS/Dijkstra/topo-sort is a core skill; the underlying data structures (queues, heaps, adjacency lists — Module 17) connect directly.

---

# 2. Real-world Analogy

### The "city map" analogy (covers most graph algorithms)

Think of a city: **intersections are nodes**, **roads are edges** (with lengths = weights):
- **BFS = ripples from a stone in a pond.** Starting at your location, explore all intersections 1 block away, then all 2 blocks away, etc. The first time you reach the destination is via the **fewest blocks** (shortest path in an *unweighted* map).
- **DFS = following one road as far as possible, backtracking at dead ends.** Good for "can I get anywhere from here?" (connectivity) or detecting a loop (cycle).
- **Dijkstra = a GPS finding the shortest-*time* route** when roads have different lengths (weights) — always expand the closest-so-far intersection next (using a priority queue / heap — Module 17).
- **Topological sort = ordering your morning tasks by prerequisites** ("coffee before meeting; shower before dressing") — a valid order exists only if there are no circular dependencies (a DAG).
- **Minimum spanning tree = the cheapest way to lay cable connecting every intersection** without redundant loops.

The map analogy makes each algorithm's *purpose* concrete: fewest steps (BFS), reach/loops (DFS), shortest weighted route (Dijkstra), valid ordering (topo-sort), cheapest connection (MST).

---

# 3. Internal Working

### Representing a graph (Module 17 structures)

```
   ADJACENCY LIST: for each node, a list of its neighbors. {A:[B,C], B:[D], ...}
        Space O(V + E). Great for SPARSE graphs (most real graphs) — the usual choice.
   ADJACENCY MATRIX: a V×V grid; matrix[i][j]=1 (or weight) if an edge exists.
        Space O(V²). O(1) edge lookup. Good for DENSE graphs or when you query edges constantly.
   → V = vertices, E = edges. Most real graphs are sparse → adjacency list. (Module 17.)
```

### BFS — breadth-first (shortest path in unweighted graphs)

```
   Use a QUEUE (FIFO — Module 17). Explore level by level: all distance-1 nodes, then distance-2, ...
   Mark nodes VISITED to avoid revisiting (and infinite loops on cycles).
   Guarantees the SHORTEST path (fewest edges) in an unweighted graph — the first time you reach a
   node is via the fewest steps. Complexity O(V + E).
```

### DFS — depth-first (connectivity, cycles, ordering)

```
   Use a STACK (or recursion — Module 5 l.03). Go DEEP along one path, backtrack at dead ends.
   Uses: detect CYCLES, find CONNECTED COMPONENTS, TOPOLOGICAL SORT, maze/backtracking (lesson 01).
   Complexity O(V + E). (Recursive DFS can overflow the stack on huge/deep graphs → use an explicit
   stack — Module 5 l.03 / Module 9 l.03's recursion-to-iteration point.)
```

### Dijkstra — shortest path in weighted graphs (non-negative weights)

```
   GREEDY + a PRIORITY QUEUE (min-heap — Module 17). Repeatedly expand the closest-so-far node,
   updating ("relaxing") its neighbors' tentative distances.
   Complexity O((V + E) log V) with a binary heap. Powers GPS/routing.
   ⚠ Requires NON-NEGATIVE weights. For negative edges, use BELLMAN-FORD (O(V·E), also detects
     negative cycles). (This is why real routing handles weights carefully.)
```

### Topological sort — ordering a DAG

```
   For a DAG (directed, no cycles), produce an order where every node comes AFTER its prerequisites.
   Two methods:
   • Kahn's (BFS-based): repeatedly remove nodes with no remaining incoming edges.
   • DFS-based: DFS, then reverse the finish order.
   Uses: build systems (compile order), task scheduling, course prerequisites, package dependency
   resolution. If a CYCLE exists → NO valid ordering (circular dependency detected). O(V + E).
```

### Minimum spanning tree & union-find

```
   MST: connect all nodes with minimum total edge weight, no cycles (cheapest network).
   • Kruskal's: sort edges by weight, add each if it doesn't form a cycle (uses UNION-FIND).
   • Prim's: grow the tree from a start node, always adding the cheapest edge out (uses a heap).
   UNION-FIND (disjoint set): near-O(1) "are these two nodes connected?" and "merge two groups" —
   used by Kruskal's and for connectivity/grouping problems (Module 17).
```

---

# 4. Step-by-Step Explanation

### Step 1 — Model the problem as a graph (the first skill)

```
   Ask: what are the NODES? what are the EDGES (relationships)? DIRECTED or undirected? WEIGHTED?
   Examples:
   • "fewest moves for a knight to reach a square" → nodes=squares, edges=legal moves, unweighted → BFS.
   • "cheapest flights between cities" → nodes=cities, edges=flights (weighted) → Dijkstra.
   • "order to compile modules given dependencies" → nodes=modules, directed edges → topological sort.
   → Correctly modeling the problem is half the battle; the algorithm follows from the model.
```

### Step 2 — BFS for shortest unweighted path (lesson 01, deepened)

```python
from collections import deque
def bfs_shortest(graph, start, goal):
    q = deque([(start, 0)]); seen = {start}
    while q:
        node, dist = q.popleft()          # FIFO → explores by increasing distance
        if node == goal: return dist       # first arrival = fewest edges
        for nb in graph.get(node, []):
            if nb not in seen:
                seen.add(nb); q.append((nb, dist + 1))
    return -1                              # unreachable
```

### Step 3 — DFS for cycle detection / connectivity

```python
def has_cycle_directed(graph):
    WHITE, GRAY, BLACK = 0, 1, 2           # unvisited, in-progress, done
    color = {n: WHITE for n in graph}
    def dfs(n):
        color[n] = GRAY                    # entering
        for nb in graph.get(n, []):
            if color.get(nb, WHITE) == GRAY: return True   # back-edge to in-progress → CYCLE
            if color.get(nb, WHITE) == WHITE and dfs(nb): return True
        color[n] = BLACK                   # done
        return False
    return any(color[n] == WHITE and dfs(n) for n in graph)
```

### Step 4 — Dijkstra for weighted shortest path (heap — Module 17)

```python
import heapq
def dijkstra(graph, start):                # graph: {node: [(neighbor, weight), ...]}
    dist = {start: 0}
    pq = [(0, start)]                      # min-heap of (distance, node) — Module 17
    while pq:
        d, node = heapq.heappop(pq)        # expand the closest-so-far node (greedy)
        if d > dist.get(node, float('inf')): continue   # stale entry, skip
        for nb, w in graph.get(node, []):
            nd = d + w                      # relax the edge
            if nd < dist.get(nb, float('inf')):
                dist[nb] = nd; heapq.heappush(pq, (nd, nb))
    return dist                             # shortest distance to every reachable node
```

### Step 5 — Topological sort (Kahn's, BFS-based)

```python
from collections import deque
def topo_sort(graph):                      # graph: {node: [dependents]}
    indeg = {n: 0 for n in graph}
    for n in graph:
        for m in graph[n]: indeg[m] = indeg.get(m, 0) + 1
    q = deque([n for n in indeg if indeg[n] == 0])   # nodes with no prerequisites
    order = []
    while q:
        n = q.popleft(); order.append(n)
        for m in graph.get(n, []):
            indeg[m] -= 1
            if indeg[m] == 0: q.append(m)
    return order if len(order) == len(indeg) else None   # None → a CYCLE exists (no valid order)
```

### Step 6 — Choosing the right graph algorithm (the recognition skill)

```
   "fewest steps / shortest UNWEIGHTED path"     → BFS
   "shortest WEIGHTED path (non-negative)"       → Dijkstra (heap)
   "shortest path with NEGATIVE weights"         → Bellman-Ford (also detects negative cycles)
   "detect a cycle / is it a DAG"                → DFS (colors) / topo-sort failure
   "valid order given dependencies"              → topological sort
   "connected? / group merging"                  → union-find (or BFS/DFS for components)
   "cheapest network connecting everything"      → MST (Kruskal's/Prim's)
   → Model as a graph (Step 1), then pick from this table. Most graph interview problems reduce to these.
```

---

# 5. Visual Diagrams

### BFS (level-by-level) vs DFS (deep-first)

```
   Graph:  A—B—D
           |   |
           C—E—F
   BFS from A:  A | B C | D E | F     (by distance: ripples outward → shortest unweighted path)
   DFS from A:  A B D F E C           (dive deep, backtrack → cycles/connectivity/ordering)
```

### Dijkstra (greedy expansion with a heap)

```
   Expand the closest-so-far node; relax neighbors:
   start(0) → pop nearest → update neighbor tentative distances → push to heap → repeat
   heap always yields the globally-closest unsettled node → correct shortest paths (non-negative weights)
```

### Topological sort (Kahn's)

```
   DAG:  shower → dress ;  coffee → meeting
   Repeatedly remove nodes with indegree 0:  [shower, coffee] → [dress, meeting]
   Valid order: shower, coffee, dress, meeting.  A CYCLE (A→B→A) → no node ever reaches indegree 0 → no order.
```

---

# 6. Examples

**GPS routing:** cities = nodes, roads = weighted edges (distance/time); **Dijkstra** finds the fastest route (Step 4). Real GPS adds heuristics (A*) for speed on huge maps.

**Build systems / package managers:** modules with dependencies form a DAG; **topological sort** gives a valid compile/install order, and a **cycle** means a circular dependency error (Step 5) — exactly what `npm`/`cargo`/`make` do.

**Social network "degrees of separation":** people = nodes, friendships = unweighted edges; **BFS** finds the shortest connection chain (Step 2) — LinkedIn's "2nd-degree connection."

**Network design:** connecting offices with minimum cabling cost = **minimum spanning tree** (Kruskal's/Prim's, Section 3). Detecting whether adding a link creates a redundant loop uses **union-find**.

---

# 7. Programming Connection

### Represent a graph (adjacency list — Module 17)
```python
# Undirected, unweighted
graph = {"A": ["B", "C"], "B": ["A", "D"], "C": ["A", "E"], "D": ["B", "F"], "E": ["C", "F"], "F": ["D", "E"]}
# Weighted (for Dijkstra): {node: [(neighbor, weight), ...]}
wgraph = {"A": [("B", 4), ("C", 1)], "C": [("B", 2)], "B": [("D", 5)], "D": []}
```

### BFS shortest path + Dijkstra (Steps 2 & 4 — run them)
```python
from collections import deque
import heapq
def bfs(graph, s, g):
    q, seen = deque([(s,0)]), {s}
    while q:
        n,d = q.popleft()
        if n==g: return d
        for nb in graph[n]:
            if nb not in seen: seen.add(nb); q.append((nb,d+1))
    return -1
print(bfs(graph, "A", "F"))          # 2 (A→B→D→F is 3; A→C→E→F is 3; fewest edges = 3? check your graph)

def dijkstra(g, s):
    dist={s:0}; pq=[(0,s)]
    while pq:
        d,n=heapq.heappop(pq)
        if d>dist.get(n,1e9): continue
        for nb,w in g.get(n,[]):
            if d+w < dist.get(nb,1e9): dist[nb]=d+w; heapq.heappush(pq,(d+w,nb))
    return dist
print(dijkstra(wgraph, "A"))         # shortest weighted distances from A
```

### Cycle detection & topological sort (dependency resolution)
```python
def topo(deps):                       # deps: {task: [tasks it depends on]}
    from collections import deque
    graph = {t: [] for t in deps}; indeg = {t: 0 for t in deps}
    for t, ds in deps.items():
        for d in ds: graph[d].append(t); indeg[t]+=1
    q = deque([t for t in indeg if indeg[t]==0]); order=[]
    while q:
        t=q.popleft(); order.append(t)
        for m in graph[t]:
            indeg[m]-=1
            if indeg[m]==0: q.append(m)
    return order if len(order)==len(deps) else "CYCLE!"
print(topo({"dress":["shower"], "shower":[], "meeting":["coffee"], "coffee":[]}))
```

### Real graph libraries
```python
# networkx (Python): shortest_path, topological_sort, minimum_spanning_tree, etc.
# import networkx as nx; nx.shortest_path(G, "A", "F")
# Databases: graph DBs (Neo4j) run these natively (Module 15). Routing engines use A*/Dijkstra.
```

> **Unifying idea:** graphs model relationships; the core algorithms (BFS/DFS/Dijkstra/topo-sort/MST/union-find) answer path, ordering, connectivity, and minimum-cost questions. The skill is **modeling a problem as a graph** (Step 1), then picking the right algorithm (Step 6) — all built on Module 17's queues, heaps, and adjacency lists.

---

# 8. Complexity/Representation

Graph algorithms and their complexity (V=vertices, E=edges):
```
   Algorithm       │ Complexity        │ Structure used         │ Answers
   ────────────────┼───────────────────┼────────────────────────┼──────────────────────────
   BFS             │ O(V + E)          │ queue (Module 17)      │ shortest UNWEIGHTED path, levels
   DFS             │ O(V + E)          │ stack/recursion (M5 l.03)│ cycles, connectivity, ordering
   Dijkstra        │ O((V+E) log V)    │ min-heap (Module 17)   │ shortest WEIGHTED (non-negative)
   Bellman-Ford    │ O(V · E)          │ arrays                 │ shortest with negative weights
   Topological sort│ O(V + E)          │ queue / DFS            │ valid order of a DAG
   Kruskal's MST   │ O(E log E)        │ union-find (Module 17) │ min spanning tree
   → Representation: adjacency LIST O(V+E) space (sparse, usual); adjacency MATRIX O(V²) (dense).
```

---

# 9. Common Misconceptions

**❌ "BFS and DFS both find the shortest path."**
✅ **BFS** finds the shortest path in an **unweighted** graph (explores by distance). **DFS** does *not* (it dives deep, not by distance) — DFS is for cycles/connectivity/ordering (Section 3).

**❌ "Dijkstra works with negative edge weights."**
✅ Dijkstra requires **non-negative** weights (its greedy choice breaks otherwise). Use **Bellman-Ford** for negative edges (it also detects negative cycles) (Step 4/6).

**❌ "You always need an adjacency matrix."**
✅ Most real graphs are **sparse** → an **adjacency list** (O(V+E) space) is far more efficient than a matrix (O(V²)). Use a matrix only for dense graphs or constant edge-lookups (Section 3, Module 17).

**❌ "Topological sort works on any graph."**
✅ Only on a **DAG** (directed, acyclic). A **cycle** means no valid ordering exists — topo-sort *detecting* that is how dependency cycles are found (Step 5).

**❌ "Recursive DFS is always fine."**
✅ On huge/deep graphs, recursive DFS can **overflow the call stack** (Module 5 l.03) → use an explicit stack (iterative DFS) — the recursion-to-iteration point (Module 9 l.03).

**❌ "Graph problems are rare/niche."**
✅ Graphs model routing, scheduling, dependencies, social networks, and the web — an enormous share of real and interview problems. The skill is *recognizing* the graph (Step 1).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a graph? Directed vs undirected, weighted vs unweighted?
2. BFS vs DFS — how do they differ and when use each?
3. How do you represent a graph? (Adjacency list vs matrix — Module 17.)

**Intermediate**
4. Which algorithm finds the shortest path in an unweighted graph? A weighted one?
5. How does Dijkstra work, and what data structure does it need? (Heap — Module 17.)
6. What is topological sort and what does it require (a DAG)?

**Advanced**
7. Why does Dijkstra fail with negative weights, and what do you use instead? (Bellman-Ford.)
8. How do you detect a cycle in a directed graph? (DFS colors / topo-sort failure.)
9. What is union-find and how does Kruskal's MST use it? (Module 17.)
10. Adjacency list vs matrix — space/time tradeoffs for sparse vs dense graphs.

---

# 11. Practice Questions

**Conceptual**
1. Why does BFS find shortest paths in unweighted graphs but DFS doesn't?
2. Why do most real graphs use adjacency lists?

**Modeling**
3. Model "minimum transfers between bus stops" and "course scheduling with prerequisites" as graph problems; name the algorithm for each.
4. Model the web as a graph; what does BFS crawling do?

**Reasoning**
5. You run Dijkstra and get wrong shortest paths; the graph has a negative edge. What's the fix?
6. A package manager reports "circular dependency." Which algorithm detected it and how?

**Complexity**
7. What's the complexity of BFS/DFS on a graph with V nodes and E edges? *(O(V+E))*

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw a small graph; list the BFS and DFS visitation orders from a start node.
2. Run Dijkstra by hand on a 4-node weighted graph; give shortest distances.
3. Topologically sort a DAG of 5 tasks with dependencies; then add a cycle and show it fails.
4. Choose the algorithm for: fewest moves, cheapest route, valid build order, are-two-nodes-connected.

---

# 13. Programming Exercises (Python)

**1 — BFS shortest path in a grid/maze:**
```python
from collections import deque
def maze_bfs(grid, start, goal):        # grid: 0=open, 1=wall; start/goal = (r,c)
    R, C = len(grid), len(grid[0])
    q, seen = deque([(start, 0)]), {start}
    while q:
        (r, c), d = q.popleft()
        if (r, c) == goal: return d
        for dr, dc in ((1,0),(-1,0),(0,1),(0,-1)):
            nr, nc = r+dr, c+dc
            if 0<=nr<R and 0<=nc<C and grid[nr][nc]==0 and (nr,nc) not in seen:
                seen.add((nr,nc)); q.append(((nr,nc), d+1))
    return -1
```

**2 — Dijkstra (Step 4) — run on a weighted graph:**
```python
import heapq
def dijkstra(g, s):
    dist = {s: 0}; pq = [(0, s)]
    while pq:
        d, n = heapq.heappop(pq)
        if d > dist.get(n, float('inf')): continue
        for nb, w in g.get(n, []):
            if d + w < dist.get(nb, float('inf')):
                dist[nb] = d + w; heapq.heappush(pq, (d + w, nb))
    return dist
print(dijkstra({"A":[("B",4),("C",1)], "C":[("B",2),("D",5)], "B":[("D",1)], "D":[]}, "A"))
# {'A':0,'C':1,'B':3,'D':4} — A→C→B→D beats A→B directly
```

**3 — Union-find (for connectivity / Kruskal's MST — Module 17):**
```python
class UnionFind:
    def __init__(self, n): self.p = list(range(n))
    def find(self, x):
        while self.p[x] != x: self.p[x] = self.p[self.p[x]]; x = self.p[x]   # path compression
        return x
    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb: return False       # already connected (would form a cycle)
        self.p[ra] = rb; return True
uf = UnionFind(5)
print(uf.union(0,1), uf.union(1,2), uf.union(0,2))  # True True False (0,2 already connected)
```

---

# 14. Debugging Exercises (conceptual)

**1 — Using DFS for a shortest path:**
```python
# ❌ DFS returns SOME path, not the shortest (it dives deep first)
# ✅ use BFS for unweighted shortest paths; Dijkstra for weighted (Section 3)
```

**2 — Dijkstra with negative weights:**
```python
# ❌ negative edges break Dijkstra's greedy assumption → wrong distances
# ✅ use Bellman-Ford (O(V·E)); it also detects negative cycles (Step 6)
```

**3 — Forgetting the visited set (infinite loop):**
```python
# ❌ BFS/DFS without marking visited nodes → revisits + infinite loops on cycles
# ✅ track a 'seen' set and skip already-visited nodes (Steps 2-3)
```

**4 — Recursive DFS stack overflow on a huge graph:**
```python
# ❌ recursion depth exceeds the limit on a deep/large graph (Module 5 l.03)
# ✅ use an explicit stack (iterative DFS) for large graphs (Section 3 / Module 9 l.03)
```

---

# 15. Summary

- A **graph** (nodes + edges) models relationships — maps, networks, dependencies, the web. Represent it as an **adjacency list** (sparse, O(V+E), usual) or **matrix** (dense, O(V²)) — Module 17.
- **BFS** (queue) finds shortest **unweighted** paths and explores by level; **DFS** (stack/recursion) handles cycles, connectivity, and ordering — both **O(V+E)**.
- **Dijkstra** (min-heap — Module 17) finds shortest **weighted** paths with **non-negative** weights, O((V+E)log V); **Bellman-Ford** handles negative weights/cycles.
- **Topological sort** orders a **DAG** by dependencies (build systems, scheduling); a cycle means no valid order. **MST** (Kruskal's/Prim's) finds the cheapest connecting network; **union-find** answers connectivity/grouping in near-O(1).
- The core skill: **model the problem as a graph** (Step 1), then pick the algorithm by what you need (fewest steps → BFS, weighted shortest → Dijkstra, ordering → topo-sort, connectivity → union-find).

---

# 16. Key Takeaways

1. **Graphs are the universal model for relationships** — recognizing "this is a graph problem" is the key skill (Step 1).
2. **BFS = shortest unweighted path; Dijkstra = shortest weighted (non-negative); DFS = cycles/connectivity/ordering** — pick by the question (Step 6).
3. **Topological sort orders DAGs and detects dependency cycles** — the algorithm behind build systems and package managers.
4. **Graph algorithms rely on Module 17 structures** — queues (BFS), heaps (Dijkstra/Prim), union-find (Kruskal's/connectivity), adjacency lists.
5. **Match representation to the graph** (list for sparse, matrix for dense) and beware recursion depth (iterative DFS for huge graphs — Module 5 l.03).

---

# 17. Next Deep-Dive Connection

🎉 **Module 16 is now deep** — you've mastered dynamic programming (lesson 02) and graph algorithms (this lesson), the two richest algorithmic domains. But algorithms operate *on* data structures — BFS needs a queue, Dijkstra a heap, Kruskal's a union-find, indexes a B-tree (Module 15). The efficiency of an algorithm is inseparable from its data structures.

Next: **Module 17 — [Data Structures](../17%20-%20Data%20Structures/)** deep-dives (hash tables in depth; trees, heaps & balancing), which open up the structures these algorithms depend on — hash tables (O(1) lookup), balanced trees & B-trees (Module 15's indexes), and heaps (Dijkstra's priority queue).

> **Algorithms (Module 16) and data structures (Module 17) are one skill** — DP fills tables (arrays), graph algorithms traverse adjacency lists with queues/heaps/union-find. The algorithmic core deep-dives conclude with the structures beneath them.

---

## Answers to Section 11
- **Q3:** Bus transfers → nodes=stops, edges=direct routes, **unweighted → BFS** (fewest transfers). Course scheduling → nodes=courses, directed edges=prerequisites, **topological sort** (valid order; detects cycles).
- **Q4:** Web = pages (nodes) + hyperlinks (directed edges). **BFS crawling** discovers pages level by level from seed URLs (nearest links first) — the basis of web crawlers.
- **Q5:** A negative edge breaks Dijkstra's greedy correctness → use **Bellman-Ford** (O(V·E)), which handles negative weights and detects negative cycles.
- **Q6:** **Topological sort** — if it can't order all nodes (some never reach indegree 0), a **cycle** exists → that's the circular dependency (Step 5). DFS cycle-detection (colors) also finds it.
- **Q7:** **O(V + E)** — each vertex and edge is processed once.
