# Results: Parsing and Fan-out (E04–E05)

> **Claims under test.** *(E05)* top-level work in DAG files adds parse time that is additive per file. *(E04)* dynamic task mapping and static task generation differ in cost.
> **Verdict: E05 verified (strongly); E04 qualified** — the in-process harness cannot see the parse-time half of the trade-off.

## 1. E05 — DAG parse time

![Parse time, lean vs top-level I/O](images/fig-parse-time.png)
<sub>Figure 5 — Median load time of a generated DAG folder (log scale). Labels show the penalty factor of top-level I/O.</sub>

`harness.bench_parse` generates *N* DAG files with *T* chained tasks, optionally injecting `time.sleep(0.02)` at module level (a stand-in for an API call, database query or heavy import), then loads the folder three times.

| DAG files | Tasks/DAG | Lean (s) | Top-level I/O (s) | Δ (s) | ×  | extra per file |
|--:|--:|--:|--:|--:|--:|--:|
| 10 | 5 | 0.014 | 0.212 | 0.20 | 15 | 19.8 ms |
| 10 | 50 | 0.057 | 0.275 | 0.22 | 4.8 | 21.8 ms |
| 100 | 5 | 0.106 | 2.176 | 2.07 | 21 | 20.7 ms |
| 100 | 50 | 0.511 | 2.736 | 2.22 | 5.4 | 22.2 ms |
| 500 | 5 | 0.599 | 10.640 | 10.04 | 18 | 20.1 ms |
| 500 | 50 | 2.094 | 12.903 | 10.81 | 6.2 | 21.6 ms |

**Findings**
1. The penalty is **additive per file**: measured 19.8–22.2 ms per file against 20 ms injected; the small excess (≈ 0–2 ms) scales with task count.
2. A least-squares fit over the six lean cells gives **≈ 0.86 ms per file + 67 µs per task** (≈ 12,000 tasks/s at 500 files × 50 tasks).
3. The *relative* penalty looks smaller with more tasks only because lean time grows; the *absolute* penalty is independent of task count.
4. All cells loaded every DAG with zero import errors (`loader=dagbag`).

**Why this matters.** Airflow re-parses DAG files continuously; the official best-practices guide warns that top-level code and heavy imports are executed on every parse and degrade scheduler performance. For illustration, with a 30-second re-parse interval, 10 s of avoidable work per cycle would consume a third of the budget on code that does nothing useful.

## 2. E04 — Mapping vs static fan-out

![Mapped vs static](images/fig-mapping-scale.png)
<sub>Figure 6 — Net in-process run time of the same Σi² computation expressed as one mapped task vs N static tasks.</sub>

| N | Mapped (s) | Static (s) | Mapped ÷ Static |
|--:|--:|--:|--:|
| 10 | 7.64 | 6.97 | 1.10 |
| 100 | 16.37 | 16.29 | 1.00 |
| 500 | 54.77 | 46.13 | 1.19 |

Linear fits: mapped ≈ 6.7 s + 96 ms × N; static ≈ 7.2 s + 78 ms × N. At N = 500 static was **16 % faster** (46.1 s vs 54.8 s; note mapped ÷ static = 1.19).

**Interpretation and limits**
- In-process `dag.test()` executes tasks serially; it measures per-task orchestration cost, *not* distributed throughput.
- Static generation moves cost into **parsing and serialisation**, which E04 does not capture (E05 shows parse cost is real). Mapping moves cost into **run-time expansion**, visible here as the higher per-task slope.
- Decision rule supported by the evidence: **mapping when width is data-dependent or large; static when width is small and fixed.** Our measurement does not justify "mapping is faster".

## 3. Real-world mapping
| Scenario | Guidance |
|---|---|
| per-file / per-tenant / per-partition fan-out | dynamic mapping; cap the width |
| DAG factories reading YAML/DB at import | read configuration once, cache, or generate files at deploy time |
| heavy libraries (pandas, ML) | import inside the task callable |

<details><summary><b>Q1.</b> If you inject 20 ms per file and 500 files parse in 10.6 s instead of 0.6 s, where did the time go?</summary>

500 × 20 ms = 10 s of sequential module-level work; the remaining 0.6 s is genuine parsing. Parsing is serial per process in this benchmark, so the injected work adds linearly.
</details>

<details><summary><b>Q2.</b> Why can't E04 settle "mapping vs static" on its own?</summary>

It measures run-time cost in one process. The static variant's parse and serialisation penalty, and distributed execution behaviour, are outside its scope.
</details>

<details><summary><b>[Numerical]</b> Predict lean parse time for 2,000 files × 20 tasks using 0.86 ms/file + 67 µs/task; then the time with 20 ms top-level work per file.</summary>

1. Lean: 2,000×0.86 ms = 1.72 s
2. Tasks 40,000×67 µs = 2.68 s  
   ⇒ **≈ 4.4 s**
3. With top-level work: + 2,000 × 20 ms = 40 s  
   ⇒ **≈ 44.4 s** (×10)
4. The top-level term is ~9× the whole lean cost
</details>
<details><summary><b>[Numerical]</b> Using the mapped fit 6.7 s + 96 ms×N and the static fit 7.2 s + 78 ms×N, at what N do they cross?</summary>

1. 6.7 + 0.096N = 7.2 + 0.078N  
   ⇒ 0.018N = 0.5  
   ⇒ **N ≈ 28**
2. Below ≈ 28 mapped is slightly faster in this model
3. Above it static is
4. The fitted difference at N = 500 is ≈ 8.4 s (measured 8.6 s)
</details>

## References
- Airflow best practices — top-level code — <https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html>
- Dynamic task mapping — <https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/dynamic-task-mapping.html>
