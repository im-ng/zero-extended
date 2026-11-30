# zero head-to-head scorecard

> Gate smoke · generated 2026-11-30 08:57 UTC · positioning, not ranking. Every axis names its own winner; losses stay visible.

## Executive summary

| Framework | Axes won |
|---|---:|
| zero | 10 of 10 |
| gofr | 0 of 10 |
| fastapi | 0 of 10 |
| axum | 0 of 10 |

zero leads read-heavy throughput with **5,504 req/s** (3.3× GoFr). Remaining losses are listed in [Where we are behind](#where-we-are-behind-and-what-to-fix).


## Honest scorecard (median of runs; raw JSON retained)

| Metric | zero | gofr | fastapi | axum | Best |
|---|---:|---:|---:|---:|---|
| p50 [read-heavy] | 4.37 | 14.94 | 538.78 | 48.21 | zero |
| p95 [read-heavy] | 19.25 | 64.89 | 809.53 | 66.98 | zero |
| p99 [read-heavy] | 37.49 | 103.71 | 858.40 | 73.25 | zero |
| rps [read-heavy] | 5504.12 | 1676.33 | 77.46 | 756.51 | zero |
| errors [read-heavy] | 0.00 | 0.00 | 0.00 | 0.00 | zero |
| p50 [balanced] | 7.36 | 19.63 | 102.05 | 58.83 | zero |
| p95 [balanced] | 32.40 | 91.27 | 2185.11 | 95.67 | zero |
| p99 [balanced] | 61.67 | 201.08 | 5048.66 | 109.85 | zero |
| rps [balanced] | 3318.03 | 968.66 | 54.20 | 607.30 | zero |
| errors [balanced] | 0.00 | 0.00 | 0.03 | 0.00 | zero |

Latency in ms, throughput in req/s, errors as a rate. Percentiles use the steady stage only (warmup/spike excluded; the window is derived from each run's own timestamps, so the 10 s smoke gate and 60 s bench are both correct).


> Gate-smoke runs (`round=smoke`) are included for visibility. They are threshold checks with a 10 s steady stage, **not** publishable bench numbers.

## Footprint & breadth tax

| Framework | Idle MiB | Peak MiB | Cold start s | Binary MiB | Deps | Config lines | App LOC |
|---|---:|---:|---:|---:|---:|---:|---:|
| zero | 43.96 | 60.62 | 0.00 | 32.78 | 1 | 23 | 238 |
| gofr | 32.27 | 49.95 | 0.00 | 55.86 | 101 | 14 | 161 |
| fastapi | 36.45 | 67.53 | 1.00 | — | 2 | 20 | 87 |
| axum | 5.12 | 17.32 | 1.00 | 3.30 | 14 | 5 | 151 |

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
