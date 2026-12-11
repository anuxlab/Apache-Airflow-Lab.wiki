# Results: Scheduler Latency (E10)

> **Claim under test.** *Per-hop latency between dependent tasks is governed by `scheduler_idle_sleep_time`; prior hypothesis: gap ≈ idle/2 + constant.*
> **Verdict: effect verified; hypothesis refuted; model fitted.** Gap ≈ **0.18 s + 0.65 × idle**. Reducing the setting from 5 s to 0.1 s made a 20-task chain **8.0× faster**.

![Scheduler latency](images/fig-scheduler-latency.png)
<sub>Figure 9 — Mean and p95 gap between consecutive tasks in a 20-task chain, vs `scheduler_idle_sleep_time`. Dotted: least-squares fit; dash-dot: the refuted idle/2 hypothesis.</sub>

## 1. Method
DAG `e10_chain_latency`: 20 no-op Python tasks in a strict chain (not `EmptyOperator`, which bypasses the executor). LocalExecutor, Postgres. Gap *k* = start(task *k+1*) − end(task *k*), read from the metadata database.

## 2. Results
| idle-sleep (s) | Mean gap (s) | Median (s) | p95 (s) | Max (s) | 20-task chain (s) | s / hop |
|--:|--:|--:|--:|--:|--:|--:|
| 0.1 | 0.215 | 0.218 | 0.248 | 0.253 | 9.5 | 0.48 |
| 1 | 0.868 | 0.985 | 1.090 | 1.172 | 23.1 | 1.15 |
| 5 | 3.425 | 4.590 | 5.098 | 5.218 | 75.9 | 3.79 |

## 3. Analysis
- **Linear model:** gap ≈ 0.18 + 0.65·idle (3 points). Slope between the first two points 0.73, between the last two 0.64.
- **Hypothesis refuted:** idle/2 predicts 0.05 / 0.5 / 2.5 s above a constant; observed increments are larger. A slope near 0.65 suggests slightly more than one scheduler-loop wait per dependent hop (for example one to notice completion and another to queue the successor) — **an interpretation, not a diagnosis**.
- **Floor:** at 0.1 s the gap (0.215 s) approaches the cost of starting a task process, so lowering the knob further has diminishing returns.
- **Distribution:** p95 ≈ idle-sleep ×1.0 at 1 s and 5 s — the worst hop waits roughly one full idle period.

## 4. What this does *not* show
The **cost** of low idle-sleep (scheduler CPU, metadata-database query rate) was not measured, so no tuning recommendation follows. Only LocalExecutor with a single scheduler was tested, on one version.

## 5. Real-world implications
| Situation | Guidance |
|---|---|
| Long chains of short tasks (micro-batch, event-driven flows) | latency accumulates per hop; measure it before blaming task code |
| Tuning `scheduler_idle_sleep_time` | treat as a latency/CPU trade-off; measure both sides |
| Removing hops | merging trivial tasks removes a full scheduling gap per merge |
| Event-driven needs | prefer asset-triggered runs ([E07](Results-Scheduling-and-Resilience)) over frequent polling schedules |

<details><summary><b>Q1.</b> Why use Python tasks rather than <code>EmptyOperator</code> in the chain?</summary>

Empty operators are handled by the scheduler without going through the executor, so they would not measure executor/queue/process-start latency.
</details>

<details><summary><b>Q2.</b> What experiment would complete this study?</summary>

Record scheduler CPU and database queries per second at each idle-sleep value, and repeat on Celery to see whether broker round-trips change the intercept.
</details>

<details><summary><b>[Numerical]</b> Predict the total time for a 30-hop chain of 1-second tasks at idle-sleep 0.5 s (fit: gap = 0.18 + 0.65·idle).</summary>

1. gap = 0.18 + 0.325 = 0.505 s  
   ⇒ 30 × (1 + 0.505) = **≈ 45 s**
2. With idle 5 s: gap 3.43  
   ⇒ 30 × 4.43 = **133 s**
</details>

## References
- Scheduler configuration — <https://airflow.apache.org/docs/apache-airflow/stable/configurations-ref.html>
- Little's law — <https://en.wikipedia.org/wiki/Little%27s_law>
