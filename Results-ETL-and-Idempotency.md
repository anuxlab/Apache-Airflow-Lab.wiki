# Results: ETL, Quality Gate and Idempotency (E03)

> **Claim under test.** *A partition-replace load is idempotent, and a data-quality gate stops bad data before it is loaded.*
> **Verdict: verified.** Rerunning produced identical warehouse state with zero duplicates; 45.7 % rejects were blocked with nothing loaded. **Runtime was sub-linear in rows** — a fixed cost of ≈ 7.6 s dominated.

![ETL cost versus rows](images/fig-etl-scale.png)
<sub>Figure 4 — Net run time per partition size; dashed line = fitted fixed cost.</sub>

## 1. Design
DAG `e03_etl_orders`: `extract → transform → quality_gate → load → report`.

| Step | Principle demonstrated |
|---|---|
| extract | deterministic, date-seeded synthetic orders (2 % defects by default) |
| transform | explicit reject reasons: `missing_price`, `non_positive_qty`, `unknown_currency`, `duplicate_id` |
| quality_gate | reject rate above 20 % raises `AirflowFailException` (**non-retryable**) |
| load | `DELETE` partition + `INSERT` in **one transaction** into SQLite, primary key `(order_date, order_id)` |
| XCom | only file paths and small metadata, never row data |

Each clean case ran **twice** against the same logical date; `verify_etl` then compared the warehouse with an independently computed expectation.

## 2. Results
| Case | Rows in | Expected = actual rows | Clean rate | Duplicates | Net time (s) |
|---|--:|--:|--:|--:|--:|
| small | 1,000 | 978 | 97.8 % | 0 | 7.07 |
| medium | 20,000 | 19,606 | 98.0 % | 0 | 8.66 |
| large | 100,000 | 97,991 | 98.0 % | 0 | 9.34 |
| gate-trips (50 % dirty) | 1,000 | **0 loaded** (blocked) | 54.3 % clean | 0 | 8.22 |

**Gate evidence (from the job log):** `reject rate 45.7% > 20%: {unknown_currency: 128, non_positive_qty: 132, duplicate_id: 76, missing_price: 121}` raised as `airflow.sdk.exceptions.AirflowFailException`; the harness required exit code **1** (DagRun *failed*) and an empty partition.

## 3. Cost model
Least-squares fit on the three clean cells:

$$T_{\text{net}} \approx 7.6\ \text{s} + 18.7\ \mu\text{s} \times \text{rows}.$$

A 100× increase in rows (1k → 100k) added only ≈ 2.3 s. The fixed component (process start, serialisation, task orchestration, database setup) dominates; row-level optimisation is the wrong first lever below ~10⁵ rows. With only three points the fit is a summary, not a law.

## 4. Why this design is production-relevant
- **Delete-write by partition** makes retries and backfills safe, the same property Airflow's own guidance asks of tasks ("produce the same outcome on every re-run").
- **Failing non-retryably** on data-quality violations avoids pointless retries and surfaces the incident immediately.
- **Independent verification** (a different code path computes the expected count) guards against a load and a check that share a bug.

## 5. Limitations
The warehouse is SQLite on the runner; contention and transaction behaviour on a server database are not exercised. Data are synthetic. Timing includes in-process orchestration, not distributed scheduling.

<details><summary><b>Q1.</b> Why raise a non-retryable exception for a quality-gate failure?</summary>

Retrying cannot fix bad input; it only delays the alert and wastes compute. `AirflowFailException` marks the task failed immediately without consuming retries.
</details>

<details><summary><b>Q2.</b> What would break idempotency in <code>load</code>?</summary>

Using plain `INSERT` without removing the existing partition (duplicates on retry), or splitting delete and insert into separate transactions (a crash between them loses data).
</details>

<details><summary><b>[Numerical]</b> Using the fit T ≈ 7.6 s + 18.7 µs × rows, predict the net time for 250,000 rows. What reject count would trip a 20 % gate on 1,000 rows, and how does the observed gate case compare?</summary>

1. T ≈ 7.6 + 18.7×10⁻⁶ × 250,000 = 7.6 + 4.68 ≈ **12.3 s** (extrapolation beyond the measured 100k range — verify)
2. Gate: 20 % of 1,000 = **200 rejects**
3. The observed case had **457** (45.7 %), i.e. 2.3× the threshold, so it failed non-retryably
</details>
<details><summary><b>[Numerical]</b> Clean rate was 97.8 % for 1,000 requested rows with 2 % injected defects. Why is the clean rate not exactly 98 %?</summary>

1. Defects are drawn randomly per row (probability 0.02), and a *duplicate-id* defect on the first row has no predecessor to copy so it falls back to another path
2. Also a defect type can still produce a valid row (e.g. a duplicate of an already-rejected id)
3. The seeded generator makes the exact value (978) reproducible
</details>

## References
- Airflow best practices — idempotent tasks — <https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html>
- Kleppmann, *Designing Data-Intensive Applications* — <https://dataintensive.net/>
