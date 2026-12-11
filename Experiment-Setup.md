# Experiment Setup

![Runtime topology](images/fig-architecture.png)
<sub>Figure 1 — Runtime topology on one runner (Airflow 3 architecture: dag-processor, scheduler with executor, api-server exposing the Execution API, metadata database). All processes share one VM.</sub>

## 1. Platform
| Item | Value (measured from run artifacts) |
|---|---|
| Runner | GitHub-hosted `ubuntu-latest` (Azure kernel), **`os.cpu_count()` = 4** |
| Python | 3.11.18 (and 3.12) |
| Airflow | 3.1.8 and 3.4.0, installed with the **official constraints files** |
| Providers | `apache-airflow-providers-standard` 1.21.0 (on 3.4.0); Celery and Postgres extras where needed |
| Services | `postgres:16`, `redis:7` as job service containers |
| Trigger | `workflow_dispatch` only (manual) |

## 2. Workflows
| File | Experiments | Key inputs (defaults) |
|---|---|---|
| `00-env-smoke` | E00, E01 | `airflow_versions` `["3.1.8","3.4.0"]`, `python_versions` `["3.11","3.12"]` |
| `01-dag-quality` | E02 | `airflow_version` 3.4.0, `python_versions` |
| `02-etl-idempotency` | E03 | `airflow_version`, `python_version` |
| `03-dynamic-mapping-scale` | E04 | `map_sizes` `[10,100,500]` |
| `04-parse-benchmark` | E05 | `dag_counts` `[10,100,500]` |
| `05-executor-parallelism` | E06 | `tasks` 64, `sleep_seconds` 5 |
| `06-scheduling-semantics` | E07 | `airflow_versions` |
| `07-resilience` | E08 | `airflow_versions` |
| `08-celery-multiworker` | E09 | `tasks` 48, `sleep_seconds` 5 |
| `09-research-scheduler-latency` | E10 | `hops` 20 |
| `99-aggregate-report` | consolidation | `commit_report` |

All experiment workflows also expose `commit_results` (default on).

## 3. Reusable components
| Component | Responsibility |
|---|---|
| `.github/actions/setup-airflow` | install with constraints, export environment, migrate DB, print diagnostics |
| `.github/actions/publish-results` | convert successful result cells to `docs/results/<workflow>/` and commit with retry/rebase |
| `airlab/compat.py` | version-proof DAG loading (`make_dagbag`, `load_dags`, cycle check) |
| `airlab/bench.py` | result schema (`write_result`) |
| `airlab/etl.py` | deterministic data generation, transform, validation, idempotent load |
| `harness/bench_executor.py` | start API server, DAG processor, scheduler (and Celery workers); trigger and observe |
| `harness/af_observe.py` | read runs, task instances, import errors from the metadata DB |

## 4. Key environment configuration
| Variable | Value | Why |
|---|---|---|
| `AIRFLOW__CORE__DAG_DISCOVERY_SAFE_MODE` | `False` | safe mode skips files lacking "airflow" and "dag" — see [Lessons](Threats-to-Validity-and-Lessons) |
| `AIRFLOW__CORE__LOAD_EXAMPLES` | `False` | keep the DAG set under our control |
| `AIRFLOW__API_AUTH__JWT_SECRET` | CI-only constant | all Airflow 3 processes must share it for the Execution API |
| `AIRFLOW__DAG_PROCESSOR__MIN_FILE_PROCESS_INTERVAL` | `5` | faster DAG pick-up in short jobs |
| `AIRFLOW__CORE__EXECUTOR` | `LocalExecutor` or the Celery executor class | per experiment |
| `AIRFLOW__SCHEDULER__SCHEDULER_IDLE_SLEEP_TIME` | `0.1 / 1 / 5` (E10) | the studied knob |
| `PYTHONUNBUFFERED` | `1` | live logs |

## 5. Result schema
```json
{ "experiment": "e06_parallel", "case": "postgres-p16", "status": "ok",
  "metrics": { "dagrun_seconds": 42.036, "ideal_seconds": 20.0, "efficiency": 0.476,
               "peak_concurrency": 16, "overhead_per_task_seconds": 1.413 },
  "params": { "db": "postgres", "parallelism": 16, "tasks": 64, "sleep": 5.0 },
  "env": { "airflow": "3.4.0", "python": "3.11.18", "cpu_count": 4 } }
```

## 6. Commands
```bash
# GitHub CLI
gh workflow run 05-executor-parallelism.yml -f airflow_version=3.4.0 -f tasks=64 -f sleep_seconds=5
gh run watch
gh run download <run-id> -D out --pattern 'results-*'

# Local (no Docker)
./scripts/local_quickstart.sh 3.4.0 3.11
export PYTHONPATH=$PWD AIRFLOW__CORE__DAGS_FOLDER=$PWD/dags AIRFLOW__CORE__DAG_DISCOVERY_SAFE_MODE=False
pytest tests -v
python -m harness.run_dag_test --dag-id e03_etl_orders --logical-date 2025-01-01
python -m harness.bench_parse --dags 100 --tasks 50 --style toplevel_io
python -m harness.diagnose
```

<details><summary><b>Q1.</b> Why must the JWT secret be shared across Airflow 3 processes?</summary>

In Airflow 3 task processes report to the API server over the Execution API using short-lived tokens signed with this secret; if each process generated its own, tasks could not authenticate.
</details>

## Questions and answers

<details><summary><b>[Basic]</b> Why does the lab install Airflow with constraints files?</summary>

They pin the tested dependency versions, making installs reproducible for each Airflow/Python pair.
</details>
<details><summary><b>[Intermediate]</b> Why must the JWT secret be identical for the API server, scheduler and workers?</summary>

Tokens used by tasks to call the Execution API are signed with it; mismatched secrets make authentication fail.
</details>
<details><summary><b>[Advanced]</b> What risk comes from running Postgres and Redis service containers on the same 4 vCPU as Airflow?</summary>

Resource contention couples the system under test to its dependencies, inflating overhead; the lab keeps this constant across cells and states it as a threat to validity.
</details>

## References
- Airflow architecture overview — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html>
- Installation from PyPI (constraints) — <https://airflow.apache.org/docs/apache-airflow/stable/installation/installing-from-pypi.html>
- GitHub-hosted runners — <https://docs.github.com/en/actions/using-github-hosted-runners/using-github-hosted-runners/about-github-hosted-runners>
