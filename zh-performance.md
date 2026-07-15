# 性能与资源基线

本页记录一次可复现的 RegiMux 集成与压力测试基线。它用于观察趋势和发现资源热点，不代表生产容量上限。

## 测试快照

| 项目 | 值 |
| --- | --- |
| 日期 | 2026-07-15 |
| 源提交 | [934e2bd](https://github.com/lyonbrown4d/regimux/tree/934e2bd) |
| 元数据存储 | SQLite |
| 缓存状态 | 全新 volume，冷缓存 |
| 压测配置 | k6 smoke |
| 最大并发 | 4 VU |
| 负载窗口 | 约 198 秒 |
| 资源采样 | 100 个 Docker stats 样本 |
| Docker CPU | 16 个逻辑核 |
| Docker 内存上限 | 30.14 GiB |

资源数据只统计 RegiMux 容器，不包含 Redis、Docker-in-Docker 和 k6 容器。

## 验证结果

以下命令均通过：

    go test ./...
    golangci-lint run ./...
    task integration
    task stress:smoke

集成测试覆盖 container、Go modules、npm、PyPI 和 Maven 客户端。完整集成流程耗时约 4 分 42 秒。

## k6 Smoke 结果

| 指标 | 结果 |
| --- | ---: |
| 请求数 | 60,506 |
| 请求速率 | 311.59 req/s |
| 失败率 | 0.00% |
| 平均延迟 | 4.19 ms |
| p95 | 2.94 ms |
| p99 | 206.88 ms |
| 接收数据 | 1017.67 MiB |
| Warmup p95 | 3284.13 ms |
| 冷 manifest 延迟 | 674.76 ms |
| 冷 blob p95 | 2370.08 ms |

整体 p95 受大量健康检查、tags/list 和 referrers 轻量请求影响。评估具体协议路径时，应优先查看对应 scenario 的 p95 和 p99。

## RegiMux 容器资源

| 指标 | 平均 | p95 | 峰值 |
| --- | ---: | ---: | ---: |
| CPU，单核口径 | 13.62% | 41.18% | 88.33% |
| CPU，16 核总容量口径 | 0.85% | - | 5.52% |
| 内存 | 33.73 MiB | 47.89 MiB | 48.68 MiB |
| PIDs | 13.94 | - | 20 |

| I/O 指标 | 压测窗口增量 |
| --- | ---: |
| 网络接收 | 49.44 MiB |
| 网络发送 | 约 1.00 GiB |
| 块设备读取 | 0 |
| 块设备写入 | 约 1.27 GiB |

容器重启次数为 0，未发生 OOM。

## 结果解释

- Smoke 负载下 CPU 和内存余量较大。
- 主要资源消耗来自制品响应产生的网络发送，以及 artifact cache 和 SQLite 产生的写盘。
- 两个冷请求场景各保留 45 秒排程窗口，因此整体 CPU 平均值包含较长低负载区间；p95 和峰值更适合判断并发阶段。
- 单次结果只能作为基线。性能回归判断应保持相同硬件、镜像、上游和缓存状态，并进行多轮重复测量。
- 容量上限应使用 load 或 stress profile，而不是 smoke profile。

## 复现

运行完整验证：

    task integration
    task stress:smoke

运行更高负载：

    task stress

比较 SQLite、MySQL 和 Postgres：

    task stress:databases
