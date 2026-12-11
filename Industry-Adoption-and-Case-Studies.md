# Industry Adoption and Case Studies

> **Level:** applied. What organisations report about running Airflow in production — how many DAGs, how many runs, how much data — drawn from their own engineering blogs, conference talks and community surveys. **All numbers are company-reported, from different years and counting methods; they are cited, not verified by this project.**

## 1. Community adoption (surveys)
| Source | Finding |
|---|---|
| Airflow community survey 2025 | **5,818 responses from 122 countries**, described by the project as the largest data-engineering survey to date |
| Astronomer *State of Airflow 2026* (survey run 15 Sep – 20 Nov 2025) | **89 %** of users expect to use Airflow for more revenue-generating or external solutions; **32 %** run GenAI or MLOps use cases in production (vendor-sponsored report) |
| Astronomer *State of Airflow 2025* (N ≈ 5,000+) | >90 % of respondents said Airflow is important to their business; 53.8 % classed it as business-critical; >35 % of users with 5+ years' experience use it for ML/AI |
| Airflow community survey 2022 (**N = 210**) | 64 % of users work at companies with 200+ employees; **62.5 %** have 11–250 DAGs in their largest instance; **75 %** have ≤ 100 tasks per DAG; 85 % run 1–7 instances; **55.1 %** run a single scheduler |

### What the 2022 survey says about *how* Airflow is run
| Dimension | Reported distribution |
|---|---|
| Executor | Celery **52.7 %**, Kubernetes **39.4 %**, Local 24.1 %, CeleryKubernetes 6.9 % (multiple choice) |
| Metadata database | PostgreSQL **81.7 %** (v12+v13), MySQL ≈ 16 %, others < 3 % |
| Deployment | virtual machines 30.6 %, managed service 26.2 %, Kubernetes (official Helm chart) 22.3 %, on-premises 20.9 % |
| DAG distribution | sync process (git-sync, GCS fuse …) **49 %**, baked into image 25 %, shared file system 14.7 % |
| Customisation | **81.3 %** run vanilla Airflow |
| Task data passing | XCom 69.8 %, external storage 49 %, TaskFlow 18.3 % |
| Most-wanted features | **DAG versioning 66.2 %**, data-driven scheduling 42.6 %, more dynamic task structure 42.1 %, multi-tenancy 37.9 % |

> *Airflow 3 later delivered DAG versioning, asset/event-driven scheduling and a service-oriented architecture — features at the top of this wish-list.*

![Survey 2022 distributions](images/fig-survey-2022.png)
<sub>Figure 1 — Typical Airflow estates in the 2022 community survey: most instances hold tens to a couple of hundred DAGs, and over half run a single scheduler.</sub>

**Reading:** the *median* deployment is modest; the large-scale stories below are the tail of the distribution — useful because they show where things break.

## 2. Reported production scale
![Reported scale](images/fig-industry-scale.png)
<sub>Figure 2 — Reported DAG/pipeline counts and daily run volumes (log scales). Uber's figure counts pipelines on its Airflow-based platform.</sub>

