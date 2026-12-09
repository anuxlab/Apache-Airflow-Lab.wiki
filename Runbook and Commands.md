# Runbook and Commands

## Run on GitHub
1. Push the codebase to a repo (public recommended). Actions → select workflow → **Run workflow** → keep defaults.
2. Open the run → each matrix job's **Summary** shows a draft results table. Download artifacts `results-*` for JSON + logs.
3. Run **99 · Aggregate benchmark report** (tick `commit_report` to save `docs/results/LATEST.md`).
Tick **commit_results** (default on) to have successful experiments commit `docs/results/<workflow>/SUMMARY.md` back to the repo.
Suggested order: 00 → 01 → 02 → 03 → 04 → 05 → 06 → 07 → 08 → 09 → 99.

## CLI equivalents (gh)
```bash
gh workflow run 00-env-smoke.yml -f airflow_versions='["3.4.0"]' -f python_versions='["3.12"]'
gh workflow run 03-dynamic-mapping-scale.yml -f map_sizes='[10,100]'
gh workflow run 05-executor-parallelism.yml -f tasks=32 -f sleep_seconds=3
gh run list --workflow 05-executor-parallelism.yml; gh run watch
gh run download <run-id> -D out --pattern 'results-*'
```

## Local commands
```bash
./scripts/local_quickstart.sh 3.4.0 3.11
export PYTHONPATH=$PWD AIRFLOW__CORE__DAGS_FOLDER=$PWD/dags
pytest tests -v
python -m harness.run_dag_test --dag-id e03_etl_orders --logical-date 2025-01-01
python -m harness.bench_parse --dags 100 --tasks 50 --style toplevel_io
python -m harness.time_cmd --experiment x --case y --repeat 3 --baseline -- airflow version
python -m harness.aggregate results --title "My run" --csv out.csv
```
Scheduler-based scenarios (`bench_executor`) need Postgres for fidelity; see workflow 05 for env vars.

## Publish this wiki
```bash
git clone https://github.com/<owner>/<repo>.wiki.git   # create first page in the UI once
unzip airflow-lab.wiki.zip -d <repo>.wiki && cd <repo>.wiki && git add . && git commit -m "Add lab wiki" && git push
```

## Debugging (see [[Troubleshooting and Run 1 Lessons]])
```bash
python -m harness.diagnose                 # versions, env, DagBag signature, DAG discoverability
python -m harness.run_dag_test --dag-id e01_hello_taskflow   # exit code tells you why
python -m harness.dump_logs                # print useful bits of results/logs/**
```
| Symptom | Check |
|---|---|
| pip install fails | constraints file for that Airflow/Python pair must exist; change inputs |
| Scenario `timeout`/`error` | artifact `results/logs/<case>/*.log` (api-server, scheduler, dag-processor) |
| Tasks stuck queued (3.x) | api-server up? same `JWT_SECRET`? |
| `trigger` fails repeatedly | DAG not yet serialized; raise `--timeout`; check dag-processor log |
| Import errors | `python -m harness.run_dag_test` prints them; run pytest E02 |
