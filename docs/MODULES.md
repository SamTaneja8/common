# common: module and orchestrator reference

> What each part of `common` does, who uses it, and what it writes. Commands
> are in [../SCRIPTS.md](../SCRIPTS.md) and [../scripts/README.md](../scripts/README.md);
> the whole pipeline is in the deal-pipeline runbook (`deal-pipeline/ARCHITECTURE.md`).

`common` has four parts:

| Part | Path | Runs where |
|---|---|---|
| Shared Python library | `common_utils/` | Copied into each consumer's image (amazonnew, dealnews1, dealmoon1, affiliate, autopub) or installed editable from `../common` (reviewgate, autopub outside Docker) |
| Cron orchestrator | `orchestration/run_pipeline.py` + `pipeline.yaml` | VPS1 host, in `common/.venv` |
| Scraper base image | `Dockerfile.scraper-base`, `.github/workflows/` | Built here, published to `ghcr.io/samtaneja8/scraper-base` |
| Observability | `observability/` | Grafana Alloy on both hosts, Grafana Cloud dashboards and alerts, the telemetry tables' SQL |

## 1. The orchestrator

One crontab line on VPS1 runs it every hour:

```
0 * * * * python3 ~/common/orchestration/run_pipeline.py >> ~/common/logs/orchestrator.log 2>&1
```

```mermaid
flowchart TD
    A[cron, every hour at :00] --> B[run_pipeline.py: re-exec in common/.venv]
    B --> C[load common/.env, then common/.env.host]
    C --> D{steps whose schedule matches now}
    D -->|none| Z[log and exit, no pipeline_run row]
    D --> E[insert telemetry_db.pipeline_run]
    E --> F[for each due step, in file order]
    F --> G[wait_for_capacity: load per CPU under 1.5, at most 5 min]
    G --> H[scripts/run_script.sh repo/path args<br/>repeat times, batch_env=batch_size]
    H -->|timeout_minutes passed| K[kill it and its job containers]
    H --> I{exit code}
    I -->|fail, on_failure: halt| J[stop the run]
    I -->|ok, or on_failure: continue| F
    F --> L[finish pipeline_run: status, error summary]
```

A step in `pipeline.yaml`:

| Field | Default | Meaning |
|---|---|---|
| `name` | required | Step id, shown in `pipeline_run.current_step_name` and the logs |
| `script` | required | `<repo>/<scripts-or-jobs>/<file>.sh`, relative to the folder holding `common` (`/home/botuser`) |
| `args` | `[]` | Passed to the script |
| `schedule` | always due | 5-field cron, checked against the local time at :00. Only the hour fields matter, because cron starts the orchestrator on the hour. `"0 0 31 2 *"` (31 February) is how a step is paused |
| `timeout_minutes` | 90 | The step is killed after this, with its Docker job containers |
| `on_failure` | `continue` | `halt` stops the rest of the run |
| `repeat` | 1 | Runs the step this many times in a row, each with its own `job_run_metering` row |
| `batch_env`, `batch_size` | none | Sets the env var `batch_env` to `batch_size` for each run, e.g. `SELECT_LIMIT: 25` with `repeat: 2` for dealnews1-redirects |

Every step runs through `scripts/run_script.sh`, the same as running it by
hand, so locking, per-run logs and job telemetry are the same both ways.
The orchestrator sets `PIPELINE_RUN_ID` and a fresh `JOB_RUN_ID` for each
run of a step, and links that `job_run_metering` row to the run.
`--trigger-source` (default `cron`) is recorded on `pipeline_run`. Other options: `--pipeline-file` for a
second schedule file.

Host dependencies are in `requirements-host.txt`, installed into
`common/.venv` by `scripts/setup_host_python.sh`. Without that venv, or
without `common/.env.host`, the steps still run but the `pipeline_run`
writes fail. The cause is that Ubuntu 24.04's packaged MySQL connector
can't connect on Python 3.12.

## 2. `common_utils` modules

### Run telemetry and logging

