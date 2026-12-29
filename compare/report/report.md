# zero head-to-head scorecard

> Gate smoke · generated 2026-12-29 01:14 UTC · positioning, not ranking. Every axis names its own winner; losses stay visible.


## Run metadata

| mode | generated | build | repo | framework |
|---|---|---|---|---|
| gate | 2026-12-29 01:14:06 UTC | 60 | ng/zero-soak | zero @ main (740b0e8) · https://gitea.pi/ng/zero.git |

## Executive summary

| Framework | Axes won |
|---|---:|
| zero | 9 of 10 |
| gofr | 1 of 10 |
| fastapi | 0 of 10 |
| axum | 0 of 10 |

zero leads read-heavy throughput with **5,513 req/s** (3.3× GoFr). Remaining losses are listed in [Where we are behind](#where-we-are-behind-and-what-to-fix).


## Honest scorecard (median of runs; raw JSON retained)

| Metric | zero | gofr | fastapi | axum | Best |
|---|---:|---:|---:|---:|---|
| p50 [read-heavy] | 4.69 | 15.03 | 381.12 | 53.03 | zero |
| p95 [read-heavy] | 18.85 | 65.76 | 798.24 | 69.35 | zero |
| p99 [read-heavy] | 29.52 | 101.80 | 912.65 | 74.72 | zero |
| rps [read-heavy] | 5513.16 | 1673.17 | 76.97 | 708.15 | zero |
| errors [read-heavy] | 0.00 | 0.00 | 0.00 | 0.00 | zero |
| p50 [balanced] | 7.42 | 19.70 | 75.63 | 65.68 | zero |
| p95 [balanced] | 39.78 | 95.23 | 1773.82 | 112.38 | zero |
| p99 [balanced] | 183.63 | 156.43 | 1893.71 | 346.65 | gofr |
| rps [balanced] | 2373.08 | 1193.65 | 72.81 | 485.06 | zero |
| errors [balanced] | 0.00 | 0.00 | 0.00 | 0.00 | zero |

Latency in ms, throughput in req/s, errors as a rate. Percentiles use the steady stage only (warmup/spike excluded; the window is derived from each run's own timestamps, so the 10 s smoke gate and 60 s bench are both correct).


> Gate-smoke runs (`round=smoke`) are included for visibility. They are threshold checks with a 10 s steady stage, **not** publishable bench numbers.

## Footprint & breadth tax

| Framework | Idle MiB | Peak MiB | Cold start s | Binary MiB | Deps | Config lines | App LOC |
|---|---:|---:|---:|---:|---:|---:|---:|
| zero | 45.13 | 61.75 | 1.00 | 32.08 | 1 | 23 | 234 |
| gofr | 33.71 | 50.94 | 1.00 | 55.86 | 101 | 14 | 161 |
| fastapi | 36.44 | 64.10 | 2.00 | — | 2 | 20 | 87 |
| axum | 4.51 | 15.53 | 2.00 | 3.30 | 14 | 5 | 151 |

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

- **p99 [balanced]**: best `gofr` (156.43), zero 183.63. See `contract.md` workload notes; investigate before widening the claim.

## Reproduce

```bash
bash compare/run.sh bench
python3 compare/report.py
```

Full methodology and pinned versions: `compare/contract.md`, `results/<fw>/<fw>.version.json`, `results/<fw>-<mix>-<round>.raw.json`.

Operational evidence (leak gates, chaos recovery): the zero-soak report.
