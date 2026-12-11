# Observability and Debugging

> **Design goal.** Every job must be diagnosable *without re-running it*. The first execution cost hours because it was not.

## 1. Layers
| Layer | What it provides | Implementation |
|---|---|---|
| **Diagnostics at start** | versions, masked configuration, installed `DagBag` signature, per-file *safe-mode visibility*, loaded DAG ids, `airflow db check` | `harness/diagnose.py` → log group + `results/diagnostics.txt` |
| **Live progress** | timestamped, flushed lines (`[airlab +12.3s INFO]`); 15 s heartbeat with run and task-state counts | `airlab/logutil.py`, `bench_executor.py` |
| **Fail-fast discovery** | after 150 s, report registered DAG ids, import errors and DAG-processor log tail | `wait_registered()` |
| **Service liveness** | abort if the API server, scheduler or a worker exits early, with its log tail | `Stack.check_alive()` |
| **Failure dump** | collapsible service-log tails; suspicious lines in the job summary | `harness/dump_logs.py` |
| **Structured results** | `error`, `output_tail`, task states, mismatches in the result JSON | `bench.write_result` |
| **Draft report** | Markdown table per job in the Summary tab, with collapsible *Failure details* | `harness/aggregate.py` |
| **Artifacts** | JSON, diagnostics, service logs, task logs (as `.tar.gz`) | `upload-artifact` with `if: always()` |

## 2. Where to look — a triage order
1. **Job Summary** — result table and failure details.
2. **`airlab diagnostics` group** — is the environment what you think it is? Are all DAG files visible?
3. **Step log** — heartbeat lines show whether progress stalled and where.
4. **Artifact `logs/<case>/*.log`** — `dag-processor.log` (registration and import errors), `scheduler.log`, `api-server.log`, `worker*.log`.
5. **Task logs** — `airflow-task-logs.tar.gz` (extract; directory names contain run IDs).

## 3. Exit codes of `run_dag_test`
| Code | Meaning |
|---|---|
| 0 | DagRun success |
| 1 | DagRun failed |
| 3 | import errors |
| 4 | DAG not found |
| 5 | harness crash |

## 4. Symptom → cause table (from our own incidents)
| Symptom | Likely cause | Check |
|---|---|---|
| `DagNotFound` for a DAG that exists | file skipped by safe-mode discovery | diagnostics: `safe_mode_visible`; dag-processor log "Found N files" |
| `TypeError … unexpected keyword argument` on `DagBag` | API drift between versions | diagnostics: `DagBag` signature |
| runs happen but harness sees none | observation via fragile CLI output | read the metadata DB |
| no log output for minutes | buffered stdout | `PYTHONUNBUFFERED=1` |
| artifact upload fails on a path | `:` in Airflow log directory names | pack logs into `.tar.gz` |
| cache step fails | invalid cache key (comma) | use simple keys |

## 5. Principles
- **Say what you see, not what you expect:** log the facts (versions, signatures, discovered files).
- **Fail early with context** instead of timing out silently.
- **Prefer the source of truth** (database) over parsed text.
- **Keep raw evidence** (logs, JSON) next to every summary.

<details><summary><b>Q1.</b> Why print the <code>DagBag</code> signature in diagnostics?</summary>

It makes API drift visible immediately — the exact signature of the installed version is in the log, so a "unexpected keyword argument" error can be understood without reproducing locally.
</details>

## Questions and answers

<details><summary><b>[Basic]</b> What is a heartbeat log line for?</summary>

It shows liveness and progress (run and task-state counts) during long waits so a stall is visible immediately.
</details>
<details><summary><b>[Intermediate]</b> Why store <code>output_tail</code> and <code>error</code> inside the result JSON?</summary>

The artifact stays self-explanatory: a failed cell carries its own diagnosis even if logs are lost.
</details>
<details><summary><b>[Advanced]</b> Design three alerts for scheduler health.</summary>

(1) scheduler heartbeat age; (2) scheduling delay — time from `scheduled` to `queued`/`running` p95; (3) DAG parse duration and import-error count. These detect 'alive but not scheduling' conditions.
</details>

## References
- GitHub Actions: workflow commands and log grouping — <https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions>
- Airflow architecture overview — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html>
