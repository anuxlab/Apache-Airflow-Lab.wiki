# Achievements, Gaps and Next Steps

## 1. Achievements
| Area | Achievement | Evidence |
|---|---|---|
| Breadth | 10 experiments across 4 difficulty tiers, 55 result cells | [Results Overview](Results-Overview) |
| Rigour | hypotheses stated first; 2 of 10 refuted and reported | [Experiment Design](Experiment-Design) |
| Correctness | idempotency and gating verified with independent oracles | [ETL and Idempotency](Results-ETL-and-Idempotency) |
| Performance | quantified parse-time tax, efficiency ceilings, latency model | E05, E06, E10 |
| Engineering | reusable composite actions, success-gated publishing, version-proof loader | [Experiment Setup](Experiment-Setup) |
| Reliability | seven defects found, fixed and documented; all ten workflows green on rerun | [Threats and Lessons](Threats-to-Validity-and-Lessons) |
| Observability | diagnostics, heartbeats, failure dumps, packed task logs | [Observability and Debugging](Observability-and-Debugging) |

## 2. Gaps
| Gap | Impact | Next step |
|---|---|---|
| Single run per cell (E05–E10) | no confidence intervals | ≥ 5 repeats, bootstrap CIs |
| No scheduler CPU / DB-load measurement | E10 gives half a trade-off | add `psutil` sampling and DB statistics |
| Start-up overhead unexplained (E06) | CPU-contention hypothesis untested | profile process start; vary vCPU availability |
| E04 excludes parse/serialisation cost | mapping vs static incomplete | add serialised-DAG size and scheduler memory |
| Only LocalExecutor + Celery on one VM | no distribution or isolation effects | KubernetesExecutor on `kind`; multi-VM runners |
| Synthetic data and tasks | external validity | add I/O-bound and CPU-bound task mixes |
| Two minor versions | no cross-major view | add 2.x baseline where supported |

## 3. Roadmap
1. **Replication hardening** — repeat all cells, publish dispersion.
2. **Cost side of tuning** — E10 with CPU/DB metrics and a `parsing_processes` sweep.
3. **Deferrable operators and the triggerer** — resource use of thousands of waiting tasks.
4. **Postgres-backed ETL** — contention and transaction behaviour under concurrent partitions.
5. **Comparative orchestrators** — same workloads on another orchestrator.

<details><summary><b>Q1.</b> What is the single most valuable next experiment?</summary>

E10 extended with scheduler CPU and database load: it turns a latency curve into a defensible tuning recommendation.
</details>

## Questions and answers

<details><summary><b>[Intermediate]</b> Which gap most limits actionable conclusions?</summary>

The missing CPU/DB cost measurements in E10 — latency gains cannot be weighed without cost.
</details>
<details><summary><b>[Advanced]</b> Prioritise the roadmap by value/effort.</summary>

Replication (cheap, high value) → E10 cost metrics (cheap) → overhead profiling (medium) → Kubernetes/deferrable studies (expensive).
</details>

## References
- See [Research Directions](Research-Directions) and [Reproducing and Extending](Reproducing-and-Extending).
