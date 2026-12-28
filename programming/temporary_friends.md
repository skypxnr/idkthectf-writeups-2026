# Temporary Friends

## Problem Summary

Given an undirected weighted graph with $n$ nodes and $m$ edges (all weights positive), find the minimum cost to travel from a starting node $s$ to a destination node $t$. You are given a single **express pass** that can be applied to at most one edge along the route, reducing that edge's cost from $w$ to $\lfloor w / 2 \rfloor$. If $t$ is unreachable from $s$, output `-1`.

**Constraints:**
- $1 \le n \le 100,000$
- $0 \le m \le 200,000$
- $1 \le w \le 10^9$

---

## Approach: 2-State (Layered) Dijkstra

A standard Dijkstra's algorithm tracks only the minimum distance to each node $u$. However, in this problem, the best path to a node depends on whether the express pass is still available. Taking a slightly more expensive path to $u$ while keeping the pass unused might allow a massive discount on a heavy edge later.

To model this, we expand the graph into **two layers** (states) per node:
1. **State $(u, 0)$:** Reached node $u$ **without** using the express pass.
2. **State $(u, 1)$:** Reached node $u$ **after** using the express pass.

### State Transitions

For every undirected edge $(u, v)$ with weight $w$:
- **From $(u, 0)$:**
  - Move to $(v, 0)$ with cost $w$ (save the pass for later).
  - Move to $(v, 1)$ with cost $\lfloor w / 2 \rfloor$ (spend the pass on this edge).
- **From $(u, 1)$:**
  - Move to $(v, 1)$ with cost $w$ (pass is already spent).

Since all edge weights are positive (and $\lfloor w / 2 \rfloor \ge 0$), Dijkstra's algorithm on this $2n$-node state graph guarantees the optimal shortest path.

### Optimization Details

- **Bit-Packed State Encoding:** Instead of storing tuples `(u, used)` in the priority queue and a 2D `dist` array, each state is packed into a single integer:
  - `state = (u << 1) | used`
  - Node index: `u = state >> 1`
  - Pass status: `used = state & 1`
  - Halved weight: `w >> 1` (equivalent to `w // 2` for non-negative integers)
- **Early Exit:** The first time any state corresponding to the destination node `t` is popped from the min-heap, its distance is guaranteed to be the global minimum. We can print it and terminate immediately.
- **Fast I/O:** Reading all input at once with `sys.stdin.buffer.read().split()` avoids Python's line-by-line I/O overhead, which is important when $m = 200,000$.

---

## Sample Walkthrough

**Input:**
```text
5 6 1 5
1 2 10
2 5 10
1 3 2
3 4 2
4 5 20
2 3 3
```

Comparing candidate routes from node `1` to node `5`:
- `1 -> 2 -> 5`: Normal cost `10 + 10 = 20`. With pass on either edge: `5 + 10 = 15`.
- `1 -> 3 -> 4 -> 5`: Normal cost `2 + 2 + 20 = 24`. With pass on `4 -> 5`: `2 + 2 + 10 = 14`.
- `1 -> 3 -> 2 -> 5`: Normal cost `2 + 3 + 10 = 15`. With pass on `2 -> 5`: `2 + 3 + 5 = 10`.

The optimal route is `1 -> 3 -> 2 -> 5` using the express pass on edge `(2, 5)`, giving a total cost of **`10`**.

---

## Solution (Python 3)

```python
def main():
    import heapq
    import sys

    data = sys.stdin.buffer.read().split()
    if not data:
        return

    it = iter(data)
    n = int(next(it))
    m = int(next(it))
    s = int(next(it))
    t = int(next(it))

    if s == t:
        print(0)
        return

    adj = [[] for _ in range(n + 1)]
    for _ in range(m):
        u = int(next(it))
        v = int(next(it))
        w = int(next(it))
        adj[u].append((v, w))
        adj[v].append((u, w))

    INF = 10**18
    # state = (node << 1) | used_pass
    dist = [INF] * (2 * (n + 1))
    start_state = s << 1
    dist[start_state] = 0

    pq = [(0, start_state)]

    while pq:
        d, state = heapq.heappop(pq)
        if d > dist[state]:
            continue

        u = state >> 1
        if u == t:
            print(d)
            return

        used = state & 1
        if not used:
            for v, w in adj[u]:
                # Option 1: do not use the express pass on this road
                nd = d + w
                ns = v << 1
                if nd < dist[ns]:
                    dist[ns] = nd
                    heapq.heappush(pq, (nd, ns))

                # Option 2: use the express pass on this road
                nd_half = d + (w >> 1)
                ns_used = ns | 1
                if nd_half < dist[ns_used]:
                    dist[ns_used] = nd_half
                    heapq.heappush(pq, (nd_half, ns_used))
        else:
            for v, w in adj[u]:
                nd = d + w
                ns_used = (v << 1) | 1
                if nd < dist[ns_used]:
                    dist[ns_used] = nd
                    heapq.heappush(pq, (nd, ns_used))

    print(-1)


if __name__ == "__main__":
    main()
```

---

## Complexity Analysis

- **Time Complexity:** $O((n + m) \log n)$
  The state graph has $2n$ vertices and at most $3m$ directed transitions per orientation ($6m$ total). Each edge relaxation pushes at most one entry into the binary heap.
- **Space Complexity:** $O(n + m)$
  Used for the adjacency list ($2m$ entries), the flat `dist` array ($2n + 2$ entries), and the priority queue.

---

## Edge Cases Handled

- **$s = t$:** Handled immediately at the start by outputting `0`.
- **Disconnected graph ($m = 0$ or no path):** The heap empties without popping `t`, and the program outputs `-1`.
- **Large total cost:** With $n = 10^5$ and $w = 10^9$, path costs can reach $10^{14}$. Setting `INF = 10**18` safely exceeds any valid path length.
- **Odd weights:** Using `w >> 1` accurately computes $\lfloor w / 2 \rfloor$ (e.g., weight `1` becomes `0`, weight `3` becomes `1`).