# zero-soak report (gate)

generated: 2026-11-30 12:22:53 UTC · build: 46
framework: zero @ main (1593b51f) · https://gitea.pi/ng/zero.git

**FAIL** — 2 services, 1 pass, 1 fail, 0 missing.


## Framework probes (hot-path micro-benchmark)

| Metric | Value |
|---|---|
| allocs / request | 20.00 |
| bytes / request | 13615 |
| alloc leak | 0 bytes OK |
| route-match allocs | 0 |
| route match time | 550.07 ns |

_Dispatch/routing internals — not application throughput._

| Service | Status | Port | Backends | Chaos | Checks | RSS growth | Links | TLS |
|---|---|---|---|---|---|---|---|---|
| zero-proto | FAIL | 8080 | postgres | no | 1/1 | — | <a href="logs/zero-proto.log">log</a> · <a href="logs/zero-proto.vmrss.txt">rss</a> | — |
| zero-vault-pg | PASS | 8080 | postgres, vault | no | 5/0 | 6072 KiB | <a href="logs/zero-vault-pg.log">log</a> · <a href="logs/zero-vault-pg.vmrss.txt">rss</a> | — |

## Details

### zero-proto (FAIL)

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| FAIL | server crashed during load (see /drone/src/soak/zero-proto.log) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate

### zero-vault-pg (PASS)

**RSS**

| Metric | Value |
|---|---|
| Baseline | 229552 KiB |
| Overall RSS | 235624 KiB |
| dRss (growth) | 6072 KiB |

| Status | Check | Detail |
|---|---|---|
| PASS | health up |  |
| PASS | vault: secrets injected from Vault at startup |  |
| PASS | vault: injected Postgres connection works (/users -> 200) |  |
| PASS | server survived load |  |
| PASS | RSS plateau (no leak) |  |

**Load applied:** loader=go-wrk, concurrency=5 (per route), duration_min=0.25, mode=gate


## Framework probes

### Allocation probe (GET /ping → pong)

| backing | allocs/req | bytes/req | latency/req ns | alloc-time/req ns | dispatch-only/req ns | leaked |
|---|---|---|---|---|---|---|
| fallback | 20.00 | 13615 | 60520.9 | 4084.4 | 56436.5 | 0 bytes OK |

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
- route match time: 550.07 ns/req
- match-time allocs: 0
