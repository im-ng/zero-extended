# zero-soak report (gate)

generated: 2026-12-26 04:34:32 UTC · build: 57
framework: zero @ main (740b0e8a) · https://gitea.pi/ng/zero.git

**PASS** — 19 services, 19 pass, 0 fail, 0 missing.


## Framework probes (hot-path micro-benchmark)

| Metric | Value |
|---|---|
| allocs / request | 20.00 |
| bytes / request | 13615 |
| alloc leak | 0 bytes OK |
| route-match allocs | 0 |
| route match time | 547.50 ns |

_Dispatch/routing internals — not application throughput._

| Service | Status | Port | Backends | Chaos | Checks | RSS growth | Links | TLS |
|---|---|---|---|---|---|---|---|---|
| zero-auth | PASS | 8080 | — | no | 3/0 | 3200 KiB | <a href="logs/zero-auth.log">log</a> · <a href="logs/zero-auth.vmrss.txt">rss</a> | — |
| zero-autocrud | PASS | 8082 | — | no | 3/0 | 2660 KiB | <a href="logs/zero-autocrud.log">log</a> · <a href="logs/zero-autocrud.vmrss.txt">rss</a> | — |
| zero-basic-secure | PASS | 8080 | postgres | yes | 5/0 | 50932 KiB | <a href="logs/zero-basic-secure.log">log</a> · <a href="logs/zero-basic-secure.vmrss.txt">rss</a> | 🔒 |
| zero-circuitbreaker | PASS | 9090 | zero-auth-oauth | yes | 6/0 | 8236 KiB | <a href="logs/zero-circuitbreaker.log">log</a> · <a href="logs/zero-circuitbreaker.vmrss.txt">rss</a> | — |
| zero-duckdb | PASS | 8083 | — | no | 3/0 | 5748 KiB | <a href="logs/zero-duckdb.log">log</a> · <a href="logs/zero-duckdb.vmrss.txt">rss</a> | — |
| zero-graphql | PASS | 8080 | postgres | yes | 6/0 | 2268 KiB | <a href="logs/zero-graphql.log">log</a> · <a href="logs/zero-graphql.vmrss.txt">rss</a> | — |
| zero-hello-sqlite | PASS | 8084 | — | no | 3/0 | 6188 KiB | <a href="logs/zero-hello-sqlite.log">log</a> · <a href="logs/zero-hello-sqlite.vmrss.txt">rss</a> | — |
| zero-kv | PASS | 8080 | nats | no | 3/0 | 2752 KiB | <a href="logs/zero-kv.log">log</a> · <a href="logs/zero-kv.vmrss.txt">rss</a> | — |
| zero-nosql-secure | PASS | 8080 | cassandra | no | 3/0 | 2380 KiB | <a href="logs/zero-nosql-secure.log">log</a> · <a href="logs/zero-nosql-secure.vmrss.txt">rss</a> | 🔒 |
| zero-pubsub-subscriber | PASS | 8080 | nats | no | 4/0 | 4624 KiB | <a href="logs/zero-pubsub-subscriber.log">log</a> · <a href="logs/zero-pubsub-subscriber.vmrss.txt">rss</a> | — |
| zero-ratelimit | PASS | 8080 | postgres | yes | 6/0 | 2588 KiB | <a href="logs/zero-ratelimit.log">log</a> · <a href="logs/zero-ratelimit.vmrss.txt">rss</a> | — |
| zero-redis | PASS | 8080 | redis | yes | 5/0 | 3008 KiB | <a href="logs/zero-redis.log">log</a> · <a href="logs/zero-redis.vmrss.txt">rss</a> | — |
| zero-search | PASS | 8080 | solr | no | 3/0 | 7876 KiB | <a href="logs/zero-search.log">log</a> · <a href="logs/zero-search.vmrss.txt">rss</a> | — |
| zero-sql-secure | PASS | 8080 | mysql | yes | 5/0 | 4264 KiB | <a href="logs/zero-sql-secure.log">log</a> · <a href="logs/zero-sql-secure.vmrss.txt">rss</a> | — |
| zero-sqlite | PASS | 8081 | — | no | 3/0 | 4988 KiB | <a href="logs/zero-sqlite.log">log</a> · <a href="logs/zero-sqlite.vmrss.txt">rss</a> | — |
| zero-timeseries | PASS | 8080 | influx | no | 3/0 | 2624 KiB | <a href="logs/zero-timeseries.log">log</a> · <a href="logs/zero-timeseries.vmrss.txt">rss</a> | — |
| zero-vault-pg | PASS | 8080 | postgres, vault | no | 5/0 | 6068 KiB | <a href="logs/zero-vault-pg.log">log</a> · <a href="logs/zero-vault-pg.vmrss.txt">rss</a> | — |
| zero-websocket | PASS | 8080 | — | no | 3/0 | 0 KiB | <a href="logs/zero-websocket.log">log</a> · <a href="logs/zero-websocket.vmrss.txt">rss</a> | — |
| zero-ws-client | PASS | 8080 | — | no | 3/0 | 88 KiB | <a href="logs/zero-ws-client.log">log</a> · <a href="logs/zero-ws-client.vmrss.txt">rss</a> | 🔒 |

