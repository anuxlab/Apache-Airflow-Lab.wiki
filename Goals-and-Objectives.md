# Goals and Objectives

## 1. Purpose
This project is a **knowledge base** for Apache Airflow with three connected purposes:

1. **Teach** — a guided path from orchestration fundamentals to architecture, scheduling theory, scaling models and production practice, with graded questions and worked numericals.
2. **Measure** — a reproducible experiment ladder that tests the theory and quantifies design trade-offs on free CI infrastructure.
3. **Connect to practice** — sourced industry case studies and a structured comparison with other orchestrators, so readers can relate the measurements to real deployments.

## 2. Objectives
| # | Objective | Realised by |
|---|---|---|
| G1 | Teach Airflow progressively: authoring → testing → scaling → tuning | Levels: beginner (E00–E02), intermediate (E03–E05), advanced (E06–E09), research (E10) |
| G2 | Practise realistic data-engineering design (idempotency, quality gates, resilience) | E03, E08 |
| G3 | Quantify trade-offs (parse time, parallel efficiency, latency) | E05, E06, E09, E10 |
| G4 | Use only free infrastructure; every result reproducible from one click | `workflow_dispatch` workflows on GitHub-hosted runners |
| G5 | Make failures diagnosable without re-running | [Observability and Debugging](Observability-and-Debugging) |
| G6 | Report honestly, including refuted hypotheses and our own defects | [Threats to Validity and Lessons](Threats-to-Validity-and-Lessons) |

## 3. Research questions and hypotheses
Hypotheses were written **before** running the experiments; verdicts are recorded in [Results Overview](Results-Overview).

| ID | Research question | Prior hypothesis |
|---|---|---|
| RQ1 | What does each CLI/DAG invocation cost per version and Python? | Start-up is a fixed multi-second tax that must be subtracted. |
| RQ2 | Can DAG quality be enforced mechanically? | A small pytest suite catches cycles, missing metadata and parse regressions. |
| RQ3 | Is a partition-replace load idempotent, and does a gate stop bad data? | Yes; and cost grows ~linearly with rows. |
| RQ4 | Mapping vs static fan-out? | Static pays at parse time; mapping pays at run time. |
| RQ5 | How does top-level work affect parse time? | Additive per file, independent of task count. |
| RQ6 | How does LocalExecutor scale, and does the metadata DB matter? | Efficiency drops at high P; **SQLite degrades or errors** under concurrency. |
| RQ7 | Do catch-up and asset semantics differ across minor versions? | Unknown — observe and record. |
| RQ8 | Do resilience primitives compose as documented? | Yes. |
| RQ9 | Does worker topology matter at equal slot count? | Similar efficiency; extra processes add overhead. |
| RQ10 | Does scheduler idle-sleep govern hop latency? | gap ≈ idle/2 + constant. |

## 4. Success criteria
- Every workflow runs from the Actions tab with defaults. ✅
- Each job emits a result JSON, a summary draft and an artifact, even on failure. ✅
- Successful experiments commit a summary to the repository; failed ones commit nothing. ✅
- A consolidated report and `final_results.zip` are produced by one workflow. ✅
- Each finding is stated with hypothesis, measurement and caveat. ✅

## 5. Non-goals
Kubernetes/Helm deployments, managed services (MWAA, Cloud Composer, Astronomer), true multi-node clusters, security hardening, provider integrations beyond SQLite/Postgres/Redis, long soak tests.

## 6. Audience
| Reader | What they gain |
|---|---|
| Beginner | A runnable, explained path with checkpoints |
| Practitioner | Defensible defaults and the evidence behind them |
| Researcher | Explicit hypotheses, metrics, threats to validity, open questions |
| Platform / architecture reviewers | Verifiable evidence: every number traces to a run and every claim to a source |

<details><summary><b>Q1.</b> Why state hypotheses before running experiments?</summary>

It prevents post-hoc rationalisation: when a result contradicts the hypothesis (as with SQLite and with the idle/2 model) the contradiction is itself a finding rather than an inconvenience.
</details>

## Questions and answers

<details><summary><b>[Intermediate]</b> Why phrase objectives as testable research questions?</summary>

Each question maps to an experiment with an oracle, so the objective can be answered with data or refuted.
</details>

## References
- Apache Airflow documentation — <https://airflow.apache.org/docs/apache-airflow/stable/>
- GitHub Actions: matrix strategies — <https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs>
