# zero-soak report (gate)

generated: 2026-11-29 04:09:47 UTC · build: 35
framework: zero @ main (1593b51f) · https://gitea.pi/ng/zero.git

**MISSING** — 15 services, 0 pass, 0 fail, 15 missing.


## Framework probes (hot-path micro-benchmark)

| Metric | Value |
|---|---|
| allocs / request | 20.00 |
| bytes / request | 13615 |
| alloc leak | 0 bytes OK |
| route-match allocs | 0 |
| route match time | 553.61 ns |

_Dispatch/routing internals — not application throughput._

| Service | Status | Port | Backends | Chaos | Checks | RSS growth | Links | TLS |
|---|---|---|---|---|---|---|---|---|
| zero-auth | MISSING | 8080 | — | no | — | — | — | — |
| zero-autocrud | MISSING | 8082 | — | no | — | — | — | — |
| zero-basic-secure | MISSING | 8080 | postgres | yes | — | — | — | — |
| zero-circuitbreaker | MISSING | 9090 | zero-auth-oauth | yes | — | — | — | — |
| zero-duckdb | MISSING | 8083 | — | no | — | — | — | — |
| zero-graphql | MISSING | 8080 | postgres | yes | — | — | — | — |
| zero-nosql-secure | MISSING | 8080 | cassandra | no | — | — | — | — |
| zero-pubsub-subscriber | MISSING | 8080 | nats | no | — | — | — | — |
| zero-ratelimit | MISSING | 8080 | postgres | yes | — | — | — | — |
| zero-redis | MISSING | 8080 | redis | yes | — | — | — | — |
| zero-search | MISSING | 8080 | solr | no | — | — | — | — |
| zero-sql-secure | MISSING | 8080 | mysql | yes | — | — | — | — |
| zero-sqlite | MISSING | 8081 | — | no | — | — | — | — |
| zero-timeseries | MISSING | 8080 | influx | no | — | — | — | — |
| zero-ws-client | MISSING | 8080 | — | no | — | — | — | — |

## Details

### zero-auth (MISSING)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-autocrud (MISSING)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-basic-secure (MISSING)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-circuitbreaker (MISSING)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-duckdb (MISSING)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-graphql (MISSING)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-nosql-secure (MISSING)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-pubsub-subscriber (MISSING)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-ratelimit (MISSING)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-redis (MISSING)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-search (MISSING)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-sql-secure (MISSING)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-sqlite (MISSING)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-timeseries (MISSING)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-ws-client (MISSING)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |


## Framework probes

### Allocation probe (GET /ping → pong)

| backing | allocs/req | bytes/req | latency/req ns | alloc-time/req ns | dispatch-only/req ns | leaked |
|---|---|---|---|---|---|---|
| fallback | 20.00 | 13615 | 61374.3 | 4232.9 | 57141.4 | 0 bytes OK |

top call-sites (alloc-probe-fallback.json):

| site | count/req | bytes/req |
|---|---|---|
| 0x195df04 | 4.00 | 8448 |
| 0x195d6a4 | 1.00 | 3136 |
| 0x14285c7 | 1.00 | 768 |
| 0x14282f3 | 1.00 | 256 |
| 0x142912e | 1.00 | 248 |

### Route probe (literal static routes)

- routes: 1000
- registration allocs: 9
- registration bytes: 625680
- bytes/route: 625.7
- route match time: 553.61 ns/req
- match-time allocs: 0