| Organisation | Domain | Reported scale | Setup / notable practice | Source |
|---|---|---|---|---|
| **Airbnb** | origin of Airflow | created 2014, open-sourced 2015 | built to manage growing data workflows | project history |
| **Lyft** | ride-sharing | 500+ DAGs, 800+ DagRuns and 25,000+ task instances **per day** (2019 post) | Celery executor; Airflow 1.8.2 with in-house patches; monitoring with StatsD/Datadog/Grafana/PagerDuty; tuned parallelism, pools, `max_active_runs`; one of the earliest production adopters | Lyft Engineering |
| **Uber** | mobility, delivery | Piper platform (Airflow-based): **200,000 pipelines**, 1,000+ teams, ≈ 450,000 pipeline runs and ≈ 750,000 task runs per day (2024 talk); recap cites 1,000+ machines. Company data estate: **>100 PB** of raw data (2019 post) | custom fork; migrating towards Airflow 3; GitSync delivery from a monorepo with 100–200 commits/day | Uber Engineering; Astronomer recaps |
| **Shopify** | e-commerce | **10,000+ DAGs**; ≈ **400+ tasks running at any moment**; **150,000+ runs/day** (2022) | Airflow 2.2 on Kubernetes, Celery executor, MySQL 8; DAGs synced from cloud storage by a custom script; per-team namespaces via manifest + DAG policy; **28-day metadata retention**; later a multi-instance architecture | Shopify Engineering; Airflow Summit |
| **Pinterest** | social media | company data: **600 TB new data/day, 500+ PB total** (2022); workflow platform "Spinner" built on Airflow after load/stress tests (DAG count, tasks per DAG, concurrent task instances) | modified Kubernetes executor to submit to the internal cluster; code isolation in a Python monorepo | Pinterest Engineering |
| **Adyen** | payments (on-premises, open-source-only policy) | 600+ DAGs, **10,000+ tasks** run regularly (mostly hourly/daily), 250+ data professionals in 40+ teams (Jan 2024) | 3 schedulers + 3 Celery workers + 3 web servers; HA PostgreSQL with Patroni and **synchronous commits** (≈ 10 % scheduler slowdown accepted; a CPU-starved standby once cut scheduling to a few tasks/min instead of > 1,000); LDAP groups → per-team **edit** rights with read access for all; sensor-priority changed from *downstream* to *upstream* weighting so ETL is not starved by thousands of sensors; pre-merge DAG tests (unique ids, owners, PII, schema) taking 20–30 min | Adyen knowledge hub |
| **Bosch** | industrial | scaled from 1k to **50k DAG runs/hour**; **1.2 M pipeline runs/day**; ~1 s average latency | summary of conference talk | Astronomer *Airflow in Action* |
| **Bloomberg** | financial data | 2,500+ DAGs | four configuration fixes (no code change) reported to halve some runtimes | Astronomer *Airflow in Action* |
| **Descartes** | logistics / ML | 1,000+ DAGs run by three data engineers | config-driven DAG generation, data-quality checks, automated tests | Astronomer *Airflow in Action* |
| **Qualcomm** | semiconductors | millions of chip-design (EDA) tasks per day, Airflow 3 | orchestration across global data centres | Astronomer *Airflow in Action* |
| **Robinhood** | finance | workflows from trading to clearing | upgraded a 1.7 deployment to 1.10; made tasks idempotent; built scheduler health/latency monitoring | Robinhood engineering |
| **Stripe** | payments | pipelines processing **petabytes per day** (summary of a talk) | compliance-aware dev/test tooling | Astronomer *Airflow in Action* |
| **Amex, Panasonic, Laurel** | finance, manufacturing, GenAI | 100+ production DAGs (Amex metadata); battery production workflows; LLM cost reduction of ~$500K/yr (Laurel) | various | Astronomer *Airflow in Action* |

> [!NOTE]
> "Data volume" in these stories is the **company's data estate or processing**, not "bytes passing through Airflow". Airflow orchestrates the jobs; engines and warehouses move the bytes ([Fundamentals](Workflow-Orchestration-Fundamentals)).

## 3. Use-case families
| Family | Typical pipelines | Why Airflow fits |
|---|---|---|
| **Analytics engineering / ELT** | ingest → load warehouse → transform (SQL/dbt) → publish | dependencies, backfills, idempotent partitions |
| **ML / MLOps / GenAI** | feature pipelines, training, evaluation, batch inference, retraining | schedules + assets, retries, resource-aware executors |
| **Financial & regulatory operations** | reconciliation, clearing, reporting | auditability, retries, SLAs, strict ordering |
| **Platform / self-service** | a shared "pipelines-as-a-service" platform for many teams | multi-tenancy, DAG policies, RBAC, CI/CD deploys |
| **Industrial & scientific compute** | EDA, battery manufacturing, simulation campaigns | massive task counts, remote/edge execution (Airflow 3) |
| **Data maintenance** | table compaction, retention, quality checks | simple scheduled jobs with alerts |

