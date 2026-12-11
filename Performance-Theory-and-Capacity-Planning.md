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

(a) ⌈64/4⌉×5 = **80 s**, ⌈64/16⌉×5 = **20 s**, ⌈64/32⌉×5 = **10 s**.
(b) 80/127.1 = **63.0 %**, 20/42.0 = **47.6 %**, 10/27.7 = **36.0 %**.
</details>

### Numerical N2 — Little's law check
At P = 32 the run produced λ = 64/27.7 = 2.31 tasks/s with mean task duration W = 5 + 3.99 = 8.99 s. Average concurrency? Compare with P.
<details><summary><b>Solution</b></summary>

L = λW = 2.31 × 8.99 ≈ **20.7**. The configured limit was 32 and the peak reached 32, but the *average* was ≈ 21: ramp-up and ramp-down lowered it (and the same calculation gives L ≈ 2.7 at P=4 and ≈ 9.8 at P=16). Average concurrency, not the limit, determines real throughput.
</details>

### Numerical N3 — speed-up
Throughput at P=4 is 0.504 tasks/s and at P=32 is 2.307 tasks/s. Speed-up and parallel efficiency of the scaling?
<details><summary><b>Solution</b></summary>

Speed-up = 2.307/0.504 = **4.58×** for 8× the slots ⇒ scaling efficiency = 4.58/8 = **57 %**.
</details>

## 3. Parse budget
![Parse budget](images/fig-parse-budget.png)
<sub>Figure 2 — Serial parse time versus number of DAG files for different per-file costs (model extrapolated from E05). Real deployments parse files in parallel processes, so divide by the number of processes for a first-order estimate.</sub>

### Numerical N4 — how many files fit?
Re-parse interval 30 s; serial parsing; (a) lean file 0.86 ms; (b) file with 21 ms of top-level work; (c) 500 ms (remote call).
<details><summary><b>Solution</b></summary>

Files ≈ 30 s ÷ cost: (a) **≈ 34,900**; (b) **≈ 1,430**; (c) **60**. A single remote call at import time reduces capacity by almost three orders of magnitude. With 4 parsing processes the capacity is roughly 4× higher in each case.
</details>

### Numerical N5 — measured penalty
E05: 500 files, 5 tasks each — lean 0.599 s, top-level I/O 10.640 s. Per-file extra and factor?
<details><summary><b>Solution</b></summary>

Extra = 10.640 − 0.599 = 10.041 s ⇒ **20.1 ms per file** (injected 20 ms); factor = 10.640/0.599 = **×17.8**.
</details>

## 4. Scheduling latency
Gap ≈ **0.18 s + 0.65 × idle-sleep** (E10). For a chain of *K* dependent tasks of duration *d*: runtime ≈ *K*(*d* + gap).

### Numerical N6 — chain runtime
A chain of 50 one-second tasks. Estimate runtime with idle-sleep 5 s versus 0.1 s. (Use the fitted gap model.)
<details><summary><b>Solution</b></summary>

Gap(5) = 0.18 + 3.25 = 3.43 s ⇒ 50 × (1 + 3.43) ≈ **222 s**. Gap(0.1) = 0.18 + 0.065 = 0.245 s ⇒ 50 × 1.245 ≈ **62 s** (3.6× faster). Merging pairs of tasks (25 hops) halves the gap cost in either case. Remember the CPU/database cost of low idle-sleep was *not* measured.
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

L = 10 × 6 = **60** concurrent slots (plus headroom).
</details>
<details><summary><b>[Advanced]</b> A new top-level import adds 120 ms per file to 600 files. Impact?</summary>

600 × 0.12 = **72 s** extra serial parse per cycle — larger than a 30 s interval; the processors fall behind and DAG updates lag. Move the import into the task.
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
