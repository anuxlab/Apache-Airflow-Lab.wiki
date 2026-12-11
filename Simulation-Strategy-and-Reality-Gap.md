# Simulation Strategy and the Reality Gap

> **Question.** What can a free CI runner tell us about production Airflow — and what can it not?

## 1. What the lab simulates
| Production concern | Simulation | Fidelity |
|---|---|---|
| Real data volumes | deterministic synthetic orders (1k–100k rows) | logic exact, I/O optimistic |
| Long-running tasks | `sleep` tasks (5 s) | scheduling exact, CPU/I/O variance absent |
| Many DAG files | generated files with optional top-level I/O | parse mechanics exact, real import costs approximated by `sleep` |
| Production database | Postgres 16 service container on the same VM | functional, but shares CPU with Airflow |
| Distributed workers | Celery worker *processes* on one VM | topology exercised, network and node failure not |
| Schedules over time | catch-up over 5 historical days | semantics exact, long horizons not |

## 2. What CI cannot reveal
- **Network effects:** latency/bandwidth between scheduler, broker, workers and database.
- **Multi-node failure modes:** worker loss, broker partitions, split-brain.
- **Multi-scheduler contention** on the metadata database.
- **Noisy neighbours and hardware diversity:** CI cores are shared and vary between runners.
- **Real task heterogeneity:** CPU-bound, memory-bound, I/O-bound mixes.
- **Long-term effects:** metadata database growth, log retention, upgrade paths.

## 3. How we compensate
| Technique | Purpose |
|---|---|
| Report **ratios** and fitted slopes, not only absolutes | portable across hardware |
| Compute **ideal** (e.g. ⌈N/P⌉ × sleep) | separates scheduling losses from workload |
| Keep **hardware metadata** in every result (`cpu_count`, platform) | enable cross-run comparison |
| State **bounded claims** (e.g. "per-task overhead rose" not "CPU contention is the cause") | avoid over-interpretation |
| Plan **replication** and profiling | convert hypotheses to findings |

## 4. Using the results responsibly
- Quote *shapes* (monotonic decline, additive per-file cost, linear latency model) with confidence; quote *absolute seconds* only with the hardware statement.
- Before applying any number in production, repeat the experiment on production-like hardware — the harness is designed for exactly that.

<details><summary><b>Q1.</b> Why is "ideal = ⌈N/P⌉ × sleep" useful on noisy hardware?</summary>

It normalises by the workload's theoretical minimum, so efficiency (ideal ÷ observed) is comparable across cells even when absolute speeds differ between runners.
</details>

## Questions and answers

<details><summary><b>[Intermediate]</b> Name two production effects a single-VM Celery test cannot reveal.</summary>

Network latency/partitions between broker, workers and database; node failure and recovery behaviour.
</details>
<details><summary><b>[Advanced]</b> How would you extend the lab toward production realism?</summary>

Use multi-VM runners or a Kubernetes cluster, realistic task mixes (CPU/IO/memory), concurrent DAG runs and multiple schedulers, and record scheduler CPU and DB load.
</details>

## References
- GitHub-hosted runners — <https://docs.github.com/en/actions/using-github-hosted-runners/using-github-hosted-runners/about-github-hosted-runners>
- Amdahl's law — <https://en.wikipedia.org/wiki/Amdahl%27s_law>
