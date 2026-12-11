# Design Principles

Fifteen principles, each tied to evidence from this lab (or flagged as supported by documentation). The final column states when **not** to apply it.

| # | Principle | Evidence | Limit / when not to apply |
|---|---|---|---|
| 1 | **Keep DAG files cheap to import** — no I/O, API or heavy imports at top level | E05: +20 ms/file per 20 ms of top-level work (+10 s at 500 files) | Cheap constants and light imports are fine |
| 2 | **Gate DAG quality in CI** (imports, cycles, tags, retries, parse budget) | E02: 38 tests in ≈ 2 s | Do not gate on style trivia that slows contributors |
| 3 | **Assert discovery** — N files must yield N DAGs | Run-1 defect: 2 of 8 files parsed | none |
| 4 | **Business logic outside DAG files** and unit-testable | E03 unit + integration tests | Trivial glue may stay inline |
| 5 | **Idempotent loads** — delete-write a partition in one transaction | E03: 0 duplicates after re-run | Append-only event logs may be idempotent by key instead |
| 6 | **Pass references, not data, through XCom** | E03 passes paths/metadata | Tiny scalars are fine |
| 7 | **Fail fast, non-retryably, on bad data** | E03: `AirflowFailException` at reject rate 45.7 % | Transient infra errors *should* retry |
| 8 | **Choose fan-out deliberately** — mapping for data-dependent width | E04 | Small fixed width: static is simple and no slower |
| 9 | **Measure efficiency against ideal**, not only wall time | E06: 63 % → 36 % | Needs a meaningful ideal (independent tasks) |
| 10 | **Scale out, not up, past the core count** | E06 overhead 0.4 → 4 s; E09 neutral on one host | Memory-bound tasks may differ |
| 11 | **Use a server database for production** | docs; E06 shows SQLite is fine only for light, short, single-scheduler loads | Dev/CI smoke tests |
| 12 | **Verify time semantics per version** | E07 | Stable, already-tested configurations |
| 13 | **Design for failure** — retries with delay, tolerant joins, `all_done` cleanup, callbacks | E08 | Do not retry deterministic failures |
| 14 | **Treat scheduler knobs as latency/CPU trade-offs; measure both** | E10 (latency side only) | Defaults suffice for long tasks |
| 15 | **Make observability part of the design** — diagnostics, heartbeats, fail-early | Run-1 post-mortem | Avoid log volume that hides signal |

## How to use this list
- **In design review:** pick the principles relevant to the change and ask "what evidence do we have?"
- **In documentation:** cite principles by number (e.g. "violates P3") so decisions stay traceable.
- **When extending the lab:** a new experiment should either support, refine or refute a principle.

<details><summary><b>Q1.</b> Which principle was learnt the hard way, and from which event?</summary>

Principle 3 (assert discovery): the first run silently skipped six of eight DAG files because of safe-mode discovery.
</details>

<details><summary><b>Q2.</b> Which principle is only half-evidenced?</summary>

Principle 14: E10 measured the latency benefit of lower idle-sleep but not the CPU/database cost.
</details>

## Questions and answers

<details><summary><b>[Basic]</b> Which principle protects against silent DAG loss?</summary>

Principle 3 — assert discovery (N files → N DAGs).
</details>
<details><summary><b>[Advanced]</b> Two principles can conflict: 'merge trivial tasks' (fewer hops) and 'design for failure' (granular retries). How do you decide?</summary>

Estimate hop gap (≈ 0.18 s + 0.65·idle) against the cost of re-running a larger unit. Merge when tasks are cheap and fail together; keep separate when re-run cost or failure isolation dominates.
</details>

## References
- Airflow best practices — <https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html>
- Kleppmann, *Designing Data-Intensive Applications* — <https://dataintensive.net/>
