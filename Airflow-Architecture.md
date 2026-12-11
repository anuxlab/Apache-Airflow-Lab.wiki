# Airflow Architecture

> **Level:** foundations → intermediate. Statements follow the official *Architecture Overview* for Airflow 3; the lab's own measurements are cited where they illustrate a component.

![Airflow 3 architecture](images/fig-airflow3-architecture.png)
<sub>Figure 1 — Airflow 3 components. Tasks reach the system through the API server (Execution API) rather than the database.</sub>

## 1. Components
| Component | Responsibility | Notes |
|---|---|---|
| **API server** | REST API, UI, and the **Execution API** used by running tasks | replaces the 2.x webserver; stateless, scale horizontally |
| **Scheduler** | creates DagRuns, decides which task instances are ready, hands them to the **executor** | HA: several schedulers may run, coordinating through the database (row-level locking) |
| **DAG processor** | parses DAG files from **DAG bundles**, serialises DAGs into the database | standalone and required in Airflow 3 |
| **Executor** | *where/how* tasks run (Local, Celery, Kubernetes, Edge …) | configured as part of the scheduler |
| **Workers / task runner** | execute task code using the Task SDK; report state via the Execution API | processes, long-lived workers, or pods |
| **Triggerer** | runs deferred tasks as asyncio coroutines | optional; see [Sensors and Deferrable Operators](Sensors-and-Deferrable-Operators) |
| **Metadata database** | durable state of DAGs, runs, tasks, XComs, connections… | PostgreSQL or MySQL in production; SQLite for development |
| **DAG bundle** | versioned source of DAG code (git, local folder, object storage…) | enables DAG versioning |

## 2. How a DAG run happens
```mermaid
sequenceDiagram
  participant Dev as DAG author
  participant Proc as DAG processor
  participant DB as Metadata DB
  participant Sch as Scheduler
  participant Exe as Executor
  participant Wrk as Worker (task runner)
  participant API as API server
  Dev->>Proc: DAG file appears in bundle
  Proc->>DB: serialised DAG
  Sch->>DB: create DagRun, mark tasks scheduled
  Sch->>Exe: queue ready task instances
  Exe->>Wrk: start task
  Wrk->>API: "I am running" (Execution API)
  Wrk->>Wrk: run user code
  Wrk->>API: state = success / failed, XCom
  API->>DB: persist
  Sch->>DB: read state → schedule downstream
```

## 3. Airflow 2 vs 3 at a glance
| Aspect | Airflow 2.x | Airflow 3.x |
|---|---|---|
| Task ↔ database | tasks (workers) access the DB directly | tasks use the **Execution API** |
| DAG parsing | DAG processor could be inside the scheduler | **standalone** DAG processor |
| UI | Flask-based webserver | React UI on FastAPI |
| DAG code versions | latest file only | **DAG versioning** |
| Backfills | CLI process outside scheduler | **scheduler-managed** |
| Authoring imports | `airflow.decorators`, `airflow.models.DAG` | stable **`airflow.sdk`** |
| Remote / multi-language tasks | limited | Task SDK + Edge Executor |

## 4. Failure domains (what happens if X stops?)
| Component down | Effect |
|---|---|
| Scheduler | no new runs/tasks scheduled; running tasks continue |
| DAG processor | new/changed DAGs are not picked up; existing runs continue |
| API server | UI/API unavailable; **running tasks cannot report state** (Airflow 3) |
| Triggerer | deferred tasks do not resume |
| Worker | its running tasks fail/are rescheduled per retry policy |
| Metadata DB | everything stalls — it is the single source of truth |

## 5. Lab evidence
- The harness starts **api-server + dag-processor + scheduler** (plus Celery workers) on one runner (see [Experiment Setup](Experiment-Setup)); a shared JWT secret is required so tasks can authenticate to the Execution API.
- The *discovery* failure of our first run lived in the DAG processor ("Found 2 files"), not the scheduler — knowing the component boundaries shortened diagnosis ([Lessons](Threats-to-Validity-and-Lessons)).

## Questions and answers

<details><summary><b>[Basic]</b> Which component parses DAG files in Airflow 3?</summary>

The standalone DAG processor; the scheduler reads the serialised result from the metadata database.
</details>
<details><summary><b>[Basic]</b> Where does an executor run?</summary>

It is configured as part of the scheduler; it launches or queues tasks on workers.
</details>
<details><summary><b>[Intermediate]</b> Why did Airflow 3 introduce the Execution API?</summary>

To stop tasks from touching the metadata database directly: better isolation/security, simpler worker dependencies, and the possibility of remote or non-Python task execution.
</details>
<details><summary><b>[Intermediate]</b> Workers are healthy but the UI shows tasks "running" forever. What do you check first?</summary>

API-server availability and reachability from workers (state updates travel through the Execution API), the shared JWT secret/token validity, then worker logs.
</details>
<details><summary><b>[Advanced]</b> How can several schedulers run concurrently without double-scheduling?</summary>

They coordinate through the database using row-level locks when selecting task instances; this requires a database with proper locking support (PostgreSQL or MySQL 8+), not SQLite.
</details>
<details><summary><b>[Advanced]</b> A DAG file is edited while a run is in progress. What does DAG versioning change?</summary>

Runs remain associated with the DAG version they started with, so the UI/API can show which code produced a run and results are auditable.
</details>

## References
- Architecture overview — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html>
- Executors — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/executor/index.html>
