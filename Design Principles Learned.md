# Design Principles Learned

Each principle is tied to an experiment so claims are evidence-backed.

| # | Principle | Evidence |
|---|-----------|----------|
| 1 | **Keep DAG files cheap to import** — no I/O/API/DB calls at top level | E05 `toplevel_io` vs `lean` |
| 2 | **Gate DAGs in CI** (imports, tags, retries, cycles, parse budget) before deploy | E02 |
| 3 | **Business logic outside DAG files**, unit-test it without Airflow | E03 unit TCs |
| 4 | **Idempotent loads** (delete-write partition in one transaction); reruns must be safe | E03 |
| 5 | **Pass references, not data, through XCom** | E03 (paths/metadata only) |
| 6 | **Fail fast on non-retryable errors** (`AirflowFailException`) | E03 gate-trips |
| 7 | **Choose fan-out style deliberately**: mapping = runtime width, static = parse-time width | E04 |
| 8 | **Use a real metadata DB for concurrency** (Postgres, not SQLite) | E06 |
| 9 | **Measure efficiency vs ideal**, not just wall time; identify the resource ceiling | E06, E09 |
| 10 | **Understand time semantics** (logical date, catchup, assets) and verify per version | E07 |
| 11 | **Design for failure**: retries with delay, trigger rules, cleanup, callbacks | E08 |
| 12 | **More workers ≠ more speed** if CPU-bound; topology matters | E09 |
| 13 | **Tune scheduler knobs against latency/CPU trade-off** | E10 |
| 14 | **Isolate version drift** in one compat module; pin with constraints | repo design |
| 15 | **Make results machine-readable** so findings are reproducible | `airlab.bench` |

> After running, replace "Evidence" with your measured numbers in [[Results Template]].
