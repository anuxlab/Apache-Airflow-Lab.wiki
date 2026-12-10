# References

Primary documentation is cited for statements about Airflow behaviour; page paths may move between Airflow versions (the `stable` alias tracks the latest release). Quantities labelled *measured* come from this lab's result archives.

## A. Apache Airflow
1. Apache Airflow documentation (stable) — <https://airflow.apache.org/docs/apache-airflow/stable/>
2. *Architecture Overview* (components, Execution API, DAG processor) — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html>
3. *Executors* — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/executor/index.html>
4. *Best Practices* (top-level code, idempotency, testing) — <https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html>
5. *Dynamic Task Mapping* — <https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/dynamic-task-mapping.html>
6. *Asset-Aware Scheduling* — <https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html>
7. *DAG Runs* — <https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html>
8. *Installation from PyPI* (constraints files) — <https://airflow.apache.org/docs/apache-airflow/stable/installation/installing-from-pypi.html>
9. *Configuration Reference* — <https://airflow.apache.org/docs/apache-airflow/stable/configurations-ref.html>

## B. CI and tooling
10. GitHub Actions — matrix strategies — <https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs>
11. GitHub-hosted runners — <https://docs.github.com/en/actions/using-github-hosted-runners/using-github-hosted-runners/about-github-hosted-runners>
12. Workflow syntax — <https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions>
13. Workflow commands (log groups) — <https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions>
14. `actions/upload-artifact` — <https://github.com/actions/upload-artifact>
15. GitHub CLI manual — <https://cli.github.com/manual/>
16. Celery documentation — <https://docs.celeryq.dev/>

## C. Performance and data-systems theory
17. Amdahl's law — <https://en.wikipedia.org/wiki/Amdahl%27s_law>
18. Little's law — <https://en.wikipedia.org/wiki/Little%27s_law>
19. Idempotence — <https://en.wikipedia.org/wiki/Idempotence>
20. M. Kleppmann, *Designing Data-Intensive Applications* — <https://dataintensive.net/>
21. J. Reis and M. Housley, *Fundamentals of Data Engineering* (O'Reilly) — search the publisher catalogue for the title.

## D. This project
22. Repository — <https://github.com/anuxlab/Apache-Airflow-Lab>
23. Committed results — `docs/results/<workflow>/` (`SUMMARY.md`, `results.csv`, `raw/*.json`)
24. Workflow runs: 48412285979 · 48412311679 · 48412334746 · 48412362404 · 48412386317 · 48412409520 · 48413900457 · 48412456261 · 48412481527 · 48412502818 (`https://github.com/anuxlab/Apache-Airflow-Lab/actions/runs/<id>`)

> [!NOTE]
> Apache Airflow® is a trademark of the Apache Software Foundation. This project is independent and not endorsed by the ASF.
