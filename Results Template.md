# Results Template
Copy numbers from workflow 99 (`docs/results/LATEST.md`). Date: ____ Airflow: ____ Python: ____ Repo run URL: ____

| Exp | Finding (1 sentence) | Key numbers | Confidence (repeat count) | Caveat |
|---|---|---|---|---|
| E05 | Top-level I/O adds ~__ s at 500 DAGs | lean __ s vs io __ s | | runner noise |
| E06 | Postgres efficiency at P=4 / 16 / 32 | __ / __ / __ % | | 2 vCPU |
| E07 | 2.x vs 3.x catchup run counts | __ vs __ | | |
| E09 | Best topology for 4 slots | __ | | single VM |
| E10 | Latency drop idle 5→0.1 s | __ → __ s/hop | | |

## Interpretation notes
- What surprised me:
- What I would change in production:
- Next experiment:
