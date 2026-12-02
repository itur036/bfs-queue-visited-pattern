# BFS Template: The One Queue-and-Visited Pattern That Covers Grids, Graphs, and Shortest Paths (and When You Can Skip `visited`)

Almost every BFS problem you'll meet in an interview runs on the same skeleton: a `deque`, a `visited` set, and a loop over neighbors. The differences between "tree level order," "rotting oranges," and "shortest path in a grid" are small edits on top of that skeleton, not new algorithms. This article gives you the universal template first, then the variants for each structure, a decision table for when `visited` is optional, and the two performance traps that turn an 8-second solution into a 0.14-second one.

> **Quick take:** the templates below are enough for most interview prep on their own. If you'd rather learn the whole pattern approach systematized (a library of roughly 48 templates plus a decision flowchart), AlgoMonster's pricing page currently shows Pro at $99/year or $189 lifetime, with a free plan you can try first. 👉 [see AlgoMonster's current plans and prices](https://algo.monster/subscribe?fpr=li69)

## AlgoMonster plans at a glance

AlgoMonster sells no monthly plan, so full access means paying for at least a year up front. Prices move with seasonal promotions (third-party reviews caught $119/year and $459/lifetime earlier in 2026; the current page shows $99 and $189), and there is no published refund policy, so confirm the number at checkout before paying.

| Plan | Price | Billing | What's included | Link |
| --- | --- | --- | --- | --- |
| Free | $0 | Ongoing | Free lessons, limited AI assistant usage | [start with the free plan](https://algo.monster/subscribe?fpr=li69) |
| Pro (Annual) | $99 (promotional; has been $119) | Per year | All Pro content: ~48 pattern templates, 300 curated problems, Flowchart, Speedrun drills, AI assistant, Low-Level Design, LLM and agentic-workflow courses, Discord, free updates | [open Pro annual](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | $189 (promotional, October 2026; has been $459) | One-time | Same Pro content with no renewals | [check the lifetime price](https://algo.monster/special-offer?fpr=li69) |

Partner courses developed with external companies, such as Quant SWE Interview Prep, are sold separately even on paid plans.

## The universal BFS template

BFS is level-by-level exploration: a FIFO queue makes sure you visit every node at distance 1 before any node at distance 2. Three components do all the work:

1. `queue` — what to visit next
2. `visited` — what's already been seen
3. `neighbors` — where you can go from the current node

python
from collections import deque

def bfs(start):
    queue = deque([start])
    visited = set([start])
    while queue:
        node = queue.popleft()
        # process node
        for neighbor in get_neighbors(node):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)


Use `collections.deque` rather than a plain list, because `.popleft()` is O(1). The `get_neighbors` helper is the only part you customize: for a grid it returns 4-direction (or 8-direction) offsets, for a graph it returns `graph[node]`, for a tree it returns `[node.left, node.right]` when they exist.

## When do you actually need `visited`?

The rule of thumb from the most-shared template post on LeetCode Discuss: **"If there's a chance of revisiting, use `visited`."**

| Structure | `visited` needed? | Why |
| --- | --- | --- |
| Graph (can have cycles) | ✅ Yes | Prevents infinite loops |
| Grid (cells can be revisited) | ✅ Yes | Prevents reprocessing the same cell |
| Tree (no cycles) | ❌ No | You never revisit a node |
| Shortest path problems | ✅ Yes | Otherwise you revisit nodes and get wrong distances |

Three situations let you safely skip the set:

1. You're modifying the input to mark progress (for example turning `grid[i][j]` from 1 to 2) and the input doesn't need to stay intact.
2. The structure can't contain cycles, like a tree.
3. The problem guarantees each node is visited once by design.

Mapping that onto real problems: Rotting Oranges (LC 994) works without `visited` because you mark cells by mutating the grid; Clone Graph and Word Ladder must have it; Flood Fill can go either way.

## Scenario templates

### Tree level-order traversal

The trick for collecting nodes level by level is to snapshot the queue size, then process exactly that many nodes before moving on:

python
from collections import deque

def bfs_tree(root):
    if not root:
        return []
    queue = deque([root])
    result = []
    while queue:
        level = []
        for _ in range(len(queue)):  # process level-by-level
            node = queue.popleft()
            level.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        result.append(level)
    return result


On the tree `1 / 2,3 / 4,5,6,7` this prints `1 2 3 4 5 6 7`, while an iterative DFS with a stack prints `1 2 4 5 3 6 7`. The only line that changes between the two traversals is `queue.popleft()` versus `stack.pop()`.

### Grid BFS with obstacles

python
from collections import deque

def bfs(grid, start):
    rows, cols = len(grid), len(grid[0])
    directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]  # up, down, left, right
    queue = deque([start])
    visited = set([start])
    while queue:
        r, c = queue.popleft()
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if (0 <= nr < rows and 0 <= nc < cols
                    and (nr, nc) not in visited
                    and grid[nr][nc] != '#'):  # '#' = obstacle
                visited.add((nr, nc))
                queue.append((nr, nc))


For Rotting Oranges-style problems where mutating the input is fine, drop the set entirely: seed with `grid[i][j] = 2` and expand with `if grid[x][y] == 1: grid[x][y] = 2`.

### Graph BFS

Same skeleton, with `visited` mandatory since graphs can loop back:

python
def bfs_graph(start, graph):  # graph: {node: [neighbors]}
    queue = deque([start])
    visited = set([start])
    while queue:
        node = queue.popleft()
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)


### Shortest path (unweighted graph or grid)

Store `(node, distance)` tuples instead of bare nodes, and return `-1` when the queue drains without hitting the target:

python
def bfs_shortest_path(start, end, graph):
    queue = deque([(start, 0)])
    visited = set([start])
    while queue:
        node, dist = queue.popleft()
        if node == end:
            return dist
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add((neighbor) if isinstance(neighbor, tuple) else neighbor)
                queue.append((neighbor, dist + 1))
    return -1  # if end not reachable


The grid version is the same idea with `(r, c, distance)` in the queue and boundary checks in the expansion step. This works because the graph is unweighted: the first time BFS reaches a node, it has arrived by a minimum-edge-count path. Weighted graphs need Dijkstra instead.

### Multi-source BFS with level counting

Instead of one start cell, seed the queue with **all** sources at once, then process the queue in whole layers using a `size` snapshot and a `level` counter. This one Java-shaped template has been reported solving seven medium matrix problems: Pacific Atlantic Water Flow (417), Number of Islands (200), Maximum Number of Fish in a Grid (2658), Rotting Oranges (994), Shortest Path in Binary Matrix (1091), Max Area of Island (695), and 01 Matrix (542).

python
from collections import deque

def bfs_multi_source(grid):
    m, n = len(grid), len(grid[0])
    queue = deque()
    visited = [[False] * n for _ in range(m)]
    # batch-enqueue every starting cell per the problem's condition
    for i in range(m):
        for j in range(n):
            if grid[i][j] == 1:  # change condition as needed
                queue.append((i, j))
                visited[i][j] = True
    level = 0  # useful for problems requiring distance
    while queue:
        size = len(queue)
        for _ in range(size):
            r, c = queue.popleft()
            for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                nr, nc = r + dr, c + dc
                if 0 <= nr < m and 0 <= nc < n and not visited[nr][nc] and grid[nr][nc] != 0:
                    visited[nr][nc] = True
                    queue.append((nr, nc))
        level += 1  # increment after each full layer
    return level  # change return value per problem


### Returning the full path

To recover the actual sequence of states, seed the queue with `[init_state]` and store whole paths:

python
def bfs_path(init_state, succ_fn, is_goal_fn):
    queue = [[init_state]]
    while queue:
        path = queue.pop(0)
        if is_goal_fn(path[-1]):
            return path
        for next_state in succ_fn(path[-1]):
            queue.append(path + [next_state])
    return None


Keep this version in mind for readability, but note the `queue.pop(0)` on a Python list is O(n); swap in a `deque` with `popleft()` if the state space is large.

## The abstract frame: three functions solve most search problems

Any exhaustive-search question decomposes into three pieces, and then any of the templates above applies:

- `init_state` — where the search starts
- `succ_fn` — given a state, which states come next
- `is_goal_fn` — have we arrived?

Take Word Ladder (LeetCode 127): given words `a` and `b` of equal length plus a dictionary, can you turn `a` into `b` changing one character at a time, with every intermediate word in the dictionary? The mapping is mechanical: `init_state` is the word `a`; `succ_fn` tries every position and every letter of `string.ascii_lowercase` (`new_word = word[:i] + ch + word[i+1:]`) and keeps the ones in the dictionary; `is_goal_fn` is `word == b`. For `hot` to `tap`, BFS returns a shortest chain such as `['hot', 'tot', 'tat', 'tap']`; other equally short chains exist, so don't assume the path is unique. Some pairs have no transformation at all, like "interview" to "flashback".

## Two performance traps worth real points in interviews

**Trap 1: `list.pop(0)` is O(n).** Plenty of tutorial code pops from the front of a Python list, which shifts every remaining element. `deque.popleft()` is O(1). On small inputs you'll never notice; on a big state space it's a hidden quadratic cost.

**Trap 2: missing `visited` floods the queue with duplicates.** The Coding Interview Patterns series on Medium measured this on Word Ladder, and the numbers make the lesson concrete:

| Version | Measured runtime |
| --- | --- |
| Naive (no `visited`, dictionary as a list) | close to 8 seconds |
| Add a `visited` set | 2.7 seconds |
| Also convert the dictionary with `words = set(words)` | 0.14 seconds |

That's over a 50x speedup, and the two fixes address different costs. The `visited` set kills repeated states being re-enqueued (without it, every neighbor of `hot` adds `hot` back to the queue on the second layer). The `set(words)` conversion turns each dictionary lookup from O(n) scanning into O(1) hashing. Their debugging advice matches how you'd want to talk in an interview: fix the inner loop first (the lookup cost), then look at the outer search.

## A cross-language footnote on boundary checks

If you write BFS in Kotlin, the idiomatic bounds check is `if (row in grid.indices && col in grid[0].indices)`, which reads cleaner than hand-writing four comparisons and behaves the same (the range end is the last valid index). One caution: a widely shared Kotlin BFS template online ships without any `visited` structure at all. That's only safe when you mark cells by mutating the grid, Flood Fill style; copied onto a cyclic graph, it loops forever. Port the template, keep the `visited` rule.

## Where a full course earns its price

Everything above is the manual version of what AlgoMonster productized. Built by an ex-Google engineer, it organizes prep around roughly 48 reusable pattern templates (BFS among them), a Flowchart that maps an unfamiliar problem to its pattern, a curated set of about 300 problems chosen to teach those patterns rather than a 3,000-question dump, Speedrun drills for quick recall checks, an AI assistant that explains lessons and debugs your code in context, and a Discord community. The company says over a million developers have used it; its marketing cites an 83% job-offer rate among completers, which you should read as self-reported rather than independently verified.

The honest limits: no monthly plan, so trying it seriously costs $99 up front on the annual plan; no published refund policy; and prices fluctuate enough that reviewers found three different figures within one year. Partner courses such as Quant prep cost extra.

Who doesn't need it? If your goal is BFS specifically, the templates in this article plus LeetCode's free problem set cover the ground; LeetCode's free tier gives you the problems, it just leaves the pattern explanations to community write-ups. If you already know your patterns and grind problems by volume, a structured course adds less. It fits best for beginners or self-taught developers who want a text-and-diagram curriculum with an in-browser IDE, and for anyone who wants the "which template for which problem" decision made for them. If that's you, 👉 [see what each AlgoMonster plan includes](https://algo.monster/subscribe?fpr=li69) before the promotional pricing changes again.

## FAQ

**When can I skip `visited`?** Three cases: you're marking progress by mutating the input (like 1→2 in Rotting Oranges), the structure has no cycles (trees), or the problem guarantees each state is reached once. Otherwise include it. Missing `visited` on a cyclic structure doesn't just slow you down; it produces wrong answers in shortest-path problems.

**BFS or DFS?** Pick BFS when the problem asks for shortest distance, minimum steps, or anything level-by-level, or when recursion depth could overflow the stack. DFS with a stack is fine for pure reachability, path existence, and backtracking. The code differs by one line: `popleft()` versus `pop()`.

**What is multi-source BFS?** You enqueue all starting points at once before the main loop, so distance propagates from every source simultaneously. It's the standard approach for 01 Matrix and Rotting Oranges, and the layer-by-layer `size`/`level` pattern gives you distances without storing them per node.

**Why is BFS enough for shortest path?** Only for unweighted graphs and grids. Because the queue processes nodes in nondecreasing distance order, the first arrival at the target is optimal. Add edge weights and that guarantee breaks, which is when Dijkstra enters the picture.

## Which route should you take?

If you're here for the template, work through the code above: get the universal skeleton down, then practice the visited decision on ten problems, paying special attention to the multi-source and shortest-path variants since they show up constantly in mediums. That path costs nothing.

If you keep getting stuck on "which pattern does this problem even need," that's the gap a structured course closes. Confirm two things before paying: the price at checkout (it has moved between $99 and $119 for annual, and $189 and $459 for lifetime, within 2026), and the fact that there's no published refund policy, which makes the free plan worth a real test drive first. 👉 [open AlgoMonster's plans page](https://algo.monster/subscribe?fpr=li69) to check today's numbers and start free.
