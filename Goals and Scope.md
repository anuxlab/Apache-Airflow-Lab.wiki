# Goals and Scope

## Goals
| # | Goal | Evidence produced |
|---|------|-------------------|
| G1 | Learn Airflow progressively: authoring → testing → scaling → tuning | 10 experiments in 3 levels + research |
| G2 | Practice realistic data-engineering design (ETL, idempotency, quality gates, resilience) | E03, E08 |
| G3 | Quantify trade-offs with benchmarks (parse time, parallel efficiency, latency) | JSON + CSV + Markdown reports |
| G4 | Use only free infrastructure; everything reproducible by one click | `workflow_dispatch` workflows |
| G5 | Produce a resume-grade portfolio | Wiki + report + README |

## In scope
Airflow 3.x (primary), 2.x tolerated via `airlab/compat.py`; LocalExecutor, CeleryExecutor; SQLite and Postgres metadata DB; Redis broker; TaskFlow API; dynamic mapping; assets; retries/branching/trigger rules/callbacks; pytest DAG gates.

## Out of scope
Kubernetes/Helm, managed services (MWAA/Composer/Astronomer), true multi-node clusters, UI testing, long-running soak tests, security hardening, provider integrations (cloud/DBs beyond SQLite/Postgres).

## Success criteria
- Every workflow runs from the Actions tab with defaults.
- Each job emits a result JSON + summary + artifact (even on failure).
- Report workflow (99) produces a consolidated table and CSV.
- You can explain each finding with a hypothesis, measurement and caveat.
