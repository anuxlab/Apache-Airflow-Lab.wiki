# Resume and Interview Guide

> This project was created **for resume and interview purposes** as well as for learning. This page shows how to present it *honestly and verifiably*: every number below traces to a committed result file, and every claim states its limits. Interviewers reward calibrated claims; they punish inflated ones.

## 1. The 60-second pitch
> "I built a reproducible benchmark lab for Apache Airflow on free GitHub Actions: ten experiments from a hello-world DAG to executor topology and scheduler tuning, each a manual matrix workflow that publishes results only when the whole experiment succeeds. I stated hypotheses up front — two were wrong, which improved the models. The biggest measured effect was DAG-file design: 20 ms of top-level work per file added 10 seconds to parsing 500 files. I also documented why my first run failed completely — seven harness defects including a silent DAG-discovery trap — and what I changed so failures are diagnosable without rerunning."

## 2. Resume bullets (choose 3–5)
| Theme | Bullet (numbers from the committed results) |
|---|---|
| Project | Designed and executed a 10-experiment, 55-cell benchmark study of Apache Airflow 3.1/3.4 using GitHub Actions matrices, composite actions and service containers (Postgres, Redis); results are reproducible from one click. |
| Performance | Quantified a **per-file parse penalty** of DAG top-level work (+10.0 s per 500 files, ×6–×21) and fitted a lean-parse cost model (≈ 0.9 ms/file + 67 µs/task). |
| Scaling | Measured LocalExecutor **parallel efficiency** (63 % → 36 % from 4 to 32 slots on 4 vCPU) and showed Celery topology is neutral on a single host (16 slots ≈ LocalExecutor throughput). |
| Correctness | Verified an **idempotent partition load** and a **non-retryable quality gate** with independent oracles (exact row counts, 0 duplicates; 45.7 % rejects blocked, nothing loaded). |
| Research | Fitted a scheduler latency model (gap ≈ 0.18 s + 0.65 × idle-sleep); an 8.0× faster 20-task chain at 0.1 s vs 5 s; **refuted** my own idle/2 hypothesis. |
| Reliability | Root-caused and fixed seven harness defects (silent DAG discovery, API drift, buffered logs, swallowed errors); added diagnostics, heartbeats and success-gated publishing. |
| CI/CD | Built reusable composite actions, dynamic matrices (`fromJSON`), artifact pipelines and an automated consolidation workflow producing a final results archive. |

> [!TIP]
> Replace adjectives with numbers and always include a limitation in the interview ("single run per cell on a shared 4-vCPU runner").

## 3. STAR stories
### Story A — The silent failure
- **Situation:** the first execution of all ten workflows failed.
- **Task:** find out why and make failures cheap to diagnose.
- **Action:** read the logs; found the DAG processor reporting "Found 2 files"; traced it to safe-mode discovery skipping files without the words "airflow" and "dag"; found five more defects (API drift in `DagBag`, cache-key comma, sort bug, swallowed observation errors, buffered output); added diagnostics, fail-fast discovery, database-based observation and discovery tests.
- **Result:** all ten workflows produced valid results on the next run; failure analysis is documented in the wiki.

### Story B — The refuted hypothesis
- **Situation:** I expected scheduler latency per hop ≈ idle/2.
- **Action:** measured 0.1/1/5 s on a 20-task chain, fitted the data.
- **Result:** slope 0.65 — refuted; the fitted model and an 8× speed-up are more useful than the guess; I recorded that the CPU cost of low idle-sleep is unmeasured.

### Story C — Honest benchmarking
- **Situation:** SQLite did not fail under concurrency as predicted.
- **Action:** reported it as unsupported, listed plausible reasons (light workload, one scheduler, shared CPU) and refused to infer production safety.
- **Result:** a bounded recommendation ("acceptable for short-task CI smoke tests").

## 4. Interview questions and model answers
### Beginner
**What is a DAG and why acyclic?** A set of tasks with dependencies; acyclicity guarantees an execution order exists. Our quality suite has a fixture with a cycle that must be rejected.
**What is idempotency and why does it matter?** Re-running yields the same state. Our load deletes and inserts a partition in one transaction; double execution gave identical rows and zero duplicates.
**What does `catchup` do?** Creates runs for missed intervals; we observed 5 runs for 5 days. Safe only with idempotent tasks.

### Intermediate
**Mapping vs static tasks?** Mapping decides width at run time; static fixes it at parse time. We measured equal cost up to ~100 tasks and a 16 % in-process advantage for static at 500, but that excludes parse/serialisation cost — so the rule is "mapping for data-dependent width".
**How do you keep the scheduler healthy with many DAGs?** Keep DAG files declarative; our benchmark showed +10 s for 500 files with 20 ms of top-level work each.
**How do you test a pipeline?** Pyramid: unit tests, DAG hygiene, in-process runs, service scenarios, invariant verifiers; plus meta-tests (a must-fail fixture, a discovery guard).

### Advanced
**Why does efficiency drop at high parallelism?** Per-task overhead grew from ≈ 0.4 s to ≈ 4 s while concurrency matched the setting; consistent with CPU contention at task-process start on 4 vCPU (hypothesis; I did not profile).
**Would you use Celery on one machine?** No performance reason: 16 slots matched LocalExecutor throughput. Use it to distribute across machines.
**How would you validate a scheduler tuning change?** Measure both latency (gap, chain time) and cost (scheduler CPU, DB QPS); we measured only the first, which is why I'd not recommend a setting yet.
**What are the threats to validity here?** Shared 4-vCPU runners, one run per cell, synthetic workloads, in-process measurement for E04, 2-second observation resolution in E07.

## 5. What *not* to claim
- ✘ "Mapping is faster than static" — not supported.
- ✘ "SQLite is fine for production" — not shown.
- ✘ "Celery speeds up Airflow" — not on one host.
- ✘ Absolute throughput numbers as production capacity.
- ✘ Any claim about a specific company's Airflow usage.

## 6. How to present the repository
1. Pin the repo; make the README summary table the first thing a reader sees.
2. Link the wiki *Results Overview* and *Design Principles*.
3. Show one job-summary screenshot and the `docs/results/` folder.
4. Prepare to run one workflow live (e.g. E05 with `[10,100]`) and explain the output.
5. Be ready to discuss Run 1: it demonstrates debugging discipline.

<details><summary><b>Q1.</b> Why mention the first-run failures in an interview?</summary>

They show diagnosis, root-cause analysis and the engineering changes that followed — evidence of experience that a flawless-looking result cannot give.
</details>

## References
- Project README and wiki: *Results Overview*, *Design Principles*, *Threats to Validity and Lessons*.
