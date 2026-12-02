# zero head-to-head scorecard

> Gate smoke · generated 2026-12-02 12:36 UTC · positioning, not ranking. Every axis names its own winner; losses stay visible.


## Run metadata

| mode | generated | build | repo | framework |
|---|---|---|---|---|
| gate | 2026-12-02 12:36:01 UTC | 55 | ng/zero-soak | zero @ main (bc8f0e2) · https://gitea.pi/ng/zero.git |

## Executive summary

| Framework | Axes won |
|---|---:|
| zero | 10 of 10 |
| gofr | 0 of 10 |
| fastapi | 0 of 10 |
| axum | 0 of 10 |

zero leads read-heavy throughput with **5,949 req/s** (3.5× GoFr). Remaining losses are listed in [Where we are behind](#where-we-are-behind-and-what-to-fix).


## Honest scorecard (median of runs; raw JSON retained)

| Metric | zero | gofr | fastapi | axum | Best |
|---|---:|---:|---:|---:|---|
| p50 [read-heavy] | 4.03 | 14.80 | 525.61 | 48.02 | zero |
| p95 [read-heavy] | 17.94 | 64.09 | 814.79 | 65.85 | zero |
| p99 [read-heavy] | 32.63 | 100.69 | 853.33 | 70.72 | zero |
| rps [read-heavy] | 5948.77 | 1709.00 | 79.68 | 753.79 | zero |
| errors [read-heavy] | 0.00 | 0.00 | 0.00 | 0.00 | zero |
| p50 [balanced] | 7.55 | 16.38 | 18.32 | 58.34 | zero |
| p95 [balanced] | 30.58 | 88.85 | 1785.58 | 96.02 | zero |
| p99 [balanced] | 53.27 | 217.86 | 2013.77 | 112.43 | zero |
| rps [balanced] | 3334.72 | 1141.21 | 87.07 | 610.11 | zero |
| errors [balanced] | 0.00 | 0.00 | 0.00 | 0.00 | zero |

Latency in ms, throughput in req/s, errors as a rate. Percentiles use the steady stage only (warmup/spike excluded; the window is derived from each run's own timestamps, so the 10 s smoke gate and 60 s bench are both correct).


> Gate-smoke runs (`round=smoke`) are included for visibility. They are threshold checks with a 10 s steady stage, **not** publishable bench numbers.

## Footprint & breadth tax

| Framework | Idle MiB | Peak MiB | Cold start s | Binary MiB | Deps | Config lines | App LOC |
|---|---:|---:|---:|---:|---:|---:|---:|
| zero | 43.86 | 60.41 | 1.00 | 32.79 | 1 | 23 | 238 |
| gofr | 32.92 | 51.18 | 1.00 | 55.86 | 101 | 14 | 161 |
| fastapi | 36.53 | 63.93 | 2.00 | — | 2 | 20 | 87 |
| axum | 5.14 | 17.00 | 2.00 | 3.30 | 14 | 5 | 151 |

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
