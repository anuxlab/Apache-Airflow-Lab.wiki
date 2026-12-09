# Experiment Design

## Method
Each experiment: **hypothesis → controlled variables → matrix of independent variables → measured metrics → expected outcome → caveats**. Cells run in parallel as GitHub matrix jobs (`fail-fast: false`).

## Matrix strategy
| Technique | Where |
|---|---|
| `fromJSON(inputs.x)` dynamic axes (user picks versions/sizes at dispatch) | 00, 01, 03, 04, 06, 07 |
| `include:` named cells (non-cartesian) | 02 (ETL cases), 08 (Celery topologies) |
| Cartesian product | 04 (dags × tasks × style), 05 (db × parallelism) |
| Conditional `continue-on-error` | 05 (sqlite) |
| Service containers per job | 05, 08, 09 |

Free-tier limits: ≤20 concurrent jobs (public repos); private repos have 2,000 min/month — reduce matrix inputs if needed.

## Metrics
| Metric | Meaning |
|---|---|
| `wall_seconds_*`, `net_seconds_median` | command time; net = minus `airflow version` start-up |
| `load_seconds_*`, `dags_per_sec` | DagBag parse throughput |
| `dagrun_seconds`, `ideal_seconds`, `efficiency` | ideal = ceil(N/P)·sleep; efficiency = ideal/observed |
| `peak_concurrency` | max overlapping task instances (sweep-line) |
| `overhead_per_task_seconds` | mean task duration − sleep |
| `mean/p95_gap_seconds`, `seconds_per_hop` | scheduling latency between chained tasks |

## Assumptions
1. Runner variance (noisy neighbours) is ±10–30 %; use repeats and compare *ratios*.
2. 2 vCPUs cap parallel speed-up; Celery "workers" are processes on one VM.
3. Synthetic, deterministic data (seeded by date) stands in for real workloads.
4. Airflow CLI JSON output (`-o json`) is parsed best-effort; raw state is kept in results.
5. Airflow 3 semantics (logical date, assets) differ from 2.x — E07 records rather than asserts counts.
6. Versions default to 3.1.8 / 3.4.0 (seen in official docs); confirm availability before running.
