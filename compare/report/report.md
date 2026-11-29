# zero head-to-head scorecard

> Gate smoke · generated 2026-11-29 06:31 UTC · positioning, not ranking. Every axis names its own winner; losses stay visible.

## Executive summary

| Framework | Axes won |
|---|---:|
| zero | 10 of 10 |
| gofr | 0 of 10 |
| fastapi | 0 of 10 |
| axum | 0 of 10 |

zero leads read-heavy throughput with **6,107 req/s** (3.7× GoFr). Remaining losses are listed in [Where we are behind](#where-we-are-behind-and-what-to-fix).


## Honest scorecard (median of runs; raw JSON retained)

| Metric | zero | gofr | fastapi | axum | Best |
|---|---:|---:|---:|---:|---|
| p50 [read-heavy] | 4.08 | 14.92 | 512.35 | 49.85 | zero |
| p95 [read-heavy] | 17.60 | 66.96 | 796.00 | 70.35 | zero |
| p99 [read-heavy] | 29.21 | 108.91 | 836.48 | 75.34 | zero |
| rps [read-heavy] | 6106.54 | 1657.59 | 78.19 | 728.49 | zero |
| errors [read-heavy] | 0.00 | 0.00 | 0.00 | 0.00 | zero |
| p50 [balanced] | 7.40 | 18.33 | 62.49 | 63.56 | zero |
| p95 [balanced] | 28.79 | 82.46 | 1728.70 | 109.79 | zero |
| p99 [balanced] | 52.82 | 132.76 | 1879.04 | 126.46 | zero |
| rps [balanced] | 3438.92 | 1347.37 | 73.87 | 564.59 | zero |
| errors [balanced] | 0.00 | 0.00 | 0.00 | 0.00 | zero |

Latency in ms, throughput in req/s, errors as a rate. Percentiles use the steady stage only (warmup/spike excluded; the window is derived from each run's own timestamps, so the 10 s smoke gate and 60 s bench are both correct).


> Gate-smoke runs (`round=smoke`) are included for visibility. They are threshold checks with a 10 s steady stage, **not** publishable bench numbers.

## Footprint & breadth tax

| Framework | Idle MiB | Peak MiB | Cold start s | Binary MiB | Deps | Config lines | App LOC |
|---|---:|---:|---:|---:|---:|---:|---:|
| zero | 43.99 | 60.66 | 1.00 | 32.78 | 1 | 23 | 238 |
| gofr | 33.78 | 52.02 | 1.00 | 55.86 | 101 | 14 | 161 |
| fastapi | 36.20 | 64.08 | 1.00 | — | 2 | 20 | 87 |
| axum | 5.11 | 14.28 | 1.00 | 3.30 | 14 | 5 | 151 |

## Run configuration

The only intentional difference is how each stack waits for a free SQLite connection. Everything else is held constant.

| | zero | gofr | fastapi | axum |
|---|---|---|---|---|
| Connections | 1 (`SQLITE_POOL_SIZE`) | 1 (`DB_MAX_OPEN_CONNECTION`) | 1 per request | 1 (`max_connections`) |
| If all busy | waits | queues | opens a new one | queues |

Held constant: WAL journal, `NORMAL` sync, 5 s busy timeout, 1 process (1 uvicorn worker).

- **zero build:** ReleaseFast (see `results/zero/zero.version.json`)
- **Logging:** quiet — zero logs nothing, gofr fatal, fastapi critical, axum off (`COMPARE_QUIET_LOGS=1`; flip to `0` to change)
- **Timeouts:** health gate 120 s; k6 10 s warmup + 10 s steady + 10 s spike; pass = under 1% failed requests and p95 under 2 s

> Check the **errors** row before believing a latency or RPS win. A pool that fails instead of waiting makes the survivors look fast.


## Design internals (framework-level evidence)

This CRUD scorecard is dominated by SQLite and JSON encoding. The framework's own hot-path micro-benchmarks — allocations per dispatch, route-match allocations and match time — are in the soak report's **Framework probes** section (`soak/report/index.html#probes`). They measure the framework, not the application.


## Where we are behind (and what to fix)

- No axis lost in this run — check methodology before believing it.

## Reproduce

```bash
bash compare/run.sh bench
python3 compare/report.py
```

Full methodology and pinned versions: `compare/contract.md`, `results/<fw>/<fw>.version.json`, `results/<fw>-<mix>-<round>.raw.json`.

Operational evidence (leak gates, chaos recovery): the zero-soak report.