## Details

### zero-auth (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 212220 KiB |
| Overall RSS | 215420 KiB |
| dRss (growth) | 3200 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-autocrud (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 218632 KiB |
| Overall RSS | 221292 KiB |
| dRss (growth) | 2660 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-basic-secure (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 173588 KiB |
| Overall RSS | 224520 KiB |
| dRss (growth) | 50932 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |
| PASS | chaos survived + recovered |  |
| PASS | chaos cleanup: postgres reachable |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate, chaos kill-window=3s

### zero-circuitbreaker (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 213756 KiB |
| Overall RSS | 221992 KiB |
| dRss (growth) | 8236 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | dep zero-auth-oauth up |  |
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |
| PASS | chaos baseline: data route /keys OK |  |
| PASS | circuit breaker: degraded gracefully under outage + recovered |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate, chaos kill-window=6s

### zero-duckdb (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 249464 KiB |
| Overall RSS | 255212 KiB |
| dRss (growth) | 5748 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-graphql (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 215644 KiB |
| Overall RSS | 217912 KiB |
| dRss (growth) | 2268 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |
| PASS | graphql query OK (200, data.users present) |  |
| PASS | chaos survived + recovered |  |
| PASS | chaos cleanup: postgres reachable |  |

**Load applied:** loader=graphql POST loop, concurrency=1 (sequential), duration_min=0.25, mode=gate, chaos kill-window=3s

### zero-hello-sqlite (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 240164 KiB |
| Overall RSS | 246352 KiB |
| dRss (growth) | 6188 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-kv (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 212776 KiB |
| Overall RSS | 215528 KiB |
| dRss (growth) | 2752 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-nosql-secure (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 214204 KiB |
| Overall RSS | 216584 KiB |
| dRss (growth) | 2380 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-pubsub-subscriber (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 261568 KiB |
| Overall RSS | 266192 KiB |
| dRss (growth) | 4624 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | dep zero-pubsub-publisher up |  |
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-ratelimit (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 216224 KiB |
| Overall RSS | 218812 KiB |
| dRss (growth) | 2588 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | rate limit: server returned 429 (30/40 requests rejected) |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |
| PASS | chaos survived + recovered |  |
| PASS | chaos cleanup: postgres reachable |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate, chaos kill-window=3s

### zero-redis (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 213292 KiB |
| Overall RSS | 216300 KiB |
| dRss (growth) | 3008 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |
| PASS | chaos survived + recovered |  |
| PASS | chaos cleanup: redis reachable |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate, chaos kill-window=3s

### zero-search (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 212684 KiB |
| Overall RSS | 220560 KiB |
| dRss (growth) | 7876 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-sql-secure (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 214856 KiB |
| Overall RSS | 219120 KiB |
| dRss (growth) | 4264 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |
| PASS | chaos survived + recovered |  |
| PASS | chaos cleanup: mysql reachable |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate, chaos kill-window=3s

### zero-sqlite (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 219244 KiB |
| Overall RSS | 224232 KiB |
| dRss (growth) | 4988 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-timeseries (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 214508 KiB |
| Overall RSS | 217132 KiB |
| dRss (growth) | 2624 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-vault-pg (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 230100 KiB |
| Overall RSS | 236168 KiB |
| dRss (growth) | 6068 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | vault: secrets injected from Vault at startup |  |
| PASS | vault: injected Postgres connection works (/users -> 200) |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-websocket (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 225872 KiB |
| Overall RSS | 225872 KiB |
| dRss (growth) | 0 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-ws-client (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 218848 KiB |
| Overall RSS | 218936 KiB |
| dRss (growth) | 88 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate


## Framework probes

### Allocation probe (GET /ping → pong)

| backing | allocs/req | bytes/req | latency/req ns | alloc-time/req ns | dispatch-only/req ns | leaked |
|---|---|---|---|---|---|---|
| fallback | 20.00 | 13615 | 61084.8 | 4234.2 | 56850.5 | 0 bytes OK |

top call-sites (alloc-probe-fallback.json):

| site | count/req | bytes/req |
|---|---|---|
| 0x18c9944 | 4.00 | 8448 |
| 0x18c90e4 | 1.00 | 3136 |
| 0x13c12c7 | 1.00 | 768 |
| 0x13c0ff3 | 1.00 | 256 |
| 0x13c1e2e | 1.00 | 248 |

### Route probe (literal static routes)

- routes: 1000
- registration allocs: 9
- registration bytes: 625680
- bytes/route: 625.7
- route match time: 547.50 ns/req
- match-time allocs: 0
