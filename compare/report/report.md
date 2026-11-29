# zero head-to-head scorecard

> Gate smoke · generated 2026-11-29 04:18 UTC · positioning, not ranking. Every axis names its own winner; losses stay visible.

## Executive summary

| Framework | Axes won |
|---|---:|
| zero | 8 of 10 |
| gofr | 1 of 10 |
| fastapi | 0 of 10 |
| axum | 1 of 10 |

zero leads read-heavy throughput with **9,128 req/s** (5.2× GoFr). Remaining losses are listed in [Where we are behind](#where-we-are-behind-and-what-to-fix).


## Honest scorecard (median of runs; raw JSON retained)

| Metric | zero | gofr | fastapi | axum | Best |
|---|---:|---:|---:|---:|---|
| p50 [read-heavy] | 2.72 | 14.42 | 514.60 | 48.95 | zero |
| p95 [read-heavy] | 11.50 | 62.67 | 801.99 | 68.27 | zero |
| p99 [read-heavy] | 19.46 | 97.25 | 867.24 | 72.71 | zero |
| rps [read-heavy] | 9127.72 | 1742.22 | 79.34 | 743.87 | zero |
| errors [read-heavy] | 0.00 | 0.00 | 0.00 | 0.00 | zero |
| p50 [balanced] | 6.98 | 19.04 | 47.95 | 62.99 | zero |
| p95 [balanced] | 109.81 | 81.50 | 1699.64 | 105.42 | gofr |
| p99 [balanced] | 291.30 | 128.27 | 1847.06 | 118.04 | axum |
| rps [balanced] | 1541.68 | 1325.06 | 79.78 | 565.06 | zero |
| errors [balanced] | 0.00 | 0.00 | 0.00 | 0.00 | zero |

Latency in ms, throughput in req/s, errors as a rate. Percentiles use the steady stage only (warmup/spike excluded; the window is derived from each run's own timestamps, so the 10 s smoke gate and 60 s bench are both correct).


> Gate-smoke runs (`round=smoke`) are included for visibility. They are threshold checks with a 10 s steady stage, **not** publishable bench numbers.

## Footprint & breadth tax

| Framework | Idle MiB | Peak MiB | Cold start s | Binary MiB | Deps | Config lines | App LOC |
|---|---:|---:|---:|---:|---:|---:|---:|
| zero | 45.46 | 66.31 | 1.00 | 32.78 | 1 | 22 | 238 |
| gofr | 33.52 | 53.00 | 1.00 | 55.86 | 101 | 14 | 161 |
| fastapi | 36.43 | 63.78 | 1.00 | — | 2 | 20 | 87 |
| axum | 5.07 | 15.96 | 1.00 | 3.30 | 14 | 5 | 151 |

## Run configuration

The only intentional difference is how each stack waits for a free SQLite connection. Everything else is held constant.

| | zero | gofr | fastapi | axum |
|---|---|---|---|---|
| Connections | 4 (`SQLITE_POOL_SIZE`) | 1 (`DB_MAX_OPEN_CONNECTION`) | 1 per request | 1 (`max_connections`) |
| If all busy | waits | queues | opens a new one | queues |

Held constant: WAL journal, `NORMAL` sync, 5 s busy timeout, 1 process (1 uvicorn worker).

- **zero build:** ReleaseFast (see `results/zero/zero.version.json`)
- **Logging:** quiet — zero logs nothing, gofr fatal, fastapi critical, axum off (`COMPARE_QUIET_LOGS=1`; flip to `0` to change)
- **Timeouts:** health gate 120 s; k6 10 s warmup + 10 s steady + 10 s spike; pass = under 1% failed requests and p95 under 2 s

> Check the **errors** row before believing a latency or RPS win. A pool that fails instead of waiting makes the survivors look fast.


## Design internals (framework-level evidence)

This CRUD scorecard is dominated by SQLite and JSON encoding. The framework's own hot-path micro-benchmarks — allocations per dispatch, route-match allocations and match time — are in the soak report's **Framework probes** section (`soak/report/index.html#probes`). They measure the framework, not the application.


## Where we are behind (and what to fix)

- **p95 [balanced]**: best `gofr` (81.50), zero 109.81. See `contract.md` workload notes; investigate before widening the claim.
- **p99 [balanced]**: best `axum` (118.04), zero 291.30. See `contract.md` workload notes; investigate before widening the claim.

## Reproduce

```bash
bash compare/run.sh bench
python3 compare/report.py
```

Full methodology and pinned versions: `compare/contract.md`, `results/<fw>/<fw>.version.json`, `results/<fw>-<mix>-<round>.raw.json`.

Operational evidence (leak gates, chaos recovery): the zero-soak report.
