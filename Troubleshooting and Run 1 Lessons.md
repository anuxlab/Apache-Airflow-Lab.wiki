# Troubleshooting and Run 1 Lessons

## Where to look when a job fails (in this order)
1. **Job Summary tab** — *Draft report* table + a collapsible **Failure details** block; on failure also **🔎 Debug dump** with suspicious log lines per service.
2. **Log group `airlab diagnostics`** (top of every job): versions, `AIRFLOW__*` env, DagBag signature, per-file *safe_mode_visible*, loaded DAG ids, `airflow db check`.
3. **Step log**: timestamped `[airlab +12.3s INFO]` lines; 15 s heartbeats show run + task-state counts; failures print service log tails in collapsible groups.
4. **Artifacts** `results-*`: `*.json` results, `diagnostics.txt`, `logs/<case>/{api-server,dag-processor,scheduler,worker*}.log`, `logs/<case>/airflow-task-logs/**`, `logs/<experiment>__<case>.log` (full command output).
5. **Exit codes** of `run_dag_test`: `0` success · `1` DagRun failed · `3` import errors · `4` DAG not found · `5` harness crash.

## Lessons from Run 1 (all 10 experiments failed — for 7 fixable reasons)
| # | Lesson | Principle |
|---|---|---|
| 1 | Airflow safe mode ignores files lacking the words `airflow` and `dag` | Never let discovery be implicit; assert "N files → N DAGs" in CI (TC-07) |
| 2 | `DagBag(include_examples=…)` vanished in 3.4.0 | Wrap volatile APIs behind one compat function; introspect signatures; keep a fallback loader |
| 3 | `actions/cache` keys can't contain commas | Keep cache keys boring; validate with a small matrix first |
| 4 | `list.sort(key=…list.index…)` raises | Don't touch a list inside its own sort key |
| 5 | Swallowed errors make a working system look dead (5 runs happened, 0 observed) | Never `except: pass`; read state from the source of truth (metadata DB) |
| 6 | Piped Python stdout is block-buffered | `PYTHONUNBUFFERED=1` + flush in every logger |
| 7 | An expected-failure test that accepts *any* failure proves nothing | Assert the failure's exit code and side effects |

Meta-lesson: **fail early and loudly with context** (the old harness waited 10 minutes to say nothing).

## Commit-back rules
* Each experiment workflow has a `publish` job: runs only if **every** job of that workflow succeeded and `commit_results` is ticked.
* It commits only **successful cells** to `docs/results/<workflow>/` (`SUMMARY.md` with auto-generated observations, `results.csv`, `raw/*.json`).
* Failed/timeout cells are never committed (a note says how many were omitted). Commits carry `[skip ci]`; pushes retry with `pull --rebase`.
* If the branch is protected the push is skipped with a warning; the summary is still in the job summary + artifacts.
* Workflow **99** builds `final_results.zip` (everything, incl. failures and logs) and commits `docs/results/LATEST.md` (successful only).
