# Results: Environment and Beginner Experiments (E00–E02)

> **Claims under test.** *(E00)* CLI start-up is a fixed tax. *(E01)* a minimal TaskFlow DAG runs end-to-end. *(E02)* DAG quality can be enforced mechanically in CI.
> **Verdict: verified — with one new observation:** start-up cost and execution cost moved in opposite directions between Airflow versions.

![CLI start-up and hello-DAG cost](images/fig-cli-startup.png)
<sub>Figure 3 — Left: `airflow version` median of 3. Right: hello-DAG median net of the measured start-up baseline (3 repeats each).</sub>

## 1. E00 — CLI start-up
| Airflow | Python | median (s) | min | max |
|---|---|--:|--:|--:|
| 3.1.8 | 3.11 | 1.366 | 1.352 | 1.369 |
| 3.1.8 | 3.12 | 2.184 | 2.141 | 2.211 |
| 3.4.0 | 3.11 | **0.803** | 0.782 | 0.811 |
| 3.4.0 | 3.12 | 1.031 | 1.006 | 1.040 |

Repeats are tight (spread ≤ 0.07 s inside a cell), so differences *between* cells of several hundred milliseconds exceed within-cell noise. Python 3.12 was slower than 3.11 in both Airflow versions in these runs (+0.2 to +0.8 s). Because each cell ran on a different runner, a **runner effect cannot be excluded**; the consistent direction across two Airflow versions makes it suggestive, not conclusive.

## 2. E01 — Hello DAG
| Airflow | Python | wall (s) | net of start-up (s) |
|---|---|--:|--:|
| 3.1.8 | 3.11 | 5.53 | 4.15 |
| 3.1.8 | 3.12 | 8.55 | 6.32 |
| 3.4.0 | 3.11 | 7.39 | 6.60 |
| 3.4.0 | 3.12 | 8.77 | 7.76 |

The DAG (extract → transform → load, asserting a total of 119.5) succeeded in every cell. **Observation:** 3.4.0 starts the CLI faster yet needs ≈ 2.4 s *more* net time to execute the same DAG in-process on Python 3.11. A plausible explanation is heavier per-run initialisation in the 3.4.0 test runner; we did not profile it. The practical lesson is methodological: *never infer execution cost from start-up cost* — measure both.

## 3. E02 — DAG quality gates
38 pytest cases, 0 failures, 0 errors, 0 skipped on Python 3.11 and 3.12 (median 2.10 s and 2.63 s for the whole suite). The loader used the stock `DagBag` (`loader=dagbag`), and the diagnostics confirmed the 3.4.0 constructor signature `DagBag(dag_folder, safe_mode, load_op_links, collect_dags, known_pools, bundle_path, bundle_name, parse_lang_sdk_files)` — *without* `include_examples`, the parameter whose removal broke the first run.

| Test case | Intent |
|---|---|
| TC-01 | no import errors anywhere in `dags/` |
| TC-02 | every DAG has tags |
| TC-03 | ETL-tagged DAGs have `retries ≥ 1` |
| TC-04 | whole-folder load under a 60 s budget |
| TC-05 | **a deliberately broken cycle fixture must be reported** (proves the gate can fail) |
| TC-06 | owner is not the default for ETL DAGs |
| TC-07 | every DAG file yields a DAG (guards against silent discovery loss) |

## 4. Why it matters
- A 2-second quality gate is cheap enough to run on every commit.
- TC-05 and TC-07 are *meta-tests*: they test the test infrastructure. TC-07 exists because a real defect once hid six of eight DAG files.

<details><summary><b>Q1.</b> Why report <i>net</i> time for E01?</summary>

Gross time includes the fixed CLI start-up (0.8–2.2 s here); subtracting a measured baseline isolates the cost attributable to the DAG.
</details>

<details><summary><b>Q2.</b> Why include a deliberately broken DAG in a quality suite?</summary>

A test suite that has never been seen to fail may be broken itself. The fixture proves the cycle check actually fires.
</details>

<details><summary><b>[Numerical]</b> A CI job runs the hello DAG 20 times as separate CLI invocations on 3.4.0/py3.11 (net 6.6 s, start-up 0.8 s). Total time? How much is start-up?</summary>

1. Gross per run = 6.6 + 0.8 = 7.4 s  
   ⇒ 20 runs = **148 s**
2. Start-up share = 16 s (**≈ 11 %**)
3. Running all DAGs in one process (as the quality suite does) avoids paying that 0.8 s per DAG
</details>

## References
- Airflow best practices (testing and DAG writing) — <https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html>
- Installation and constraints — <https://airflow.apache.org/docs/apache-airflow/stable/installation/installing-from-pypi.html>
