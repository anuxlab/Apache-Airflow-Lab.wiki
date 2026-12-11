# Testing and CI for Data Pipelines

## 1. A test pyramid for orchestrated pipelines
| Layer | Example here | Speed | Catches |
|---|---|---|---|
| Pure-function unit tests | `tests/test_etl_units.py` (TC-10…14: determinism, transform rules, gate, idempotent load, partition isolation) | milliseconds | logic bugs |
| DAG hygiene tests | `tests/test_dag_quality.py` (38 cases) | ≈ 2 s | import errors, cycles, missing tags/retries, discovery loss |
| In-process DAG run | `harness.run_dag_test` → `dag.test()` | seconds | task wiring, XCom, trigger rules |
| Scenario tests with real services | `harness.bench_executor` | tens of seconds | scheduler/executor/DB behaviour |
| Property verifiers | `harness.verify_etl` | seconds | warehouse invariants after execution |

## 2. CI design decisions
| Decision | Rationale |
|---|---|
| **Constraints files** for installation | reproducible dependency sets |
| **Composite action** `setup-airflow` | one place to fix install/environment logic across 10 workflows |
| **Matrix with dynamic axes** | operators choose versions/sizes at dispatch |
| **`fail-fast: false`** | one failing cell must not hide others |
| **`continue-on-error` only for expected-risk cells** (SQLite) | risk is a finding, not noise |
| **Artifacts with `if: always()`** | failed runs are the most important to inspect |
| **Success-gated publish job** | the repository never holds partial results |
| **Expected-failure cases with reason assertions** | a test must fail for the *right* reason |

## 3. Test oracles used
| Experiment | Oracle |
|---|---|
| E03 | warehouse rows == independently computed expectation; duplicates == 0; gate ⇒ exit code 1 and empty partition |
| E07 | run list (DB) consistent with side-effect stamps (files) |
| E08 | exact expected state per task + attempt log + callback file |
| E05 | DAGs loaded == generated; import errors == 0 |

## 4. Meta-tests
- **Cycle fixture must fail** — proves the cycle check works.
- **Discovery guard** — asserts that every file yields a DAG.
- **Reason-asserting expected failures** — prevent "green for the wrong reason".

## 5. Practical advice
1. Run hygiene tests on every pull request; they are cheap.
2. Keep scenario tests manual or scheduled — they are slower and use services.
3. Store results as data (JSON) so trends can be tracked and tests can be compared across commits.
4. Pin the Airflow version per workflow; upgrade by running the *whole* matrix on the new version first.

<details><summary><b>Q1.</b> Which layers would you run on every commit?</summary>

Pure unit tests and DAG hygiene tests (≈ seconds); scenario tests on demand or nightly.
</details>

## Questions and answers

<details><summary><b>[Basic]</b> Why run DAG-load tests in CI?</summary>

Import errors, cycles and missing metadata are caught before deployment.
</details>
<details><summary><b>[Intermediate]</b> What is a meta-test and give one example from the suite?</summary>

A test of the test infrastructure — e.g. the cycle fixture that must be reported, or the discovery guard asserting N files → N DAGs.
</details>
<details><summary><b>[Numerical]</b> The quality suite takes 2.1 s per run. How long for 50 pull requests a day, 3 pushes each?</summary>

1. Pushes per day = 50 pull requests × 3 = 150
2. CI time per run = 2.1 s
3. Total = 150 × 2.1 = **315 s**
4. In minutes = 315 / 60 ≈ **5.3 min/day**
5. Negligible compared with the value of catching defects early
</details>

## References
- Airflow best practices (testing DAGs) — <https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html>
- GitHub Actions workflow syntax — <https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions>
