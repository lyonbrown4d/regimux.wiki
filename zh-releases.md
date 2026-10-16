# 发布与验证

主维护及默认分支为 `main`，正常改动经 PR、评审和 `checks` 检查合入。禁止强推与删除主分支；仓库管理员保留维护应急旁路。`master` 保留为迁移前回退引用，不作为新改动目标。已有克隆可执行：

```sh
git fetch origin
git switch --track origin/main
git remote set-head origin -a
```

RegiMux 使用 GoReleaser，提供 [GitHub Releases](https://github.com/lyonbrown4d/regimux/releases) 和镜像。标签 `v*` 可触发 GitHub Actions；云端不可用时按[本地发布流程](https://github.com/lyonbrown4d/regimux/blob/main/docs/release.md)分阶段发布。

本地发布先固定干净源码与远端 tag，应用和 build 模块的测试、lint、构建、打包均在容器中执行，宿主机负责 Git、gh 与 Docker 编排。镜像可优先发布：先推固定版本，逐架构验证 `--version` 和 `/livez`，再更新滚动标签。附件先上传 Release 草稿，核对全部名称、大小、SHA-256 后正式公开。v1.3.5 使用 Go 1.27.2、GoReleaser 2.17.0、UPX 5.2.1。

## 镜像

GHCR 与 Docker Hub 同时提供 `linux/amd64`、`linux/arm64`：

```sh
docker pull ghcr.io/lyonbrown4d/regimux:1.3.5
docker pull lyonbrown4d/regimux:1.3.5
```

两个仓库都提供 `1.3.5`、`v1.3.5`、`1.3.5-alpine`、`v1.3.5-alpine`、`latest`、`alpine`；Debian 使用 `1.3.5-debian`、`v1.3.5-debian`、`latest-debian`、`debian`。默认是 Alpine。回退时拉取明确的旧版本标签，并按原部署方式重建服务。

## 附件与验收

标准发布共 13 个附件：Linux/macOS 的 amd64、arm64 `tar.gz`，Windows 两架构 `zip` 和独立 `exe`，Linux 两架构 `deb`、`rpm`，以及 `checksums.txt`。Linux 二进制使用 UPX 压缩。安装包布局为 `/usr/bin/regimuxd`、`/etc/regimux/regimux.hcl`、`/lib/systemd/system/regimuxd.service`、`/var/lib/regimux`。

v1.3.5 的 Maven 修复、全应用测试、Maven race、lint 与 std/Fiber HTTP 验收见[容器验收报告](https://github.com/lyonbrown4d/regimux/blob/v1.3.5/tests/integration/acceptance/ACCEPTANCE-20261016-ISSUE5.md)。容器内合成时延不代表生产 SLA。macOS/Windows 完成交叉构建与归档核对，原生运行验证需在对应系统执行。