| Module | What it gives | Writes |
|---|---|---|
| `metering` | `JobMeter` (`start`, `update_progress`, `finish`) for one job run; `ensure_metering_table`; `collect_system_metrics`; `shell_mark_failure` / `shell_mark_success` for shell wrappers | `telemetry_db.job_run_metering` |
| `metering_cli` | The CLI `scripts/run_job_common.sh` calls to open and close a metering row around a container run (also `bin/metering_cli.py`, copied into the base image) | same |
| `telemetry_events` | `record_proxy_attempt(ProxyAttemptEvent)`, `record_journey_event(JourneyEvent)`, `ProxyAttemptTimer`; settings from `TELEMETRY_MYSQL_*`, else `MYSQL_*` | `proxy_attempt_events`, `pipeline_journey_events` |
| `proxy_telemetry` | In-process, thread-safe proxy counters: `record_proxy_attempt/success/failure`, `snapshot_proxy_metrics`, `merge_proxy_metrics` (to fold a child process's counts into the parent), `used_proxy_names`, remaining-data hints from `<PROVIDER>_REMAINING_*` env vars | nothing (goes into run reports) |
| `deal_correlation` (table: `observability/sql/deal_correlation.sql`) | `record_deal_match`, `record_deal_publish`: ties a source deal to the Amazon product it matched and to its publish, for the deal funnel dashboards. Never raises | `telemetry_db.deal_correlation` |
| `journey` | `build_deal_journey_id(source_name, source_id)`: a stable `dj_<32 hex>` id (UUID5) for one deal across repos; `extract_deal_journey_id`, `normalize_deal_journey_id` | nothing |
| `log_context` | `LOG_FORMAT`, `resolve_log_dir(log_home, project_name, default_dir)`, and `bind_log_context(**fields)` / `push_log_context` + `ContextFilter` to add fields such as `run_uuid` to every log line | nothing |
| `discord_alerts` | Discord embeds: `build_deal_progress_embed` (stage, status, run ids, links to the run's Grafana logs), `build_playwright_exception_embed`, `grafana_logs_url`, `grafana_run_url` | nothing (callers post) |
| `playwright_exceptions` | `PlaywrightExceptionPipeline`: saves a failed page's screenshot and HTML, records it, alerts once; `resolve_scheduled_slot` | `playwright_exception_events`, files under the caller's `logs/playwright_exceptions/` |

### Proxies and browser stealth

| Module | What it gives |
|---|---|
| `proxy_settings` | Loads proxy credentials from `common/.env` (or `SHARED_PROXY_ENV_FILE`); `build_proxy_configs()` returns one config per provider in the app's `PROXY` order (Evomi, Bright Data, Decodo, FloppyData, `DIRECT`), each `{"name", "playwright": {server, username, password}}` (`DIRECT` gives `{"name": "no-proxy", "playwright": None}`) |
| `stealth.proxy_runner` (`stealth.StealthProxyRunner`) | `fetch(url, selector, scroll, …)`: opens a page with each provider in turn (2 attempts each), detects bot challenges, closes browsers within 15 s, and returns a `StealthFetchResult` (HTML, final URL, provider). Raises `ProxyFailure`, `BotBlockedError` or `NavigationFailure` (`stealth.exceptions`) when all fail |
| `stealth.context_builder` | `ContextBuilder` + `BrowserProfile` (user agent, viewport, locale, time zone): launch arguments, a hardened init script and `playwright_stealth`. `bundled_chromium_major_version()` reads `/etc/chromium_version` (written when the base image is built) so the claimed Chrome version matches the real one |
| `stealth.resource_blocking` | `ResourceBlockPolicy`: which resource types and file extensions to abort (default images, media, fonts) |
| `stealth.navigation` | `scroll_and_wait`, `warm_session` (async and sync forms) |
| `stealth.bot_detection` | `detect_bot_challenge(title, body, html)`: CAPTCHA and "access denied" markers |

### Checks

| Module | Run by | Does |
|---|---|---|
| `env_check` | each repo's `scripts/check_env_config.sh` | Checks a `.env` against that repo's `scripts/env_schema.yaml`: required keys, placeholders left in, shared proxy credentials present |
| `proxy_balance_check` | `scripts/check_proxy_balances.sh` (step `proxy-balance-check`, daily 06:00) | Evomi and FloppyData authorization and remaining balance; log only |
| `api_balance_check` (table: `observability/sql/api_balance_check.sql`) | `scripts/check_api_balances.sh` (step `api-balance-check`, daily 06:00) | OpenAI, HuggingFace, DeepSeek and Gemini authorization and balance, written to `telemetry_db.api_balance_check` |

### Embeddings

`embeddings.embed_text(text, api_key, model, dimensions)` calls OpenAI's
embeddings API (`text-embedding-3-small`, 512 dimensions by default; 30 s
timeout) and raises on failure, so callers decide whether to retry or skip.
`vector_literal(values)` formats the result for a pgvector column. Used at
publish time by reviewgate and amazonnew, and by autopub's backfill.

### Dealvant publishing (`common_utils.dealvant`)

The one write path into Dealvant's Postgres. The modules are listed in the
[README](../README.md#dealvant-publishing) and roundups are explained in
[ROUNDUPS.md](../common_utils/dealvant/ROUNDUPS.md). The two affiliate
modules:

- `promotion_queue`: the `affiliate_db` queue the affiliate repo fills and
  reviewgate's `/affiliate` page works from: `status_counts`,
  `list_promotions`, `changed_since_publish`, `get_promotion`,
  `save_draft`, `reject`, `request_rewrite`, `live_deals_elsewhere` (the
  store's live deals from other sources), and `publish` (marks it
  `PUBLISHED`, after `promotions.publish_promotion`). `NETWORKS` lists the
  networks it accepts.
- `promotions`: `publish_promotion(conn, PromotionDraft)` turns a store-wide
  deal or coupon into a Dealvant offer. Offer ids come from
  `offer_id_for(network, promotion_id)`, so a re-publish updates the same
  offer. It reuses the store's existing merchant, or creates one
  (`merchant_id_for(slug)`).

## 3. Scripts not covered elsewhere

| Script | Does |
|---|---|
| `scripts/load_env.sh` | Sourced by other scripts: `load_env_file FILE` exports a Docker Compose-style `.env` without running it as shell, because values can hold characters a shell can't parse. The same file exists in aistage, amazon and dealvant |
| `scripts/setup_host_python.sh` | Creates or updates `common/.venv` from `requirements-host.txt`, for the orchestrator and balance checks. Safe to re-run; needs `python3-venv` |
| `scripts/backup_dir_to_backblaze.sh --dir DIR --name NAME [--mutable FILE]... [--check]` | Copies a folder's top-level files to B2 under `<BACKBLAZE_B2_ROOT_PATH>/<NAME>` without overwriting or deleting, for stores of files that never change (dealvant design releases). `--mutable` files are replaced. B2 settings from `RELEASE_BACKUP_ENV`, else `common/.env.host`, else `setup_mysql/.env` |

## 4. Environment variables read at run time

These are set by the orchestrator, `run_job_common.sh` or Docker, not in
`.env`:

| Variable | Set by | Used for |
|---|---|---|
| `PIPELINE_RUN_ID` | orchestrator | Links job rows, logs and Discord messages to one `pipeline_run` |
| `JOB_RUN_ID` | orchestrator (one per `repeat`), else `run_job_common.sh` generates one | The `job_run_metering` row of this run |
| `JOB_TRIGGER_SOURCE` | `run_job_common.sh` (default `shell`) | Recorded on the metering row. The orchestrator's `--trigger-source` goes on `pipeline_run` only |
| `JOB_ARGUMENTS_JSON` | `run_job_common.sh` | The wrapper's arguments, copied into the run's parameters |
| `RUN_SCHEDULED_AT_UTC`, `RUN_SCHEDULED_SLOT_UTC` | nothing in `common` sets them today; the repos' job scripts pass them into the container if present | The slot a run belongs to, in run reports |
| `RUN_LOG_FILE` | the app's logging setup | Lets child processes write to the parent's log file |
| `RUN_PIPELINE_IN_VENV` | `run_pipeline.py` | Marks that it already re-executed in `.venv` |
| `HOSTNAME`, `APP_ENV` / `ENVIRONMENT` | Docker / host | Labels on telemetry rows and Grafana links |
| `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASS`, `MYSQL_DATA` | the app's `.env` | Fallback for `TELEMETRY_MYSQL_*` |

## 5. Tests

```bash
pip install -e . && pytest tests
DEALVANT_TEST_PG_URI=postgresql://... pytest tests   # also the Dealvant database tests
```
