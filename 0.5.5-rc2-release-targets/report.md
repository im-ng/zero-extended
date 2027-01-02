# zero-soak report (gate)

generated: 2027-01-02 10:41:24 UTC · build: 67
framework: zero @ 0.5.5-rc2-release-targets (45267f61) · https://gitea.pi/ng/zero.git

**FAIL** — 35 services, 34 pass, 1 fail, 0 missing.


## Framework probes (hot-path micro-benchmark)

| Metric | Value |
|---|---|
| allocs / request | 20.00 |
| bytes / request | 13615 |
| alloc leak | 0 bytes OK |
| route-match allocs | 0 |
| route match time | 550.39 ns |

_Dispatch/routing internals — not application throughput._

| Service | Datasource | Status | Port | Backends | Chaos | Checks | RSS growth | Links | TLS |
|---|---|---|---|---|---|---|---|---|---|
| zero-opentsdb | timeseries/opentsdb | FAIL | 8080 | opentsdb | no | 3/3 | 2120 KiB | <a href="logs/zero-opentsdb.log">log</a> · <a href="logs/zero-opentsdb.vmrss.txt">rss</a> | — |
| zero-arango | nosql/arangodb | PASS | 8080 | arango | no | 8/0 | 3220 KiB | <a href="logs/zero-arango.log">log</a> · <a href="logs/zero-arango.vmrss.txt">rss</a> | — |
| zero-auth | — | PASS | 8080 | — | no | 3/0 | 3200 KiB | <a href="logs/zero-auth.log">log</a> · <a href="logs/zero-auth.vmrss.txt">rss</a> | — |
| zero-autocrud | sql/sqlite | PASS | 8082 | — | no | 3/0 | 5044 KiB | <a href="logs/zero-autocrud.log">log</a> · <a href="logs/zero-autocrud.vmrss.txt">rss</a> | — |
| zero-basic-secure | sql/postgres (TLS) | PASS | 8080 | postgres | yes | 5/0 | 11480 KiB | <a href="logs/zero-basic-secure.log">log</a> · <a href="logs/zero-basic-secure.vmrss.txt">rss</a> | 🔒 |
| zero-circuitbreaker | — | PASS | 9090 | zero-auth-oauth | yes | 6/0 | 6168 KiB | <a href="logs/zero-circuitbreaker.log">log</a> · <a href="logs/zero-circuitbreaker.vmrss.txt">rss</a> | — |
| zero-clickhouse | sql/clickhouse | PASS | 8080 | clickhouse | no | 6/0 | 5964 KiB | <a href="logs/zero-clickhouse.log">log</a> · <a href="logs/zero-clickhouse.vmrss.txt">rss</a> | — |
| zero-couchbase | nosql/couchbase | PASS | 8080 | couchbase | no | 8/0 | 2792 KiB | <a href="logs/zero-couchbase.log">log</a> · <a href="logs/zero-couchbase.vmrss.txt">rss</a> | — |
| zero-dgraph | graph/dgraph | PASS | 8080 | dgraph | no | 5/0 | 2460 KiB | <a href="logs/zero-dgraph.log">log</a> · <a href="logs/zero-dgraph.vmrss.txt">rss</a> | — |
| zero-duckdb | sql/duckdb | PASS | 8083 | — | no | 3/0 | 6284 KiB | <a href="logs/zero-duckdb.log">log</a> · <a href="logs/zero-duckdb.vmrss.txt">rss</a> | — |
| zero-gcs | filestore/gcs (emulator, emulator) | PASS | 8080 | gcs | no | 4/0 | 5176 KiB | <a href="logs/zero-gcs.log">log</a> · <a href="logs/zero-gcs.vmrss.txt">rss</a> | — |
| zero-graphql | sql/postgres | PASS | 8080 | postgres | yes | 6/0 | 2204 KiB | <a href="logs/zero-graphql.log">log</a> · <a href="logs/zero-graphql.vmrss.txt">rss</a> | — |
| zero-hello-sqlite | sql/sqlite | PASS | 8084 | — | no | 3/0 | 6564 KiB | <a href="logs/zero-hello-sqlite.log">log</a> · <a href="logs/zero-hello-sqlite.vmrss.txt">rss</a> | — |
| zero-kv | kv/memory | PASS | 8080 | — | no | 7/0 | 2300 KiB | <a href="logs/zero-kv.log">log</a> · <a href="logs/zero-kv.vmrss.txt">rss</a> | — |
| zero-kv-nats | kv/nats | PASS | 8080 | nats | no | 7/0 | 3564 KiB | <a href="logs/zero-kv-nats.log">log</a> · <a href="logs/zero-kv-nats.vmrss.txt">rss</a> | — |
| zero-kv-redis | kv/redis | PASS | 8080 | redis | no | 7/0 | 2672 KiB | <a href="logs/zero-kv-redis.log">log</a> · <a href="logs/zero-kv-redis.vmrss.txt">rss</a> | — |
| zero-kv-sqlite | kv/sqlite | PASS | 8080 | — | no | 7/0 | 3728 KiB | <a href="logs/zero-kv-sqlite.log">log</a> · <a href="logs/zero-kv-sqlite.vmrss.txt">rss</a> | — |
| zero-meili | search/meilisearch | PASS | 8080 | meili | no | 7/0 | 7080 KiB | <a href="logs/zero-meili.log">log</a> · <a href="logs/zero-meili.vmrss.txt">rss</a> | — |
| zero-mongodb-secure | nosql/mongodb (TLS) | PASS | 8080 | mongodb | no | 9/0 | 3180 KiB | <a href="logs/zero-mongodb-secure.log">log</a> · <a href="logs/zero-mongodb-secure.vmrss.txt">rss</a> | 🔒 |
| zero-nosql-secure | nosql/cassandra (TLS) | PASS | 8080 | cassandra | no | 6/0 | 2908 KiB | <a href="logs/zero-nosql-secure.log">log</a> · <a href="logs/zero-nosql-secure.vmrss.txt">rss</a> | 🔒 |
| zero-pubsub-gcp-subscriber | pubsub/gcp_pubsub (emulator, emulator) | PASS | 8080 | gcp | no | 6/0 | 2320 KiB | <a href="logs/zero-pubsub-gcp-subscriber.log">log</a> · <a href="logs/zero-pubsub-gcp-subscriber.vmrss.txt">rss</a> | — |
| zero-pubsub-kafka-subscriber | pubsub/kafka | PASS | 8080 | kafka | no | 6/0 | 4644 KiB | <a href="logs/zero-pubsub-kafka-subscriber.log">log</a> · <a href="logs/zero-pubsub-kafka-subscriber.vmrss.txt">rss</a> | — |
| zero-pubsub-mqtt-subscriber | pubsub/mqtt | PASS | 8080 | mosquitto | no | 6/0 | 2248 KiB | <a href="logs/zero-pubsub-mqtt-subscriber.log">log</a> · <a href="logs/zero-pubsub-mqtt-subscriber.vmrss.txt">rss</a> | — |
| zero-pubsub-sqs-subscriber | pubsub/sqs (emulator, emulator) | PASS | 8080 | sqs | no | 6/0 | 4664 KiB | <a href="logs/zero-pubsub-sqs-subscriber.log">log</a> · <a href="logs/zero-pubsub-sqs-subscriber.vmrss.txt">rss</a> | — |
| zero-pubsub-subscriber | pubsub/nats | PASS | 8080 | nats | no | 6/0 | 4624 KiB | <a href="logs/zero-pubsub-subscriber.log">log</a> · <a href="logs/zero-pubsub-subscriber.vmrss.txt">rss</a> | — |
| zero-ratelimit | — | PASS | 8080 | postgres | yes | 6/0 | 2656 KiB | <a href="logs/zero-ratelimit.log">log</a> · <a href="logs/zero-ratelimit.vmrss.txt">rss</a> | — |
| zero-redis | kv/redis | PASS | 8080 | redis | yes | 5/0 | 3008 KiB | <a href="logs/zero-redis.log">log</a> · <a href="logs/zero-redis.vmrss.txt">rss</a> | — |
| zero-s3 | filestore/s3 | PASS | 8080 | rustfs | yes | 6/0 | 3592 KiB | <a href="logs/zero-s3.log">log</a> · <a href="logs/zero-s3.vmrss.txt">rss</a> | — |
| zero-search | search/solr | PASS | 8080 | solr | no | 6/0 | 5860 KiB | <a href="logs/zero-search.log">log</a> · <a href="logs/zero-search.vmrss.txt">rss</a> | — |
| zero-sql-secure | sql/mysql | PASS | 8080 | mysql | yes | 11/0 | 3920 KiB | <a href="logs/zero-sql-secure.log">log</a> · <a href="logs/zero-sql-secure.vmrss.txt">rss</a> | — |
| zero-sqlite | sql/sqlite | PASS | 8081 | — | no | 3/0 | 4988 KiB | <a href="logs/zero-sqlite.log">log</a> · <a href="logs/zero-sqlite.vmrss.txt">rss</a> | — |
| zero-timeseries | timeseries/influxdb | PASS | 8080 | influx | no | 5/0 | 2456 KiB | <a href="logs/zero-timeseries.log">log</a> · <a href="logs/zero-timeseries.vmrss.txt">rss</a> | — |
| zero-vault-pg | sql/postgres | PASS | 8080 | postgres, vault | no | 5/0 | 3380 KiB | <a href="logs/zero-vault-pg.log">log</a> · <a href="logs/zero-vault-pg.vmrss.txt">rss</a> | — |
| zero-websocket | — | PASS | 8080 | — | no | 3/0 | 0 KiB | <a href="logs/zero-websocket.log">log</a> · <a href="logs/zero-websocket.vmrss.txt">rss</a> | — |
| zero-ws-client | — | PASS | 8080 | — | no | 3/0 | 24 KiB | <a href="logs/zero-ws-client.log">log</a> · <a href="logs/zero-ws-client.vmrss.txt">rss</a> | 🔒 |

