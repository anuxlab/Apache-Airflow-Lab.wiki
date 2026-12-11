# Workflow Orchestration Fundamentals

> **Level:** foundations. **You will learn:** what orchestration is, why plain schedulers are not enough, how a DAG models work, and the reliability vocabulary (idempotency, retries, backfills, delivery semantics) used throughout this knowledge base.

## 1. From cron to orchestration
A **scheduler** answers "*when* should this command start?". An **orchestrator** answers a larger set of questions: *what depends on what, what happens when something fails, what already ran, what must be re-run, and who is told.*

```mermaid
flowchart LR
  C["cron: run at 02:00"] --> P1["problem: job B needs job A's output"]
  P1 --> D["add dependencies"]
  D --> P2["problem: A failed at 02:10 — what now?"]
  P2 --> R["add retries + alerts"]
  R --> P3["problem: reprocess last month's data"]
  P3 --> B["add backfill + idempotency"]
  B --> P4["problem: 300 jobs, who owns what, what is slow?"]
  P4 --> O["orchestrator: DAGs · state · UI · logs · RBAC"]
```

| Capability | cron / systemd timers | Orchestrator (e.g. Airflow) |
|---|---|---|
| Time-based start | ✔ | ✔ |
| Dependencies between jobs | ✘ (manual sleeps) | ✔ first-class graph |
| Retries with back-off | ✘ | ✔ per task |
| Persistent run history / state | ✘ | ✔ metadata database |
| Backfill / re-run a past period | ✘ | ✔ |
| Observability (UI, logs, metrics) | ✘ | ✔ |
| Concurrency limits across jobs | ✘ | ✔ pools, slots |
| Event/data-driven triggering | ✘ | ✔ (assets, sensors) |

## 2. Orchestration is not processing
An orchestrator **coordinates** work; engines such as Spark, a data warehouse or a Python function **do** the work. A healthy design keeps heavy computation *outside* the orchestrator (submit a job, wait for its status) and uses the orchestrator for control flow, state and observability.

| Layer | Example | Responsibility |
|---|---|---|
| Orchestration | Airflow DAG | order, retries, scheduling, state |
| Processing | Spark, SQL warehouse, dbt, Python | transform data |
| Storage | object store, warehouse, database | persist data |
| Messaging (streaming) | Kafka, Pub/Sub | continuous event transport |

> [!NOTE]
> Batch vs streaming: Airflow orchestrates **discrete, bounded runs** (a partition, a file, a model-training job). Continuous, sub-second stream processing is the domain of stream engines; Airflow can *start, monitor and reconcile* them.

## 3. The DAG model
A **directed acyclic graph** has tasks as nodes and dependencies as directed edges. *Acyclic* guarantees at least one valid execution order (a **topological order**) exists.

![Example DAG](images/fig-dag-example.png)
<sub>Figure 1 — An ETL DAG with two parallel transformation branches.</sub>

Key quantities for any DAG with task durations *dᵢ*:
- **Total work** *T₁* = Σ *dᵢ* (time on one worker).
- **Critical path** *T∞* = longest dependency chain (time with unlimited workers).
- **Parallelism bound** = *T₁ / T∞* — more workers than this cannot help.
- **Makespan on P workers** satisfies  max(*T₁/P*, *T∞*) ≤ makespan.

### Worked numerical N1 — critical path
Durations (minutes): extract 5, validate 2, transform_A 8, transform_B 6, load 4, notify 1.

<details><summary><b>Solution</b></summary>

**Step 1 — total work T₁**
- 5 + 2 + 8 + 6 + 4 + 1 = **26**

**Step 2 — paths**
- extract → validate → transform_A → load → notify = 5 + 2 + 8 + 4 + 1 = **20**
- extract → validate → transform_B → load → notify = 5 + 2 + 6 + 4 + 1 = 18

**Step 3 — critical path T∞**
- T∞ = max(20, 18) = **20** (through transform_A)

**Step 4 — parallelism bound**
- T₁ / T∞ = 26 / 20 = **1.3**
- A 2nd worker helps (runs B beside A); a 3rd adds nothing.

**Step 5 — makespan**
- 1 worker: 26
- ≥ 2 workers: **20** (lower bound reached)
- speed-up = 26 / 20 = 1.3×
</details>

## 4. Reliability vocabulary
| Term | Meaning | Why it matters |
|---|---|---|
| **Idempotent** | repeating an operation leaves the same final state | retries/backfills are safe |
| **At-least-once** | a task may run more than once, never zero | what retries give you |
| **Exactly-once (effect)** | observable effect happens once | achieved by *idempotent writes*, not by magic |
| **Retry** | automatic re-execution after failure | absorbs transient faults |
| **Backfill** | running for past periods | reprocessing, new logic, outages |
| **SLA / freshness** | deadline for data availability | drives alerting |
| **Data quality gate** | check that blocks bad data | stop the blast radius |
| **Lineage / assets** | which data each step reads/writes | impact analysis, data-aware scheduling |

## 5. Design implications used in this wiki
1. Express **dependencies**, not timing guesses.
2. Make every task **idempotent**, then retries and backfills become routine.
3. Keep **state** (what ran, what failed) in a durable store — Airflow's metadata database.
4. Make work **observable**: logs, task states, durations.

## Questions and answers

<details><summary><b>[Basic]</b> Why can't two cron jobs "A then B" be made reliable by just starting B later?</summary>

Duration varies. If A runs late or fails, B starts on stale or missing input. A dependency graph starts B only after A *succeeds*.
</details>
<details><summary><b>[Basic]</b> What does "acyclic" buy you?</summary>

A cycle would make some task wait (transitively) for itself, so no run order would exist. Acyclicity guarantees a topological order and finite execution.
</details>
<details><summary><b>[Intermediate]</b> A task sends an e-mail and is retried 3 times. Is that idempotent? How would you fix it?</summary>

No — recipients could receive up to 4 e-mails. Fix: record a deterministic *message key* (e.g. `run_id`) and skip sending if it exists, or send via an API that de-duplicates by key.
</details>
<details><summary><b>[Intermediate]</b> Why is "exactly-once" usually implemented as at-least-once + idempotent writes?</summary>

Distributed failures make it impossible to know whether a failed call took effect. Retrying (at-least-once) plus writes that converge to the same state (idempotent) yields an *exactly-once effect*.
</details>
<details><summary><b>[Advanced]</b> Why is the parallelism bound <i>T₁/T∞</i> relevant to capacity planning?</summary>

It is the maximum useful number of workers for that DAG. Provisioning beyond it wastes resources; to go faster you must shorten the critical path (split or optimise the longest chain).
</details>
<details><summary><b>[Numerical]</b> A DAG has T₁ = 120 min and T∞ = 30 min. What is the best possible makespan with 3 workers and with 8 workers?</summary>

1. Lower bound = max(T₁/P, T∞)
2. P=3: max(40, 30) = **40 min**
3. P=8: max(15, 30) = **30 min** (critical path dominates; the bound T₁/T∞ = 4, so >4 workers is wasted)
</details>

## References
- Airflow concepts — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/index.html>
- Kleppmann, *Designing Data-Intensive Applications* — <https://dataintensive.net/>
- Idempotence — <https://en.wikipedia.org/wiki/Idempotence>
