# DAGs, Tasks and Operators

> **Level:** foundations → intermediate. Authoring building blocks, their parameters and states.

## 1. Vocabulary
| Term | Definition |
|---|---|
| **DAG** | a graph of tasks with schedule and metadata |
| **Task** | a node: a unit of work in a DAG |
| **Operator** | a template for a task (e.g. `BashOperator`, a Python callable, a cloud operator) |
| **TaskFlow API** | `@dag` / `@task` decorators; function return values become XComs |
| **Hook** | an interface to an external system (uses a *connection*) |
| **Sensor** | a task that waits for a condition |
| **DagRun** | one execution of a DAG for a logical date |
| **TaskInstance (TI)** | one task within one DagRun (plus `map_index` if mapped) |
| **XCom** | small value passed between tasks, stored in the database |

## 2. A minimal TaskFlow DAG
```python
from datetime import datetime, timezone
from airflow.sdk import dag, task            # Airflow 3 stable SDK

@dag(schedule=None, start_date=datetime(2024, 1, 1, tzinfo=timezone.utc),
     catchup=False, default_args={"retries": 1}, tags=["demo"])
def hello():
    @task
    def extract(): return [{"qty": 2, "price": 10.0}, {"qty": 1, "price": 99.5}]
    @task
    def transform(rows): return sum(r["qty"] * r["price"] for r in rows)
    @task
    def load(total): print(f"revenue_total={total}")
    load(transform(extract()))
hello()
```
Lab evidence: this exact DAG ran successfully in all four Airflow × Python cells (E01).

## 3. Important DAG and task parameters
| Parameter | Scope | Effect |
|---|---|---|
| `schedule` | DAG | cron string, preset, timetable, list of assets, or `None` |
| `start_date` / `end_date` | DAG | bounds of scheduled history |
| `catchup` | DAG | create runs for missed intervals |
| `max_active_runs` | DAG | concurrent DagRuns |
| `max_active_tasks` | DAG | concurrent task instances in the DAG |
| `default_args` | DAG | defaults for every task (owner, retries …) |
| `retries`, `retry_delay` | task | number and spacing of retries |
| `retry_exponential_backoff`, `max_retry_delay` | task | growing delay between retries, capped |
| `execution_timeout` | task | kill a task running too long |
| `trigger_rule` | task | when the task may run, given upstream states |
| `pool`, `priority_weight` | task | slot-based concurrency and ordering |
| `on_failure_callback` etc. | task/DAG | run code on state changes |

## 4. XCom — small data between tasks
XComs are stored in the **metadata database**, so they must stay small (identifiers, paths, counts). Large data belongs in object storage or a warehouse; pass the **reference**.
```mermaid
flowchart LR
  A["task A"] -- "return value (≈ bytes–KB)" --> X[("XCom in metadata DB")]
  X --> B["task B"]
  A -. "large data" .-> S[("object store / warehouse")]
  S -. "path/URI passed via XCom" .-> B
```
Our ETL (E03) passes only file paths and a small metadata dict.

## 5. Templating and parameters
Task arguments can contain Jinja (e.g. `{{ ds }}`) rendered at run time with context values such as the logical date. Prefer deriving dates from context, never from `datetime.now()` ([Scheduling and Time Semantics](Scheduling-and-Time-Semantics)).

## 6. Task states
![Task lifecycle](images/fig-task-states.png)
<sub>Figure 1 — Main transitions of a task instance.</sub>

| State | Meaning |
|---|---|
| `none` → `scheduled` → `queued` → `running` | normal path to execution |
| `success` / `failed` | terminal outcomes of execution |
| `up_for_retry` | failed with retries left; waits `retry_delay` |
| `deferred` | waiting on a trigger (no worker slot held) |
| `skipped` | not executed (branch not chosen, short-circuit) |
| `upstream_failed` | an upstream failed and the trigger rule prevents running |

## 7. Retry timing — numerical
**N1.** A task has `retries=4`, `retry_delay=1 min`, exponential back-off that doubles each retry (ignore jitter), no cap. What is the maximum extra waiting time before the DAG gives up?

<details><summary><b>Solution</b></summary>

**Step 1 — delays (doubling, no cap)**
- retry 1: 1 min
- retry 2: 2 min
- retry 3: 4 min
- retry 4: 8 min

**Step 2 — total waiting**
- 1 + 2 + 4 + 8 = **15 min** (plus the 5 executions themselves)

**Step 3 — with `max_retry_delay` = 3 min**
- delays: 1, 2, 3, 3
- total = **9 min**
</details>

**N2.** With `retries=3` and `retry_delay=2 s`, the lab's flaky task (fails on tries 1–2) succeeded. How many attempts and how much delay?

<details><summary><b>Solution</b></summary>

**Step 1 — attempts**
- E08 measured exactly **3** attempts

**Step 2 — delays**
- before attempts 2 and 3: 2 × 2 s = **4 s**

**Step 3 — when would it fail?**
- Only if all 4 allowed attempts (1 + 3 retries) failed.
</details>

## Questions and answers

<details><summary><b>[Basic]</b> Operator vs task vs task instance?</summary>

An operator is a template; a task is an operator instance in a DAG; a task instance is that task in one specific DagRun.
</details>
<details><summary><b>[Basic]</b> Why not pass a 500 MB dataframe via XCom?</summary>

XComs live in the metadata database; large values bloat it and slow scheduling and the UI. Pass a path/URI.
</details>
<details><summary><b>[Intermediate]</b> What is the difference between <code>max_active_runs</code> and <code>max_active_tasks</code>?</summary>

The first limits concurrent DagRuns of one DAG; the second limits concurrently running task instances within that DAG (across its runs).
</details>
<details><summary><b>[Intermediate]</b> Why should DAG files avoid expensive top-level code?</summary>

The DAG processor imports files repeatedly; top-level work is paid on every parse. The lab measured ≈ 20–22 ms extra per file for 20 ms of top-level I/O (+10 s per 500 files).
</details>
<details><summary><b>[Advanced]</b> What is the semantic difference between a retry and a re-run of the same logical date?</summary>

A retry re-executes a failed *task instance attempt* inside the same run (try number increments); a re-run (clear/backfill) re-executes task instances for a run again. Both require idempotent tasks to be safe.
</details>
<details><summary><b>[Advanced]</b> How can a TaskFlow function receive an XCom from a <i>mapped</i> upstream?</summary>

It receives a lazy sequence of the mapped results (as in the lab's `total(values)`), which can be iterated or reduced without loading everything eagerly.
</details>

## References
- DAGs — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dags.html>
- Tasks — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/tasks.html>
- XComs — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/xcoms.html>
