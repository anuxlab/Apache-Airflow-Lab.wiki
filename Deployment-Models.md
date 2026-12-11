# Deployment Models

> **Level:** intermediate → advanced. From a single VM to Kubernetes and managed services.

![Deployment models](images/fig-deployment-models.png)
<sub>Figure 1 — Three self-managed topologies. Managed services run topology B or C on your behalf.</sub>

## 1. Options
| Model | Components | When it fits | Watch-outs |
|---|---|---|---|
| **A. Single node** | scheduler, DAG processor, API server, LocalExecutor, PostgreSQL | small teams, modest volume | one host's CPU is the ceiling (lab: ≈ 2.3–2.4 short tasks/s on 4 vCPU) |
| **B. Multi-node Celery** | control plane ×N, broker, PostgreSQL, worker hosts ×M | steady high volume, homogeneous tasks | broker ops, shared worker image |
| **C. Kubernetes** | official Helm chart; Celery or Kubernetes executor; git-sync or baked images | elastic scale, isolation, platform teams | cluster expertise, pod start latency |
| **D. Managed Airflow** | cloud or vendor operates the control plane (e.g. AWS MWAA, Google Cloud Composer, Astronomer Astro) | teams that want less operations work | cost, version/feature lag, limits on customisation |
| **E. Docker Compose** | the quick-start in the docs | **learning and local development only** | not a production topology |

## 2. Getting DAG code to the cluster
| Method | Notes |
|---|---|
| Git-sync / DAG bundles | pull from git; versioned in Airflow 3 |
| Baked into the image | immutable, reproducible; rebuild per change |
| Object storage sync | Shopify synced DAGs from cloud storage to a shared volume via a custom script to avoid per-pod bucket reads at scale |

Rules: all schedulers, DAG processors and workers must see **the same DAG code** (or version).

## 3. Environments and promotion
```mermaid
flowchart LR
  D["dev: local / ephemeral cluster"] --> S["staging: prod-like data"]
  S --> P["production: CD only"]
  C["CI: lint · pytest gates · DAG-load test · version matrix"] --> S
```
Use ephemeral clusters for realistic DAG tests and run the **same hygiene tests** in CI (lab's E02) before promotion.

## 4. Upgrades
1. Read release notes; pin versions with **constraints files**.
2. Run your DAG-load/quality suite against the new version in a matrix (as the lab does for 3.1.8 and 3.4.0).
3. Back up the database; run `db migrate` in a controlled step.
4. Upgrade control plane, then workers; keep rollbacks possible.
Surveys report that migrating from Airflow 2 to 3 is a major undertaking for large estates — plan for refactoring (e.g. imports and logical-date semantics).

## 5. Sizing sketch
| Dimension | Rule of thumb source |
|---|---|
| Worker slots | Little's law: L = λ × W (tasks/s × seconds) |
| Scheduler/DAG processor | grows with DAG-file count and parse cost (lab: 0.9 ms/file lean; +20 ms per file for top-level I/O) |
| Database | rows/day = DagRuns × tasks; plan retention ([Metadata DB](Metadata-Database-and-State)) |
| Triggerer | concurrent deferred tasks |

### Numerical N1 — size a Celery pool
Target 3 tasks/s, average task duration 40 s, 8 slots per worker host, 30 % headroom.

<details><summary><b>Solution</b></summary>

**Step 1 — average concurrency (Little's law)**
- L = λ × W = 3 × 40 = **120 tasks**

**Step 2 — add 30 % headroom**
- 120 × 1.3 = **156 slots**

**Step 3 — hosts**
- ⌈156 / 8⌉ = ⌈19.5⌉ = **20 hosts**
</details>

### Numerical N2 — cost of static vs baked
A 2-minute image rebuild on every DAG change with 40 changes/day vs git-sync (≈ 10 s propagation). Daily CI time saved by git-sync?

<details><summary><b>Solution</b></summary>

**Step 1 — image rebuild**
- 40 changes × 2 min = **80 min/day**

**Step 2 — git-sync**
- 40 changes × 10 s = 400 s ≈ **6.7 min/day**

**Step 3 — time saved**
- 80 − 6.7 ≈ **73 min/day**

**Trade-off:** weaker immutability than baked images.
</details>

## Questions and answers

<details><summary><b>[Basic]</b> Why is Docker Compose not a production deployment?</summary>

It is a single-host convenience for learning; it lacks HA, scaling, and operational controls.
</details>
<details><summary><b>[Basic]</b> What must all components agree on?</summary>

The DAG code/version they parse or execute, and the metadata database/API endpoints.
</details>
<details><summary><b>[Intermediate]</b> Helm + KubernetesExecutor vs Helm + CeleryExecutor?</summary>

Kubernetes executor gives per-task isolation and scale-to-zero at the price of pod start latency; Celery has long-lived workers with fast starts but shared images and idle capacity.
</details>
<details><summary><b>[Intermediate]</b> What do managed services offload and what remains yours?</summary>

They run scheduler, workers, database and upgrades; you still own DAG quality, dependencies, cost control and the limits of the offering.
</details>
<details><summary><b>[Advanced]</b> Shopify moved to a multi-instance architecture at 10,000+ DAGs. Why might one big instance stop being the right answer?</summary>

Blast radius (one bad DAG affects everyone), metadata growth, scheduler contention and noisy-neighbour effects; multiple instances partition load and failure domains at the cost of cross-instance dependency management.
</details>
<details><summary><b>[Advanced]</b> How do you validate an upgrade safely?</summary>

Matrix CI across old/new versions (load all DAGs, run quality gates and representative scenarios), staging with production-like data, database backup/restore rehearsal, canary promotion.
</details>

## References
- Production deployment — <https://airflow.apache.org/docs/apache-airflow/stable/administration-and-deployment/production-deployment.html>
- Helm chart — <https://airflow.apache.org/docs/helm-chart/stable/index.html>
- Docker Compose quick start (learning only) — <https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html>
