# RHCloud1 备份说明

本仓库是 [cedar2025/Xboard](https://github.com/cedar2025/Xboard) 的备份 fork，目的是在原作者删库后仍能独立搭建。所有依赖原作者的地址都已改为 RHCloud1：

| 用途 | 原地址 | 备份地址 |
|---|---|---|
| 面板源码（Dockerfile 构建时 clone） | cedar2025/Xboard | RHCloud1/Xboard |
| 后台前端（子模块 public/assets/admin） | cedar2025/xboard-admin-dist | RHCloud1/xboard-admin-dist |
| Docker 镜像 | ghcr.io/cedar2025/xboard | ghcr.io/rhcloud1/xboard |
| 后台“检查更新” | api.github.com/repos/cedar2025/xboard | api.github.com/repos/RHCloud1/Xboard |
| 机器节点一键安装（MachineController） | cedar2025/xboard-node | RHCloud1/Xboard-Node（含 release 二进制） |
| Xboard-Node 依赖的内核 fork | cedar2025/sing-box、cedar2025/Xray-core | RHCloud1/sing-box、RHCloud1/Xray-core |

Xboard-Node 的 release：v1.0.2、v1.10–v1.13 是原作者二进制的原样存档（sha256 与原版一致，但其中 xbctl 的升级地址仍指向 cedar2025）；`v1.13-rhcloud1` 由本 fork 的 CI 从 v1.13 加地址修改编译，设为 Latest，安装脚本默认装它。

Docker 镜像由 `.github/workflows/docker-publish.yml` 在 push 到 master 时构建（amd64 + arm64），按 `latest`、`new` 和短 commit 打标签。

Xboard-Node 的 `go.mod` 已 replace 到 `github.com/RHCloud1/sing-box` 和 `github.com/RHCloud1/Xray-core`，commit 与原作者 pin 的相同（源码逐文件比对一致）。Go 代码里的模块名 `github.com/cedar2025/xboard-node` 只是包名，不联网下载，不用改。

## 部署

与原版相同，见 README 的 Quick Start（`compose` 分支已指向 ghcr.io/rhcloud1/xboard）。

## 同步原作者更新

```bash
git remote add upstream https://github.com/cedar2025/Xboard
git fetch upstream
git merge upstream/master   # 冲突只会出现在上表这几处地址，保留 RHCloud1 的写法
git push origin master      # 触发镜像构建
```

不要在 Xboard、Xboard-Node 的 GitHub 页面上点 “Sync fork” 的 “Discard commits”，那会丢掉上表的地址修改；用上面的命令在本地合并。

后台前端（xboard-admin-dist 没有改动，可直接快进）：

```bash
git clone https://github.com/RHCloud1/xboard-admin-dist && cd xboard-admin-dist
git remote add upstream https://github.com/cedar2025/xboard-admin-dist
git fetch upstream && git merge --ff-only upstream/main && git push origin main
```

再在本仓库执行 `git submodule update --remote public/assets/admin` 并提交。
