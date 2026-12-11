# Lab Findings → Production Decisions

> How each lab finding maps to a production decision. For what specific organisations report about their own deployments (with sources and scale), see [Industry Adoption and Case Studies](Industry-Adoption-and-Case-Studies); the scenarios below are generic engineering patterns. Airflow originated at Airbnb (2014) and is an Apache Software Foundation top-level project, widely used for batch data and ML pipelines.

## 1. Scenario map
| Scenario | Lab experiment | Decision supported | Evidence |
|---|---|---|---|
| **Large DAG estates** (hundreds of files, YAML/DB-driven factories) | E05 | enforce a parse-time budget; ban I/O at import time | +10 s per 500 files at 20 ms/file |
| **Daily regulatory or financial reporting** | E03, E07 | partition-replace loads + non-retryable gates; safe backfills | 0 duplicates; gate at 20 % rejects |
| **Per-tenant / per-file processing** | E04 | dynamic mapping with bounded width | mapped ≈ static ≤ 100 |
| **Capacity planning on one host** | E06 | plan around throughput per host (≈ 2.3–2.4 short tasks/s on 4 vCPU), not slot counts | saturation at P ≥ 16 |
| **Scaling beyond one host** | E09 | distribute with Celery/Kubernetes only across machines | topology-neutral on one VM |
| **Developer machines and CI** | E06 | SQLite acceptable for short-task smoke tests | no failures observed |
| **Latency-sensitive micro-batch chains** | E10 | tune idle-sleep (measure CPU/DB cost) and merge trivial hops | 75.9 s → 9.5 s per 20-hop chain |
| **Cross-team data dependencies** | E07 | assets instead of aligned cron schedules | consumer ran `asset_triggered` |
| **Flaky external APIs** | E08 | retries with delay, tolerant joins, guaranteed cleanup, alerting callbacks | all states as designed |
| **Upgrading Airflow versions** | E00–E02, Run-1 lessons | per-version matrix, compat layer, discovery guard | 3.4 `DagBag` change |

## 2. Worked examples
### 2.1 "Our scheduler feels slow"
1. Count DAG files and measure folder load time (E05 method). If hundreds of files each do I/O at import, fix that first: it was the largest single effect we measured (×6 to ×21).
2. Measure the gap between dependent tasks (E10 method). If it is seconds per hop, the idle-sleep setting and the number of hops matter more than task runtime.
3. Only then consider executors.

### 2.2 "We want 10× throughput"
1. Compute ideal vs observed for your task mix (E06 method).
2. If efficiency is already falling at your current P, more slots on the same host will not help.
3. Scale out across hosts and re-measure throughput per host.

### 2.3 "We must re-process 400 days"
1. Confirm tasks are idempotent (E03 method), and keys derive from `ds`.
2. Cap `max_active_runs`; run catch-up in bounded windows (E07).
3. Verify results with an independent expected-count check.

## 3. Adoption checklist
- [ ] Parse-time budget in CI
- [ ] Discovery guard (N files → N DAGs)
- [ ] Idempotent writes with partition keys
- [ ] Non-retryable quality gates
- [ ] Efficiency tracked against ideal for large fan-outs
- [ ] Time semantics tested per Airflow version
- [ ] Retries, tolerant joins, cleanup, alert callbacks
- [ ] Diagnostics and logs retained as artifacts

<details><summary><b>Q1.</b> A pipeline of 30 trivial dependent tasks takes minutes though each task runs in a second. What do you measure first?</summary>

The gap between consecutive tasks (E10): with a default-like idle-sleep, latency per hop can dwarf task runtime. Then consider merging tasks or tuning the scheduler.
</details>

## Questions and answers

<details><summary><b>[Basic]</b> Which lab experiment should you reproduce first for a large DAG estate?</summary>

E05 (parse benchmark) with your real import costs.
</details>
<details><summary><b>[Numerical]</b> A team adds a 0.3 s remote call at import time to 400 files. Extra serial parse time per cycle?</summary>

1. 400 × 0.3 = **120 s** — four times a 30 s interval
2. Move the call into a task
</details>

## References
- Airflow documentation — <https://airflow.apache.org/docs/apache-airflow/stable/>
- Best practices — <https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html>
