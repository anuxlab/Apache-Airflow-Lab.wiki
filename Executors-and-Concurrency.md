# Executors and Concurrency

> **Level:** intermediate → advanced. How tasks are launched, how many run at once, and which limit binds.

![Executor models](images/fig-executor-models.png)
<sub>Figure 1 — Three execution models: local processes, long-lived Celery workers behind a broker, one pod per task.</sub>

## 1. Executors
| Executor | Model | Strengths | Costs / limits |
|---|---|---|---|
| **LocalExecutor** | task processes on the scheduler's host | no extra infrastructure; simple | bounded by one machine; no isolation between tasks |
| **CeleryExecutor** | broker (Redis/RabbitMQ) + long-lived worker processes on many hosts | horizontal scale; queues per worker pool; fast task start | broker and result-backend to operate; workers share a runtime image |
| **KubernetesExecutor** | one pod per task | per-task isolation, image and resources | pod start latency; cluster required |
| **Edge Executor** (Airflow 3) | workers at remote sites call back to the control plane | run near data/regulatory boundaries | newer; network design needed |
| *Multiple executors* | recent versions can configure several and choose per task | match workload to executor | configuration complexity |

```mermaid
flowchart TD
  Q1{"Single machine enough?"}
  Q1 -->|"yes, dev/CI or modest load"| L["LocalExecutor + Postgres in prod"]
  Q1 -->|"no"| Q2{"Need per-task isolation / custom images / bursty scale-to-zero?"}
  Q2 -->|"yes"| K["KubernetesExecutor"]
  Q2 -->|"no, steady high volume of short tasks"| C["CeleryExecutor"]
  Q2 -->|"tasks must run near data or in another network"| E["Edge Executor"]
```

## 2. The concurrency limits (the *binding constraint* is the minimum)
| Limit | Scope | Typical setting |
|---|---|---|
| `parallelism` | whole installation (per scheduler/executor) | max task instances running |
| `max_active_tasks` (per DAG) | one DAG | e.g. 16 |
| `max_active_runs` (per DAG) | concurrent DagRuns | e.g. 1–16 |
| `max_active_tis_per_dag` (per task) | one task (all runs / mapped) | protect an API |
| **pool** slots | named resource budget shared across DAGs | e.g. `warehouse: 8` |
| worker concurrency (Celery) | slots per worker process | `worker_concurrency` |
| CPU / memory of hosts | physical | the real ceiling |

**Effective concurrency = min over all applicable limits** (and the number of ready tasks).

### Numerical N1 — which limit binds?
`parallelism=32`, DAG `max_active_tasks=16`, tasks use pool `api` with 8 slots, 100 ready tasks, each 6 s.

<details><summary><b>Solution</b></summary>

**Step 1 — list the limits**
- parallelism = 32
- DAG `max_active_tasks` = 16
- pool `api` = 8 slots

**Step 2 — effective concurrency = smallest limit**
- min(32, 16, 8) = **8** (the pool binds)

**Step 3 — waves**
- ⌈100 / 8⌉ = 13

**Step 4 — minimum runtime**
- 13 × 6 s = **≥ 78 s**

**Step 5 — what does not help**
- Raising `parallelism` or `max_active_tasks` changes nothing; raise the pool if the downstream API allows.
</details>

### Numerical N2 — Celery slots
3 worker hosts × `worker_concurrency=8` ⇒ 24 slots; `parallelism=20`. Maximum concurrent tasks? How many hosts would 80 concurrent tasks need at the same setting?

<details><summary><b>Solution</b></summary>

**Step 1 — slots offered by workers**
- 3 hosts × 8 = 24 slots

**Step 2 — maximum concurrent tasks**
- min(24, parallelism 20) = **20** (parallelism binds)

**Step 3 — hosts for 80 concurrent tasks**
- Need parallelism ≥ 80 and slots ≥ 80
- hosts = 80 / 8 = **10**
</details>

## 3. Evidence from the lab
- **LocalExecutor, 4 vCPU (E06):** efficiency 63–65 % (P=4) → 48–59 % (P=16) → 36–38 % (P=32); throughput saturated near 2.3–2.4 tasks/s; per-task overhead rose from ≈ 0.4 s to ≈ 4 s ([Results](Results-Executors-and-Parallelism)).
- **Celery topology (E09):** at 4 slots, 1×4 / 2×2 / 4×1 workers → 67–73 % efficiency; 16 slots matched LocalExecutor throughput (1.57 vs 1.52 tasks/s). **An executor decides *where* work can run, not how fast one machine is.**

## 4. Pools and priorities
A **pool** is a named budget of slots; each task occupies slots while running (default 1). Use pools to protect scarce resources (warehouse connections, API rate limits). `priority_weight` orders tasks competing for slots; weight rules control how priority propagates through the DAG.

## 5. Choosing in practice
| Situation | Recommendation |
|---|---|
| Laptop, CI, short tasks | LocalExecutor (+ SQLite acceptable for smoke tests) |
| Single production host | LocalExecutor + PostgreSQL; track efficiency |
| High volume of short, homogeneous tasks across hosts | CeleryExecutor |
| Heterogeneous images/resources, strong isolation, bursty load | KubernetesExecutor |
| Execution near data / other networks | Edge Executor |

## Questions and answers

<details><summary><b>[Basic]</b> Is the executor a separate service?</summary>

No. It is a configuration of the scheduler that decides how/where task instances run.
</details>
<details><summary><b>[Basic]</b> What does a pool limit?</summary>

The number of concurrently running task slots drawing from that named budget, across DAGs.
</details>
<details><summary><b>[Intermediate]</b> Throughput stopped growing when you raised parallelism from 16 to 32. Why?</summary>

The host is saturated: process start-up and scheduling contend for the same cores. In E06, 8× more slots gave 4.6× throughput and per-task overhead grew ≈ 10×.
</details>
<details><summary><b>[Intermediate]</b> Celery vs Kubernetes executor for 10-second tasks at high volume?</summary>

Celery: workers are already running, so task start is cheap. KubernetesExecutor adds pod start latency per task, which is large relative to 10 s.
</details>
<details><summary><b>[Advanced]</b> Derive the number of Celery hosts needed to sustain λ = 5 tasks/s of 20-second tasks with 8 slots per host.</summary>

1. Little's law: average concurrency L = λW = 5 × 20 = 100 slots
2. Hosts = ⌈100/8⌉ = **13** (add headroom for variance and start-up; verify that CPU/memory per task fits)
</details>
<details><summary><b>[Advanced]</b> Why can raising <code>parallelism</code> make a pipeline slower?</summary>

More simultaneous task processes increase CPU/memory/IO contention and database writes; per-task duration grows, queues and timeouts can appear, and efficiency drops (observed in E06).
</details>

## References
- Executors — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/executor/index.html>
- Pools — <https://airflow.apache.org/docs/apache-airflow/stable/administration-and-deployment/pools.html>
- Celery — <https://docs.celeryq.dev/>
- Little's law — <https://en.wikipedia.org/wiki/Little%27s_law>
