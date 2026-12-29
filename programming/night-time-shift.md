# Nighttime Shift

| Category | Points | Solved |
|---|---|---|
| Programming | 500 | 27 Dec 2026 |

## The problem
There are `n` jobs (up to 500) and `T` time slots (up to 200), each slot with a capacity. A job can go in a slot inside its `[release, deadline]` window for a penalty of `|t - preferred| * move_cost`, or be skipped for `skip_cost`. Find the minimum total penalty, and among those the most jobs scheduled.

## My approach: min cost flow
```mermaid
flowchart LR
S((source)) --> J[jobs] --> K[slots] -->|capacity| E((sink))
```
- Start with every job skipped.
- Putting job `i` in slot `t` changes the penalty by `diff = |t - pref| * move_cost - skip_cost`. If `diff > 0` it never helps, so I drop it.
- For the tie break I used `cost = diff * (n + 1) - 1`. Penalty matters first, job count second.
- Dijkstra with potentials runs only over the slots, which keeps it fast. I stop when no path has negative cost.

Complexity is `O(F * (nT + T^2))`, where `F <= 500`.

## Testing
The sample gave `0 3`. I also ran edge cases, 500 random brute force tests and 50 comparisons with a Bellman-Ford version. The worst case took about 0.066s.

## Code

```c
#include <stdio.h>

#define MAXN 505
#define MAXT 205
#define INF 1000000000000000000LL

int rel[MAXN], ddl[MAXN], pref[MAXN], match[MAXN], nxt[MAXN];
int cap[MAXT], head[MAXT], vis[MAXT], ps[MAXT], pj[MAXT];
long long mc[MAXN], sc[MAXN], cost[MAXN][MAXT];
long long pot[MAXT], dist[MAXT];

long long myabs(long long x) {
    return x < 0 ? -x : x;
}

int main() {
    int n, T;
    if (scanf("%d %d", &n, &T) != 2) return 0;

    for (int t = 1; t <= T; t++) {
        scanf("%d", &cap[t]);
        pot[t] = 0;
        head[t] = -1;
    }

    long long M = n + 1;
    for (int i = 0; i < n; i++) {
        scanf("%d %d %d %lld %lld", &rel[i], &ddl[i], &pref[i], &mc[i], &sc[i]);
        for (int t = rel[i]; t <= ddl[i]; t++) {
            long long d = myabs(t - pref[i]) * mc[i] - sc[i];
            if (d <= 0) {
                cost[i][t] = d * M - 1;
                if (cost[i][t] < pot[t]) pot[t] = cost[i][t];
            }
        }
    }

    while (1) {
        for (int t = 1; t <= T; t++) {
            dist[t] = INF;
            vis[t] = 0;
            ps[t] = pj[t] = -1;
        }

        for (int i = 0; i < n; i++) {
            if (match[i]) continue;
            for (int t = rel[i]; t <= ddl[i]; t++) {
                if (cost[i][t] >= 0) continue;
                long long nd = cost[i][t] - pot[t];
                if (nd < dist[t]) {
                    dist[t] = nd;
                    ps[t] = 0;
                    pj[t] = i;
                }
            }
        }

        for (int it = 0; it < T; it++) {
            int s = -1;
            for (int t = 1; t <= T; t++) {
                if (!vis[t] && (s == -1 || dist[t] < dist[s])) s = t;
            }
            if (s == -1 || dist[s] == INF) break;
            vis[s] = 1;

            for (int i = head[s]; i != -1; i = nxt[i]) {
                long long base = dist[s] + pot[s] - cost[i][s];
                for (int t = rel[i]; t <= ddl[i]; t++) {
                    if (vis[t] || cost[i][t] >= 0) continue;
                    long long nd = base + cost[i][t] - pot[t];
                    if (nd < dist[t]) {
                        dist[t] = nd;
                        ps[t] = s;
                        pj[t] = i;
                    }
                }
            }
        }

        int best = -1;
        long long bestVal = 0;
        for (int t = 1; t <= T; t++) {
            if (cap[t] > 0 && dist[t] < INF) {
                long long val = dist[t] + pot[t];
                if (val < bestVal) {
                    bestVal = val;
                    best = t;
                }
            }
        }
        if (best == -1) break;

        for (int t = 1; t <= T; t++) {
            if (dist[t] < INF) pot[t] += dist[t];
        }

        cap[best]--;
        int cur = best;
        while (cur) {
            int i = pj[cur];
            int prev = ps[cur];
            match[i] = cur;
            cur = prev;
        }

        for (int t = 1; t <= T; t++) head[t] = -1;
        for (int i = 0; i < n; i++) {
            if (match[i]) {
                nxt[i] = head[match[i]];
                head[match[i]] = i;
            }
        }
    }

    long long ans = 0;
    int cnt = 0;
    for (int i = 0; i < n; i++) {
        if (!match[i]) ans += sc[i];
        else {
            cnt++;
            ans += myabs(match[i] - pref[i]) * mc[i];
        }
    }

    printf("%lld %d\n", ans, cnt);
    return 0;
}
```
