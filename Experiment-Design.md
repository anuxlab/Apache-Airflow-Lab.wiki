# Experiment Design

## 1. Design principles
1. **Hold the workload constant, vary one design choice.** Synthetic, deterministic workloads (seeded by date) isolate the choice under study.
2. **Climb a difficulty ladder.** Each level adds realism; a failure at a level is information.
3. **Test properties, not just speed.** Idempotency, gating, resilience and discovery are *correctness* experiments with pass/fail oracles.
4. **Assert the failure reason.** An expected-failure case passes only if it fails with the expected exit code and side effects (see [Lessons](Threats-to-Validity-and-Lessons)).
5. **Observe the source of truth.** Run and task state are read from the metadata database, not parsed from CLI text.
6. **Make every cell independent.** One matrix cell = one runner = one artifact; `fail-fast: false` so one failure never hides others.

## 2. The ladder
| Level | Experiment | What it probes | Oracle |
|---|---|---|---|
| Beginner | **E00** CLI start-up | fixed tax per invocation | exit 0, timings |
| | **E01** Hello DAG | minimal TaskFlow DAG end-to-end | DagRun `success`, assertion in task |
| | **E02** Quality gates | DAG hygiene in CI | 38 pytest cases; cycle fixture must fail |
| Intermediate | **E03** ETL + gate + idempotency | correctness of loads and gates | row count == independent expectation; 0 duplicates; gate ⇒ exit 1 + empty warehouse |
| | **E04** Mapping vs static | fan-out strategy | DagRun `success`; cost curve |
| | **E05** Parse benchmark | DAG-file design | 0 import errors, DAGs loaded = DAGs generated |
| Advanced | **E06** Local executor × DB | concurrency scaling | all 64 tasks succeed; efficiency |
| | **E07** Scheduling semantics | catch-up, assets | runs created, logical dates, asset-triggered run |
| | **E08** Resilience | retries, branching, trigger rules, callbacks | exact expected task states |
| | **E09** Celery topology | distributed executor | all 48 tasks succeed; efficiency |
| Research | **E10** Scheduler latency | tuning knob vs latency | gap statistics, linear fit |

## 3. Matrix techniques used
| Technique | Where | Why |
|---|---|---|
| Dynamic axes via `fromJSON(inputs.x)` | 00, 01, 03, 04, 06, 07 | the operator chooses versions/sizes at dispatch |
| `include:` named cells | 02 (ETL cases), 08 (Celery topologies) | non-Cartesian designs |
| Cartesian product | 04 (DAGs × tasks × style), 05 (DB × P) | factorial designs |
| Conditional `continue-on-error` | 05 (SQLite) | an expected-risk cell cannot fail the pipeline |
| Service containers | 05, 08, 09 | Postgres 16, Redis 7 |

## 4. Metrics
| Metric | Definition |
|---|---|
| `net_seconds_median` | median wall time of a command minus a measured `airflow version` baseline |
| `load_seconds_median` | median of 3 in-process DAG-folder loads |
| **Efficiency** | ideal ÷ observed, with ideal = ⌈N / P⌉ × sleep |
| `peak_concurrency` | maximum overlapping task instances (sweep-line over start/end times) |
| `overhead_per_task_seconds` | mean task duration − configured sleep |
| **Gap** | start(task *k+1*) − end(task *k*) in a chain: the scheduling latency per hop |
| Throughput | tasks ÷ DagRun duration |

Efficiency can be read as a measured analogue of parallel efficiency; it is bounded above by 1 and penalised by process start-up, queueing and scheduler latency (compare [Amdahl's law](https://en.wikipedia.org/wiki/Amdahl%27s_law)).

## 5. Statuses
`ok · fail · timeout · error`. A cell is `ok` only if its oracle holds. Expected-failure cells are `ok` when they fail *for the right reason*.

## 6. Per-experiment predictions (recorded before running)
| Exp | Prediction | Outcome |
|---|---|---|
| E05 | top-level I/O adds ≈ 20 ms × files regardless of tasks | ✅ 19.8–22.2 ms/file |
| E06 | efficiency falls with P; SQLite degrades | ✅ falls; ❌ SQLite did not degrade |
| E09 | equal slots ⇒ similar efficiency | ✅ spread ≈ 5 points |
| E10 | gap ≈ idle/2 + c | ❌ slope 0.65 |
| E03 | runtime ~ linear in rows | ⚠️ sub-linear; fixed cost dominates |

<details><summary><b>Q1.</b> Why subtract an <code>airflow version</code> baseline?</summary>

Importing Airflow takes about a second; without subtraction a 7-second hello-world would attribute that tax to the DAG itself.
</details>

<details><summary><b>Q2.</b> Why must an expected-failure test assert the exit code?</summary>

Any crash is a non-zero exit; only the exit code (1 = DagRun failed) and the empty warehouse prove the *quality gate* — not an import error — caused the failure.
</details>

## Questions and answers

<details><summary><b>[Advanced]</b> Why use efficiency (ideal ÷ observed) rather than speed-up alone?</summary>

Speed-up depends on the baseline chosen; efficiency normalises by the workload's theoretical minimum, so cells with different P and N remain comparable.
</details>
<details><summary><b>[Numerical]</b> If ideal = ⌈64/16⌉ × 5 s and observed = 42.0 s, what is the efficiency?</summary>

1. Ideal = 20 s  
   ⇒ efficiency = 20/42.0 = **47.6 %**
</details>

## References
- GitHub Actions: matrix — <https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs>
- Amdahl's law — <https://en.wikipedia.org/wiki/Amdahl%27s_law>
- Little's law — <https://en.wikipedia.org/wiki/Little%27s_law>
