# Airflow Overview and History

> **Level:** foundations. Apache Airflow is an open-source platform to **author, schedule and monitor workflows as code**.

## 1. Timeline
![Airflow milestones](images/fig-history-timeline.png)
<sub>Figure 1 — Project milestones (dates from project history and release notes; the 3.4 line is the one benchmarked in this lab).</sub>

| Era | Highlights |
|---|---|
| **Origins (2014–2015)** | Created at Airbnb to manage growing data workflows; open-sourced in 2015 |
| **Apache (2016–2019)** | Apache Incubator, then a Top-Level Project of the Apache Software Foundation |
| **Airflow 1.x** | Python-defined DAGs, scheduler, executors, rich UI |
| **Airflow 2.0 (Dec 2020)** | TaskFlow API, REST API, highly-available scheduler, provider packages |
| **2.x line** | data-aware scheduling (datasets, 2.4), dynamic task mapping (2.3), deferrable operators (2.2), many scale and UX improvements |
| **Airflow 3.0 (Apr 2025)** | service-oriented architecture with a Task Execution API and Task SDK, new React/FastAPI UI, DAG versioning, scheduler-managed backfills, asset/event-driven scheduling, Edge Executor |

## 2. Design philosophy
| Principle | What it means |
|---|---|
| **Configuration as code** | workflows are Python; reviewable, testable, versioned |
| **Dynamic** | DAG structure can be generated programmatically |
| **Extensible** | operators, hooks, executors, timetables, plugins, secrets backends are pluggable |
| **Scalable** | modular components; horizontal scale with distributed executors |
| **Orchestrate, don't process** | delegate heavy computation to engines |

## 3. What Airflow is — and is not
| Good fit | Poor fit |
|---|---|
| Batch ETL/ELT with dependencies | Sub-second, per-event stream processing |
| ML training/inference pipelines (scheduled or triggered) | Low-latency request/response services |
| Cross-system coordination (warehouse, Spark, APIs, ML) | Heavy in-process computation inside tasks |
| Backfills and reprocessing | Workflows needing durable, long-lived, code-level state machines (consider durable-execution engines) |
| Data-aware pipelines between teams (assets) | One-off scripts with no dependencies |

See [When to Choose Airflow](When-to-Choose-Airflow-and-Alternatives) for a systematic comparison.

## 4. Ecosystem
- **Providers:** separately versioned packages that add operators, hooks, sensors and connections for external systems (cloud services, databases, Spark, dbt, messaging, …).
- **Executors:** Local, Celery, Kubernetes, Edge, and others.
- **Community & scale:** the 2025 community survey collected **5,818 responses from 122 countries** (largest data-engineering survey to date, per the project); see [Industry Adoption](Industry-Adoption-and-Case-Studies).
- **Licence:** Apache License 2.0.

## 5. Why versions matter for this wiki
APIs changed across the 2→3 boundary and between 3.x minors (imports under `airflow.sdk`, standalone DAG processor, Execution API; the `DagBag` constructor changed between 3.1 and 3.4). The lab therefore pins versions with constraints files and wraps volatile APIs ([Lessons](Threats-to-Validity-and-Lessons)).

## Questions and answers

<details><summary><b>[Basic]</b> What problem was Airflow created to solve?</summary>

Managing growing numbers of interdependent data jobs as code at Airbnb — scheduling, dependency management, retries and visibility that ad-hoc cron scripts lacked.
</details>
<details><summary><b>[Basic]</b> Is Airflow a data-processing engine?</summary>

No. It orchestrates work performed by other systems (and by Python tasks); heavy transformation belongs in engines such as Spark or a warehouse.
</details>
<details><summary><b>[Intermediate]</b> Name three changes in Airflow 3 and the problem each addresses.</summary>

(1) Task Execution API / Task SDK — tasks no longer access the database directly, improving isolation and enabling remote/multi-language execution. (2) DAG versioning — see which DAG definition produced a run. (3) Scheduler-managed backfills — first-class, observable reprocessing.
</details>
<details><summary><b>[Advanced]</b> Why are provider packages versioned separately from core?</summary>

Integrations change on their own cadence (cloud APIs, drivers). Decoupling lets users upgrade a connector without upgrading the orchestrator core, and keeps core small.
</details>
<details><summary><b>[Advanced]</b> When would a durable-execution engine be a better fit than Airflow?</summary>

For long-lived, event-driven business processes needing code-level state, signals and timers per workflow instance (e.g. order sagas). Airflow targets batch/data workflows with scheduled or asset-triggered runs.
</details>

## References
- Apache Airflow — <https://airflow.apache.org/>
- Airflow Survey 2025 — <https://airflow.apache.org/blog/airflow-survey-2025/>
- Airflow 3 overview (release summary) — <https://www.datacamp.com/blog/apache-airflow-3-0>
