# Numericals Workbook

> Worked problems that combine several chapters. Try each one before opening the solution.
> Difficulty: ★ basic · ★★ intermediate · ★★★ advanced. Where a problem uses lab data, the source experiment is noted.
> Every solution is written **one step per line**, with the working shown, so you can follow (and check) each calculation.

---

## P1 ★ — Critical path and workers
**Given**
- Task durations (min): ingest 4, clean 3, join 6, aggregate 5, ml_features 9, publish 2
- Dependencies: ingest → clean → join → aggregate → publish, and clean → ml_features → publish

**Find** T₁, T∞, the best makespan with 2 workers, and the useful maximum number of workers.

<details><summary><b>Solution</b></summary>

**Step 1 — total work T₁**
- T₁ = 4 + 3 + 6 + 5 + 9 + 2
- T₁ = **29 min**

**Step 2 — list every path from start to end**
- Path A: ingest → clean → join → aggregate → publish = 4 + 3 + 6 + 5 + 2 = 20 min
- Path B: ingest → clean → ml_features → publish = 4 + 3 + 9 + 2 = 18 min

**Step 3 — critical path T∞**
- T∞ = max(20, 18) = **20 min**

**Step 4 — parallelism bound**
- T₁ / T∞ = 29 / 20 = 1.45
- More than 2 workers cannot help.

**Step 5 — makespan with 2 workers**
- Lower bound = max(T₁/2, T∞) = max(14.5, 20) = 20
- The bound is reachable (path B runs beside path A).

**Answer:** T₁ = 29 min, T∞ = 20 min, makespan with 2 workers = **20 min**, useful maximum = **2 workers**.
</details>

---

## P2 ★ — Efficiency (data from E06)
**Given**
- 64 tasks, each sleeping 5 s
- LocalExecutor, SQLite, P = 16
- Observed DAG-run time = 33.8 s

**Find** the ideal makespan, the efficiency and the throughput.

<details><summary><b>Solution</b></summary>

**Step 1 — number of waves**
- waves = ⌈64 / 16⌉ = 4

**Step 2 — ideal makespan**
- ideal = 4 × 5 s = **20 s**

**Step 3 — efficiency**
- efficiency = ideal / observed = 20 / 33.8
- efficiency = **59.2 %** (the lab measured 59.1 %)

**Step 4 — throughput**
- throughput = 64 tasks / 33.8 s
- throughput = **1.89 tasks/s**

**Answer:** ideal 20 s, efficiency ≈ 59 %, throughput ≈ 1.89 tasks/s.
</details>

---

## P3 ★★ — Which concurrency limit binds?
**Given**
- `parallelism` = 64
- Celery: 4 workers × 12 slots each
- DAG `max_active_tasks` = 32
- Pool `warehouse` = 6 slots (all tasks use this pool)
- 300 ready tasks, each lasting 10 s

**Find** the effective concurrency and the minimum runtime. What single change helps most if the warehouse can allow 12 slots?

<details><summary><b>Solution</b></summary>

**Step 1 — slots offered by the workers**
- 4 × 12 = 48

**Step 2 — effective concurrency = smallest limit**
- min(64, 48, 32, 6) = **6** (the pool binds)

**Step 3 — number of waves**
- waves = ⌈300 / 6⌉ = 50

**Step 4 — minimum runtime**
- runtime = 50 × 10 s = **500 s**

**Step 5 — raise the pool to 12 slots**
- effective concurrency = min(64, 48, 32, 12) = 12
- waves = ⌈300 / 12⌉ = 25
- runtime = 25 × 10 s = **250 s** (2× faster)

**Step 6 — what limits it next?**
- Beyond a pool of 32 slots the DAG limit (32) binds.

**Answer:** 6 concurrent tasks → 500 s; raising the pool to 12 → 250 s.
</details>

---

## P4 ★★ — Little's law capacity
**Given**
- Required throughput λ = 8 tasks/s
- Task mix: 70 % last 5 s, 30 % last 60 s
- 16 slots per Celery host, 25 % headroom

**Find** the mean duration, the average concurrency, and the number of hosts.

<details><summary><b>Solution</b></summary>

**Step 1 — mean duration W**
- W = 0.7 × 5 + 0.3 × 60
- W = 3.5 + 18 = **21.5 s**

