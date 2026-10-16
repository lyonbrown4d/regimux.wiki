# RegiMux 中文 Wiki

RegiMux 是面向研发和 CI 的只读依赖代理，支持 container registry、Go、npm、PyPI、Maven 和 dist。本文档覆盖运行配置、模块边界、共享存储、后台任务、发布与运维。

主维护分支为 [`main`](https://github.com/lyonbrown4d/regimux/tree/main)，本轮核对源码为 [`5fd7031`](https://github.com/lyonbrown4d/regimux/tree/5fd70310a359174cdd5d7e2e85c8718b29d079d1)。`master` 保留为迁移前的回退引用。维护入口为[仓库 Issues](https://github.com/lyonbrown4d/regimux/issues)。

- [中文文档首页](zh-README)：能力范围和入门入口。
- [使用指南](zh-usage)、[配置](zh-configuration)、[Compose 部署](zh-compose)。
- [设计与模块边界](zh-design)、[存储与外部依赖](zh-storage)。
- [调度器与凌晨清理](zh-scheduler)、[认证](zh-auth)、[Admin 运维](zh-admin)。
- [性能与资源基线](zh-performance)、[发布与容器验证](zh-releases)、[Roadmap](zh-roadmap)。

v1.3.5 的 Maven 慢缓存写入修复及 std/Fiber 容器验收见[验收报告](https://github.com/lyonbrown4d/regimux/blob/v1.3.5/tests/integration/acceptance/ACCEPTANCE-20261016-ISSUE5.md)。统一清理覆盖全部生态，默认北京时间凌晨 03:00 执行，也可从 Admin API 手动触发，详见[调度器](zh-scheduler)。

英文文档：[English documentation](en-README)。