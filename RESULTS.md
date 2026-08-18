# Results

Nine valid task pairs. One task is excluded: its baseline run hit a session
rate limit and never did real work, so it isn't a data point.

## Per task

| Task | with $ | with s | with calls | without $ | without s | without calls |
|---|---|---|---|---|---|---|
| 01 | 0.92 | 185 | 24 | 1.19 | — * | 41 * |
| 02 | 0.25 | 31 | 7 | 0.24 | 14 | 3 |
| 03 | 0.35 | 72 | 13 | 0.34 | 55 | 15 |
| 04 | 0.24 | 48 | 9 | 0.29 | 32 | 9 |
| 05 | 1.40 | 220 | 39 | 0.91 | 128 | 34 |
| 06 | 0.59 | 98 | 14 | 0.54 | 77 | 15 |
| 07 | 1.66 | 212 | 45 | 1.46 | 214 | 34 |
| 09 | 0.17 | 26 | 5 | 0.19 | 21 | 7 |
| 10 | 0.35 | 88 | 10 | 0.34 | 40 | 9 |

\* Task 01's baseline delegated to a subagent. Its parent transcript showed 3
tool calls; the subagent transcript held 38 more, for a real total of 41 at the
same $1.19. The parent's wall-clock figure doesn't reflect the subagent's
elapsed time, so it is excluded from the wall-clock comparison and used only for
cost and tool-call comparison.

## Aggregate

| | |
|---|---|
| Cheaper with the system | 3 / 9 |
| Fewer tool calls | 3 / 9 |
| Faster wall-clock | 1 / 9 |
| Total cost, with | $5.93 |
| Total cost, without | $5.31 |
| Correctness regressions | 0 |

## Against the rule

- **(a) Efficiency — fails.** Fewer tool calls in 3 of 9. The one dramatic win
  (task 01, −41% calls) doesn't generalise; most tasks are targeted lookups
  where both conditions converge.
- **(b) Economics — negative.** The system cost $0.62 more in aggregate. The
  $3.45 one-time bootstrap isn't being offset by ongoing savings at this task
  mix.
- **(c) No regression — fails clearly.** Faster in 1 of 9, often substantially
  slower. Root cause confirmed by inspection: each query spawns a Python process
  that shells out to a CLI as a separate subprocess, paying real startup latency
  per call that a plain grep does not.

**Verdict: no-go.** The system as built does not clear its own bar.

## What holds up regardless

- **Task 01's win is genuine** — −41% tool calls, −23% cost, concentrated in
  multi-hop call-graph traversal, exactly the category a grep baseline
  structurally struggles with.
- **Correctness never regressed.** Every task the system completed, it completed
  at least as well as the baseline.
- **The bootstrap cost claim holds** — $3.45, genuinely one-time, verified by
  re-running with zero source changes and confirming $0 spend.
- **The cause of the wall-clock loss is known and fixable**, not mysterious.
