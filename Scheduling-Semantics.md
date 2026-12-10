# Scheduling Semantics

> **Why it matters.** Mistakes in time semantics produce silent data errors: missing partitions, double processing, off-by-one days. E07 observed these semantics directly.

## 1. Logical date and data interval
Every DagRun has a **logical date** — an identifier of *which period* the run is about, not necessarily when it executes. Tasks that process "yesterday's partition" should derive it from the logical date (`ds`), never from the wall clock; then a re-run of an old run reproduces the same output. E03 and E07 follow this rule: partitions and stamps are keyed by `ds`.

> [!NOTE]
> Time-based schedules and their data-interval behaviour differ between Airflow 2.x and 3.x for some timetables. **Do not assume — verify**; E07 does this for the configuration we use.

## 2. Catch-up and backfill
With `catchup=True`, the scheduler creates the missed runs between `start_date` and now (or `end_date`).

| E07 observation (both 3.1.8 and 3.4.0) |
|---|
| 5 runs for 2025-01-01 → 2025-01-05, all `scheduled`, logical dates at 00:00 UTC |
| each run executed exactly once (5 distinct `ds` stamped) |
| `max_active_runs=2` bounded concurrency without changing the outcome |

**Prerequisite:** catch-up is only safe when tasks are idempotent ([E03](Results-ETL-and-Idempotency)). Otherwise a catch-up of 400 days multiplies side effects 400×.

## 3. Asset-aware (data-driven) scheduling
Instead of aligning cron schedules across teams, a producer declares the asset it updates and a consumer DAG is scheduled on that asset.

```python
ASSET = make_asset("e07_orders_daily")        # compat wrapper: Asset on 3.x
@task(outlets=[ASSET])                         # producer task
def publish(): ...
@dag(schedule=[ASSET])                         # consumer DAG
def consumer(): ...
```
Properties from the documentation and our run:
- An asset is marked updated only when the producing task **succeeds**; failed or skipped tasks do not trigger consumers.
- A consumer scheduled on several assets runs, by default, after **all** have been updated since its last run.
- External systems can push asset events through the REST API; Airflow can also *pull* via asset watchers.
- Observed (E07): the consumer run had type `asset_triggered` and completed successfully; no time schedule was involved.

## 4. Pitfalls checklist
| Pitfall | Mitigation |
|---|---|
| deriving dates from `datetime.now()` | use `ds` / logical date |
| catch-up on non-idempotent tasks | idempotent loads (delete-write by partition) |
| consumers scheduled by cron "a bit after" the producer | assets |
| assuming semantics are stable across versions | run a semantics test per version (E07) |
| hundreds of catch-up runs saturating the scheduler | `max_active_runs`, pools |

<details><summary><b>Q1.</b> Why should a task use <code>ds</code> rather than "today's date"?</summary>

A re-run or backfill of an old logical date must process that date's data. Using wall-clock time makes outputs depend on when the task happens to run.
</details>

<details><summary><b>Q2.</b> What does an asset-triggered run guarantee about the producer?</summary>

That a producing task completed successfully and emitted an asset event; it does not guarantee data quality — pair assets with quality gates.
</details>

## References
- Asset-aware scheduling — <https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html>
- DAG runs — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html>
