# zero-soak report (gate)

generated: 2026-12-01 13:58:02 UTC · build: 53
framework: zero @ main (32b23ab6) · https://gitea.pi/ng/zero.git

**PASS** — 18 services, 18 pass, 0 fail, 0 missing.


## Framework probes (hot-path micro-benchmark)

| Metric | Value |
|---|---|
| allocs / request | 20.00 |
| bytes / request | 13615 |
| alloc leak | 0 bytes OK |
| route-match allocs | 0 |
| route match time | 554.43 ns |

_Dispatch/routing internals — not application throughput._

| Service | Status | Port | Backends | Chaos | Checks | RSS growth | Links | TLS |
|---|---|---|---|---|---|---|---|---|
| zero-auth | PASS | 8080 | — | no | 3/0 | 1452 KiB | <a href="logs/zero-auth.log">log</a> · <a href="logs/zero-auth.vmrss.txt">rss</a> | — |
| zero-autocrud | PASS | 8082 | — | no | 3/0 | 2660 KiB | <a href="logs/zero-autocrud.log">log</a> · <a href="logs/zero-autocrud.vmrss.txt">rss</a> | — |
| zero-basic-secure | PASS | 8080 | postgres | yes | 5/0 | 55588 KiB | <a href="logs/zero-basic-secure.log">log</a> · <a href="logs/zero-basic-secure.vmrss.txt">rss</a> | 🔒 |
| zero-circuitbreaker | PASS | 9090 | zero-auth-oauth | yes | 6/0 | 6188 KiB | <a href="logs/zero-circuitbreaker.log">log</a> · <a href="logs/zero-circuitbreaker.vmrss.txt">rss</a> | — |
| zero-duckdb | PASS | 8083 | — | no | 3/0 | 10640 KiB | <a href="logs/zero-duckdb.log">log</a> · <a href="logs/zero-duckdb.vmrss.txt">rss</a> | — |
| zero-graphql | PASS | 8080 | postgres | yes | 6/0 | 2280 KiB | <a href="logs/zero-graphql.log">log</a> · <a href="logs/zero-graphql.vmrss.txt">rss</a> | — |
| zero-kv | PASS | 8080 | nats | no | 3/0 | 2688 KiB | <a href="logs/zero-kv.log">log</a> · <a href="logs/zero-kv.vmrss.txt">rss</a> | — |
| zero-nosql-secure | PASS | 8080 | cassandra | no | 3/0 | 2440 KiB | <a href="logs/zero-nosql-secure.log">log</a> · <a href="logs/zero-nosql-secure.vmrss.txt">rss</a> | 🔒 |
| zero-pubsub-subscriber | PASS | 8080 | nats | no | 4/0 | 4632 KiB | <a href="logs/zero-pubsub-subscriber.log">log</a> · <a href="logs/zero-pubsub-subscriber.vmrss.txt">rss</a> | — |
| zero-ratelimit | PASS | 8080 | postgres | yes | 6/0 | 2680 KiB | <a href="logs/zero-ratelimit.log">log</a> · <a href="logs/zero-ratelimit.vmrss.txt">rss</a> | — |
| zero-redis | PASS | 8080 | redis | yes | 5/0 | 3008 KiB | <a href="logs/zero-redis.log">log</a> · <a href="logs/zero-redis.vmrss.txt">rss</a> | — |
| zero-search | PASS | 8080 | solr | no | 3/0 | 6296 KiB | <a href="logs/zero-search.log">log</a> · <a href="logs/zero-search.vmrss.txt">rss</a> | — |
| zero-sql-secure | PASS | 8080 | mysql | yes | 5/0 | 4220 KiB | <a href="logs/zero-sql-secure.log">log</a> · <a href="logs/zero-sql-secure.vmrss.txt">rss</a> | — |
| zero-sqlite | PASS | 8081 | — | no | 3/0 | 5116 KiB | <a href="logs/zero-sqlite.log">log</a> · <a href="logs/zero-sqlite.vmrss.txt">rss</a> | — |
| zero-timeseries | PASS | 8080 | influx | no | 3/0 | 1264 KiB | <a href="logs/zero-timeseries.log">log</a> · <a href="logs/zero-timeseries.vmrss.txt">rss</a> | — |
| zero-vault-pg | PASS | 8080 | postgres, vault | no | 5/0 | 6064 KiB | <a href="logs/zero-vault-pg.log">log</a> · <a href="logs/zero-vault-pg.vmrss.txt">rss</a> | — |
| zero-websocket | PASS | 8080 | — | no | 3/0 | 0 KiB | <a href="logs/zero-websocket.log">log</a> · <a href="logs/zero-websocket.vmrss.txt">rss</a> | — |
| zero-ws-client | PASS | 8080 | — | no | 3/0 | 28 KiB | <a href="logs/zero-ws-client.log">log</a> · <a href="logs/zero-ws-client.vmrss.txt">rss</a> | 🔒 |

## Details

### zero-auth (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 212376 KiB |
| Overall RSS | 213828 KiB |
| dRss (growth) | 1452 KiB |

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
| Baseline | 218692 KiB |
| Overall RSS | 221352 KiB |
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
| Baseline | 167540 KiB |
| Overall RSS | 223128 KiB |
| dRss (growth) | 55588 KiB |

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
| Baseline | 213612 KiB |
| Overall RSS | 219800 KiB |
| dRss (growth) | 6188 KiB |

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
| Baseline | 248668 KiB |
| Overall RSS | 259308 KiB |
| dRss (growth) | 10640 KiB |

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
| Baseline | 215368 KiB |
| Overall RSS | 217648 KiB |
| dRss (growth) | 2280 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |
| PASS | graphql query OK (200, data.users present) |  |
| PASS | chaos survived + recovered |  |
| PASS | chaos cleanup: postgres reachable |  |

**Load applied:** loader=graphql POST loop, concurrency=1 (sequential), duration_min=0.25, mode=gate, chaos kill-window=3s

### zero-kv (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 212968 KiB |
| Overall RSS | 215656 KiB |
| dRss (growth) | 2688 KiB |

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
| Baseline | 216028 KiB |
| Overall RSS | 218468 KiB |
| dRss (growth) | 2440 KiB |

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
| Baseline | 308920 KiB |
| Overall RSS | 313552 KiB |
| dRss (growth) | 4632 KiB |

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
| Baseline | 216284 KiB |
| Overall RSS | 218964 KiB |
| dRss (growth) | 2680 KiB |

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
| Baseline | 213076 KiB |
| Overall RSS | 216084 KiB |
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
| Baseline | 212836 KiB |
| Overall RSS | 219132 KiB |
| dRss (growth) | 6296 KiB |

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
| Baseline | 214712 KiB |
| Overall RSS | 218932 KiB |
| dRss (growth) | 4220 KiB |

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
| Baseline | 219548 KiB |
| Overall RSS | 224664 KiB |
| dRss (growth) | 5116 KiB |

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
| Baseline | 214476 KiB |
| Overall RSS | 215740 KiB |
| dRss (growth) | 1264 KiB |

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
| Baseline | 230340 KiB |
| Overall RSS | 236404 KiB |
| dRss (growth) | 6064 KiB |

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
| Baseline | 226536 KiB |
| Overall RSS | 226536 KiB |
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
| Baseline | 218628 KiB |
| Overall RSS | 218656 KiB |
| dRss (growth) | 28 KiB |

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
| fallback | 20.00 | 13615 | 61300.5 | 4373.9 | 56926.5 | 0 bytes OK |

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
- route match time: 554.43 ns/req
- match-time allocs: 0
