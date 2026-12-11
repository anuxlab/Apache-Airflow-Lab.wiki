# Numericals Workbook

> Worked problems that combine several chapters. Try each before opening the solution. Difficulty: ★ basic · ★★ intermediate · ★★★ advanced. Where a problem uses lab data, the source experiment is noted.

---
### P1 ★ — Critical path and workers
Tasks (min): ingest 4, clean 3, join 6, aggregate 5, ml_features 9, publish 2. Dependencies: ingest→clean→join→aggregate→publish; clean→ml_features→publish.
**Find** T₁, T∞, the best makespan with 2 workers, and the useful maximum worker count.
<details><summary>Solution</summary>

T₁ = 4+3+6+5+9+2 = **29**. Paths: ingest-clean-join-aggregate-publish = 4+3+6+5+2 = 20; ingest-clean-ml_features-publish = 4+3+9+2 = 18 ⇒ T∞ = **20**. Bound T₁/T∞ = 1.45 ⇒ **2 workers** suffice for makespan **20 min**; a 3rd adds nothing.
</details>

### P2 ★ — Efficiency (E06 data)
64 tasks × 5 s. LocalExecutor, SQLite, P=16 took 33.8 s. **Find** ideal, efficiency, throughput.
<details><summary>Solution</summary>

Ideal = ⌈64/16⌉×5 = 20 s ⇒ efficiency = 20/33.8 = **59.2 %** (measured 59.1 %). Throughput = 64/33.8 = **1.89 tasks/s**.
</details>

### P3 ★★ — Which limit binds?
`parallelism=64`, Celery 4 workers × 12 slots, DAG `max_active_tasks=32`, task pool `warehouse` = 6 slots; 300 ready tasks, each 10 s, all in the pool.
**Find** effective concurrency and minimum runtime. What single change speeds it most, and by how much if the warehouse allows 12 slots?
<details><summary>Solution</summary>

min(64, 48, 32, 6) = **6**. Waves = ⌈300/6⌉ = 50 ⇒ **500 s**. Raising the pool to 12 ⇒ min(64,48,32,12) = 12 ⇒ ⌈300/12⌉ = 25 waves ⇒ **250 s** (2× faster). Further gains need pool ≥ 32 (then the DAG limit binds).
</details>

### P4 ★★ — Little's law capacity
A platform must sustain 8 tasks/s; durations: 70 % are 5 s, 30 % are 60 s. **Find** mean duration, required average concurrency, and Celery hosts at 16 slots each with 25 % headroom.
<details><summary>Solution</summary>

W = 0.7×5 + 0.3×60 = 3.5 + 18 = **21.5 s**. L = 8 × 21.5 = **172**. With 25 % headroom 215 slots ⇒ ⌈215/16⌉ = **14 hosts**. Note the 30 % long tasks account for 18/21.5 = 84 % of the load — splitting them into a separate queue/pool prevents starvation of short tasks.
</details>

### P5 ★★ — Parse budget (E05 data)
You have 1,200 DAG files, each with 25 ms of top-level work, plus the lean cost 0.9 ms/file + 67 µs/task with 20 tasks each. Re-parse interval 30 s; 4 parsing processes (assume perfect scaling).
**Find** serial parse time and per-cycle time with 4 processes. After moving the 25 ms into tasks?
<details><summary>Solution</summary>

Per file: 25 + 0.9 + 20×0.067 = 25 + 0.9 + 1.34 = 27.24 ms ⇒ ×1,200 = **32.7 s serial**; /4 = **8.2 s** per cycle (27 % of the interval). After the fix: 2.24 ms × 1,200 = 2.7 s serial, **0.67 s** with 4 processes (≈ 12× less).
</details>

### P6 ★★ — Retries and timeouts
`retries=5`, `retry_delay=30 s`, exponential back-off doubling each retry with `max_retry_delay=4 min`, `execution_timeout=2 min` per attempt (a failing attempt always runs to timeout). **Find** the worst-case time until final failure (ignore jitter).
<details><summary>Solution</summary>

6 attempts × 2 min = 12 min. Delays: 30 s, 60 s, 120 s, 240 s (cap), 240 s (cap) = 690 s = 11.5 min. Total ≈ **23.5 min**.
</details>

