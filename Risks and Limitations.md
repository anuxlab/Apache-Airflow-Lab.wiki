# Risks and Limitations

**Status:** Run 1 on GitHub exposed 7 harness defects (see [[Troubleshooting and Run 1 Lessons]]); all are fixed but the fixed version is validated only offline (stubbed Airflow, real Run 1 result files) until Run 2. Residual risks:
| Area | Risk | Mitigation |
|---|---|---|
| `airflow dags trigger/unpause` CLI on 3.4 | still the one CLI dependency | stderr is logged; observation uses the DB |
| `dags trigger` in 3.x | CLI may require API auth in newer 3.x | fall back to REST API with a token |
| Config env names | `[scheduler]` vs `[dag_processor]` sections moved | both families set; unknown keys ignored |
| `dag.test()` signature | `logical_date` vs `execution_date` | handled with fallback |
| DagBag API | changed in 3.1 and 3.4 | signature-aware `make_dagbag` + module-scan fallback |
| Version availability | 3.1.8 / 3.4.0 taken from docs | change inputs |
| Celery on one VM | not a real cluster | documented; relative comparisons only |
| Runner noise | ±10–30 % | repeats; compare ratios |
| SQLite + LocalExecutor | may error | `continue-on-error`, treated as finding |
| Private-repo minutes | matrices are large | shrink JSON inputs |

Security: CI-only JWT secret and Postgres password are placeholders; never reuse them.
