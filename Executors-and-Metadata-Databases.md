# Executors and Metadata Databases

> **Question.** Which executor and which database should run my workflows — and what did we measure?

## 1. Executors
An executor is the mechanism by which the scheduler runs task instances.

| Executor | Model | Strengths | Costs | Our evidence |
|---|---|---|---|---|
| **LocalExecutor** | tasks run as local processes on the scheduler's host | zero extra infrastructure; ideal for single-machine setups and CI | bounded by one host's CPU/RAM; no isolation between tasks | E06: efficiency 63 % → 36 % as P grows 4 → 32 on 4 vCPU |
| **CeleryExecutor** | tasks dispatched via a broker (Redis/RabbitMQ) to long-running workers | horizontal scale; worker pools per queue | broker + result backend to operate | E09: topology-neutral at equal slots; 16 slots ≈ LocalExecutor throughput on one host |
| **KubernetesExecutor** | one pod per task | per-task isolation and resources | pod start latency; cluster required | *not tested* |

Rule of thumb supported by the evidence: **an executor changes *where* work can run, not *how fast one machine is*.** If throughput is flat across P on one host, add hosts, not slots.

## 2. Metadata databases
| Backend | Role | Observations |
|---|---|---|
| **SQLite** | development and tests | E06: no failures, throughput on par with Postgres for short tasks |
| **PostgreSQL / MySQL** | production state store | E06/E09/E10 used Postgres 16 as a service container |

The scheduler, DAG processor, API server and workers (through the API server) all depend on this database; slow queries slow scheduling. Postgres is the lab's default because it is the typical production choice, not because SQLite failed — it did not.

## 3. Choosing — a decision checklist
1. **One machine, short tasks, dev/CI?** LocalExecutor + SQLite is acceptable; keep P near the core count.
2. **One machine, production?** LocalExecutor + Postgres; monitor efficiency vs ideal.
3. **Need more throughput than one host?** CeleryExecutor (or KubernetesExecutor) *across hosts*; validate scaling with an experiment like E09 on real hardware.
4. **Heterogeneous task resource needs or isolation?** KubernetesExecutor.
5. **Always** measure *throughput per host* before and after changing P.

## 4. Anti-patterns surfaced by the experiments
| Anti-pattern | Why it hurts |
|---|---|
| Raising `parallelism` far above core count | per-task start-up overhead rose from 0.4 s to ≈ 4 s (E06) |
| Assuming Celery is faster on one host | 16 slots matched LocalExecutor (E09) |
| Treating "SQLite didn't fail here" as a production signal | the workload had a single scheduler and short, light tasks |

<details><summary><b>Q1.</b> A team doubles Celery workers on the same VM and sees no speed-up. Explain.</summary>

Throughput is bounded by the VM's CPU; extra worker processes share the same cores (E09: 16 slots ≈ LocalExecutor throughput).
</details>

## References
- Executors — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/executor/index.html>
- Architecture overview — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html>
- Celery documentation — <https://docs.celeryq.dev/>