## Details

### zero-opentsdb (FAIL)
Datasource: timeseries/opentsdb

**RSS**

| Metric | Value |
|---|---|
| Baseline | 214076 KiB |
| Overall RSS | 216196 KiB |
| dRss (growth) | 2120 KiB |

| Status | Check | Detail |
|---|---|---|
| FAIL | backend opentsdb not ready |  |
| PASS | health up |  |
| FAIL | opentsdb write point | status 500, expected [200]: {"error":"internal server error"} |
| FAIL | opentsdb query points | status 500, expected [200]: {"error":"internal server error"} |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-arango (PASS)
Datasource: nosql/arangodb

**RSS**

| Metric | Value |
|---|---|
| Baseline | 217484 KiB |
| Overall RSS | 220704 KiB |
| dRss (growth) | 3220 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | arango write user | status=200 |
| PASS | arango read user | status=200 |
| PASS | arango list users | status=200 |
| PASS | arango delete user | status=200 |
| PASS | arango read deleted user | status=404 |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-auth (PASS)
Datasource: —

**RSS**

| Metric | Value |
|---|---|
| Baseline | 212708 KiB |
| Overall RSS | 215908 KiB |
| dRss (growth) | 3200 KiB |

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
| Baseline | 218588 KiB |
| Overall RSS | 223632 KiB |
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
| Baseline | 212584 KiB |
| Overall RSS | 224064 KiB |
| dRss (growth) | 11480 KiB |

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
| Baseline | 214212 KiB |
| Overall RSS | 220380 KiB |
| dRss (growth) | 6168 KiB |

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
| Baseline | 216184 KiB |
| Overall RSS | 222148 KiB |
| dRss (growth) | 5964 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | clickhouse create user | status=200 |
| PASS | clickhouse get user | status=200 |
| PASS | clickhouse list users | status=200 |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-couchbase (PASS)
Datasource: nosql/couchbase

