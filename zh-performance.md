# 性能与资源基线

本页记录可复现的 RegiMux 集成测试、负载测试、微基准与资源基线。数据用于观察趋势和发现热点，不代表生产容量上限。

## 完整验证快照（2026-07-15）

| 项目 | 值 |
| --- | --- |
| 源提交 | [b73579d](https://github.com/lyonbrown4d/regimux/tree/b73579d) |
| 主机 | Windows/amd64，AMD Ryzen 7 9800X3D 8-Core |
| 元数据存储 | SQLite、MySQL、Postgres |
| 协议客户端 | Container、Go modules、npm、PyPI、Maven |
| 压测配置 | k6 load |
| 核心测试耗时 | 约 42 分 14 秒 |
| 包含环境清理的总耗时 | 约 43 分钟 |
| 资源采样 | 本轮 load 测试未采集 |

以下命令均通过：

~~~sh
task integration:down
task integration:databases
task integration:replicas:databases
task stress:databases
go test -run '^$' -bench . -benchmem ./...
task integration:down
~~~

| 验证阶段 | 结果 | 耗时 |
| --- | --- | ---: |
| SQLite、MySQL、Postgres 集成测试 | 通过 | 579.7 秒 |
| 共享缓存双副本测试 | 通过 | 334.7 秒 |
| SQLite、MySQL、Postgres k6 load 测试 | 通过，失败率 0.00% | 1600.5 秒 |
| 全部 Go 微基准 | 通过 | 19.1 秒 |

所有生态客户端均以退出码 0 完成。

## 共享缓存双副本验证

| 元数据存储 | 首次请求 | 首次耗时 | 第二次请求 | 第二次耗时 | 上游 blob GET 次数 |
| --- | --- | ---: | --- | ---: | ---: |
| SQLite | miss | 0.851 秒 | hit | 0.917 秒 | 1 |
| MySQL | miss | 0.853 秒 | hit | 0.915 秒 | 1 |
| Postgres | miss | 0.932 秒 | hit | 1.015 秒 | 1 |

该结果验证了两个 RegiMux 副本之间的缓存共享和请求去重。耗时只是功能测试观测值，不是延迟基准；第二次请求略慢属于未受控的运行噪声。

## k6 Load 结果

### 总体结果

| 元数据存储 | 请求数 | 请求速率 | 失败率 | 平均延迟 | p95 | p99 | 接收数据 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SQLite | 353,247 | 866.02 req/s | 0.00% | 13.23 ms | 13.57 ms | 386.43 ms | 3.85 GiB |
| MySQL | 375,160 | 916.99 req/s | 0.00% | 12.45 ms | 16.41 ms | 327.46 ms | 4.48 GiB |
| Postgres | 366,169 | 893.29 req/s | 0.00% | 12.82 ms | 10.73 ms | 336.54 ms | 4.12 GiB |

### 各场景 p95

| 场景 | SQLite | MySQL | Postgres |
| --- | ---: | ---: | ---: |
| container blob 冷请求 | 2511.67 ms | 2475.95 ms | 2545.48 ms |
| container blob 热命中 | 245.01 ms | 228.53 ms | 348.82 ms |
| 相同 digest 并发请求 | 631.66 ms | 507.54 ms | 595.89 ms |
| container manifest 冷请求 | 2012.95 ms | 1610.97 ms | 509.69 ms |
| container manifest 热命中 | 13.88 ms | 10.17 ms | 8.39 ms |
| 多仓库混合请求 | 491.47 ms | 388.85 ms | 446.37 ms |
| container referrers/tags | 0.78 ms | 0.74 ms | 0.80 ms |
| 健康检查 | 0.28 ms | 0.28 ms | 0.26 ms |
| Maven 热命中 | 228.32 ms | 193.77 ms | 207.28 ms |
| 多生态混合请求 | 572.52 ms | 467.20 ms | 831.21 ms |
| npm metadata | 228.16 ms | 195.78 ms | 273.14 ms |
| npm tarball | 229.51 ms | 197.57 ms | 197.99 ms |
| PyPI simple | 232.80 ms | 225.22 ms | 207.52 ms |
| PyPI wheel | 274.39 ms | 219.00 ms | 203.11 ms |

### 重点场景吞吐

| 场景 | SQLite | MySQL | Postgres |
| --- | ---: | ---: | ---: |
| container blob 热命中 | 3.39 req/s | 3.86 req/s | 2.93 req/s |
| 相同 digest 并发请求 | 3.05 req/s | 3.63 req/s | 3.57 req/s |
| container manifest 热命中 | 34.21 req/s | 43.47 req/s | 43.18 req/s |
| 多仓库混合请求 | 29.60 req/s | 35.76 req/s | 32.52 req/s |
| container referrers/tags | 573.68 req/s | 603.67 req/s | 584.19 req/s |
| 多生态混合请求 | 12.81 req/s | 14.56 req/s | 9.59 req/s |

本轮 MySQL 总体吞吐最高，比 SQLite 高 5.9%，同时平均延迟和 p99 最低。Postgres 的总体 p95 最低，但多生态混合请求 p95 明显更高。冷请求主要受上游和网络行为影响。每种存储的冷 manifest 场景只有一个样本，不能据此判断性能回归。

完整生成产物位于：

~~~text
tests/stress/reports/regimux-stress-sqlite-load.json
tests/stress/reports/regimux-stress-mysql-load.json
tests/stress/reports/regimux-stress-postgres-load.json
tests/stress/reports/regimux-stress-load-comparison.md
tests/stress/reports/regimux-stress-load-comparison.json
~~~

## Go 微基准

| Benchmark | 迭代次数 | 单次耗时 | 单次分配字节 | 单次分配次数 | 附加指标 |
| --- | ---: | ---: | ---: | ---: | ---: |
| cleanup 容量回收规划 | 369 | 3,174,114 ns | 2,418,120 B | 35,356 | - |
| manifest mirror 选择 | 12,654 | 93,611 ns | 100,580 B | 231 | - |
| blob mirror 选择 | 13,542 | 89,711 ns | 100,886 B | 233 | - |
| 限制长度的 body 读取 | 93,475 | 14,222 ns | 138,186 B | 18 | 4608.00 MB/s |

这些数据来自单次运行，没有 before/after 基线、重复样本或 benchstat 统计，只能描述当前实现，不能证明性能提升或回退。cleanup benchmark 还会在计时迭代内输出 INFO 日志，这会引入噪声；在据此做优化决策前，应优先隔离日志影响。

## 历史 Smoke 资源基线

该基线使用源提交 [934e2bd](https://github.com/lyonbrown4d/regimux/tree/934e2bd)、全新 SQLite volume、4 VU、约 198 秒负载窗口和 100 个 Docker stats 样本。Docker 提供 16 个逻辑核和 30.14 GiB 内存上限。资源数据只统计 RegiMux 容器，不包含 Redis、Docker-in-Docker 和 k6 容器。

### Smoke 流量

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

### RegiMux 容器资源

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

容器重启次数为 0，未发生 OOM。Smoke 负载下 CPU 和内存余量较大；制品响应产生的网络发送，以及 artifact cache 和 SQLite 写盘，是主要资源消耗。

## 解释边界

- 单次运行只能作为基线，不构成有统计显著性的对比。
- 元数据存储结果同时受到协议流量比例、上游耗时、网络和调度器影响，不是隔离的数据库微基准。
- 整体 p95 受大量健康检查、tags/list 和 referrers 轻量请求影响；协议路径判断应查看对应场景的百分位。
- 最新 load 矩阵未采集 CPU、内存、PID、网络和块 I/O，不能把历史 Smoke 资源数据归因到本轮 load。
- 性能结论需要在相同硬件、镜像、上游、缓存状态和后台负载下重复运行，再进行统计比较。

## 复现

运行三种元数据存储的完整集成矩阵：

~~~sh
task integration:databases
task integration:replicas:databases
~~~

运行三种元数据存储的完整负载矩阵：

~~~sh
task stress:databases
~~~

采集现有 Smoke 资源基线：

~~~sh
task stress:smoke
~~~

运行全部 Go 微基准：

~~~sh
go test -run '^$' -bench . -benchmem ./...
~~~