## 4. Patterns repeated across the stories — and where the lab speaks to them
| Recurring lesson in the stories | Lab evidence |
|---|---|
| Parsing and DAG-file access limit scale; generating many DAGs at parse time is dangerous | E05: +20 ms/file per 20 ms of top-level work; ≈ 0.9 ms/file lean |
| Metadata grows fast; retain 28 days or similar | [Metadata DB](Metadata-Database-and-State) numericals |
| Scale-out executors (Celery, Kubernetes) are standard at volume | E09: Celery adds no speed on one host — its value is scale-out |
| Tune `parallelism`, pools, `max_active_runs`; protect shared resources | E06: efficiency falls as P rises; [Executors](Executors-and-Concurrency) |
| Observability of the scheduler itself (is it scheduling? delay?) | E10 gap model; [Observability](Observability-and-Debugging) |
| Idempotent tasks make upgrades and backfills routine | E03: 0 duplicates after re-run |
| DAG authors are powerful — add guardrails (policies, namespaces, CI-only prod deploys) | [Security](Connections-Secrets-and-Security) |
| Upgrades are projects, not clicks | version-matrix CI; compat layer; Run-1 lessons |

## 5. Numericals from the stories
**N1 — runs per DAG.** Shopify: 150,000 runs/day over 10,000 DAGs. Uber: 450,000 pipeline runs/day over 200,000 pipelines. Average runs per DAG/pipeline per day?

<details><summary><b>Solution</b></summary>

**Step 1 — Shopify**
- 150,000 runs ÷ 10,000 DAGs = **15 runs per DAG per day**

**Step 2 — Uber**
- 450,000 runs ÷ 200,000 pipelines = **2.25 runs per pipeline per day**

**Conclusion:** most pipelines run roughly daily; platform scale comes from the *number* of pipelines more than from high-frequency individual ones.
</details>

**N2 — Little's law at Shopify (illustrative).** Average 400 tasks running at a time. If the mean task lasts 2 minutes, what task throughput does this imply, per day?

<details><summary><b>Solution</b></summary>

**Step 1 — Little's law, λ = L ÷ W**
- L = 400 tasks, W = 2 min = 120 s

**Step 2 — throughput**
- λ = 400 / 120 = **3.33 tasks/s**

**Step 3 — per day**
- 3.33 × 86,400 ≈ **288,000 tasks/day**

**Step 4 — sensitivity**
- If W = 20 s: λ = 400 / 20 = 20 tasks/s ≈ 1.7 million/day

**Note:** the 2-minute mean is an assumption; the real mean was not reported.
</details>

**N3 — Bosch growth.** From 1,000 to 50,000 DAG runs/hour. Runs per second at each end? What does 1.2 M runs/day imply as an average hourly rate?

<details><summary><b>Solution</b></summary>

**Step 1 — runs per second at each end**
- 1,000 / 3,600 = **0.28 runs/s**
- 50,000 / 3,600 = **13.9 runs/s**

**Step 2 — daily figure as an hourly average**
- 1.2 M / 24 = **50,000 runs/hour**

**Conclusion:** 1.2 M/day corresponds to sustaining the *peak* hourly rate all day.
</details>

**N4 — Uber platform density.** 200,000 pipelines, ≈ 750,000 task runs/day. Mean task runs per pipeline per day?

<details><summary><b>Solution</b></summary>

**Step 1 — ratio**
- 750,000 task runs ÷ 200,000 pipelines = **3.75 task runs per pipeline per day**

**Conclusion:** many pipelines are small and infrequent.
</details>

## Questions and answers

<details><summary><b>[Basic]</b> Is the typical Airflow deployment as large as Shopify's?</summary>

No. In the 2022 survey 62.5 % of users had 11–250 DAGs in their largest instance and 75 % had ≤ 100 tasks per DAG.
</details>
<details><summary><b>[Basic]</b> Does "petabytes per day" mean Airflow moves petabytes?</summary>

