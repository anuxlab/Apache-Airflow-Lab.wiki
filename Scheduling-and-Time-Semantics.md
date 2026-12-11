# Scheduling and Time Semantics

> **Level:** intermediate → advanced. Mistakes here cause silent data errors: missing partitions, double processing, off-by-one days.

## 1. Ways a DagRun starts
| Trigger | Mechanism | Example |
|---|---|---|
| **Time** | cron expression, preset, or timetable | `schedule="0 2 * * *"`, `"@daily"` |
| **Data / event** | assets (producer updates → consumer runs) | `schedule=[orders_asset]` |
| **Manual / API** | UI, REST, CLI | `airflow dags trigger` |
| **Backfill** | scheduler-managed reprocessing of past dates | Airflow 3 backfills |

```mermaid
flowchart TD
  S{"How should this DAG start?"}
  S -->|"fixed calendar"| T["cron / timetable"]
  S -->|"when upstream data is updated"| A["asset schedule"]
  S -->|"human or external system decides"| M["manual / REST trigger"]
  S -->|"re-process history"| B["backfill / catch-up"]
  T --> I["make tasks idempotent + key by logical date"]
  A --> I
  B --> I
```

## 2. Cron essentials
`minute hour day-of-month month day-of-week`

| Expression | Meaning | Runs per day |
|---|---|---:|
| `0 2 * * *` | 02:00 daily | 1 |
| `*/15 * * * *` | every 15 min | 96 |
| `0 2 * * 1-5` | 02:00 Mon–Fri | 1 (5 per week) |
| `0 0 1 * *` | midnight on the 1st | 1/month |
| `@daily`, `@hourly` | presets | 1, 24 |

## 3. Logical date and data interval
A run is *about a period*, identified by its **logical date**; for interval-based timetables the period is the **data interval** `[start, end)`. Tasks must derive the period from context (`ds`, `data_interval_start/end`, `logical_date`) — never from the wall clock — so that re-running an old run reproduces the same output.

![Data interval vs execution time](images/fig-data-interval.png)
<sub>Figure 1 — Classic interval semantics: the run for a day's interval starts when the interval ends.</sub>

> [!WARNING]
> Semantics differ between timetable types (interval-based vs trigger-time cron) and have changed across Airflow generations. **Test, don't assume.** Our E07 recorded run counts and logical dates for `@daily` on 3.1.8 and 3.4.0 (identical) but did not record `data_interval_*`; recording it is listed in [Research Directions](Research-Directions).

## 4. Catch-up and backfill
- `catchup=True`: the scheduler creates runs for all missed periods between `start_date` and now (or `end_date`).
- **Backfill** (Airflow 3: scheduler-managed): explicit re-run of a date range, visible in the UI/API.
- Safe only with **idempotent** tasks ([ETL results](Results-ETL-and-Idempotency)).

**E07 observation (3.1.8 and 3.4.0):** `@daily`, 2025-01-01 → 2025-01-05, `max_active_runs=2` ⇒ **5 runs**, all `scheduled`, logical dates at 00:00 UTC, **5 distinct `ds` values** stamped by the tasks, 5/5 success.

## 5. Asset-aware (data-driven) scheduling
```python
orders = Asset("orders_daily")
@task(outlets=[orders])          # producer: marks asset updated on SUCCESS
def publish(): ...
@dag(schedule=[orders])          # consumer: runs after the asset is updated
def consume_orders(): ...
```
- An asset event is emitted only if the producing task **succeeds**.
- A consumer scheduled on several assets runs when **all** have been updated since its last run (default; richer expressions are available).
- External events can be pushed through the REST API; watchers can pull from message queues.
- **E07:** the consumer ran as `asset_triggered` and succeeded without any time schedule.

## 6. Time-zone and DST pitfalls
| Pitfall | Mitigation |
|---|---|
| Local-time schedules around daylight-saving changes (a time that does not exist, or occurs twice) | use UTC schedules; convert in the consumer |
| Naive datetimes | always use timezone-aware `start_date` |
| `datetime.now()` inside tasks | use logical date/`ds` |
| `start_date` set dynamically (e.g. "now") | use a fixed date |

## 7. Numericals
**N1 — number of runs.** A DAG with `@daily` and `catchup=True` is unpaused when `start_date` is 400 days ago; each run takes 10 min; `max_active_runs=4`; assume no other limits. Runs created? Minimum wall-clock?

<details><summary><b>Solution</b></summary>

**Step 1 — runs created**
- one per day for 400 days ≈ **400 runs**

**Step 2 — waves with max_active_runs = 4**
- ⌈400 / 4⌉ = 100

**Step 3 — wall-clock**
- 100 × 10 min = **1,000 min ≈ 16.7 h**

**Step 4 — effect of raising max_active_runs to 10**
- ⌈400 / 10⌉ = 40 waves
- 40 × 10 min = **400 min ≈ 6.7 h** (if task and pool limits allow)
</details>

**N2 — cron arithmetic.** How many runs per 30-day month for `*/15 * * * *`? For `0 2 * * 1-5` (assume 22 weekdays)?

<details><summary><b>Solution</b></summary>

**Step 1 — `*/15 * * * *` per day**
- 24 h × 4 = 96 runs/day

**Step 2 — per 30-day month**
- 96 × 30 = **2,880 runs**

**Step 3 — `0 2 * * 1-5` per month**
- one run per weekday = **22 runs**
</details>

**N3 — catch-up cost.** 400 catch-up runs × 12 tasks each = how many task instances? If metadata is retained for 28 days, what is the steady-state TI row count for a DAG that runs hourly with 12 tasks?

<details><summary><b>Solution</b></summary>

**Step 1 — task instances created by the catch-up**
- 400 runs × 12 tasks = **4,800 TIs**

**Step 2 — steady state for an hourly DAG**
- runs retained = 24 × 28 = 672

**Step 3 — rows retained**
- 672 × 12 = **8,064 TI rows**
</details>

## Questions and answers

<details><summary><b>[Basic]</b> What is a logical date?</summary>

The identifier of the period a run represents — not necessarily when it executes.
</details>
<details><summary><b>[Basic]</b> What does <code>catchup=False</code> do?</summary>

The scheduler creates only the latest due run instead of one per missed interval.
</details>
<details><summary><b>[Intermediate]</b> Why use <code>ds</code> instead of "today"?</summary>

A re-run or backfill must process *that run's* partition; wall-clock time makes the result depend on when the code runs.
</details>
<details><summary><b>[Intermediate]</b> When is an asset marked updated?</summary>

When the producing task finishes successfully; failed or skipped producers do not trigger consumers.
</details>
<details><summary><b>[Advanced]</b> Your consumer must run only after BOTH assets A and B update, but A updates 10 times before B updates once. How many consumer runs?</summary>

By default one: the condition "all assets updated since the last run" becomes true once B updates; the earlier A events do not create additional runs by themselves.
</details>
<details><summary><b>[Advanced]</b> How can a daily job be both correct under catch-up and safe under retry?</summary>

Derive the period from the logical date, write with a delete-write (or merge) keyed by that period inside one transaction, and verify with an independent expected count (the pattern of E03).
</details>

## References
- DAG runs — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html>
- Asset-aware scheduling — <https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html>
- Timetables — <https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/timetable.html>
