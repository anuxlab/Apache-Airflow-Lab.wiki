# Apache Airflow Knowledge Base

> A structured, evidence-backed guide to **Apache Airflow** — from the first principles of workflow orchestration to architecture, scheduling theory, scaling models and production practice — combined with **ten reproducible experiments** (55 benchmark cells) and **sourced industry case studies**.
>
> **How it is organised:** *theory first* → *experiments that test the theory* → *how industry uses Airflow at scale* → *reference material*. Every chapter ends with graded questions and answers (basic → advanced) and, where relevant, worked numericals with full solutions.

![One experiment job, end to end](images/fig-experiment-pipeline.png)
<sub>Figure 0 — The reproducible pipeline behind the experiments: manual dispatch → matrix cell → environment → diagnostics → scenario → results → draft report → success-gated publication.</sub>

---

## Reading map

```mermaid
flowchart LR
  A["Part I · Foundations<br/>concepts → architecture → scheduling → scaling"] --> B["Part II · Experiments<br/>hypotheses, data, analysis"]
  B --> C["Part III · Industry practice<br/>real deployments, comparisons"]
  C --> D["Part IV · Reference<br/>numericals, glossary, sources"]
```

| Part | Chapters | You will learn |
|---|---|---|
| **I · Foundations (theory)** | 14 chapters | orchestration concepts, DAG theory, Airflow 3 architecture, tasks/operators/XCom, scheduling and time semantics, dependencies and dynamic tasks, executors and concurrency, the metadata database, sensors and deferrable operators, security, deployment, performance theory, design patterns, testing and observability |
| **II · Experiments** | 14 chapters | goals and hypotheses, design, setup, results for E00–E10, threats to validity, lessons, simulation limits |
| **III · Industry practice** | 4 chapters | production scale at Uber, Shopify, Lyft, Adyen, Bosch, Pinterest and others; when and why to choose Airflow versus open-source and proprietary alternatives; lab findings translated into production decisions |
| **IV · Reference** | 6 chapters | numericals workbook, research directions, reproduction guide, glossary, references |

## Headline findings (from the experiments)
| # | Finding | Evidence | Status |
|---|---|---|---|
| 1 | Top-level DAG code is an additive per-file tax: **+10.0 s for 500 files** at 20 ms/file | E05 | ✅ |
| 2 | Idempotent partition loads and non-retryable quality gates are verifiable: exact row counts, 0 duplicates | E03 | ✅ |
| 3 | Mapping ≈ static up to ~100 tasks; at 500 static was 16 % faster *in-process* (parse cost excluded) | E04 | ⚠️ qualified |
| 4 | Parallel efficiency falls as parallelism rises on 4 vCPU: 63 % → 36 % (P 4 → 32); throughput saturates ≈ 2.3 tasks/s | E06 | ✅ |
| 5 | SQLite did not fail under short, light tasks — our hypothesis of degradation was not supported | E06 | ⚠️ |
| 6 | Celery topology is neutral on one host; 16 slots ≈ LocalExecutor throughput | E09 | ✅ |
| 7 | Scheduler idle-sleep: gap ≈ 0.18 s + 0.65 × idle (hypothesis idle/2 refuted); 8× faster chain at 0.1 s | E10 | 🔬 |
| 8 | Catch-up, asset scheduling and failure-handling semantics identical on 3.1.8 and 3.4.0 | E07, E08 | ✅ |

## Start here by goal
| If you want to… | Read |
|---|---|
| learn Airflow from scratch | [Workflow Orchestration Fundamentals](Workflow-Orchestration-Fundamentals) → [Airflow Overview](Airflow-Overview-and-History) → [Architecture](Airflow-Architecture) → [DAGs, Tasks and Operators](DAGs-Tasks-and-Operators) |
| understand scheduling bugs | [Scheduling and Time Semantics](Scheduling-and-Time-Semantics) |
| size or tune a deployment | [Executors and Concurrency](Executors-and-Concurrency) → [Performance Theory](Performance-Theory-and-Capacity-Planning) → [Numericals Workbook](Numericals-Workbook) |
| see real production numbers | [Industry Adoption and Case Studies](Industry-Adoption-and-Case-Studies) |
| decide Airflow vs other tools | [When to Choose Airflow and Alternatives](When-to-Choose-Airflow-and-Alternatives) |
| reproduce or extend the experiments | [Experiment Setup](Experiment-Setup) → [Reproducing and Extending](Reproducing-and-Extending) |

> [!NOTE]
> Quantities labelled *measured* come from this project's result archives (GitHub-hosted runners reporting **4 vCPUs**; compare ratios, not absolutes). Statements about Airflow behaviour cite official documentation; industry figures are company-reported and attributed to their sources.
