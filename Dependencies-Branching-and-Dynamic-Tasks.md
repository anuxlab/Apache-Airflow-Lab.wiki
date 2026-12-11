# Dependencies, Branching and Dynamic Tasks

> **Level:** intermediate. How tasks are wired and how graphs adapt to data.

## 1. Declaring dependencies
```python
extract >> [transform_a, transform_b] >> load      # fan-out then fan-in
chain(t1, t2, t3)                                   # linear chain helper
```
`TaskGroup`s organise large graphs visually without changing semantics.

## 2. Trigger rules
A task's **trigger rule** decides whether it may run given the states of its upstream tasks.

| Rule | Runs when… | Typical use |
|---|---|---|
| `all_success` (default) | every upstream succeeded | normal pipeline step |
| `all_failed` | every upstream failed | failure-only handler |
| `all_done` | every upstream finished (any state) | **cleanup / teardown** |
| `one_success` / `one_failed` | at least one upstream succeeded / failed | race / alert |
| `none_failed` | no upstream failed (skipped OK) | tolerant join |
| `none_failed_min_one_success` | no failures and ≥ 1 success | **join after a branch** |
| `none_skipped` | no upstream skipped | strict step |
| `always` | regardless of upstream | monitoring |

**Lab evidence (E08):** `join` with `none_failed_min_one_success` succeeded when one branch was skipped; `cleanup` with `all_done` ran although `always_fail` failed; a default-rule task downstream of the failed task became `upstream_failed`.

### Worked numerical N1 — evaluating rules
Upstream states of task X: A=success, B=skipped, C=failed.

<details><summary><b>Solution</b></summary>

| Rule | Runs? | Why |
|---|---|---|
| all_success | no → `upstream_failed` | C failed |
| all_done | **yes** | all upstreams finished |
| none_failed | no | C failed |
| one_success | **yes** | A succeeded |
| one_failed | **yes** | C failed |
| none_failed_min_one_success | no | C failed |
</details>

## 3. Branching and short-circuiting
```python
@task.branch
def pick(): return "path_a" if condition() else "path_b"   # returns task_id(s) to follow
```
Unchosen paths become `skipped`; use `none_failed_min_one_success` on the join. `ShortCircuit` skips *all* downstream tasks when its condition is false. `LatestOnly` skips runs that are not the most recent.

## 4. Setup / teardown
Mark a task as *setup* or *teardown* to guarantee resource creation and cleanup semantics (cleanup runs even if the work fails, and its failure can be configured not to fail the run).

## 5. Dynamic task mapping
![Dynamic mapping](images/fig-dynamic-mapping.png)
<sub>Figure 1 — `.expand()` creates N task instances at run time; a downstream task reduces the results.</sub>

```python
@task
def make_items(): return list_of_files()
@task
def process(path): ...
total(process.expand(path=make_items()))
```
| Aspect | Dynamic mapping | Static loop in the DAG file |
|---|---|---|
| Width decided | at **run time** (from data) | at **parse time** |
| DAG file / serialised DAG size | constant | grows with N |
| Per-task UI/graph | one mapped node with *map index* | N nodes |
| Failure/retry granularity | per mapped instance | per task |
| Lab cost (in-process) | ≈ 6.7 s + 96 ms × N | ≈ 7.2 s + 78 ms × N |

**Evidence (E04):** equal cost up to ~100 tasks; at N=500 static was 16 % faster *in-process* — but that excludes parse/serialisation cost, so the decision rule stays: **mapping for data-dependent width, static for small fixed width.**

## 6. Other control features
| Feature | Effect |
|---|---|
| `depends_on_past` | a task waits for its own previous-run instance to succeed |
| `max_active_tis_per_dag` | cap concurrent instances of one task (e.g. a mapped task) |
| `pool` | shared slot budget across tasks/DAGs ([Executors and Concurrency](Executors-and-Concurrency)) |
| `priority_weight` | ordering among queued tasks |

## 7. Numericals
**N2 — mapped width and runtime.** A mapped task expands to 600 instances, each 3 s, limited by `max_active_tis_per_dag=20`. Minimum runtime of this stage?

<details><summary><b>Solution</b></summary>

**Step 1 — waves**
- ⌈600 / 20⌉ = 30

**Step 2 — minimum runtime**
- 30 × 3 s = **90 s**

**Step 3 — add overhead**
- Scheduling and start-up overhead per wave comes on top; the lab measured 0.4–4 s per task depending on concurrency.
</details>

**N3 — fan-in with a skipped branch.** DAG: `pick → {A, B} → join`. `pick` chooses A. With the default rule, what is `join`'s state? With `none_failed_min_one_success`?

<details><summary><b>Solution</b></summary>

**Step 1 — default rule `all_success`**
- Upstream states: A = success, B = skipped
- Not all upstreams succeeded → `join` is **skipped**

**Step 2 — rule `none_failed_min_one_success`**
- No upstream failed, and at least one succeeded
- → `join` **runs**
</details>

## Questions and answers

<details><summary><b>[Basic]</b> What does <code>a >> b</code> mean?</summary>

`b` depends on `a`: `b` can start only after `a` meets b's trigger rule (default: success).
</details>
<details><summary><b>[Basic]</b> Which trigger rule fits cleanup code?</summary>

`all_done` (or a teardown task), so it runs whatever happened upstream.
</details>
<details><summary><b>[Intermediate]</b> Why does a join after a branch get skipped by default?</summary>

The unchosen branch is `skipped`, and the default `all_success` requires every upstream to succeed; use `none_failed_min_one_success`.
</details>
<details><summary><b>[Intermediate]</b> How would you process a variable number of files per run?</summary>

List them in one task and `expand` a processing task over the list; cap with `max_active_tis_per_dag`.
</details>
<details><summary><b>[Advanced]</b> When would static generation of 300 tasks be harmful?</summary>

It makes the DAG file parse slower (every parse regenerates 300 objects), enlarges the serialised DAG, and is fixed at parse time; mapping avoids this when the count is data-driven.
</details>
<details><summary><b>[Advanced]</b> How do you stop one failing mapped instance from failing everything?</summary>

Downstream logic can use a tolerant trigger rule (e.g. `none_failed_min_one_success`/`all_done` with reconciliation) and per-instance retries; decide explicitly whether partial success is acceptable.
</details>

## References
- Dynamic task mapping — <https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/dynamic-task-mapping.html>
- Trigger rules and branching — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dags.html>
