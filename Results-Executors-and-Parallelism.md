# Results: Executors and Parallelism (E06, E09)

> **Claims under test.** *(E06)* LocalExecutor efficiency falls as parallelism rises, and SQLite degrades relative to Postgres. *(E09)* at equal slot counts, worker topology (1×4, 2×2, 4×1) does not matter, and a distributed executor does not beat a single host's hardware.
> **Verdict:** efficiency decline ✅ verified; **SQLite degradation ❌ not supported**; topology neutrality ✅ verified.

![Efficiency by parallelism and topology](images/fig-parallel-efficiency.png)
<sub>Figure 7 — Left: LocalExecutor efficiency vs configured parallelism. Right: Celery efficiency by topology (48 tasks × 5 s).</sub>

## 1. Method
E06: 64 independent tasks, each `sleep 5`, `max_active_tasks = parallelism = P`, DB ∈ {SQLite, Postgres}. Ideal makespan = ⌈64/P⌉ × 5 s. **Efficiency** = ideal ÷ observed DagRun duration. Run and task times come from the metadata database. E09: 48 tasks; Celery workers with Redis broker and Postgres result/metadata DB; topologies 1×4, 2×2, 4×1 (4 slots) and 2×8 (16 slots).

## 2. E06 results
| DB | P | DagRun (s) | Ideal (s) | Efficiency | Peak conc. | Throughput (tasks/s) | Speed-up vs P=4 | Per-task overhead (s) |
|---|--:|--:|--:|--:|--:|--:|--:|--:|
| Postgres | 4 | 127.1 | 80 | 63.0 % | 4 | 0.50 | 1.00× | 0.42 |
| Postgres | 16 | 42.0 | 20 | 47.6 % | 16 | 1.52 | 3.02× | 1.41 |
| Postgres | 32 | 27.7 | 10 | 36.0 % | 32 | 2.31 | 4.58× | 3.99 |
| SQLite | 4 | 122.7 | 80 | 65.2 % | 4 | 0.52 | 1.00× | 0.51 |
| SQLite | 16 | 33.8 | 20 | 59.1 % | 16 | 1.89 | 3.63× | 1.72 |
| SQLite | 32 | 26.5 | 10 | 37.7 % | 32 | 2.41 | 4.63× | 3.58 |

All 64 tasks succeeded in every cell and the configured concurrency was reached exactly (peak = P).

![Per-task overhead](images/fig-task-overhead.png)
<sub>Figure 8 — Mean task duration minus the 5 s sleep, by configured parallelism.</sub>

**Findings**
1. **Diminishing returns.** 8× more slots (4 → 32) yielded only **4.6×** throughput; throughput saturated near **2.3–2.4 tasks/s** between P = 16 and 32.
2. **Rising per-task overhead** (≈ 0.4–0.5 s → 1.4–1.7 s → 3.6–4.0 s) is consistent with CPU contention while dozens of task processes start on four vCPUs. This is a *hypothesis*; no profiler was run.
3. **SQLite was not worse.** It matched Postgres at P = 4 and 32 (within 2.5 points) and was ahead at P = 16 (59 % vs 48 %). Our prior — lock contention or errors — was **not supported** by this workload.

## 3. Why SQLite did not fail — and why that is not a recommendation
Plausible reasons (untested): tasks are short and write little; a single scheduler is the only metadata writer besides task-state updates; the Postgres service container competes for the same four cores, adding its own cost; one sample per cell leaves room for noise (the P = 16 gap of 12 points is the only large difference). Airflow's documentation positions SQLite for development and testing; this result shows that **for CI-scale smoke tests of short tasks it is serviceable**, not that it scales to concurrent schedulers, long-lived state or production.