No — it describes the company's data processing orchestrated by Airflow; the data move through engines and storage.
</details>
<details><summary><b>[Intermediate]</b> Why did Shopify adopt a metadata retention policy?</summary>

At their scale the metadata database grew quickly and degraded performance; retaining a limited window (28 days) kept it healthy.
</details>
<details><summary><b>[Intermediate]</b> What do Lyft's and Robinhood's observability stories share?</summary>

Scheduler heartbeats are not enough: they added metrics for scheduling delay, queued vs running tasks, slot occupancy and DAG parse time, because "the scheduler is alive but not scheduling" had occurred.
</details>
<details><summary><b>[Advanced]</b> Why might a very large organisation fork Airflow (as Uber's Piper did) and what is the cost?</summary>

Custom needs (scale, multi-tenancy, internal infrastructure) justify forks, but the fork lags mainline releases, making upgrades and community fixes costly — Uber is converting pipelines to run on Airflow 3.
</details>
<details><summary><b>[Advanced]</b> Which lab experiment would you reproduce on production-like hardware first for a platform with 5,000 DAG files?</summary>

E05 (parse benchmark with your real import costs) — it reveals whether parsing, not execution, is the first bottleneck.
</details>

<details><summary><b>[Advanced]</b> Adyen's thousands of sensors starved ETL tasks under the default priority rule. Why, and what was the fix?</summary>

The default `downstream` weighting gives tasks with many dependents (sensors at the root) high priority, so all sensors ran before any ETL — which then delayed the very events the sensors awaited. Switching to `upstream` weighting let each ETL proceed as soon as its own sensor succeeded. (Modern designs would use assets or deferrable sensors — see [Sensors and Deferrable Operators](Sensors-and-Deferrable-Operators).)
</details>
<details><summary><b>[Advanced]</b> What trade-off did Adyen accept with synchronous commits?</summary>

Durability across a database fail-over (no lost task-state updates) in exchange for slower writes (≈ 10 % scheduler slowdown), compensated by adding scheduling capacity.
</details>

## References
- Airflow Survey 2025 — <https://airflow.apache.org/blog/airflow-survey-2025/>
- Airflow Survey 2022 (N = 210) — <https://airflow.apache.org/blog/airflow-survey-2022>
- Astronomer, *State of Apache Airflow 2026* (press release) — <https://astronomer.io/press-releases/astronomer-releases-state-of-apache-airflow-2026-report>
- Astronomer, *State of Airflow 2025* — <https://www.astronomer.io/state-of-airflow/2025/>
- Shopify Engineering, *Lessons learned from running Apache Airflow at scale* — <https://shopify.engineering/lessons-learned-apache-airflow-scale>
- Lyft Engineering, *Running Apache Airflow at Lyft* — <https://eng.lyft.com/running-apache-airflow-at-lyft-6e53bb8fccff>
- Uber, *Airflow in Action* recap (Astronomer) — <https://www.astronomer.io/blog/airflow-in-action-uber-2026/>
- Uber Engineering, *Managing Uber's Data Workflows at Scale* — <https://www.uber.com/blog/managing-data-workflows-at-scale/>
- Pinterest Engineering, *Spinner: Pinterest's Workflow Platform* — <https://medium.com/pinterest-engineering/spinner-pinterests-workflow-platform-c5bbe190ba5>
- Adyen, *Apache Airflow at Adyen* — <https://www.adyen.com/knowledge-hub/apache-airflow-at-adyen>
- Robinhood, *Upgrading & Scaling Airflow at Robinhood* — <https://robinhood.com/newsroom/upgrading-scaling-airflow-at-robinhood/>
- Astronomer *Airflow in Action* series (Bosch, Bloomberg, Descartes, Qualcomm, Stripe, Amex, Panasonic, Laurel) — <https://www.astronomer.io/airflow/in-action/>
