# Threats to Validity and Lessons

> Reporting what went wrong is part of the method. The first execution of this lab failed for **seven harness defects** — none was an Airflow defect, none was a performance finding. This chapter documents them, the limits of the final results, and the engineering lessons.

![Coverage run 1 vs run 2](images/fig-run1-vs-run2.png)
<sub>Figure 2 (repeated) — Valid results per experiment, first vs second execution.</sub>

## 1. Threats to validity of the final results
| Category | Threat | Effect | Mitigation / status |
|---|---|---|---|
| Hardware | Shared GitHub-hosted runners, **4 vCPUs** reported; all services share cores | absolute numbers not transferable | compare ratios; state hardware |
| Sample size | One run per cell for E05–E10; 2–3 repeats for E00–E04 | no confidence intervals | replication plan in [Research Directions](Research-Directions) |
| Runner variance | Cells run on different VMs | e.g. py3.12 vs py3.11 differences may be partly runner effects | repeat; interleave cells |
| Synthetic workloads | sleep tasks, generated DAGs, synthetic orders | isolates scheduling but omits real I/O variance | [Simulation Strategy](Simulation-Strategy-and-Reality-Gap) |
| Measurement scope | E04 is in-process; E10 measures latency, not CPU cost | conclusions bounded | stated per chapter |
| Observation resolution | harness polls every 2 s | asset-latency resolution ≈ 2 s | no finer claim made |
| Version coverage | two minor versions of one major line | no cross-major claims | recorded |
| Instrument bias | harness itself consumes CPU on a 4-vCPU host | slight overhead in all cells | constant across cells |
| Documentation footnote | early `SUMMARY.md` files carry a generic "2-vCPU" caution | contradicts measured `cpu_count = 4` | measured value in every raw JSON is authoritative |

## 2. The first-run post-mortem
Every experiment except E00 failed on the first execution. Seven root causes:

| # | Defect | Symptom | Lesson |
|---|---|---|---|
| 1 | **Safe-mode DAG discovery** silently skipped DAG files lacking the words "airflow" and "dag" — only 2 of 8 files were parsed (log: *Found 2 files … dag_discovery_safe_mode=True*) | `DagNotFound` until a 10–15 min timeout | Make discovery explicit; assert *N files → N DAGs* (test TC-07) |
| 2 | **Airflow 3.4 `DagBag` API change**: `include_examples` removed | `TypeError` in every harness/test that built a `DagBag` | Isolate volatile APIs behind one compat function; inspect signatures; log which loader ran |
| 3 | CI **cache key contained a comma** (`postgres,celery`) | setup failed before install (Celery workflow) | Keep keys simple; smoke-test new matrix cells |
| 4 | **Sort-key bug**: `list.sort(key=… list.index …)` mutated its list | the report generator crashed | Snapshot before sorting |
| 5 | **Swallowed errors**: run observation used a CLI call whose failure was ignored | 5 catch-up runs happened, 0 were observed | Never `except: pass`; read the source of truth (metadata DB) |
| 6 | **Buffered stdout** | service-start lines appeared 10 minutes late | unbuffered, timestamped, heartbeat logging |
| 7 | **Expected-failure test accepted any failure** | the gate case "passed" because of defect 2 | assert exit code and side effects, not just "non-zero" |

A later defect, found when uploading artifacts, is worth recording too: Airflow's task-log directories are named after run IDs that contain `:`, which `actions/upload-artifact@v4` rejects; logs are now packed into `.tar.gz` archives before upload.

## 3. How the fixes changed the system
- **Diagnostics first.** Every job prints versions, configuration, the installed `DagBag` signature, per-file *safe-mode visibility* and the loaded DAG list before any experiment runs ([Observability and Debugging](Observability-and-Debugging)).
- **Fail early and loudly.** A DAG that never registers now fails within 150 s with the registered DAG ids, import errors and the DAG-processor log tail — instead of a silent 10-minute timeout.
- **Observe the database.** Run and task state are read from the metadata DB.
- **Success-gated publication.** Nothing is committed unless the whole experiment succeeded, so the repository never holds partial results.

## 4. Lessons for practitioners
1. *Discovery is a feature you must test.* A DAG that is not parsed does not fail — it vanishes.
2. *Pin and wrap.* Constraints files pin dependencies; a compat layer absorbs API drift between minor versions.
3. *Tests need meta-tests.* Include a case that must fail (cycle fixture) and a guard that counts discoveries.
4. *Observability is part of the design,* not an afterthought: the cost of the first run was mostly *time to diagnosis*.
5. *Report refuted hypotheses.* Two of ten were wrong; both improved the final model.

<details><summary><b>Q1.</b> How can a DAG file be skipped without any error?</summary>

With `dag_discovery_safe_mode` enabled, Airflow only parses files whose contents include both "airflow" and "dag". Files that import everything from a helper module may contain neither word and are silently ignored.
</details>

<details><summary><b>Q2.</b> Why is "assert it fails" not enough for an expected-failure test?</summary>

Because many things fail. The test must show it failed for the intended reason — here exit code 1 (DagRun failed) plus an empty warehouse.
</details>

## Questions and answers

<details><summary><b>[Intermediate]</b> Why does one run per cell limit the conclusions?</summary>

No dispersion estimate: a 5-point difference (e.g. Celery topologies) cannot be distinguished from noise.
</details>
<details><summary><b>[Advanced]</b> How would you test whether the py3.12-vs-3.11 start-up difference is a runner effect?</summary>

Run both versions interleaved on the same runners repeatedly (≥ 10 each) and compare paired differences.
</details>

## References
- Airflow configuration reference (`dag_discovery_safe_mode`) — <https://airflow.apache.org/docs/apache-airflow/stable/configurations-ref.html>
- GitHub `upload-artifact` — <https://github.com/actions/upload-artifact>