**RSS**

| Metric | Value |
|---|---|
| Baseline | 214984 KiB |
| Overall RSS | 217776 KiB |
| dRss (growth) | 2792 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | couchbase write user | status=200 |
| PASS | couchbase read user | status=200 |
| PASS | couchbase list users | status=200 |
| PASS | couchbase delete user | status=200 |
| PASS | couchbase read deleted user | status=404 |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-dgraph (PASS)
Datasource: graph/dgraph

**RSS**

| Metric | Value |
|---|---|
| Baseline | 214620 KiB |
| Overall RSS | 217080 KiB |
| dRss (growth) | 2460 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | dgraph mutate node | status=200 |
| PASS | dgraph query node | status=200 |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-duckdb (PASS)
Datasource: sql/duckdb

**RSS**

| Metric | Value |
|---|---|
| Baseline | 251200 KiB |
| Overall RSS | 257484 KiB |
| dRss (growth) | 6284 KiB |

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
| Baseline | 225824 KiB |
| Overall RSS | 231000 KiB |
| dRss (growth) | 5176 KiB |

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
| Baseline | 215708 KiB |
| Overall RSS | 217912 KiB |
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
| Baseline | 240376 KiB |
| Overall RSS | 246940 KiB |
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
| Baseline | 213284 KiB |
| Overall RSS | 215584 KiB |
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

### zero-kv-nats (PASS)
Datasource: kv/nats

**RSS**

