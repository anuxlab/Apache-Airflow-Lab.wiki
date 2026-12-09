# Architecture

## Repository layout
```
.github/actions/setup-airflow/   reusable composite action (install w/ constraints, env, db migrate)
.github/workflows/00..09, 99     one workflow per experiment family (manual)
airlab/                          compat.py · bench.py · etl.py · dag_factory.py
dags/                            e01 … e10 experiment DAGs
harness/                         time_cmd · run_dag_test · bench_parse · bench_executor · verify_etl · aggregate
tests/                           pytest gates (DAG quality, ETL units) + broken fixture
```

## Runtime topology on a GitHub runner
```
ubuntu-latest (2 vCPU, 7 GB)
 ├─ Python venv: apache-airflow==X (+ extras) installed with official constraints file
 ├─ service container: postgres:16   (metadata DB, E06/E09/E10)
 ├─ service container: redis:7       (Celery broker, E09)
 └─ processes started by harness/bench_executor.py
     Airflow 3.x: api-server · dag-processor · scheduler [· celery workers]
     Airflow 2.x: scheduler [· celery workers]
```
Airflow 3 tasks call the **Execution API** on the api-server, so it must run for scheduler-based experiments; a fixed `JWT_SECRET` is shared by all processes.

## Data flow of one experiment job
1. `actions/checkout` → `setup-airflow` (install, export env, `airflow db migrate`)
2. Harness runs the scenario → writes `results/<exp>__<case>.json`
3. `harness.aggregate` renders a **draft report** into `$GITHUB_STEP_SUMMARY`
4. `upload-artifact` stores JSON + service logs (`if: always()`)
5. Workflow 99 downloads the latest artifacts of all workflows → `docs/results/LATEST.md` + `all.csv`

## Key design decisions
| Decision | Why |
|---|---|
| Composite action for setup | DRY; one place to fix install logic |
| Constraints-pinned install | Reproducible dependency set (official recommendation) |
| `compat.py` | Version drift isolated in one module |
| Business logic in `airlab/etl.py` | Unit-testable, cheap DAG imports |
| JSON result schema | Uniform aggregation across very different experiments |
| `continue-on-error` for SQLite+LocalExecutor cell | A failure is a *finding*, not noise |
