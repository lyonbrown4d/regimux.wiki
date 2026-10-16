# Scheduler

RegiMux uses `gocron` for dependency proxy background jobs and a worker pool for bounded asynchronous work.

## Jobs

Current jobs:

- dependency cache cleanup and object capacity control
- runtime-declared `probe` jobs
- runtime-declared `prefetch` jobs
- runtime-declared `manifest_refresh` jobs (manifest-only warmup where applicable)

When Redis or Valkey is configured, scheduler jobs can use distributed locks to avoid duplicate work across replicas. Probe jobs also publish endpoint health into Redis/Valkey hot state, while SQL metadata remains the durable source of truth.

The scheduler does not own ecosystem-specific dependency fetch logic. Ecosystem modules register runtimes through `dix`, each runtime advertises `ecosystem.JobSpec` values through `JobProvider`, and the scheduler only translates those specs into `gocron` jobs. Container, Go, npm, PyPI, Maven, and dist can add or remove ecosystem-specific background work without changing scheduler orchestration.

## Cleanup

One scheduler entry delegates logical package grouping to each ecosystem's cleanup SPI: container, Go, npm, PyPI, Maven, and dist. It removes selected metadata groups together, then sweeps shared objects only when no metadata references remain. Maven release JARs, POMs, checksums and signatures are evicted together. PyPI groups each file with matching metadata and known sidecars; project indexes stay separate and opaque filenames do not imply release groups.

The default schedule is daily at 03:00 China Standard Time, retaining groups used within seven days:

```hcl
scheduler {
  cleanup {
    enabled = true
    cron = "0 3 * * *"
    timezone = "Asia/Shanghai"
    unused_for = "168h"
    max_deletes = 1000
    max_bytes = 10737418240
    target_bytes = 8589934592
  }
}
```

A positive `interval` overrides cron for compatibility. Review plans with `dry_run = true`. `max_scan` counts logical groups, and `max_deletes` bounds candidate objects while allowing one oversized group to finish. Zero `max_scan` or `max_bytes` leaves that limit unbounded. Freshness TTL is independent of idle retention.

The same job supports local and S3-compatible storage and deletes only unreferenced keys under the configured prefix. Disable bucket lifecycle expiry for the RegiMux cache prefix so metadata and objects stay coordinated. For multiple replicas, configure Redis/Valkey, the scheduler distributed lock, and `scheduler.cleanup.distributed = true`. Access and references are checked again before deletion; writes racing with that final check may need a refetch.

Trigger the same all-ecosystem cleanup through the Admin API:

```sh
curl -X POST -H 'Accept: application/json' http://localhost:8080/admin/scheduler/cleanup
```

Supply configured admin Basic credentials and any required CSRF cookie/token. Scheduling returns `202 Accepted` with `{"status":"accepted","scope":"all"}`; the existing Admin form still returns HTML.
## Mirror Probing

Runtimes that implement `probe` can schedule mirror health checks and persist endpoint health. Container aliases use this for latency-aware blob mirror selection:

```hcl
container {
  hub {
    blob {
      mirror_policy = "latency"
      top_n = 3
      max_concurrent_attempts = 1
    }

    probe {
      enabled = true
      interval = "30s"
      timeout = "3s"
      cooldown = "2m"
      jitter = "5s"
    }
  }
}
```

Container blob fetches prefer healthy low-latency endpoints. Failing endpoints enter cooldown windows, and content mismatches can downgrade an endpoint.

Go, npm, PyPI, Maven, and dist aliases can enable the same endpoint reachability probe:

```hcl
npm {
  default {
    registry = "https://registry.npmjs.org"
    mirrors = ["https://registry.npmmirror.com"]

    probe {
      enabled = true
      interval = "1m"
      timeout = "3s"
      cooldown = "2m"
      jitter = "10s"
    }
  }
}
```

Endpoint health is stored in SQL metadata and, when the cache backend is Redis or Valkey, mirrored into a hot state index made of endpoint Hash records plus alias-level Set and ZSet indexes. Dependency ecosystem probe records use scoped metadata aliases such as `npm/default`, so they do not collide with container aliases.

## Predictive Prefetch

Runtimes that implement `prefetch` can schedule cache warming. Container prefetch predicts likely next tags from pull history, then warms manifests and referenced blobs through the same cache path as client pulls. Go, npm, PyPI, Maven, and dist currently implement recent-pull rewarming: once an artifact has been requested by a client, scheduled prefetch can refresh that exact artifact through the ecosystem proxy cache path.

```hcl
scheduler {
  prefetch {
    enabled = true
    interval = "30m"
    min_pull_count = 2
    max_candidates_per_repo = 3
    max_version_distance = 5
    max_bytes = 0
    max_tasks = 0
    max_repositories = 0
    failure_backoff = "1h"
    retry_window = "24h"
  }
}
```

Runs and outcomes are stored in metadata and can be viewed from Admin UI. Dependency ecosystem prefetch records use scoped aliases such as `go/default` or `npm/default`; version prediction for npm/PyPI/Maven/Go is intentionally left as a later ecosystem-specific layer.

## Lockfile Warm Planning

`internal/dependencyproxy/prefetch` provides the first lockfile and manifest warm-planning layer. It parses dependency inputs into existing manual-sync coordinates instead of introducing a second fetch path, so each warm still goes through the same ecosystem service and object-store metadata contract as a client request.

The parser currently recognizes container image refs and OCI descriptor JSON, `go.sum`, `package-lock.json`, `requirements.txt`, and `pom.xml`. This package is an internal execution boundary for future Admin/API/CLI entry points; it does not expose a standalone HTTP endpoint yet.

## Manifest Refresh

Manifest refresh runs the same prefetch scheduling pipeline, but in manifest-only mode. It only fetches manifest metadata (including index child manifests) and does not download blob content. This is useful for keeping repository manifest metadata fresh across aliases and mirrors without bandwidth cost of full blob prefetch.

```hcl
scheduler {
  manifest_refresh {
    enabled = true
    interval = "30m"
    distributed = true

    ecosystems {
      container {
        interval = "10m"
      }

      go {
        enabled = false
      }
    }
  }
}
```

When `ecosystems` is omitted, one manifest refresh job covers every runtime with prefetch support. When `ecosystems` is present, each runtime gets its own effective schedule: unspecified fields inherit from the top-level `manifest_refresh` block, and `enabled = false` disables that ecosystem.

## Recent-Pull Refresh

Client-facing service APIs stay cache-first. When a request hits local cache, including stale metadata, the service publishes `artifact.pulled` instead of forcing upstream refresh inline. The scheduler stores a refresh intent in metadata and deduplicates by `(ecosystem, kind, alias, repository, reference, accept)` for `scheduler.refresh.window`.

```hcl
scheduler {
  refresh {
    enabled = true
    window = "10m"
    distributed = true
  }
}
```

The default window is 10 minutes. If the same artifact is pulled 100 times inside that window, only one due refresh intent is consumed. After the window expires and the intent has been consumed, a later pull can create the next refresh intent.

## Worker Pool

```hcl
worker {
  probe_concurrency = 16
  prefetch_concurrency = 8
}
```

Set these values based on upstream rate limits, object store bandwidth, and available CPU/network capacity.
