# zero head-to-head scorecard

> Gate smoke · generated 2027-01-01 11:01 UTC · positioning, not ranking. Every axis names its own winner; losses stay visible.


## Run metadata

| mode | generated | build | repo | framework |
|---|---|---|---|---|
| gate | 2027-01-01 11:01:35 UTC | 64 | ng/zero-soak | zero @ 0.5.5-rc2-release-targets (a3b96c3) · https://gitea.pi/ng/zero.git |

## Executive summary

| Framework | Axes won |
|---|---:|
| zero | 10 of 10 |
| gofr | 0 of 10 |
| fastapi | 0 of 10 |
| axum | 0 of 10 |

zero leads read-heavy throughput with **6,596 req/s** (3.8× GoFr). Remaining losses are listed in [Where we are behind](#where-we-are-behind-and-what-to-fix).


## Honest scorecard (median of runs; raw JSON retained)

| Metric | zero | gofr | fastapi | axum | Best |
|---|---:|---:|---:|---:|---|
| p50 [read-heavy] | 3.76 | 14.81 | 521.26 | 47.65 | zero |
| p95 [read-heavy] | 15.68 | 64.28 | 810.49 | 67.17 | zero |
| p99 [read-heavy] | 26.56 | 98.49 | 858.51 | 72.68 | zero |
| rps [read-heavy] | 6596.25 | 1719.31 | 82.99 | 753.99 | zero |
| errors [read-heavy] | 0.00 | 0.00 | 0.00 | 0.00 | zero |
| p50 [balanced] | 7.80 | 18.92 | 56.67 | 60.29 | zero |
| p95 [balanced] | 32.09 | 84.96 | 1774.71 | 101.04 | zero |
| p99 [balanced] | 58.16 | 133.30 | 1887.46 | 115.25 | zero |
| rps [balanced] | 3172.54 | 1299.26 | 76.65 | 579.87 | zero |
| errors [balanced] | 0.00 | 0.00 | 0.00 | 0.00 | zero |

Latency in ms, throughput in req/s, errors as a rate. Percentiles use the steady stage only (warmup/spike excluded; the window is derived from each run's own timestamps, so the 10 s smoke gate and 60 s bench are both correct).


> Gate-smoke runs (`round=smoke`) are included for visibility. They are threshold checks with a 10 s steady stage, **not** publishable bench numbers.

## Footprint & breadth tax

| Framework | Idle MiB | Peak MiB | Cold start s | Binary MiB | Deps | Config lines | App LOC |
|---|---:|---:|---:|---:|---:|---:|---:|
| zero | 45.31 | 62.50 | 0.00 | 32.17 | 1 | 23 | 234 |
| gofr | 32.62 | 52.68 | 0.00 | 55.86 | 101 | 14 | 161 |
| fastapi | 36.39 | 63.83 | 1.00 | — | 2 | 20 | 87 |
| axum | 5.14 | 15.47 | 1.00 | 3.30 | 14 | 5 | 151 |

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
