# Performance and Resource Baseline

This page records one reproducible RegiMux integration and load-test baseline. It is intended for trend analysis and resource-hotspot discovery, not as a production capacity limit.

## Test Snapshot

| Item | Value |
| --- | --- |
| Date | 2026-07-15 |
| Source commit | [934e2bd](https://github.com/lyonbrown4d/regimux/tree/934e2bd) |
| Metadata store | SQLite |
| Cache state | Fresh volume and cold cache |
| Load profile | k6 smoke |
| Maximum concurrency | 4 VUs |
| Load window | About 198 seconds |
| Resource sampling | 100 Docker stats samples |
| Docker CPUs | 16 logical CPUs |
| Docker memory limit | 30.14 GiB |

Resource measurements cover only the RegiMux container. Redis, Docker-in-Docker, and k6 are excluded.

## Validation

All of the following commands passed:

    go test ./...
    golangci-lint run ./...
    task integration
    task stress:smoke

The integration suite covered container, Go modules, npm, PyPI, and Maven clients. The complete integration run took about 4 minutes 42 seconds.

## k6 Smoke Results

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

The overall p95 is influenced by a large number of lightweight health, tags/list, and referrers requests. Use scenario-specific p95 and p99 values when evaluating an individual protocol path.

## RegiMux Container Resources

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

The container had zero restarts and was not OOM-killed.

## Interpretation

- CPU and memory headroom remained high under the Smoke profile.
- The dominant resource costs were network transmission for artifact responses and storage writes from the artifact cache and SQLite.
- The two cold-request scenarios reserve 45-second scheduling windows, so average CPU includes long low-load periods. CPU p95 and peak are more useful for concurrent phases.
- A single run is only a baseline. Regression claims require repeated runs with the same hardware, image, upstreams, and cache state.
- Use the load or stress profile, rather than smoke, to estimate capacity limits.

## Reproduction

Run complete validation:

    task integration
    task stress:smoke

Run the higher load profile:

    task stress

Compare SQLite, MySQL, and Postgres:

    task stress:databases