| Metric | Value |
|---|---|
| Baseline | 275320 KiB |
| Overall RSS | 278884 KiB |
| dRss (growth) | 3564 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | kv natskv set | status=200 |
| PASS | kv natskv get | status=200 |
| PASS | kv natskv delete | status=200 |
| PASS | kv natskv get after delete | status=404 |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-kv-redis (PASS)
Datasource: kv/redis

**RSS**

| Metric | Value |
|---|---|
| Baseline | 213656 KiB |
| Overall RSS | 216328 KiB |
| dRss (growth) | 2672 KiB |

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
| Baseline | 219484 KiB |
| Overall RSS | 223212 KiB |
| dRss (growth) | 3728 KiB |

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
| Baseline | 214680 KiB |
| Overall RSS | 221760 KiB |
| dRss (growth) | 7080 KiB |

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
| Baseline | 219012 KiB |
| Overall RSS | 222192 KiB |
| dRss (growth) | 3180 KiB |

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
| Baseline | 218836 KiB |
| Overall RSS | 221744 KiB |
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

### zero-pubsub-gcp-subscriber (PASS)
Datasource: pubsub/gcp_pubsub (emulator, emulator)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 206056 KiB |
| Overall RSS | 208376 KiB |
| dRss (growth) | 2320 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | dep zero-pubsub-gcp-publisher up |  |
| PASS | health up |  |
| PASS | pubsub publish message | status=200 |
| PASS | pubsub receive message | found in zero-pubsub-gcp-subscriber.log |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-pubsub-kafka-subscriber (PASS)
Datasource: pubsub/kafka

**RSS**

| Metric | Value |
|---|---|
| Baseline | 211568 KiB |
| Overall RSS | 216212 KiB |
| dRss (growth) | 4644 KiB |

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
| Baseline | 207192 KiB |
| Overall RSS | 209440 KiB |
| dRss (growth) | 2248 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | dep zero-pubsub-mqtt-publisher up |  |
| PASS | health up |  |
| PASS | pubsub publish message | status=200 |
| PASS | pubsub receive message | found in zero-pubsub-mqtt-subscriber.log |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-pubsub-sqs-subscriber (PASS)
Datasource: pubsub/sqs (emulator, emulator)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 206256 KiB |
| Overall RSS | 210920 KiB |
| dRss (growth) | 4664 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | dep zero-pubsub-sqs-publisher up |  |
| PASS | health up |  |
| PASS | pubsub publish message | status=200 |
| PASS | pubsub receive message | found in zero-pubsub-sqs-subscriber.log |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-pubsub-subscriber (PASS)
Datasource: pubsub/nats

**RSS**

| Metric | Value |
|---|---|
| Baseline | 261472 KiB |
| Overall RSS | 266096 KiB |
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
| Baseline | 215884 KiB |
| Overall RSS | 218540 KiB |
| dRss (growth) | 2656 KiB |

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
| Baseline | 212764 KiB |
| Overall RSS | 215772 KiB |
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
| Baseline | 212060 KiB |
| Overall RSS | 215652 KiB |
| dRss (growth) | 3592 KiB |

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
| Baseline | 214888 KiB |
| Overall RSS | 220748 KiB |
| dRss (growth) | 5860 KiB |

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
| Baseline | 215140 KiB |
| Overall RSS | 219060 KiB |
| dRss (growth) | 3920 KiB |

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
| Baseline | 219152 KiB |
| Overall RSS | 224140 KiB |
| dRss (growth) | 4988 KiB |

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
| Baseline | 214688 KiB |
| Overall RSS | 217144 KiB |
| dRss (growth) | 2456 KiB |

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
| Baseline | 230008 KiB |
| Overall RSS | 233388 KiB |
| dRss (growth) | 3380 KiB |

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
Datasource: —

**RSS**

| Metric | Value |
|---|---|
| Baseline | 218992 KiB |
| Overall RSS | 219016 KiB |
| dRss (growth) | 24 KiB |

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
| fallback | 20.00 | 13615 | 60499.2 | 4235.4 | 56263.8 | 0 bytes OK |

top call-sites (alloc-probe-fallback.json):

| site | count/req | bytes/req |
|---|---|---|
| 0x1928b04 | 4.00 | 8448 |
| 0x19282a4 | 1.00 | 3136 |
| 0x141d2e7 | 1.00 | 768 |
| 0x141d013 | 1.00 | 256 |
| 0x141de4e | 1.00 | 248 |

### Route probe (literal static routes)

- routes: 1000
- registration allocs: 9
- registration bytes: 625680
- bytes/route: 625.7
- route match time: 550.39 ns/req
- match-time allocs: 0
