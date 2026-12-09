# Risks and Limitations

**Not executed yet.** The code was statically validated (YAML parse, Python compile, ETL unit tests via a shim) in an offline sandbox; no live Airflow ran. First-run fixes are likely, most probably in:
| Area | Risk | Mitigation |
|---|---|---|
| Airflow CLI JSON shape (`list-runs`, `states-for-dag-run`) | keys differ by version | raw states kept; adjust parsing in `bench_executor.py` |
| `dags trigger` in 3.x | CLI may require API auth in newer 3.x | fall back to REST API with a token |
| Config env names | `[scheduler]` vs `[dag_processor]` sections moved | both families set; unknown keys ignored |
| `dag.test()` signature | `logical_date` vs `execution_date` | handled with fallback |
| DagBag import path | moved in 3.1 | `compat.py` tries both |
| Version availability | 3.1.8 / 3.4.0 taken from docs | change inputs |
| Celery on one VM | not a real cluster | documented; relative comparisons only |
| Runner noise | ±10–30 % | repeats; compare ratios |
| SQLite + LocalExecutor | may error | `continue-on-error`, treated as finding |
| Private-repo minutes | matrices are large | shrink JSON inputs |

Security: CI-only JWT secret and Postgres password are placeholders; never reuse them.