**Step 2 — average concurrency (Little's law L = λ × W)**
- L = 8 × 21.5 = **172 slots**

**Step 3 — add 25 % headroom**
- 172 × 1.25 = 215 slots

**Step 4 — hosts**
- hosts = ⌈215 / 16⌉ = ⌈13.4⌉ = **14**

**Step 5 — sanity check on the mix**
- Long tasks' share of the load = 18 / 21.5 = 83.7 %
- 30 % of the tasks create 84 % of the load → give them a separate queue/pool so short tasks are not starved.

**Answer:** 14 Celery hosts.
</details>

---

## P5 ★★ — Parse budget (data from E05)
**Given**
- 1,200 DAG files, each with 25 ms of top-level work
- Lean cost: 0.9 ms per file + 67 µs per task, 20 tasks per DAG
- Re-parse interval 30 s, 4 parsing processes (assume perfect scaling)

**Find** the serial parse time and the per-cycle time with 4 processes, before and after moving the 25 ms into tasks.

<details><summary><b>Solution</b></summary>

**Step 1 — lean cost per file**
- task part = 20 × 0.067 ms = 1.34 ms
- lean per file = 0.9 + 1.34 = 2.24 ms

**Step 2 — cost per file with the top-level work**
- 25 + 2.24 = 27.24 ms

**Step 3 — serial time for 1,200 files (before)**
- 1,200 × 27.24 ms = **32.7 s**

**Step 4 — with 4 processes (before)**
- 32.7 / 4 = **8.2 s** per cycle (27 % of the 30 s interval)

**Step 5 — after moving the work into tasks**
- serial: 1,200 × 2.24 ms = 2.69 s
- with 4 processes: 2.69 / 4 = **0.67 s**

**Step 6 — improvement**
- 8.2 / 0.67 ≈ **12× less** parse time per cycle

**Answer:** 8.2 s → 0.67 s per cycle.
</details>

---

## P6 ★★ — Retries and timeouts
**Given**
- `retries` = 5 (so 6 attempts in total)
- `retry_delay` = 30 s, doubling each retry, capped by `max_retry_delay` = 4 min
- `execution_timeout` = 2 min (every failing attempt runs until it times out)
- Ignore jitter

**Find** the worst-case time until the task finally fails.

<details><summary><b>Solution</b></summary>

**Step 1 — time spent in attempts**
- 6 attempts × 2 min = 12 min

**Step 2 — delay before each retry (doubling, capped at 240 s)**
- retry 1: 30 s
- retry 2: 60 s
- retry 3: 120 s
- retry 4: 240 s
- retry 5: min(480, 240) = 240 s

**Step 3 — total waiting**
- 30 + 60 + 120 + 240 + 240 = 690 s = 11.5 min

**Step 4 — total**
- 12 + 11.5 = **23.5 min**

**Answer:** about 23.5 minutes.
</details>

---

## P7 ★★ — Sensor starvation
**Given**
- Pool `default` = 32 slots
- 40 poke-mode sensors, each waiting about 3 h (1 slot each)
- An ETL batch needing 20 slots is queued behind them

**Find** what happens to the ETL, the slot-hours wasted by the sensors, and the saving with deferrable sensors.

<details><summary><b>Solution</b></summary>

**Step 1 — slots taken by sensors**
- min(40, 32) = 32 sensors run
- 40 − 32 = 8 sensors wait in the queue

**Step 2 — slots left for the ETL**
- 32 − 32 = **0** → the ETL cannot start

**Step 3 — time the ETL waits**
- about 3 h (until sensors finish and release slots; queued sensors may take them first)

**Step 4 — wasted slot-hours**
- 40 × 3 h = **120 slot-hours** doing nothing

**Step 5 — with deferrable sensors**
- worker slots used while waiting ≈ 0 (a coroutine in the triggerer)
- the ETL starts immediately

**Answer:** ETL starved for ~3 h; 120 slot-hours wasted; ≈ 0 with deferrable mode.
</details>

---

## P8 ★★★ — Metadata growth
**Given**
- 5,000 DAGs: 40 % hourly, 60 % daily
- Average 15 tasks per DAG
- 2 XCom rows per task, 2 KB each
- 30-day retention

**Find** the task-instance rows per day, the XCom volume per day, and the rows retained.

<details><summary><b>Solution</b></summary>

**Step 1 — DAG counts**
- hourly DAGs = 0.4 × 5,000 = 2,000
- daily DAGs = 0.6 × 5,000 = 3,000

**Step 2 — runs per day**
- hourly: 2,000 × 24 = 48,000
- daily: 3,000 × 1 = 3,000
- total = **51,000 runs/day**

**Step 3 — task-instance rows per day**
- 51,000 × 15 = **765,000 TI rows/day**

**Step 4 — XCom per day**
- rows = 765,000 × 2 = 1,530,000
- volume = 1,530,000 × 2 KB = 3,060,000 KB ≈ **3.06 GB/day**

**Step 5 — retained over 30 days**
- TI rows = 765,000 × 30 = **22.95 million**
- XCom = 3.06 GB × 30 ≈ **92 GB**

**Step 6 — what dominates?**
- XCom storage (92 GB) dwarfs the TI rows → shrink XCom payloads first.
</details>

---

## P9 ★★★ — Scheduling-latency model (E10)
**Given**
- Chain of 120 tasks, each 2 s
- Gap model: gap = 0.18 + 0.65 × idle-sleep (seconds)

**Find** the runtime for idle-sleep 1 s and 0.1 s, and for a merged chain of 40 tasks × 6 s at idle-sleep 1 s.

<details><summary><b>Solution</b></summary>

**Step 1 — gap at idle-sleep 1 s**
- gap = 0.18 + 0.65 × 1 = 0.83 s

**Step 2 — runtime at idle-sleep 1 s**
- 120 × (2 + 0.83) = 120 × 2.83 = **339.6 s**

**Step 3 — gap at idle-sleep 0.1 s**
- gap = 0.18 + 0.65 × 0.1 = 0.245 s

**Step 4 — runtime at idle-sleep 0.1 s**
- 120 × (2 + 0.245) = 120 × 2.245 = **269.4 s**

**Step 5 — merge tasks (40 × 6 s) at idle-sleep 1 s**
- 40 × (6 + 0.83) = 40 × 6.83 = **273.2 s**

**Step 6 — compare**
- Tuning the scheduler saves 339.6 − 269.4 = 70.2 s
- Merging tasks saves 339.6 − 273.2 = 66.4 s, with no extra scheduler CPU.

**Answer:** 339.6 s, 269.4 s and 273.2 s respectively.
</details>

---

## P10 ★★★ — Speed-up and scaling efficiency (data from E06, Postgres)
**Given**
- Throughput: P = 4 → 0.504, P = 16 → 1.522, P = 32 → 2.307 tasks/s

**Find** the speed-up and scaling efficiency for 4 → 16 and 4 → 32, and the P with the best throughput per slot.

<details><summary><b>Solution</b></summary>

**Step 1 — speed-up 4 → 16**
- 1.522 / 0.504 = **3.02×** for 16/4 = 4× the slots

**Step 2 — scaling efficiency 4 → 16**
- 3.02 / 4 = **75.5 %**

**Step 3 — speed-up 4 → 32**
- 2.307 / 0.504 = **4.58×** for 32/4 = 8× the slots

**Step 4 — scaling efficiency 4 → 32**
- 4.58 / 8 = **57.2 %**

**Step 5 — throughput per slot**
- P = 4: 0.504 / 4 = 0.126
- P = 16: 1.522 / 16 = 0.095
- P = 32: 2.307 / 32 = 0.072

**Step 6 — marginal gain from 16 → 32**
- (2.307 − 1.522) / 16 = 0.049 tasks/s per added slot

**Answer:** best per-slot throughput at **P = 4**; the highest total at P = 32, but each extra slot is worth less.
</details>

---

## P11 ★★★ — Choosing an executor
**Given**
- 6,000 tasks per hour, mean duration 25 s
- Kubernetes pod start-up 8 s (the slot is held during start-up)
- Celery task start overhead 0.5 s

**Find** the slot-seconds per hour for each, and the extra slots Kubernetes needs.

<details><summary><b>Solution</b></summary>

**Step 1 — KubernetesExecutor load**
- per task = 25 + 8 = 33 s
- per hour = 33 × 6,000 = 198,000 slot-s
- average slots = 198,000 / 3,600 = **55**

**Step 2 — CeleryExecutor load**
- per task = 25 + 0.5 = 25.5 s
- per hour = 25.5 × 6,000 = 153,000 slot-s
- average slots = 153,000 / 3,600 = **42.5**

**Step 3 — difference**
- 55 − 42.5 = **12.5 extra slots** (+29 %) for Kubernetes

**Step 4 — when the gap matters**
- For 10-minute tasks: (600 + 8) / (600 + 0.5) = 1.0125 → only about **1.3 %** more.

**Answer:** Kubernetes needs about 12.5 more slots; the gap shrinks to ~1 % for long tasks.
</details>

---

## P12 ★★★ — Cost of top-level code at fleet scale
**Given**
- 2,000 DAG files, re-parsed every 30 s
- Each file makes one 150 ms API call at import time
- 4 parsing processes

**Find** the API calls per day and the parse time per cycle.

<details><summary><b>Solution</b></summary>

**Step 1 — parse cycles per day**
- 86,400 s / 30 s = 2,880 cycles

**Step 2 — API calls per day**
- 2,000 × 2,880 = **5.76 million calls/day**

**Step 3 — serial parse time per cycle**
- 2,000 × 0.15 s = **300 s**

**Step 4 — with 4 processes**
- 300 / 4 = **75 s**

**Step 5 — compare with the interval**
- 75 s is 2.5× the 30 s interval, so parsing cannot keep up → DAG changes are applied late.

**Step 6 — fix**
- Move the call into a task: calls then happen only when the task runs, not every parse.
</details>

## References
- See the chapter linked from each topic: [Fundamentals](Workflow-Orchestration-Fundamentals), [Executors](Executors-and-Concurrency), [Metadata DB](Metadata-Database-and-State), [Sensors](Sensors-and-Deferrable-Operators), [Performance](Performance-Theory-and-Capacity-Planning).
