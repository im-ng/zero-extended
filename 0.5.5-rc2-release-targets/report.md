# zero-soak report (gate)

generated: 2027-01-01 16:02:46 UTC · build: 65
framework: zero @ 0.5.5-rc2-release-targets (a3b96c3a) · https://gitea.pi/ng/zero.git

**PASS** — 35 services, 28 pass, 0 fail, 0 missing, 7 skipped.


## Framework probes (hot-path micro-benchmark)

| Metric | Value |
|---|---|
| allocs / request | 20.00 |
| bytes / request | 13615 |
| alloc leak | 0 bytes OK |
| route-match allocs | 0 |
| route match time | 547.94 ns |

_Dispatch/routing internals — not application throughput._

| Service | Datasource | Status | Port | Backends | Chaos | Checks | RSS growth | Links | TLS |
|---|---|---|---|---|---|---|---|---|---|
| zero-auth | — | PASS | 8080 | — | no | 3/0 | 1584 KiB | <a href="logs/zero-auth.log">log</a> · <a href="logs/zero-auth.vmrss.txt">rss</a> | — |
| zero-autocrud | sql/sqlite | PASS | 8082 | — | no | 3/0 | 5044 KiB | <a href="logs/zero-autocrud.log">log</a> · <a href="logs/zero-autocrud.vmrss.txt">rss</a> | — |
| zero-basic-secure | sql/postgres (TLS) | PASS | 8080 | postgres | yes | 5/0 | 3876 KiB | <a href="logs/zero-basic-secure.log">log</a> · <a href="logs/zero-basic-secure.vmrss.txt">rss</a> | 🔒 |
| zero-circuitbreaker | — | PASS | 9090 | zero-auth-oauth | yes | 6/0 | 8272 KiB | <a href="logs/zero-circuitbreaker.log">log</a> · <a href="logs/zero-circuitbreaker.vmrss.txt">rss</a> | — |
| zero-clickhouse | sql/clickhouse | PASS | 8080 | clickhouse | no | 6/0 | 2808 KiB | <a href="logs/zero-clickhouse.log">log</a> · <a href="logs/zero-clickhouse.vmrss.txt">rss</a> | — |
| zero-duckdb | sql/duckdb | PASS | 8083 | — | no | 3/0 | 10764 KiB | <a href="logs/zero-duckdb.log">log</a> · <a href="logs/zero-duckdb.vmrss.txt">rss</a> | — |
| zero-gcs | filestore/gcs (emulator, emulator) | PASS | 8080 | gcs | no | 4/0 | 5168 KiB | <a href="logs/zero-gcs.log">log</a> · <a href="logs/zero-gcs.vmrss.txt">rss</a> | — |
| zero-graphql | sql/postgres | PASS | 8080 | postgres | yes | 6/0 | 2204 KiB | <a href="logs/zero-graphql.log">log</a> · <a href="logs/zero-graphql.vmrss.txt">rss</a> | — |
| zero-hello-sqlite | sql/sqlite | PASS | 8084 | — | no | 3/0 | 6564 KiB | <a href="logs/zero-hello-sqlite.log">log</a> · <a href="logs/zero-hello-sqlite.vmrss.txt">rss</a> | — |
| zero-kv | kv/memory | PASS | 8080 | — | no | 7/0 | 2300 KiB | <a href="logs/zero-kv.log">log</a> · <a href="logs/zero-kv.vmrss.txt">rss</a> | — |
| zero-kv-redis | kv/redis | PASS | 8080 | redis | no | 7/0 | 1312 KiB | <a href="logs/zero-kv-redis.log">log</a> · <a href="logs/zero-kv-redis.vmrss.txt">rss</a> | — |
| zero-kv-sqlite | kv/sqlite | PASS | 8080 | — | no | 7/0 | 3408 KiB | <a href="logs/zero-kv-sqlite.log">log</a> · <a href="logs/zero-kv-sqlite.vmrss.txt">rss</a> | — |
| zero-meili | search/meilisearch | PASS | 8080 | meili | no | 7/0 | 5336 KiB | <a href="logs/zero-meili.log">log</a> · <a href="logs/zero-meili.vmrss.txt">rss</a> | — |
| zero-mongodb-secure | nosql/mongodb (TLS) | PASS | 8080 | mongodb | no | 9/0 | 2924 KiB | <a href="logs/zero-mongodb-secure.log">log</a> · <a href="logs/zero-mongodb-secure.vmrss.txt">rss</a> | 🔒 |
| zero-nosql-secure | nosql/cassandra (TLS) | PASS | 8080 | cassandra | no | 6/0 | 2908 KiB | <a href="logs/zero-nosql-secure.log">log</a> · <a href="logs/zero-nosql-secure.vmrss.txt">rss</a> | 🔒 |
| zero-pubsub-kafka-subscriber | pubsub/kafka | PASS | 8080 | kafka | no | 6/0 | 2252 KiB | <a href="logs/zero-pubsub-kafka-subscriber.log">log</a> · <a href="logs/zero-pubsub-kafka-subscriber.vmrss.txt">rss</a> | — |
| zero-pubsub-mqtt-subscriber | pubsub/mqtt | PASS | 8080 | mosquitto | no | 6/0 | 4632 KiB | <a href="logs/zero-pubsub-mqtt-subscriber.log">log</a> · <a href="logs/zero-pubsub-mqtt-subscriber.vmrss.txt">rss</a> | — |
| zero-pubsub-subscriber | pubsub/nats | PASS | 8080 | nats | no | 6/0 | 4624 KiB | <a href="logs/zero-pubsub-subscriber.log">log</a> · <a href="logs/zero-pubsub-subscriber.vmrss.txt">rss</a> | — |
| zero-ratelimit | — | PASS | 8080 | postgres | yes | 6/0 | 2592 KiB | <a href="logs/zero-ratelimit.log">log</a> · <a href="logs/zero-ratelimit.vmrss.txt">rss</a> | — |
| zero-redis | kv/redis | PASS | 8080 | redis | yes | 5/0 | 3008 KiB | <a href="logs/zero-redis.log">log</a> · <a href="logs/zero-redis.vmrss.txt">rss</a> | — |
| zero-s3 | filestore/s3 | PASS | 8080 | rustfs | yes | 6/0 | 3644 KiB | <a href="logs/zero-s3.log">log</a> · <a href="logs/zero-s3.vmrss.txt">rss</a> | — |
| zero-search | search/solr | PASS | 8080 | solr | no | 6/0 | 1996 KiB | <a href="logs/zero-search.log">log</a> · <a href="logs/zero-search.vmrss.txt">rss</a> | — |
| zero-sql-secure | sql/mysql | PASS | 8080 | mysql | yes | 11/0 | 3912 KiB | <a href="logs/zero-sql-secure.log">log</a> · <a href="logs/zero-sql-secure.vmrss.txt">rss</a> | — |
| zero-sqlite | sql/sqlite | PASS | 8081 | — | no | 3/0 | 2604 KiB | <a href="logs/zero-sqlite.log">log</a> · <a href="logs/zero-sqlite.vmrss.txt">rss</a> | — |
| zero-timeseries | timeseries/influxdb | PASS | 8080 | influx | no | 5/0 | 2464 KiB | <a href="logs/zero-timeseries.log">log</a> · <a href="logs/zero-timeseries.vmrss.txt">rss</a> | — |
| zero-vault-pg | sql/postgres | PASS | 8080 | postgres, vault | no | 5/0 | 6060 KiB | <a href="logs/zero-vault-pg.log">log</a> · <a href="logs/zero-vault-pg.vmrss.txt">rss</a> | — |
| zero-websocket | — | PASS | 8080 | — | no | 3/0 | 0 KiB | <a href="logs/zero-websocket.log">log</a> · <a href="logs/zero-websocket.vmrss.txt">rss</a> | — |
| zero-ws-client | — | PASS | 8080 | — | no | 3/0 | 76 KiB | <a href="logs/zero-ws-client.log">log</a> · <a href="logs/zero-ws-client.vmrss.txt">rss</a> | 🔒 |
| zero-arango | nosql/arangodb | SKIPPED | 8080 | arango | no | 0/0 | — | — | — |
| zero-couchbase | nosql/couchbase | SKIPPED | 8080 | couchbase | no | 0/0 | — | — | — |
| zero-dgraph | graph/dgraph | SKIPPED | 8080 | dgraph | no | 0/0 | — | — | — |
| zero-kv-nats | kv/nats | SKIPPED | 8080 | nats | no | 0/0 | — | — | — |
| zero-opentsdb | timeseries/opentsdb | SKIPPED | 8080 | opentsdb | no | 0/0 | — | — | — |
| zero-pubsub-gcp-subscriber | pubsub/gcp_pubsub (emulator, emulator) | SKIPPED | 8080 | gcp | no | 0/0 | — | — | — |
| zero-pubsub-sqs-subscriber | pubsub/sqs (emulator, emulator) | SKIPPED | 8080 | sqs | no | 0/0 | — | — | — |

