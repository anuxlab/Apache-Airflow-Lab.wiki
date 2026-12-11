# Results Overview

![Coverage of valid results, run 1 vs run 2](images/fig-run1-vs-run2.png)
<sub>Figure 2 — Experiments that produced a valid result. Run 1 failed everywhere except E00; run 2 (after fixing seven harness defects) produced valid results for all ten workflows.</sub>

## 1. Scoreboard
All numbers are medians from the committed archives (`docs/results/`). 55 result files, 10 workflows, 2026-12-09.

| Exp | Headline result | Hypothesis | Verdict |
|---|---|---|---|
| E00 | `airflow version`: 0.80 s (3.4.0/py3.11) vs 1.37 s (3.1.8/py3.11) | start-up is a fixed tax | ✅ |
| E01 | hello DAG net 4.2–7.8 s; 3.4.0 *slower* in-process despite faster start-up | — | ➕ new observation |
| E02 | 38/38 quality tests pass on py3.11 and py3.12 (≈ 2.1–2.6 s) | CI can enforce DAG hygiene | ✅ |
| E03 | exact expected rows (978 / 19,606 / 97,991), 0 duplicates; gate: 45.7 % rejects ⇒ blocked | idempotent; cost ~linear | ✅ / ⚠️ sub-linear |
| E04 | mapped ≈ static ≤ 100; N=500: 54.8 s vs 46.1 s | trade-off parse vs run | ⚠️ qualified |
| E05 | +10.0 s for 500 files with 20 ms top-level I/O | additive per file | ✅ |
| E06 | efficiency 63–65 % → 48–59 % → 36–38 % (P = 4/16/32) | efficiency falls | ✅ |
| E06 | SQLite ≈ Postgres, no failures | SQLite degrades | ❌ **not supported** |
| E07 | identical semantics on 3.1.8 and 3.4.0 | unknown | ✅ recorded |
| E08 | all 8 task states as designed on both versions | composes as documented | ✅ |
| E09 | equal slots ⇒ 67–73 %; 16 slots 49 % | similar efficiency | ✅ |
| E10 | gap = 0.18 + 0.65·idle; 8.0× chain speed-up (0.1 s vs 5 s) | gap = idle/2 + c | ❌ **refuted** |

## 2. How to read the chapters
| Chapter | Contents |
|---|---|
| [Environment and Beginner](Results-Environment-and-Beginner) | E00–E02 |
| [ETL and Idempotency](Results-ETL-and-Idempotency) | E03 |
| [Parsing and Fan-out](Results-Parsing-and-Fan-out) | E04–E05 |
| [Executors and Parallelism](Results-Executors-and-Parallelism) | E06, E09 |
| [Scheduling and Resilience](Results-Scheduling-and-Resilience) | E07, E08 |
| [Scheduler Latency](Results-Scheduler-Latency) | E10 |
| [Threats to Validity and Lessons](Threats-to-Validity-and-Lessons) | limits, run-1 post-mortem |

## 3. Provenance
| Workflow | Run ID | Cells |
|---|---|--:|
| 00 env smoke | 48412285979 | 8 |
| 01 DAG quality | 48412311679 | 2 |
| 02 ETL | 48412334746 | 8 |
| 03 mapping | 48412362404 | 3×2 = 6 |
| 04 parse | 48412386317 | 12 |
| 05 executors | 48412409520 | 6 |
| 06 scheduling | 48413900457 | 4 |
| 07 resilience | 48412456261 | 2 |
| 08 Celery | 48412481527 | 4 |
| 09 latency | 48412502818 | 3 |

Run URL pattern: `https://github.com/anuxlab/Apache-Airflow-Lab/actions/runs/<id>`.

> [!NOTE]
> Cells ran once (E00–E04 repeat 2–3×). *Medium-confidence* findings rest on one observation per cell; the [Research Directions](Research-Directions) chapter lists the replication plan.

<details><summary><b>Q1.</b> Which two hypotheses were not supported, and why is that valuable?</summary>

SQLite-degradation (E06) and idle/2 latency (E10). Unsupported hypotheses correct mental models: the first shows the failure mode of SQLite is workload-dependent; the second yields a fitted model (0.18 + 0.65·idle) that is more useful than the guess.
</details>

## Questions and answers

<details><summary><b>[Intermediate]</b> Which findings are strong enough to act on and which need replication?</summary>

Strong: E05 parse penalty, E03 correctness properties, E08 semantics. Replicate before acting: E06 SQLite/Postgres gap at P = 16, E09 topology ranking, E10 fit (3 points).
</details>
<details><summary><b>[Advanced]</b> Why report hypotheses and verdicts together?</summary>

It prevents survivorship bias — refuted hypotheses (SQLite, idle/2) are as informative as confirmed ones.
</details>

## References
- Committed results — `docs/results/<workflow>/SUMMARY.md`, `results.csv`, `raw/*.json`
