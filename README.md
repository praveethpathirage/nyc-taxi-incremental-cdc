# NIBM Data Engineering — Lab 03 starter (classroom revision)

Lecture 04: incremental ingestion and change capture. Follow the separate LMS PDF.
Previous Lab 02 dbt models are supplied complete. Use a fresh `nyc_taxi_lab03` database.

All data are bundled synthetic CSV fixtures in `data/samples/` (three months, a zone lookup,
and corrected January). No TLC download or archive backfill is needed. `setup` copies
missing files into the ignored `data/raw/` cache and loads reference zones. `stage-correction`
replaces only the working January file. `restore-samples` restores working files but does
not change the database; use a fresh dedicated database for a complete replay.

From the root, copy `.env.example` to `.env`, configure credentials, create the database,
run `uv sync --project etl`, `uv sync --project dbt`, then:

```
uv run --project etl python etl/cli.py setup
```

Implement four TODOs using the PDF: decision policy, atomic write, bounded range loop,
CDC applier. Run `uv run --project etl python -m unittest discover -s tests -p "test_*.py"`.
The untouched starter deliberately fails four policy tests and the new pipeline TODOs.
The final expected sample totals after correction are 6 trips and 103.00 in fares.

Clear inherited DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD before dbt; run
`dbt debug` with the root `.env` and verify the connection fields before `dbt build`.
For CDC, run `sql/cdc_demo/setup.sql`, then `reset.sql` before seeding. Customer IDs
are immutable. The demo assumes sequential source transactions and one consumer.

Track bundled synthetic fixtures and code; never commit the working cache, credentials,
virtual environments, or LMS materials. Dependency installation may require internet;
the lab data path does not. The separate optional integration script needs a fresh
`nyc_taxi_lab03_test` database. No real TLC data or full historical archive is required.
## Lab 03 Implementation Outcomes

- **Unit Tests:** All 9 unit tests in `tests/` (`test_policy.py` and `test_samples.py`) passed after implementing `choose_action` in `etl/policy.py`.
- **Incremental Loading & Idempotency:** Implemented atomic monthly replacement (`apply_month`) and bounded range loading (`run_range`) in `etl/pipeline.py`. Initial 3-month load (`2024-01` to `2024-03`) ingested 7 accepted rows with a total fare of `130.00`, and repeated runs confirmed idempotent `SKIP` behavior.
- **Failure Recovery & Correction:** Staged the corrected `2024-01` fixture and simulated failure after `DELETE` (`--force --fail-after-delete`). Verified transactional rollback preserved all 7 original rows (`130.00`) while logging the failure in `meta.ingestion_failures`. Normal retry replaced January, yielding 6 accepted rows and `103.00` total fare, followed by `SKIP` on rerun.
- **dbt Reconciliation:** Verified `dbt debug` against `nyc_taxi_lab03` and ran `dbt build`. All dbt tests passed, and `raw.yellow_taxi_trips`, `analytics_core.fct_trips`, and `analytics_marts.daily_taxi_report` reconciled at 6 trips and `103.00` total fare (unknown March pickup zone mapped to `Unknown`).
- **Trigger-Based CDC:** Implemented atomic CDC event application and checkpointing in `sql/cdc_demo/apply.sql`. Verified initial apply (`checkpoint = 3`), simulated rollback safety, replay idempotency (`checkpoint = 6`), and zero-row `EXCEPT` reconciliation between `source_customers` and `target_customers`.