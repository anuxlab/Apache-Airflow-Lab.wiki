# Results: Scheduling Semantics and Resilience (E07, E08)

> **Claims under test.** *(E07)* catch-up and asset-driven scheduling behave identically across minor versions — *no prior; observe and record*. *(E08)* retries, branching, trigger rules and callbacks compose as documented.
> **Verdict: both verified.** Identical results on Airflow 3.1.8 and 3.4.0.

## 1. E07 — Catch-up and data intervals
DAG `e07_catchup_demo`: `schedule="@daily"`, `start_date=2025-01-01`, `end_date=2025-01-05`, `catchup=True`, `max_active_runs=2`; each run appends its `ds` to a file.

| Observation | 3.1.8 | 3.4.0 |
|---|---|---|
| runs created | 5 | 5 |
| run type | all `scheduled` | all `scheduled` |
| logical dates | 2025-01-01 … 2025-01-05, 00:00 UTC | identical |
| distinct `ds` stamped by tasks | 5 | 5 |
| success | 5/5 | 5/5 |

The harness waits until all runs are terminal *and* the run count is stable for 20 s, then cross-checks task side effects (stamps) against the run list (database), a deliberately redundant oracle.

## 2. E07 — Asset-driven scheduling
Producer task declares `outlets=[asset]`; consumer DAG uses `schedule=[asset]`.

| Observation | 3.1.8 | 3.4.0 |
|---|---|---|
| consumer run type | `asset_triggered` | `asset_triggered` |
| consumer state | success | success |
| producer duration observed | 8.6 s | 9.5 s |
| producer start → consumer complete | 10.6 s | 9.5 s |

The consumer was created and completed **without any time-based schedule**. In 3.4.0 the consumer finished within the harness's 2-second polling interval of the producer completing, so the two timestamps coincide; the measurement resolution is ≈ 2 s, so no latency claim finer than that is made. Per the documentation, Airflow marks an asset as updated only when the producing task *succeeds*.

## 3. E08 — Resilience patterns
```text
flaky (retries=3)        ──> success   (attempts: 3)      # fails on tries 1–2
always_fail (callback)   ──> failed    (callback fired)
downstream(always_fail)  ──> upstream_failed
pick (branch) ──> path_a success · path_b skipped
join (none_failed_min_one_success) ──> success
cleanup (all_done)       ──> success
DagRun ──> failed (by design)
```
All eight expectations matched on both versions; `flaky` ran exactly three attempts and the `on_failure_callback` produced its side-effect file.

| Pattern | Semantics verified |
|---|---|
| Retries with delay | transient failures absorbed; permanent ones surface after retries |
| Branching | unchosen path is `skipped`, not failed |
| `none_failed_min_one_success` | a join survives a skipped branch |
| `all_done` | cleanup runs regardless of upstream outcome |
| Failure callback | fires on task failure |

## 4. Real-world mapping
| Scenario | Pattern |
|---|---|
| Flaky third-party API | retries with delay, then alert via callback |
| Optional processing path | branch + tolerant join |
| Resource teardown (temp tables, clusters) | `all_done` cleanup |
| Producer/consumer teams | assets instead of aligned cron schedules |
| Re-processing history | `catchup` with idempotent tasks (see [E03](Results-ETL-and-Idempotency)) |

## 5. Limits
One DAG configuration per feature, two minor versions, `LocalExecutor`. Behaviour on custom timetables, `@daily` with different time zones, multiple-asset conditions or Celery/Kubernetes executors was not tested.

<details><summary><b>Q1.</b> Why is a skipped branch not an error for the join?</summary>

The join's trigger rule `none_failed_min_one_success` requires no failed upstreams and at least one success; skipped upstreams are neither.
</details>

<details><summary><b>Q2.</b> Why cross-check run counts against task side effects?</summary>

Two independent oracles (database state and files written by tasks) make a false pass much less likely than one.
</details>

<details><summary><b>[Numerical]</b> The flaky task has <code>retries=3</code>, <code>retry_delay=2 s</code>, fails on tries 1–2. What is the minimum time before it succeeds (task body ≈ 0)?</summary>

1. Two failures  
   ⇒ two delays = **4 s** plus three process start-ups (≈ 0.5–1 s each in the lab)  
   ⇒ **≈ 5.5–7 s**
</details>
<details><summary><b>[Numerical]</b> Catch-up created 5 runs with <code>max_active_runs=2</code>, each run 20 s. Minimum wall time?</summary>

1. Waves = ⌈5/2⌉ = 3  
   ⇒ **≥ 60 s** (plus scheduling gaps)
</details>

## References
- Asset-aware scheduling — <https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html>
- Airflow best practices — <https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html>
