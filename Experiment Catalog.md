# Experiment Catalog

Legend — **H** hypothesis · **Expected** outcome · **TC** test cases.

## Beginner
### E00 · CLI start-up cost — `00-env-smoke.yml`
- Matrix: Airflow {3.1.8, 3.4.0} × Python {3.11, 3.12}. Command: `airflow version` ×3.
- H: start-up is a fixed multi-second tax that must be subtracted from DAG timings. Expected: 1–5 s.
- TC: exit 0 in every cell.

### E01 · Hello TaskFlow DAG — `00-env-smoke.yml`
- DAG `e01_hello_taskflow` (extract→transform→load, asserts total=119.5). `dag.test()` ×3 with `--baseline`.
- Expected: success in all cells; net time small (<~15 s) and similar across versions.
- TC: DagRun state = success; assertion inside `load` passes.

### E02 · DAG quality gates — `01-dag-quality.yml` · `tests/test_dag_quality.py`
- TC-01 no import errors · TC-02 tags · TC-03 ETL DAGs have retries · TC-04 parse budget <60 s · TC-05 cycle fixture is caught · TC-06 owner ≠ default.
- Expected: all pass on `dags/`; TC-05 proves the gate can fail.

## Intermediate
### E03 · ETL + quality gate + idempotency — `02-etl-idempotency.yml`
- DAG `e03_etl_orders`; cells: small/medium/large clean (1k/20k/100k rows, 2 % dirty) and `gate-trips` (50 % dirty).
- Each run executes **twice**; then `verify_etl` checks partition rows == expected and zero duplicates.
- Expected: clean cells pass and row count stays identical after rerun (delete-write idempotency); `gate-trips` fails fast via `AirflowFailException` (no pointless retry); runtime grows ~linearly with rows.
- Unit TCs (no Airflow): TC-10 determinism, TC-11 rules, TC-12 gate, TC-13 idempotent load, TC-14 partition isolation.

### E04 · Dynamic task mapping vs static loop — `03-dynamic-mapping-scale.yml`
- N ∈ {10,100,500} × variant {mapped, static}; DAGs `e04_mapped`, `e04_static`.
- H: static grows parse/serialization cost with N; mapped keeps the file constant but pays runtime expansion.
- Expected: both succeed; total time rises with N for both; static parse overhead visible at N=500. TC: run state success, total = Σi².

### E05 · Parse-time benchmark — `04-parse-benchmark.yml`
- #DAGs {10,100,500} × tasks {5,50} × style {lean, toplevel_io (20 ms sleep per file)}.
- H: parse time ∝ files×(import cost) + tasks; top-level I/O adds ≈ 0.02 s × files regardless of task count.
- Expected: `toplevel_io` at 500 DAGs ≥ +10 s vs lean; `import_errors = 0`.

## Advanced
### E06 · LocalExecutor parallelism × metadata DB — `05-executor-parallelism.yml`
- DB {sqlite, postgres} × P {4,16,32}; 64 tasks × 5 s sleep. ideal = ⌈64/P⌉·5.
- Expected: Postgres efficiency high at P=4, falling at P=32 (2 vCPUs, task start-up CPU-bound); `peak_concurrency` ≤ P; SQLite may be slower or error (write-lock contention) — recorded as finding.

### E07 · Catchup + asset scheduling — `06-scheduling-semantics.yml`
- Scenarios {catchup, asset} × Airflow {3.1.8, 3.4.0}.
- catchup: `@daily`, 2025-01-01→2025-01-05, `max_active_runs=2`; records runs created and logical dates; passes if all runs succeed and one ds stamp per run (no duplicates).
- asset: triggering producer must create a consumer run; records producer→consumer latency and `run_type`.
- Expected: asset-triggered consumer run appears within seconds; run count/logical dates may differ across versions (the finding).

### E08 · Resilience patterns — `07-resilience.yml`
- Expected task states: flaky=success (3 attempts), always_fail=failed (callback fired), downstream=upstream_failed, path_a=success, path_b=skipped, join=success, cleanup=success; DagRun=failed.
- TC: all states match; attempts log has exactly 3 lines; callback file exists.

### E09 · Celery topology — `08-celery-multiworker.yml`
- Same 4 slots as 1w×4, 2w×2, 4w×1 plus 2w×8 (16 slots); 48 tasks × 5 s; Postgres + Redis.
- H: equal slot counts give similar efficiency; extra worker processes add memory/start-up overhead on a 2-vCPU box; 16 slots shows CPU saturation.
- Expected: efficiency ranking ≈ 1w×4 ≳ 2w×2 ≳ 4w×1; 2w×8 faster than 4-slot cells but well below ideal.

## Research / innovation
### E10 · Scheduler idle-sleep vs per-hop latency — `09-research-scheduler-latency.yml`
- `scheduler_idle_sleep_time` ∈ {0.1, 1, 5}; chain of 20 no-op tasks; Postgres + LocalExecutor.
- H: per-hop gap ≈ idle_sleep/2 + fixed task start-up; lowering the knob cuts latency but raises idle CPU.
- Expected: mean gap decreases monotonically 5 → 1 → 0.1 s, flattening at the start-up floor. Extension ideas: add CeleryExecutor axis, `parsing_processes`, pool/priority-weight contention.
