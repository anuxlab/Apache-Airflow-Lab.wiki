# Glossary

| Term | Meaning |
|---|---|
| **Asset** | A named data object; tasks *produce* it (`outlets`), DAGs can be *scheduled* on it. |
| **Backfill** | Running a DAG for past intervals, deliberately or via catch-up. |
| **Catch-up (`catchup`)** | Scheduler behaviour of creating runs for missed intervals. |
| **Constraints file** | Version-pinned dependency list published per Airflow/Python version, used for reproducible installs. |
| **DagBag** | Airflow's in-process collection of parsed DAGs; its constructor changed between 3.1 and 3.4. |
| **DAG processor** | Component that parses DAG files and serialises them to the metadata database (standalone in Airflow 3). |
| **DagRun / TaskInstance** | One execution of a DAG / of a task within a DAG run. |
| **`ds`** | Logical date as `YYYY-MM-DD`; used to key partitions. |
| **Dynamic task mapping** | Expanding one task definition into *N* run-time instances (`.expand`). |
| **Efficiency** | ideal ÷ observed makespan, with ideal = ⌈N/P⌉ × task duration. |
| **Execution API** | API-server interface through which Airflow 3 tasks report state without direct database access. |
| **Executor** | Mechanism by which the scheduler runs task instances (Local, Celery, Kubernetes). |
| **Gap** | Time between the end of one task and the start of its successor in a chain; scheduling latency per hop. |
| **Idempotent** | Re-execution yields the same final state. |
| **Logical date** | Identifier of the period a run represents; not necessarily its wall-clock execution time. |
| **Matrix (CI)** | A set of job variants generated from axes (versions, sizes, configurations). |
| **Metadata database** | Store of DAG, run and task state (SQLite for dev; PostgreSQL/MySQL for production). |
| **Overhead per task** | Mean task duration minus its intended duration (sleep). |
| **Peak concurrency** | Maximum number of task instances overlapping in time. |
| **Quality gate** | Check that stops a pipeline when data violate thresholds. |
| **Safe-mode discovery** | DAG discovery setting that parses only files containing both "airflow" and "dag". |
| **Scheduler idle sleep** | Wait between scheduler loops when no work is found (`scheduler_idle_sleep_time`). |
| **TaskFlow API** | Decorator-based DAG authoring (`@dag`, `@task`) with implicit XCom passing. |
| **Throughput** | Tasks completed per second over a DagRun. |
| **Trigger rule** | Condition on upstream task states that allows a task to run. |
| **Triggerer** | Optional component running deferred tasks in an asyncio loop. |
| **XCom** | Small values exchanged between tasks through the metadata database. |
