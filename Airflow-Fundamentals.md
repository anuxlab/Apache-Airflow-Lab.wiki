# Airflow Fundamentals

> A compact, accurate mental model of Apache Airflow 3 — enough to read every experiment in this wiki. Statements about architecture follow the official *Architecture Overview*.

## 1. The core abstractions
| Concept | Meaning | Where we exercise it |
|---|---|---|
| **DAG** | A directed acyclic graph of tasks with a schedule and metadata | all experiments |
| **Task / Operator** | A unit of work; operators are task templates (`@task`, `BashOperator`, …) | E01–E10 |
| **TaskFlow API** | Python-decorator authoring; return values flow as XComs | E01, E03, E04 |
| **XCom** | Small values passed between tasks via the metadata database | E03 passes *paths*, not data |
| **DagRun / TaskInstance** | One execution of a DAG / of a task within a run | observed in E06–E10 |
| **Dynamic task mapping** | One task definition expanded at run time into N instances | E04 |
| **Asset** | A named data object; tasks *produce* it, DAGs can be scheduled on it | E07 |
| **Trigger rule** | Condition on upstream states that lets a task run (`all_success`, `all_done`, `none_failed_min_one_success`, …) | E08 |

## 2. Components of an Airflow 3 deployment
![Runtime topology](images/fig-architecture.png)
<sub>Figure 1 (repeated) — The components our harness starts on one VM.</sub>

| Component | Responsibility |
|---|---|
| **Scheduler** | triggers scheduled workflows and submits tasks to the executor; the *executor* is a configuration property of the scheduler, not a separate service |
| **DAG processor** | parses DAG files and serialises them into the metadata database; a **required, standalone** process in Airflow 3, which keeps author code out of the scheduler |
| **API server** | serves the REST API and UI; also the **Execution API** through which tasks report state without direct database access |
| **Metadata database** | stores state of DAGs, runs and tasks — usually PostgreSQL or MySQL in production |
| **Workers** | execute tasks (inside the scheduler process for LocalExecutor; separate long-running processes for Celery; pods for Kubernetes) |
| **Triggerer (optional)** | runs deferred tasks in an asyncio event loop |

## 3. Life of a task (as exercised by our harness)
1. The DAG processor imports the DAG file and writes the serialised DAG to the database (**E05 measures this step**).
2. The scheduler creates a DagRun (scheduled, manual or asset-triggered — **E07**) and decides which task instances are ready.
3. The executor starts or queues the task (**E06, E09**); a task process starts (**per-task overhead in E06**).
4. The task reports state through the Execution API; the scheduler notices completion on its next loop (**E10 latency gap**).
5. Downstream tasks become ready according to trigger rules (**E08**).

Each experiment therefore targets one stage of this pipeline, which is why results compose into a coherent picture of end-to-end latency.

## 4. Version note
Airflow 3 changed several APIs (SDK imports under `airflow.sdk`, standalone DAG processor, Execution API). Minor versions also drift (the `DagBag` constructor changed between 3.1 and 3.4). The lab's `compat.py` exists for this reason; see [Threats and Lessons](Threats-to-Validity-and-Lessons).

<details><summary><b>Q1.</b> Why does the scheduler not run DAG-author code in Airflow 3?</summary>

Parsing happens in a separate DAG-processor process, and tasks run in workers; the scheduler only reads serialised DAGs from the database. This separates author-provided code from the component that controls scheduling.
</details>

<details><summary><b>Q2.</b> Which stage does E10 measure?</summary>

Stage 4→5: the delay between a task finishing and its successor starting — scheduler loop, queueing and task-process start.
</details>

## References
- Architecture overview — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html>
- Executors — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/executor/index.html>
- Dynamic task mapping — <https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/dynamic-task-mapping.html>