### P7 ★★ — Sensor starvation
Pool `default` has 32 slots. 40 poke-mode sensors each wait ≈ 3 h. A 10-minute ETL batch needing 20 slots is queued behind them. **Find** the wait for the ETL; how many slot-hours do sensors waste; and the saving with deferrable mode.
<details><summary>Solution</summary>

32 sensors run, 8 queue; the ETL gets **no slots** until sensors finish (~3 h, then the next 8 sensors might take the freed slots first depending on priority). Waste = 40 × 3 = **120 slot-hours**. Deferrable ≈ 0 worker slot-hours (coroutines in the triggerer) ⇒ ETL starts immediately.
</details>

### P8 ★★★ — Metadata growth
5,000 DAGs; 40 % hourly, 60 % daily; avg 15 tasks; 2 XCom rows per task at 2 KB. **Find** TI rows/day, XCom volume/day, and rows retained with 30-day retention.
<details><summary>Solution</summary>

Runs/day = 2,000×24 + 3,000×1 = 48,000 + 3,000 = 51,000. TI rows/day = 51,000 × 15 = **765,000**. XCom rows = 1.53 M/day × 2 KB = **3.06 GB/day**. Retained (30 d): **22.95 M TI rows**; XCom ≈ **92 GB** — XCom volume, not TI rows, dominates storage; shrink it first.
</details>

### P9 ★★★ — Scheduling latency model (E10)
Chain of 120 tasks (2 s each). Model: gap = 0.18 + 0.65·idle. Compare idle = 1 s vs 0.1 s, and the effect of merging into 40 tasks (6 s each).
<details><summary>Solution</summary>

idle 1 s: gap 0.83 ⇒ 120×(2+0.83) = **339.6 s**. idle 0.1 s: gap 0.245 ⇒ 120×2.245 = **269.4 s**. Merged (40 tasks × 6 s) at idle 1 s: 40×(6+0.83) = **273.2 s** — merging with the *default-like* setting almost matches tuning the scheduler, and costs nothing in CPU.
</details>

### P10 ★★★ — Speed-up and scaling efficiency (E06 data)
Throughput (Postgres): P=4 → 0.504, P=16 → 1.522, P=32 → 2.307 tasks/s. **Find** speed-up and scaling efficiency from 4→16 and 4→32. What P maximises throughput per slot?
<details><summary>Solution</summary>

4→16: 3.02× for 4× slots ⇒ **75.5 %**. 4→32: 4.58× for 8× ⇒ **57.2 %**. Throughput per slot: 0.126, 0.095, 0.072 tasks/s/slot ⇒ the **most efficient per slot is P=4**; the highest total is P=32 but each added slot is worth less (marginal: 16→32 adds 0.785 tasks/s for 16 slots = 0.049 per slot).
</details>

### P11 ★★★ — Deciding between executors
Workload: 6,000 tasks/hour, 25 s mean duration; pod start latency 8 s; Celery task start overhead 0.5 s. **Compare** slot-seconds consumed per hour if pods hold a slot during start-up, and the extra slots needed.
<details><summary>Solution</summary>

Kubernetes: (25+8) × 6,000 = 198,000 slot-s/h ⇒ 55 slots average. Celery: (25+0.5) × 6,000 = 153,000 ⇒ 42.5 slots. Difference 45,000 slot-s/h = **12.5 slots** more for K8s (+29 %) — the price of isolation and elasticity; at 10-minute tasks the difference would be only 1.3 %.
</details>

### P12 ★★★ — Cost of top-level code at fleet scale
2,000 DAG files re-parsed every 30 s; each does one 150 ms API call at import. **Find** API calls per day, and the serial parse time per cycle.
<details><summary>Solution</summary>

Cycles/day = 86,400/30 = 2,880 ⇒ calls/day = 2,000 × 2,880 = **5.76 M**; serial parse = 2,000 × 0.15 = **300 s** per cycle (10× the interval — the system cannot keep up even with 4 processes: 75 s). Move the call into a task: calls drop to the number of actual task runs.
</details>

## References
- See the chapter linked from each topic: [Fundamentals](Workflow-Orchestration-Fundamentals), [Executors](Executors-and-Concurrency), [Metadata DB](Metadata-Database-and-State), [Sensors](Sensors-and-Deferrable-Operators), [Performance](Performance-Theory-and-Capacity-Planning).
