# Metadata Database and State

> **Level:** intermediate → advanced. The metadata database is Airflow's single source of truth; its health sets the ceiling of the whole system.

## 1. What is stored
| Data | Examples |
|---|---|
| Definitions | serialised DAGs, DAG versions, import errors |
| Runs & tasks | DagRuns, TaskInstances (state, try number, start/end times, hostname) |
| Inter-task data | XComs |
| Configuration data | connections, variables, pools |
| Scheduling data | asset events, backfills |
| Audit | event log |

## 2. Choosing the backend
| Backend | Use | Notes |
|---|---|---|
| **SQLite** | development, tests, CI | single-writer; no HA scheduling |
| **PostgreSQL** | production (common default) | row-level locking supports multiple schedulers; mature tooling |
| **MySQL** | production alternative | e.g. Shopify's reported setup used MySQL 8 |

**Lab evidence (E06):** SQLite completed all 64 tasks at P up to 32 with throughput on par with a Postgres service container — *for short, light tasks and one scheduler*. That is not evidence about concurrent schedulers, long transactions or large histories.

## 3. Why the database is the bottleneck-in-waiting
```mermaid
flowchart LR
  S["scheduler loops"] -->|"read/write state"| DB[("metadata DB")]
  A["API server"] --> DB
  P["DAG processor"] -->|"serialised DAGs"| DB
  W["workers via Execution API"] --> A
  H["UI / API users"] --> A
```
Every task state change, every scheduler loop and every UI page touches this database. Large histories slow queries and the UI.

## 4. Growth and retention
**Rows per day ≈ DagRuns/day × tasks per DAG** (plus XComs, logs rows, events). Without clean-up it grows without bound. Remedies:
- `airflow db clean` to archive/delete old rows (available since 2.3); schedule it as a maintenance DAG.
- Keep XComs small; avoid per-task payloads.
- Right-size connection pools; add read replicas only for reporting.
- Shopify reported a **28-day metadata retention policy** at 10,000+ DAGs scale to keep the database healthy.

### Numerical N1 — retained rows
A platform runs 150,000 DagRuns/day with an average of 10 tasks per DAG (illustrative). Task-instance rows added per day? Retained after 28 days vs 365 days?

<details><summary><b>Solution</b></summary>

**Step 1 — task-instance rows per day**
- 150,000 runs × 10 tasks = **1.5 million rows/day**

**Step 2 — retained with 28-day retention**
- 1.5 M × 28 = **42 million rows**

**Step 3 — retained with 365-day retention**
- 1.5 M × 365 = **547.5 million rows**

**Step 4 — ratio**
- 547.5 / 42 ≈ **13×** larger

**Conclusion:** unbounded retention multiplies table size and index maintenance by an order of magnitude (before counting XComs and events).
</details>

### Numerical N2 — XCom size
200 mapped tasks each return a 50 KB result via XCom, 24 runs/day. Daily XCom volume?

<details><summary><b>Solution</b></summary>

**Step 1 — XCom per run**
- 200 tasks × 50 KB = 10,000 KB = **10 MB**

**Step 2 — per day (24 runs)**
- 10 MB × 24 = **240 MB/day**

**Step 3 — per 28 days**
- 240 MB × 28 = 6,720 MB ≈ **6.7 GB**

**Step 4 — alternative: pass a URI instead**
- 200 tasks × 100 bytes × 24 runs = 480,000 bytes ≈ **0.5 MB/day**

**Conclusion:** writing results to object storage and passing a URI cuts the volume by about 500×.
</details>

## 5. Operational practices
| Practice | Reason |
|---|---|
| Back up and test restores | the DB holds all state |
| Use connection pooling and tune pool sizes | many components connect |
| Monitor slow queries, table sizes, locks | early warning |
| Run `db migrate` as a controlled upgrade step | schema changes between versions |
| Keep DAG processor and scheduler close to the DB | latency multiplies per loop |

## Questions and answers

<details><summary><b>[Basic]</b> Which database should production use?</summary>

PostgreSQL or MySQL; SQLite is for development and tests.
</details>
<details><summary><b>[Basic]</b> What is stored in XCom?</summary>

Small values passed between tasks; stored in the metadata database.
</details>
<details><summary><b>[Intermediate]</b> The UI has become slow after a year. First checks?</summary>

Table sizes (task_instance, dag_run, xcom, log), retention policy / `db clean`, missing indexes or bloat, and the number of runs displayed per DAG.
</details>
<details><summary><b>[Intermediate]</b> Why does SQLite not support highly-available scheduling?</summary>

It lacks the row-level locking the scheduler relies on to avoid two schedulers picking the same task; use PostgreSQL/MySQL.
</details>
<details><summary><b>[Advanced]</b> Design a retention policy for a 10,000-DAG platform.</summary>

Define per-table retention (e.g. 28–90 days for runs/TIs, shorter for XCom/log rows), run `db clean` regularly with archive-before-delete if audit is required, keep long-term analytics in a warehouse fed from Airflow's API/exports, and alert on table-size growth.
</details>
<details><summary><b>[Advanced]</b> Why can a single huge DAG (10,000 tasks) hurt even with a fast DB?</summary>

Each scheduler loop evaluates dependencies for its task instances; large run graphs mean many rows and bigger serialised DAGs, more locking, and slow UI rendering. Split into sub-DAGs/asset-linked DAGs.
</details>

## References
- Set up a database backend — <https://airflow.apache.org/docs/apache-airflow/stable/howto/set-up-database.html>
- Shopify Engineering: lessons running Airflow at scale — <https://shopify.engineering/lessons-learned-apache-airflow-scale>
