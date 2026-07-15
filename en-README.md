# RegiMux Documentation

RegiMux is a read-only dependency proxy for development and CI environments. Clients configure Docker/containerd, Go, npm, PyPI, Maven, or generic binary distribution downloads to use RegiMux as their dependency endpoint; RegiMux forwards misses to configured upstreams, caches immutable artifacts, and keeps metadata for observability, cleanup, and background refresh.

Container registry, Go modules, npm, PyPI, Maven, and dist are first-class dependency ecosystems with independent configuration blocks, endpoint services, and runtime capabilities. The scheduler consumes runtime-declared jobs and capabilities instead of importing per-ecosystem orchestration logic.

## Start Here

- [Usage](en-usage): run released artifacts, configure clients to use RegiMux as a dependency proxy, use Admin UI, and run Docker Compose examples.
- [Configuration](en-configuration): config files, command-line overrides, environment variables, and dotenv.
- [Storage](en-storage): metadata drivers and object storage drivers.
- [Scheduler](en-scheduler): cleanup, capacity control, mirror probing, and predictive prefetch.
- [Authentication](en-auth): Docker login flow, configured users, and repository scopes.
- [Admin UI](en-admin): embedded admin pages and manual refresh.

## Reference

- [Design](en-design): architecture and protocol overview.
- [Performance and resource baseline](en-performance): integration validation, k6 Smoke results, and CPU, memory, and I/O samples.
- [Roadmap](en-roadmap): planned work and non-goals.
- [Releases](en-releases): CI, GoReleaser, packages, and Docker images.
- [Compose](en-compose): runnable Docker Compose examples.

Chinese documentation: [中文文档](zh-README)
