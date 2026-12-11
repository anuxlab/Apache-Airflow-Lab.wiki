# Performance Theory and Capacity Planning

> **Level:** advanced. The mathematical models behind the lab's measurements, with worked solutions. Each model is paired with a measured data point.

## 1. Models at a glance
| Model | Formula | Used for | Lab data |
|---|---|---|---|
| Ideal makespan | ⌈N/P⌉ × d | lower bound for N independent tasks of length d on P slots | E06/E09 |
| Efficiency | ideal ÷ observed | scheduling/start-up losses | 63 % → 36 % |
| Speed-up | T(P₀)/T(P) | scaling curve | 4.6× for 8× slots |
| Little's law | L = λ × W | slots needed for a throughput | E06 |
| Latency per hop | gap ≈ a + b·idle | chains of dependent tasks | 0.18 + 0.65·idle |
| Parse cost | files × cost/file | DAG-folder load time | 0.86 ms/file + 67 µs/task |
| Critical path | longest chain | DAG makespan floor | [Fundamentals](Workflow-Orchestration-Fundamentals) |

## 2. Speed-up and Amdahl-style saturation
![Speed-up and Little's law](images/fig-efficiency-model.png)
<sub>Figure 1 — Left: measured speed-up relative to P=4 against ideal linear scaling. Right: average concurrency implied by Little's law versus the configured P (Postgres runs).</sub>

If a fraction *s* of work is serial (scheduling, start-up that does not parallelise), speed-up on *P* workers is bounded by 1/(*s* + (1−*s*)/*P*) ([Amdahl's law](https://en.wikipedia.org/wiki/Amdahl%27s_law)). On a 4-vCPU host, task start-up competes for the same cores, so the effective *s* grows with *P* — consistent with the measured per-task overhead rising 0.4 s → 4 s.

### Numerical N1 — makespan and efficiency
64 independent tasks, 5 s each. (a) Ideal makespan at P = 4, 16, 32? (b) Observed (Postgres) 127.1 s, 42.0 s, 27.7 s ⇒ efficiency?

<details><summary><b>Solution</b></summary>

**Step 1 — waves = ⌈N / P⌉**
- P = 4: ⌈64 / 4⌉ = 16
- P = 16: ⌈64 / 16⌉ = 4
- P = 32: ⌈64 / 32⌉ = 2

**Step 2 — (a) ideal makespan = waves × 5 s**
- P = 4: 16 × 5 = **80 s**
- P = 16: 4 × 5 = **20 s**
- P = 32: 2 × 5 = **10 s**

**Step 3 — (b) efficiency = ideal ÷ observed**
- P = 4: 80 / 127.1 = **63.0 %**
- P = 16: 20 / 42.0 = **47.6 %**
- P = 32: 10 / 27.7 = **36.0 %**
</details>

### Numerical N2 — Little's law check
At P = 32 the run produced λ = 64/27.7 = 2.31 tasks/s with mean task duration W = 5 + 3.99 = 8.99 s. Average concurrency? Compare with P.

<details><summary><b>Solution</b></summary>

**Step 1 — throughput λ**
- λ = 64 tasks / 27.7 s = 2.31 tasks/s

**Step 2 — mean task duration W**
- W = 5 s sleep + 3.99 s overhead = 8.99 s

**Step 3 — Little's law, L = λ × W**
- L = 2.31 × 8.99 = **≈ 20.7 tasks** running on average

**Step 4 — compare with the configured P = 32**
- The peak concurrency reached 32, but the average was only ≈ 21 (ramp-up and ramp-down lower it).

**Step 5 — same calculation for the other cells**
- P = 4: λ = 0.504, W = 5.42 → L ≈ 2.7
- P = 16: λ = 1.522, W = 6.41 → L ≈ 9.8

**Conclusion:** average concurrency, not the configured limit, sets real throughput.
</details>

### Numerical N3 — speed-up
Throughput at P=4 is 0.504 tasks/s and at P=32 is 2.307 tasks/s. Speed-up and parallel efficiency of the scaling?

<details><summary><b>Solution</b></summary>

**Step 1 — speed-up**
- speed-up = 2.307 / 0.504 = **4.58×**

**Step 2 — resources added**
- slot ratio = 32 / 4 = 8×

**Step 3 — scaling efficiency**
- 4.58 / 8 = **0.57 = 57 %**

**Conclusion:** 8× the slots delivered only 4.6× the throughput.
</details>

## 3. Parse budget
![Parse budget](images/fig-parse-budget.png)
<sub>Figure 2 — Serial parse time versus number of DAG files for different per-file costs (model extrapolated from E05). Real deployments parse files in parallel processes, so divide by the number of processes for a first-order estimate.</sub>

### Numerical N4 — how many files fit?
Re-parse interval 30 s; serial parsing; (a) lean file 0.86 ms; (b) file with 21 ms of top-level work; (c) 500 ms (remote call).

<details><summary><b>Solution</b></summary>

**Step 1 — budget**
- Interval = 30 s (serial parsing assumed)

**Step 2 — files that fit = budget ÷ cost per file**
- (a) lean file, 0.86 ms: 30 / 0.00086 ≈ **34,900 files**
- (b) 21 ms of top-level work: 30 / 0.021 ≈ **1,430 files**
- (c) 500 ms (remote call): 30 / 0.5 = **60 files**

**Step 3 — interpret**
- One remote call at import time cuts capacity by almost three orders of magnitude (34,900 → 60).

**Step 4 — with 4 parsing processes**
- Capacity is roughly 4× higher in each case.
</details>

### Numerical N5 — measured penalty
E05: 500 files, 5 tasks each — lean 0.599 s, top-level I/O 10.640 s. Per-file extra and factor?

<details><summary><b>Solution</b></summary>

**Step 1 — extra time**
- 10.640 − 0.599 = 10.041 s

**Step 2 — extra per file**
- 10.041 s / 500 files = 0.0201 s = **20.1 ms per file** (injected: 20 ms)

**Step 3 — penalty factor**
- 10.640 / 0.599 = **×17.8**
</details>

## 4. Scheduling latency
Gap ≈ **0.18 s + 0.65 × idle-sleep** (E10). For a chain of *K* dependent tasks of duration *d*: runtime ≈ *K*(*d* + gap).

### Numerical N6 — chain runtime
A chain of 50 one-second tasks. Estimate runtime with idle-sleep 5 s versus 0.1 s. (Use the fitted gap model.)

<details><summary><b>Solution</b></summary>

**Step 1 — gap at idle-sleep 5 s**
- gap = 0.18 + 0.65 × 5 = 0.18 + 3.25 = 3.43 s

**Step 2 — runtime at idle-sleep 5 s**
- 50 × (1 + 3.43) = 50 × 4.43 = **≈ 222 s**

**Step 3 — gap at idle-sleep 0.1 s**
- gap = 0.18 + 0.65 × 0.1 = 0.245 s

**Step 4 — runtime at idle-sleep 0.1 s**
- 50 × (1 + 0.245) = 50 × 1.245 = **≈ 62 s**

**Step 5 — compare**
- 222 / 62 = 3.6× faster

**Note:** merging pairs of tasks (25 hops) halves the gap cost in either case; the CPU/database cost of a low idle-sleep was not measured.
</details>

## 5. Tuning checklist
| Symptom | Measure | Typical lever |
|---|---|---|
| slow scheduling with many DAGs | folder load time, DAG count | remove top-level I/O; parallel parsing; split environments |
| low throughput | efficiency, avg concurrency | scale out across hosts; fix pools; reduce per-task start-up |
| long chains slow | gap per hop | merge tasks; scheduler loop settings (measure cost) |
| UI/DB slow | table sizes, slow queries | retention, indexes, pool sizing |
| sensor starvation | slot occupancy | reschedule/deferrable, separate pool |

## Questions and answers

<details><summary><b>[Basic]</b> Define parallel efficiency.</summary>

Ideal makespan divided by observed makespan; 100 % means no scheduling or start-up loss.
</details>
<details><summary><b>[Intermediate]</b> Why can efficiency decline although concurrency reaches the limit?</summary>

Peak concurrency says tasks overlapped, not how long ramp-up, start-up and queueing took; wall time includes those losses.
</details>
<details><summary><b>[Intermediate]</b> Use Little's law to size workers for 10 tasks/s of 6-second tasks.</summary>

1. Little's law: L = λ × W
2. λ = 10 tasks/s, W = 6 s
3. L = 10 × 6 = **60 concurrent slots**
4. Add headroom (for example 25 % → 75 slots)
</details>
<details><summary><b>[Advanced]</b> A new top-level import adds 120 ms per file to 600 files. Impact?</summary>

1. Extra cost per file = 120 ms = 0.12 s
2. Extra serial parse time per cycle = 600 × 0.12 = **72 s**
3. Compare with the interval: 72 s > 30 s
4. Consequence: the processors fall behind and DAG updates lag
5. Fix: move the import into the task
</details>
<details><summary><b>[Advanced]</b> Why is a fitted linear model from three points only a summary?</summary>

It has one degree of freedom for error; it cannot reveal curvature or confirm causes. Treat as a working model and replicate with more points and repeats.
</details>
<details><summary><b>[Advanced]</b> How would you test the CPU-contention hypothesis for rising per-task overhead?</summary>

Vary available CPU (cgroup/taskset), measure task start-up phases with timestamps, compare overhead at fixed P across vCPU counts; if overhead scales with CPU oversubscription, the hypothesis holds.
</details>

## References
- Amdahl's law — <https://en.wikipedia.org/wiki/Amdahl%27s_law>
- Little's law — <https://en.wikipedia.org/wiki/Little%27s_law>
- Airflow best practices — <https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html>
