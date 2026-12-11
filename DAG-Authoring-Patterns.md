# DAG Authoring Patterns

> Patterns used in the lab's DAGs, with the code that implements them and the experiment that validated them.

## 1. Declarative DAG file, logic in a library
```python
# dags/e03_etl_orders.py (excerpt)
from airlab import etl
from airlab.compat import AirflowFailException, current_ds, dag, task

@dag(dag_id="e03_etl_orders", schedule=None, catchup=False, max_active_runs=1,
     default_args={"owner": "data-platform", "retries": 1}, tags=["airlab", "etl"])
def e03_etl_orders():
    @task
    def extract() -> str:                       # returns a PATH, not rows
        ds = current_ds()
        rows = etl.generate_orders(n, ds, seed, dirty)
        return str(etl.write_csv(DATA / "raw" / f"orders_{ds}.csv", rows))
    ...
```
*Why:* imports stay cheap (E05), logic is unit-testable (E03), XCom stays small.

## 2. Idempotent partition load
```python
# airlab/etl.py
with con:                                        # one transaction
    con.execute("DELETE FROM fact_orders WHERE order_date=?", (ds,))
    con.executemany("INSERT INTO fact_orders VALUES (?,?,?,?,?,?,?)", rows)
```
Primary key `(order_date, order_id)` backs the guarantee. Validated: 0 duplicates after double execution.

## 3. Non-retryable quality gate
```python
try:
    etl.validate(res, float(os.environ.get("AIRLAB_ETL_MAX_REJECT", "0.2")))
except etl.DataQualityError as e:
    raise AirflowFailException(str(e))           # retrying bad data is pointless
```
Observed: `reject rate 45.7% > 20%` with a per-reason breakdown, DagRun failed, nothing loaded.

## 4. Dynamic mapping
```python
@task
def make_items() -> list[int]: return list(range(N))
@task
def square(x: int) -> int: return x * x
_total(square.expand(x=make_items()))            # width decided at run time
```
Use when the number of items is known only at run time; cap and monitor width (E04).

## 5. Failure handling
```python
@task(retries=3, retry_delay=timedelta(seconds=2))
def flaky():                                     # succeeds on the 3rd attempt
    n = get_current_context()["ti"].try_number
    if n <= 2: raise RuntimeError("transient failure")

@task(trigger_rule="none_failed_min_one_success")   # tolerant join after a branch
def join(): ...
@task(trigger_rule="all_done")                      # cleanup always runs
def cleanup(): ...
```

## 6. Assets
```python
@task(outlets=[ASSET])            # producer
def publish(): ...
@dag(schedule=[ASSET])            # consumer — no cron alignment needed
```

## 7. Version-proof imports
```python
try:    from airflow.sdk import DAG, Asset, dag, task          # Airflow 3.x
except ImportError:  from airflow import DAG ...               # Airflow 2.x
```
Confined to `airlab/compat.py` so DAG files never branch on versions.

## 8. Anti-pattern gallery
| Anti-pattern | Fix | Evidence |
|---|---|---|
| API/DB call at module level | move into a task | E05 |
| Large dataframes in XCom | pass file/object-store paths | design principle 6 |
| `datetime.now()` in tasks | use `ds` | [Scheduling and Time Semantics](Scheduling-and-Time-Semantics) |
| Plain `INSERT` on retry | delete-write partition | E03 |
| Retrying deterministic failures | `AirflowFailException` | E03 |
| DAG file without both words "airflow" and "dag" under safe mode | disable safe mode and test discovery | [Lessons](Threats-to-Validity-and-Lessons) |

<details><summary><b>Q1.</b> Why return a file path from <code>extract</code>?</summary>

XComs are stored in the metadata database; passing data through them bloats it and slows scheduling. A path (or object-store URI) keeps the database small and decouples storage from orchestration.
</details>

## Questions and answers

<details><summary><b>[Basic]</b> What makes a load idempotent?</summary>

Re-running produces the same final state: delete-then-insert of the partition in one transaction, with a primary key on the partition key.
</details>
<details><summary><b>[Intermediate]</b> Why raise <code>AirflowFailException</code> instead of a normal exception for a quality-gate failure?</summary>

It marks the task failed without consuming retries; retrying deterministic bad data wastes time and delays the alert.
</details>
<details><summary><b>[Advanced]</b> A mapped task returns 5,000 small dicts via XCom. What would you change?</summary>

Write results to object storage/table and return only a manifest path or count — XCom rows live in the metadata database and 5,000 per run multiplies storage and UI cost (see [Metadata Database](Metadata-Database-and-State)).
</details>

## References
- Airflow best practices — <https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html>
- Dynamic task mapping — <https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/dynamic-task-mapping.html>