## 4. E09 — Celery topology
| Topology | Slots | DagRun (s) | Ideal (s) | Efficiency | Peak conc. | Throughput (tasks/s) | Per-task overhead (s) |
|---|--:|--:|--:|--:|--:|--:|--:|
| 1 worker × 4 | 4 | 82.5 | 60 | 72.7 % | 4 | 0.58 | 0.64 |
| 2 workers × 2 | 4 | 89.2 | 60 | 67.3 % | 4 | 0.54 | 0.70 |
| 4 workers × 1 | 4 | 83.5 | 60 | 71.9 % | 4 | 0.57 | 0.70 |
| 2 workers × 8 | 16 | 30.5 | 15 | 49.1 % | 16 | 1.57 | 2.43 |

**Findings**
1. At equal slots the three topologies span 5.4 efficiency points — comparable to runner noise; **no topology effect is demonstrated**.
2. **16 Celery slots (1.57 tasks/s) ≈ 16 LocalExecutor slots (1.52 tasks/s, Postgres).** A distributed executor cannot outrun the hardware it shares; its value is *horizontal* scale across machines, isolation and fault tolerance, none of which a single-VM test exercises.
3. Celery's DagRun overhead per wave of tasks was lower than LocalExecutor's at 4 slots (≈ 1.9–2.4 s vs 2.7–2.9 s per wave), yet its in-task overhead was higher (0.64–0.70 s vs 0.42–0.51 s). One reading — pre-forked workers reduce per-wave scheduling gaps but add in-task overhead — remains a hypothesis. *Task counts differ between E06 (64) and E09 (48), so compare throughput and per-wave overhead, not raw efficiency.*

## 5. Real-world implications
| Situation | Evidence-based guidance |
|---|---|
| "Let's raise `parallelism` to 128 to go faster" | Measure efficiency against ideal; beyond the core count you mostly buy start-up contention |
| Choosing LocalExecutor vs Celery on one machine | Equivalent throughput here; choose Celery for distribution/isolation, not speed |
| CI/dev environments | SQLite is acceptable for short-task smoke tests; use a server database for anything concurrent or persistent |
| Capacity planning | Plan on *throughput ceilings per host* (≈ 2.3–2.4 short tasks/s on 4 vCPU here), not slot counts |

<details><summary><b>Q1.</b> Why does efficiency fall while peak concurrency equals P?</summary>

Concurrency measures how many tasks overlap; efficiency compares total time with the ideal. Process start-up, queueing and scheduler gaps lengthen each task and each wave, so wall time exceeds the ideal even when P tasks overlap.
</details>

<details><summary><b>Q2.</b> Which result would change your mind about SQLite?</summary>

Failures or large slowdowns under concurrent writers — e.g. multiple schedulers, many parallel DAG runs, or long transactions — none of which this experiment exercised.
</details>

<details><summary><b>Q3.</b> Why compare throughput rather than efficiency between E06 and E09?</summary>

The ideal makespan depends on the task count (64 vs 48), so efficiency values are not directly comparable; throughput (tasks/s) is.
</details>

<details><summary><b>[Numerical]</b> Predict the DAG-run time for 200 tasks of 5 s at P = 16 using the measured Postgres efficiency (47.6 %).</summary>

1. Ideal = ⌈200/16⌉ × 5 = 13 × 5 = 65 s
2. Observed ≈ 65 / 0.476 ≈ **137 s**
3. (Efficiency also depends on task count; treat as an estimate.)
</details>
<details><summary><b>[Numerical]</b> From E06 Postgres: throughput saturates ≈ 2.3 tasks/s. How long to run 10,000 five-second tasks on this host at best?</summary>

1. 10,000 / 2.3 ≈ **4,350 s ≈ 72 min** — whereas the ideal for P = 32 would be ⌈10,000/32⌉ × 5 = 1,565 s ≈ 26 min
2. Capacity planning from the *measured* ceiling is 2.8× more pessimistic than from slot counts
</details>

## References
- Airflow executors — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/executor/index.html>
- Airflow architecture overview — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html>
- Amdahl's law — <https://en.wikipedia.org/wiki/Amdahl%27s_law>
