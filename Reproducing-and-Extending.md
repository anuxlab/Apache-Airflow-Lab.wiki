# Reproducing and Extending

## 1. Reproduce the published results
1. Fork the repository `anuxlab/Apache-Airflow-Lab`; enable Actions and (optionally) allow workflow write permissions for result commits.
2. Run workflows in order `00 → 01 → 02 → 03 → 04 → 05 → 06 → 07 → 08 → 09 → 99` with default inputs.
3. Compare your `docs/results/<workflow>/SUMMARY.md` with the committed ones; expect similar *shapes*, different absolute values (runner variance).
4. Download the `final_results` artifact from workflow 99 for the consolidated archive.

```bash
gh workflow run 04-parse-benchmark.yml -f airflow_version=3.4.0 -f dag_counts='[10,100,500]'
gh workflow run 05-executor-parallelism.yml -f airflow_version=3.4.0 -f tasks=64 -f sleep_seconds=5
gh run list --workflow 05-executor-parallelism.yml
gh run download <run-id> -D out --pattern 'results-*'
```

> [!NOTE]
> Private repositories on the free plan have a monthly minutes quota; reduce matrix inputs (e.g. `dag_counts='[10,100]'`).

## 2. Run locally
```bash
./scripts/local_quickstart.sh 3.4.0 3.11
export PYTHONPATH=$PWD AIRFLOW__CORE__DAGS_FOLDER=$PWD/dags AIRFLOW__CORE__DAG_DISCOVERY_SAFE_MODE=False
python -m harness.diagnose
pytest tests -v
python -m harness.bench_parse --dags 100 --tasks 50 --style lean
```

## 3. Add a new experiment (checklist)
1. **Hypothesis first** — write it in the wiki *Experiment Design* table.
2. **DAG** — add `dags/eNN_<name>.py`; assign the DAG object (`dag_x = x()`); keep imports cheap; include a short docstring.
3. **Scenario** — either use `harness.run_dag_test` (in-process) or add a scenario function to `harness/bench_executor.py` returning `(ok, metrics)`.
4. **Oracle** — decide what makes the cell `ok` (assert reasons, not just "something failed").
5. **Workflow** — copy a neighbour in `.github/workflows/`; set matrix, `time_cmd`/scenario step, debug dump, draft report, artifact upload, and the `publish` job with `commit_results`.
6. **Metrics** — use `airlab.bench.write_result(experiment, case, status, metrics, params)`.
7. **Publisher** — if useful, add an observation rule in `harness/publish_results.py`.
8. **Document** — add a results chapter with claim, verdict, table, figure, limits, questions, references.

## 4. Result files and schema
`results/<experiment>__<case>.json` → `status` (`ok|fail|timeout|error`), `metrics`, `params`, `env`, `timestamp`. Artifacts include `diagnostics.txt` and `logs/**`. Committed: `docs/results/<workflow>/{SUMMARY.md,results.csv,raw/*.json}`.

## 5. Troubleshooting
See [Observability and Debugging](Observability-and-Debugging) and [Threats to Validity and Lessons](Threats-to-Validity-and-Lessons).

## 6. Publishing this wiki
```bash
git clone https://github.com/anuxlab/Apache-Airflow-Lab.wiki.git
cp -r <this-wiki-folder>/* Apache-Airflow-Lab.wiki/     # includes images/
cd Apache-Airflow-Lab.wiki && git add . && git commit -m "Update wiki" && git push
```
(The wiki repository exists after the first page is created in the GitHub UI.)

<details><summary><b>Q1.</b> Why must an expected-failure experiment define its oracle explicitly?</summary>

Without a reason-specific oracle any crash passes. State the exit code and a side effect (e.g. empty warehouse).
</details>

## Questions and answers

<details><summary><b>[Basic]</b> What is the first workflow to run after forking?</summary>

`00-env-smoke`, to confirm installation, constraints and diagnostics.
</details>
<details><summary><b>[Intermediate]</b> How do you add a new matrix axis safely?</summary>

Expose it as a JSON `workflow_dispatch` input, use `fromJSON` in the matrix, give artifacts unique names including the axis, and keep `fail-fast: false`.
</details>

## References
- GitHub CLI — <https://cli.github.com/manual/gh_workflow_run>
- GitHub Actions — <https://docs.github.com/en/actions>
