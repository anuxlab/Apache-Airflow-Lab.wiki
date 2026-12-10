# Apache Airflow Lab — Engineering Knowledge Base

> **Mission.** Understand, measure and explain how Apache Airflow behaves under realistic engineering decisions — DAG design, data-quality control, fan-out strategy, executor choice, metadata-database choice and scheduler tuning — by combining *theory* (how Airflow works and why), *experiments* (a reproducible, matrix-parallel ladder on free CI) and *practice* (what the evidence means for production systems).
>
> **Purpose of this project.** It was created as a **portfolio and interview-preparation artefact** that is simultaneously an open learning resource: every claim is tied to a measurement, every hypothesis is stated before it is tested, and refuted hypotheses and our own defects are documented rather than hidden.

![One experiment job, end to end](images/fig-experiment-pipeline.png)
<sub>Figure 0 — The lifecycle of one experiment cell: manual dispatch → matrix cell → environment → diagnostics → scenario → results → draft report → success-gated publication.</sub>

---

## The question behind everything

A workflow orchestrator is mostly *scheduling, state and process management*, and its performance characteristics are decided by a handful of design choices that are easy to get wrong and hard to see: how much work DAG files do at import time, whether loads are safe to retry, how wide a fan-out is, how many tasks run concurrently on a given machine, which database holds state, and how often the scheduler wakes up. **Which of these choices matter, by how much, and why?** This knowledge base answers with data from 55 result cells.

## What we did

Ten experiments (E00–E10) in three difficulty levels plus one research study, each a manually dispatched GitHub Actions workflow with its own matrix: Airflow 3.1.8 and 3.4.0; Python 3.11 and 3.12; SQLite and Postgres; LocalExecutor and CeleryExecutor (Redis broker); up to 500 DAG files, 25,000 parsed tasks, 100,000 ETL rows and 500-wide fan-outs. See [Experiment Design](Experiment-Design) and [Experiment Setup](Experiment-Setup).

## What we found — verified against the committed result archives

| # | Finding | Evidence | Status |
|---|---|---|---|
| 1 | **Top-level DAG code is an additive per-file tax**: ≈ 20–22 ms per file for 20 ms of simulated I/O, i.e. **+10.0 s for 500 files** (×17.8). Lean parsing costs ≈ 0.9 ms/file + 67 µs/task. | [Parsing and Fan-out](Results-Parsing-and-Fan-out) | ✅ verified |
| 2 | **Idempotent ETL and a quality gate are verifiable properties**: exact expected row counts after double execution, zero duplicates; 50 %-dirty data stopped non-retryably with nothing loaded. | [ETL and Idempotency](Results-ETL-and-Idempotency) | ✅ verified |
| 3 | **Mapping ≈ static up to ~100 tasks**; at N = 500 static was 16 % faster *in-process* — a result that excludes parse-time and serialisation costs. | [Parsing and Fan-out](Results-Parsing-and-Fan-out) | ⚠️ qualified |
| 4 | **Parallel efficiency falls with configured parallelism** on a 4-vCPU host (63–65 % → 48–59 % → 36–38 %); throughput saturates near 2.3–2.4 tasks/s. | [Executors and Parallelism](Results-Executors-and-Parallelism) | ✅ verified (single run/cell) |
| 5 | **SQLite did not fail** in this short-task workload — our expectation of lock contention was **not supported**; it does not overturn production guidance. | [Executors and Parallelism](Results-Executors-and-Parallelism) | ⚠️ qualified |
| 6 | **Celery topology is neutral on one host**; 16 slots matched LocalExecutor throughput. | [Executors and Parallelism](Results-Executors-and-Parallelism) | ✅ verified |
| 7 | **Scheduler idle-sleep controls hop latency**: gap ≈ 0.18 s + 0.65 × idle; 8.0× faster chain at 0.1 s vs 5 s. Our `idle/2` hypothesis was **refuted**. | [Scheduler Latency](Results-Scheduler-Latency) | 🔬 hypothesis refuted, model fitted |
| 8 | **Scheduling semantics and failure handling were identical across 3.1.8 and 3.4.0** for the tested configuration. | [Scheduling and Resilience](Results-Scheduling-and-Resilience) | ✅ verified |
| 9 | **The first execution failed entirely — for seven harness defects, none an Airflow defect**, including a silent DAG-discovery trap. | [Threats to Validity and Lessons](Threats-to-Validity-and-Lessons) | ✅ documented |

## How this wiki is organised

| Part | What you will learn | Start here |
|---|---|---|
| **I · The Study** | Objectives, hypotheses, design, setup, every result, what went wrong | [Goals and Objectives](Goals-and-Objectives) |
| **II · Foundations** | How Airflow works; executors and databases; scheduling semantics; design principles | [Airflow Fundamentals](Airflow-Fundamentals) |
| **III · Engineering Practice** | Authoring patterns, testing and CI, observability, real-world use cases, simulation limits | [DAG Authoring Patterns](DAG-Authoring-Patterns) |
| **IV · Careers** | Turning this work into resume bullets and interview answers — honestly | [Resume and Interview Guide](Resume-and-Interview-Guide) |
| **V · Future** | Research directions, reproduction and extension | [Research Directions](Research-Directions) |

### Suggested reading paths
- **Beginner →** Airflow Fundamentals → DAG Authoring Patterns → Results: Environment and Beginner → Design Principles.
- **Practitioner choosing production settings →** Results Overview → Executors and Parallelism → Real-World Use Cases → Executors and Metadata Databases.
- **Researcher →** Experiment Design → Threats to Validity → Research Directions → Reproducing and Extending.
- **Interview candidate →** Results Overview → Design Principles → Resume and Interview Guide.

> [!NOTE]
> Every chapter ends with **check-your-understanding questions** (collapsible answers) and a **References** list. Quantities labelled *measured* come from our result archives; statements about Airflow behaviour cite the official documentation.

> [!IMPORTANT]
> Absolute numbers come from shared GitHub-hosted runners that reported **4 vCPUs**. Compare **ratios between cells**, not absolute values, and read [Threats to Validity](Threats-to-Validity-and-Lessons) before quoting any figure.