## Details

### zero-auth (PASS)
Datasource: —

**RSS**

| Metric | Value |
|---|---|
| Baseline | 212764 KiB |
| Overall RSS | 214348 KiB |
| dRss (growth) | 1584 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-autocrud (PASS)
Datasource: sql/sqlite

**RSS**

| Metric | Value |
|---|---|
| Baseline | 218620 KiB |
| Overall RSS | 223664 KiB |
| dRss (growth) | 5044 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-basic-secure (PASS)
Datasource: sql/postgres (TLS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 220448 KiB |
| Overall RSS | 224324 KiB |
| dRss (growth) | 3876 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |
| PASS | chaos survived + recovered |  |
| PASS | chaos cleanup: postgres reachable |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate, chaos kill-window=3s

### zero-circuitbreaker (PASS)
Datasource: —

**RSS**

| Metric | Value |
|---|---|
| Baseline | 214068 KiB |
| Overall RSS | 222340 KiB |
| dRss (growth) | 8272 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | dep zero-auth-oauth up |  |
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |
| PASS | chaos baseline: data route /keys OK |  |
| PASS | circuit breaker: degraded gracefully under outage + recovered |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate, chaos kill-window=6s

### zero-clickhouse (PASS)
Datasource: sql/clickhouse

**RSS**

| Metric | Value |
|---|---|
| Baseline | 216176 KiB |
| Overall RSS | 218984 KiB |
| dRss (growth) | 2808 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | clickhouse create user | status=200 |
| PASS | clickhouse get user | status=200 |
| PASS | clickhouse list users | status=200 |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-duckdb (PASS)
Datasource: sql/duckdb

**RSS**

| Metric | Value |
|---|---|
| Baseline | 248924 KiB |
| Overall RSS | 259688 KiB |
| dRss (growth) | 10764 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-gcs (PASS)
Datasource: filestore/gcs (emulator, emulator)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 225908 KiB |
| Overall RSS | 231076 KiB |
| dRss (growth) | 5168 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |
| PASS | filestore round-trip (upload+download) OK |  |

**Load applied:** loader=filestore (upload→download→delete), concurrency=1, duration_min=0.25, mode=gate

### zero-graphql (PASS)
Datasource: sql/postgres

**RSS**

| Metric | Value |
|---|---|
| Baseline | 215668 KiB |
| Overall RSS | 217872 KiB |
| dRss (growth) | 2204 KiB |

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
Datasource: sql/sqlite

**RSS**

| Metric | Value |
|---|---|
| Baseline | 240552 KiB |
| Overall RSS | 247116 KiB |
| dRss (growth) | 6564 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-kv (PASS)
Datasource: kv/memory

**RSS**

| Metric | Value |
|---|---|
| Baseline | 213348 KiB |
| Overall RSS | 215648 KiB |
| dRss (growth) | 2300 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | kv mem set | status=200 |
| PASS | kv mem get | status=200 |
| PASS | kv mem delete | status=200 |
| PASS | kv mem get after delete | status=404 |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-kv-redis (PASS)
Datasource: kv/redis

**RSS**

| Metric | Value |
|---|---|
| Baseline | 213548 KiB |
| Overall RSS | 214860 KiB |
| dRss (growth) | 1312 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | kv redis set | status=200 |
| PASS | kv redis get | status=200 |
| PASS | kv redis delete | status=200 |
| PASS | kv redis get after delete | status=404 |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-kv-sqlite (PASS)
Datasource: kv/sqlite

**RSS**

| Metric | Value |
|---|---|
| Baseline | 219364 KiB |
| Overall RSS | 222772 KiB |
| dRss (growth) | 3408 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | kv sqlkv set | status=200 |
| PASS | kv sqlkv get | status=200 |
| PASS | kv sqlkv delete | status=200 |
| PASS | kv sqlkv get after delete | status=404 |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-meili (PASS)
Datasource: search/meilisearch

**RSS**

| Metric | Value |
|---|---|
| Baseline | 214292 KiB |
| Overall RSS | 219628 KiB |
| dRss (growth) | 5336 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | meili index document | status=200 |
| PASS | meili get document | status=200 |
| PASS | meili search document | status=200 |
| PASS | meili delete document | status=200 |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-mongodb-secure (PASS)
Datasource: nosql/mongodb (TLS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 218856 KiB |
| Overall RSS | 221780 KiB |
| dRss (growth) | 2924 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | mongodb insert document | status=200 |
| PASS | mongodb get document | status=200 |
| PASS | mongodb update document | status=200 |
| PASS | mongodb read updated document | status=200 |
| PASS | mongodb delete document | status=200 |
| PASS | mongodb list collection | status=200 |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-nosql-secure (PASS)
Datasource: nosql/cassandra (TLS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 218908 KiB |
| Overall RSS | 221816 KiB |
| dRss (growth) | 2908 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | nosql write user | status=200 |
| PASS | nosql read user | status=200 |
| PASS | nosql delete user | status=200 |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-pubsub-kafka-subscriber (PASS)
Datasource: pubsub/kafka

**RSS**

| Metric | Value |
|---|---|
| Baseline | 211500 KiB |
| Overall RSS | 213752 KiB |
| dRss (growth) | 2252 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | dep zero-pubsub-kafka-publisher up |  |
| PASS | health up |  |
| PASS | pubsub publish message | status=200 |
| PASS | pubsub receive message | found in zero-pubsub-kafka-subscriber.log |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-pubsub-mqtt-subscriber (PASS)
Datasource: pubsub/mqtt

**RSS**

| Metric | Value |
|---|---|
| Baseline | 205000 KiB |
| Overall RSS | 209632 KiB |
| dRss (growth) | 4632 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | dep zero-pubsub-mqtt-publisher up |  |
| PASS | health up |  |
| PASS | pubsub publish message | status=200 |
| PASS | pubsub receive message | found in zero-pubsub-mqtt-subscriber.log |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-pubsub-subscriber (PASS)
Datasource: pubsub/nats

**RSS**

| Metric | Value |
|---|---|
| Baseline | 261484 KiB |
| Overall RSS | 266108 KiB |
| dRss (growth) | 4624 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | dep zero-pubsub-publisher up |  |
| PASS | health up |  |
| PASS | pubsub publish message | status=200 |
| PASS | pubsub receive message | found in zero-pubsub-subscriber.log |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-ratelimit (PASS)
Datasource: —

**RSS**

| Metric | Value |
|---|---|
| Baseline | 216024 KiB |
| Overall RSS | 218616 KiB |
| dRss (growth) | 2592 KiB |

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
Datasource: kv/redis

**RSS**

| Metric | Value |
|---|---|
| Baseline | 212972 KiB |
| Overall RSS | 215980 KiB |
| dRss (growth) | 3008 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |
| PASS | chaos survived + recovered |  |
| PASS | chaos cleanup: redis reachable |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate, chaos kill-window=3s

### zero-s3 (PASS)
Datasource: filestore/s3

**RSS**

| Metric | Value |
|---|---|
| Baseline | 212280 KiB |
| Overall RSS | 215924 KiB |
| dRss (growth) | 3644 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |
| PASS | filestore round-trip (upload+download) OK |  |
| SKIP | filestore delete cleanup (S3) | RustFS 204 response has no Content-Length; zul DELETE waits for EOF (framework fix pending) |
| PASS | chaos survived + recovered |  |
| PASS | chaos cleanup: rustfs reachable |  |

**Load applied:** loader=filestore (upload→download), concurrency=1, duration_min=0.25, mode=gate, chaos kill-window=3s

### zero-search (PASS)
Datasource: search/solr

**RSS**

| Metric | Value |
|---|---|
| Baseline | 214972 KiB |
| Overall RSS | 216968 KiB |
| dRss (growth) | 1996 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | solr index document | status=200 |
| PASS | solr get document | status=200 |
| PASS | solr delete document | status=200 |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-sql-secure (PASS)
Datasource: sql/mysql

**RSS**

| Metric | Value |
|---|---|
| Baseline | 215132 KiB |
| Overall RSS | 219044 KiB |
| dRss (growth) | 3912 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | mysql create user | status=200 |
| PASS | mysql get user | status=200 |
| PASS | mysql delete user | status=200 |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |
| PASS | chaos survived + recovered |  |
| PASS | chaos cleanup: mysql reachable |  |
| PASS | mysql create user | status=200 |
| PASS | mysql get user | status=200 |
| PASS | mysql delete user | status=200 |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate, chaos kill-window=3s

### zero-sqlite (PASS)
Datasource: sql/sqlite

**RSS**

| Metric | Value |
|---|---|
| Baseline | 219408 KiB |
| Overall RSS | 222012 KiB |
| dRss (growth) | 2604 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-timeseries (PASS)
Datasource: timeseries/influxdb

**RSS**

| Metric | Value |
|---|---|
| Baseline | 214684 KiB |
| Overall RSS | 217148 KiB |
| dRss (growth) | 2464 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | timeseries write point | status=200 |
| PASS | timeseries query points | status=200 |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-vault-pg (PASS)
Datasource: sql/postgres

**RSS**

| Metric | Value |
|---|---|
| Baseline | 229752 KiB |
| Overall RSS | 235812 KiB |
| dRss (growth) | 6060 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | vault: secrets injected from Vault at startup |  |
| PASS | vault: injected Postgres connection works (/users -> 200) |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-websocket (PASS)
Datasource: —

**RSS**

| Metric | Value |
|---|---|
| Baseline | 225840 KiB |
| Overall RSS | 225840 KiB |
| dRss (growth) | 0 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-ws-client (PASS)
Datasource: —

**RSS**

| Metric | Value |
|---|---|
| Baseline | 218864 KiB |
| Overall RSS | 218940 KiB |
| dRss (growth) | 76 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-arango (SKIPPED)
Datasource: nosql/arangodb

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-couchbase (SKIPPED)
Datasource: nosql/couchbase

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-dgraph (SKIPPED)
Datasource: graph/dgraph

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-kv-nats (SKIPPED)
Datasource: kv/nats

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-opentsdb (SKIPPED)
Datasource: timeseries/opentsdb

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-pubsub-gcp-subscriber (SKIPPED)
Datasource: pubsub/gcp_pubsub (emulator, emulator)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |

### zero-pubsub-sqs-subscriber (SKIPPED)
Datasource: pubsub/sqs (emulator, emulator)

| Status | Check | Detail |
|---|---|---|
| — | no checks recorded | |


## Framework probes

### Allocation probe (GET /ping → pong)

| backing | allocs/req | bytes/req | latency/req ns | alloc-time/req ns | dispatch-only/req ns | leaked |
|---|---|---|---|---|---|---|
| fallback | 20.00 | 13615 | 61170.6 | 4281.1 | 56889.5 | 0 bytes OK |

top call-sites (alloc-probe-fallback.json):

| site | count/req | bytes/req |
|---|---|---|
| 0x1927694 | 4.00 | 8448 |
| 0x1926e34 | 1.00 | 3136 |
| 0x141d2e7 | 1.00 | 768 |
| 0x141d013 | 1.00 | 256 |
| 0x141de4e | 1.00 | 248 |

### Route probe (literal static routes)

- routes: 1000
- registration allocs: 9
- registration bytes: 625680
- bytes/route: 625.7
- route match time: 547.94 ns/req
- match-time allocs: 0
