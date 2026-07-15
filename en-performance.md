# Performance and Resource Baseline

This page records reproducible RegiMux integration, load-test, microbenchmark, and resource baselines. The figures are intended for trend analysis and hotspot discovery, not as production capacity limits.

## Full Validation Snapshot (2026-07-15)

| Item | Value |
| --- | --- |
| Source commit | [b73579d](https://github.com/lyonbrown4d/regimux/tree/b73579d) |
| Host | Windows/amd64, AMD Ryzen 7 9800X3D 8-Core |
| Metadata stores | SQLite, MySQL, Postgres |
| Protocol clients | Container, Go modules, npm, PyPI, Maven |
| Load profile | k6 load |
| Core test time | About 42 minutes 14 seconds |
| Total time including cleanup | About 43 minutes |
| Resource sampling | Not collected during this load run |

The following commands passed:

~~~sh
task integration:down
task integration:databases
task integration:replicas:databases
task stress:databases
go test -run '^$' -bench . -benchmem ./...
task integration:down
~~~

| Validation stage | Result | Duration |
| --- | --- | ---: |
| SQLite, MySQL, and Postgres integration suites | Passed | 579.7 s |
| Shared-cache dual-replica suites | Passed | 334.7 s |
| SQLite, MySQL, and Postgres k6 load suites | Passed, 0.00% failures | 1600.5 s |
| All Go microbenchmarks | Passed | 19.1 s |

All ecosystem clients exited with code 0.

## Shared-Cache Replica Verification

| Metadata store | First request | First elapsed | Second request | Second elapsed | Upstream blob GETs |
| --- | --- | ---: | --- | ---: | ---: |
| SQLite | miss | 0.851 s | hit | 0.917 s | 1 |
| MySQL | miss | 0.853 s | hit | 0.915 s | 1 |
| Postgres | miss | 0.932 s | hit | 1.015 s | 1 |

This verifies cache sharing and request deduplication across two RegiMux replicas. The elapsed values are functional-test observations, not a latency benchmark; the second request being slightly slower is within uncontrolled run noise.

## k6 Load Results

### Overall

| Metadata store | Requests | Req/s | Failed | Average | p95 | p99 | Received |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SQLite | 353,247 | 866.02 | 0.00% | 13.23 ms | 13.57 ms | 386.43 ms | 3.85 GiB |
| MySQL | 375,160 | 916.99 | 0.00% | 12.45 ms | 16.41 ms | 327.46 ms | 4.48 GiB |
| Postgres | 366,169 | 893.29 | 0.00% | 12.82 ms | 10.73 ms | 336.54 ms | 4.12 GiB |

### Scenario p95

| Scenario | SQLite | MySQL | Postgres |
| --- | ---: | ---: | ---: |
| container blob cold | 2511.67 ms | 2475.95 ms | 2545.48 ms |
| container blob hot | 245.01 ms | 228.53 ms | 348.82 ms |
| same digest concurrent | 631.66 ms | 507.54 ms | 595.89 ms |
| container manifest cold | 2012.95 ms | 1610.97 ms | 509.69 ms |
| container manifest hot | 13.88 ms | 10.17 ms | 8.39 ms |
| multi-repository mixed | 491.47 ms | 388.85 ms | 446.37 ms |
| container referrers/tags | 0.78 ms | 0.74 ms | 0.80 ms |
| health | 0.28 ms | 0.28 ms | 0.26 ms |
| Maven hot | 228.32 ms | 193.77 ms | 207.28 ms |
| mixed ecosystems | 572.52 ms | 467.20 ms | 831.21 ms |
| npm metadata | 228.16 ms | 195.78 ms | 273.14 ms |
| npm tarball | 229.51 ms | 197.57 ms | 197.99 ms |
| PyPI simple | 232.80 ms | 225.22 ms | 207.52 ms |
| PyPI wheel | 274.39 ms | 219.00 ms | 203.11 ms |

### Selected scenario throughput

| Scenario | SQLite | MySQL | Postgres |
| --- | ---: | ---: | ---: |
| container blob hot | 3.39 req/s | 3.86 req/s | 2.93 req/s |
| same digest concurrent | 3.05 req/s | 3.63 req/s | 3.57 req/s |
| container manifest hot | 34.21 req/s | 43.47 req/s | 43.18 req/s |
| multi-repository mixed | 29.60 req/s | 35.76 req/s | 32.52 req/s |
| container referrers/tags | 573.68 req/s | 603.67 req/s | 584.19 req/s |
| mixed ecosystems | 12.81 req/s | 14.56 req/s | 9.59 req/s |

MySQL delivered the highest aggregate throughput, 5.9% above SQLite, and the lowest average and p99 latency in this run. Postgres had the lowest aggregate p95, but its mixed-ecosystem p95 was materially higher. Cold scenarios are dominated by upstream and network behavior. The cold manifest row had only one sample per store and must not be used for a regression claim.

The detailed generated artifacts are:

~~~text
tests/stress/reports/regimux-stress-sqlite-load.json
tests/stress/reports/regimux-stress-mysql-load.json
tests/stress/reports/regimux-stress-postgres-load.json
tests/stress/reports/regimux-stress-load-comparison.md
tests/stress/reports/regimux-stress-load-comparison.json
~~~

## Go Microbenchmarks

| Benchmark | Iterations | Time/op | Bytes/op | Allocs/op | Extra metric |
| --- | ---: | ---: | ---: | ---: | ---: |
| cleanup capacity-reclaim planning | 369 | 3,174,114 ns | 2,418,120 B | 35,356 | - |
| manifest mirror selection | 12,654 | 93,611 ns | 100,580 B | 231 | - |
| blob mirror selection | 13,542 | 89,711 ns | 100,886 B | 233 | - |
| limited body read | 93,475 | 14,222 ns | 138,186 B | 18 | 4608.00 MB/s |

These are single-run measurements without a before/after baseline, repeated samples, or benchstat; they characterize the current implementation but do not prove a regression or improvement. The cleanup benchmark also emits INFO logs inside measured iterations, which adds noise and makes it a priority for benchmark isolation before optimization decisions.

## Historical Smoke Resource Baseline

This earlier baseline used source commit [934e2bd](https://github.com/lyonbrown4d/regimux/tree/934e2bd), a fresh SQLite volume, 4 VUs, an approximately 198-second window, and 100 Docker stats samples. Docker exposed 16 logical CPUs and a 30.14 GiB memory limit. Resource measurements cover only the RegiMux container; Redis, Docker-in-Docker, and k6 are excluded.

### Smoke traffic

| Metric | Result |
| --- | ---: |
| Requests | 60,506 |
| Request rate | 311.59 req/s |
| Failed rate | 0.00% |
| Average latency | 4.19 ms |
| p95 | 2.94 ms |
| p99 | 206.88 ms |
| Data received | 1017.67 MiB |
| Warmup p95 | 3284.13 ms |
| Cold manifest latency | 674.76 ms |
| Cold blob p95 | 2370.08 ms |

### RegiMux container resources

| Metric | Average | p95 | Peak |
| --- | ---: | ---: | ---: |
| CPU, single-core scale | 13.62% | 41.18% | 88.33% |
| CPU, total 16-core capacity | 0.85% | - | 5.52% |
| Memory | 33.73 MiB | 47.89 MiB | 48.68 MiB |
| PIDs | 13.94 | - | 20 |

| I/O metric | Change during the load window |
| --- | ---: |
| Network receive | 49.44 MiB |
| Network transmit | About 1.00 GiB |
| Block read | 0 |
| Block write | About 1.27 GiB |

The container had zero restarts and was not OOM-killed. CPU and memory headroom remained high under this Smoke profile; network transmission and cache/SQLite writes were the dominant measured resource costs.

## Interpretation Limits

- A single run is a baseline, not a statistically significant comparison.
- Metadata-store results also include protocol mix, upstream timing, network behavior, and scheduler effects; they are not isolated database microbenchmarks.
- Overall p95 is weighted by many lightweight health, tags/list, and referrers requests. Use scenario-specific percentiles for protocol-path decisions.
- No CPU, memory, PID, network, or block-I/O samples were captured during the latest load matrix. Do not attribute the historical Smoke resource figures to the load run.
- Performance claims require repeated runs on the same hardware, image, upstreams, cache state, and background load, followed by statistical comparison.

## Reproduction

Run the complete three-store integration matrix:

~~~sh
task integration:databases
task integration:replicas:databases
~~~

Run the complete three-store load matrix:

~~~sh
task stress:databases
~~~

Capture the existing Smoke resource baseline:

~~~sh
task stress:smoke
~~~

Run all Go microbenchmarks:

~~~sh
go test -run '^$' -bench . -benchmem ./...
~~~
