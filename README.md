# common

Shared code and shared operations for the deal pipeline's repos (amazonnew,
dealnews1, dealmoon1, affiliate, autopub, reviewgate, aistage):

- **`common_utils/`**, the shared Python library: run metering and
  telemetry, logging context, proxy configs and the Playwright stealth
  runner, Playwright failure capture, Discord embeds, `.env` checks, proxy
  and API balance checks, OpenAI embeddings, and the one write path into
  Dealvant's Postgres (`common_utils.dealvant`).
- **`orchestration/`**: `run_pipeline.py` and `pipeline.yaml`, the hourly
  VPS1 cron entry that runs every scheduled job in every repo, one after
  another.
- **The shared scraper base image** (`Dockerfile.scraper-base`), published
  to `ghcr.io/samtaneja8/scraper-base`.
- **Observability** (`observability/`): Grafana Alloy config, Grafana
  dashboards and alerts, and the telemetry tables' SQL.
- **Shared credentials:** `common/.env` holds the proxy and AI-provider keys
  that the other repos load before their own `.env`; `common/.env.host`
  holds the host-side settings for the orchestrator.

**Every module, the orchestrator's step fields, and the run-time env vars:
[docs/MODULES.md](docs/MODULES.md).** Scripts: [SCRIPTS.md](SCRIPTS.md).

## Dealvant publishing

The one write path into Dealvant's Postgres, used by amazonnew, reviewgate
and autopub:

- `common_utils/dealvant/store.py`: upserts for products, offers, articles
  and roundups; `require_schema()` checks `schema_meta.schema_version`.
- `common_utils/dealvant/products.py`: Amazon page scan to product record, US
  price parsing, the shared foreign-price rule.
- `common_utils/dealvant/roundups.py`: roundup prompt, safe link assembly,
  pick labels and JSON-LD.
- `common_utils/dealvant/checks.py`: SEO/grammar/spelling checks (needs
  `pyspellchecker` in the consumer).
- `common_utils/dealvant/requests.py`: the roundup request queue
  (`reviewgate_roundup_requests` in dealstage MySQL) between reviewgate and
  autopub's worker; `testing.py` has an in-memory stand-in for tests.
- `common_utils/dealvant/ROUNDUPS.md`: how roundup articles are made.

Tests: `DEALVANT_TEST_PG_URI=postgresql://... pytest tests` (database tests
are skipped without it; they need a throwaway database with
`dealvant/db/schema.sql` applied).

## Shared Scraper Base Image

`common` owns the shared scraper base image. The image includes Python 3.11,
Playwright Chromium, shared scraper libraries, and the `run_job_common.sh` /
`metering_cli.py` helpers. It does **not** contain `common_utils`: each image
built on it (amazonnew, dealnews1, dealmoon1) copies `common_utils` in as one
of its own last layers, so a `common_utils` change neither rebuilds the base
nor invalidates the dependency installs layered on top of it.

Which repos a `common` change actually needs rebuilt is worked out by
`scripts/common_consumers.py` (used by deal-pipeline's `deploy.sh common`):
it maps the changed files to `common_utils` modules and finds the repos that
import them.

### Local Build

Build a local copy of the shared scraper base image with:

```bash
./scripts/build_scraper_base.sh
```

That now creates:

- a versioned tag like `local/scraper-base:py311-playwright-20260619-174500`
- a floating compatibility alias `local/scraper-base:py311-playwright`

If you want a custom version suffix:

```bash
./scripts/build_scraper_base.sh --version 20260619-174500
```

If a scraper repo wants to pin a specific tested base image version, set:

```env
SCRAPER_BASE_IMAGE=local/scraper-base:py311-playwright-20260619-174500
```

in that repo's `.env`.

### GitHub Container Registry

Pushing a semantic version tag from this repo publishes the shared base image to
GitHub Container Registry:

```bash
git tag v1.1.0
git push origin v1.1.0
```

The workflow publishes:

- `ghcr.io/<github-owner-lowercase>/scraper-base:1.1.0`
- `ghcr.io/<github-owner-lowercase>/scraper-base:1.1`
- `ghcr.io/<github-owner-lowercase>/scraper-base:1`

For this account, consumers should pin the exact version:

```env
SCRAPER_BASE_IMAGE=ghcr.io/samtaneja8/scraper-base:1.1.0
```

The workflow lowercases the GitHub owner before building the image name because
Docker image references must be lowercase.

### Automatic Cleanup

After each versioned build, the build script automatically runs:

- [scripts/cleanup_scraper_base_images.sh](scripts/cleanup_scraper_base_images.sh)

The cleanup logic preserves:

- any `local/scraper-base:*` image currently used by a Docker container
- any `SCRAPER_BASE_IMAGE=` tag referenced by a sibling repo `.env`
- the freshly built versioned tag
- the floating alias tag

To preview cleanup without deleting anything:

```bash
./scripts/build_scraper_base.sh --cleanup-dry-run
```

## Notes

- Put real proxy credentials in `common/.env` (the repo root, not `common_utils/`) on the machine that runs the jobs.
- `PROXY` should remain in each application repo's own `.env`
- `LOG_SAVE_DAYS` can live in an app repo `.env`; if missing there, wrappers use `common/.env`
- provider credentials like `EVOMI_*` and `FLOPPYDATA_*` are intended to live here
- set `SHARED_PROXY_ENV_FILE` to read an extra proxy env file first; `common/.env` is still read after it for anything it didn't set

## VPS Observability and Cron

`common` also owns the shared VPS observability setup that replaces the old
`vpsmonitor` logging and host-monitoring role:

- [observability/alloy/config.alloy](observability/alloy/config.alloy) tails app-owned log files, Docker JSON logs, host metrics, Docker container metrics, and Alloy self metrics into Grafana Cloud.
- [scripts/run_cron_job.sh](scripts/run_cron_job.sh) is the simple shared cron wrapper for running one repo-owned job now.
- [scripts/setup_grafana_alloy.sh](scripts/setup_grafana_alloy.sh) installs the Grafana-provided Alloy plumbing on VPS1/VPS2 using values from `common/.env`.
- [docs/grafana-cloud-logging.md](docs/grafana-cloud-logging.md) documents the VPS install and cron examples.

The shared cron wrapper itself does not build images, clean Docker images,
mutate MySQL, or replay missed jobs. Those operations stay repo-owned or
manual, depending on the app script cron invokes.
