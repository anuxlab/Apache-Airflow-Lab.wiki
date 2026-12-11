# Research Directions

Open questions that this lab can help answer, ordered from low-effort replications to new studies.

| # | Question | Proposed experiment | Metric | Difficulty |
|---|---|---|---|---|
| R1 | How stable are the findings? | repeat every cell ≥ 5×, interleave cells across runners | median, IQR, bootstrap CI | low |
| R2 | What is the **CPU/DB cost** of low `scheduler_idle_sleep_time`? | E10 + `psutil` sampling + DB statistics | scheduler CPU %, queries/s vs gap | low |
| R3 | Why does per-task overhead rise with P (0.4 → 4 s)? | profile task-process start; vary CPU quota (`taskset`/cgroups) | start-up phases, CPU wait | medium |
| R4 | Does the idle/2 model hold on CeleryExecutor? | E10 on Celery with Redis | intercept, slope | medium |
| R5 | What does static fan-out cost at **parse and serialisation** time? | E04 + serialised-DAG size, scheduler memory | KB, MB, parse s | medium |
| R6 | When does SQLite fail? | add concurrent DAG runs, multiple writers, long transactions | error rate, lock waits | medium |
| R7 | How do real tasks change efficiency curves? | CPU-bound, I/O-bound and mixed task bodies | efficiency vs P per mix | medium |
| R8 | Does KubernetesExecutor change the picture? | `kind` cluster, pod-per-task | pod start latency, throughput | high |
| R9 | How do deferrable operators scale? | thousands of deferred tasks and the triggerer | memory, wake-up latency | high |
| R10 | Are there cross-version regressions? | add one more minor version per matrix; track trends | per-experiment deltas | low |
| R11 | Which timetable semantics did E07 exercise (interval-based vs trigger-time)? | record `data_interval_start/end` and run times for catch-up on each version | interval fields vs logical date | low |

## Hypotheses worth testing next
- **H-A:** per-hop gap has two scheduler-loop waits on average (slope ≈ 0.65 ≈ 1.3 × 0.5). *Test:* instrument loop timestamps.
- **H-B:** SQLite stays competitive until concurrent writers exceed a threshold. *Test:* R6.
- **H-C:** pre-forked Celery workers lower per-wave scheduling gaps but raise in-task overhead (E09 hint). *Test:* decompose gap vs task duration at 4 and 16 slots.

## Methodological upgrades
1. Report dispersion with every median.
2. Randomise cell-to-runner assignment where possible.
3. Record `os.cpu_count()`, kernel and CPU model in every result (partly done).
4. Pre-register hypotheses in the wiki before running (done for E03–E10).

<details><summary><b>Q1.</b> Which question turns an existing result into an actionable recommendation?</summary>

R2 — adding cost metrics to E10 allows a latency-vs-CPU trade-off curve.
</details>

## Questions and answers

<details><summary><b>[Intermediate]</b> Why record <code>data_interval_*</code> in E07 next time?</summary>

It distinguishes interval-based from trigger-time timetable semantics, which logical dates alone cannot.
</details>
<details><summary><b>[Numerical]</b> Run-to-run standard deviation of efficiency is about σ = 3 points. How many repeats <i>n</i> per cell are needed so that a 5-point difference between two cells is distinguishable at ≈ 95 % confidence?</summary>

1. For two means, SE_diff = σ√(2/n)
2. Require 1.96 × SE_diff ≤ 5  
   ⇒ n ≥ 2 × (1.96 × 3 / 5)² = 2 × 1.38 ≈ **2.8  
   ⇒ 3 repeats** under a normal approximation
3. With so few samples σ is itself uncertain and the t-distribution is wider, so plan **n ≥ 5** (and measure σ first)
</details>

## References
- Airflow configuration reference — <https://airflow.apache.org/docs/apache-airflow/stable/configurations-ref.html>
- Airflow executors — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/executor/index.html>
