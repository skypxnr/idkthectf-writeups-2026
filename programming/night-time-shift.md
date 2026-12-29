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

Code: `Nighttime_Shift_sol.c`
