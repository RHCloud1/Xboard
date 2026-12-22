# RHCloud1 备份说明

本仓库是 [cedar2025/Xboard](https://github.com/cedar2025/Xboard) 的备份 fork，目的是原作者删库后仍能独立搭建。面板代码没有改，只把所有依赖原作者的地址改成了 RHCloud1。

## 相比原项目改了什么

**master / new-dev 分支**

| 用途 | 原地址 | 现在 | 文件 |
|---|---|---|---|
| 后台前端（子模块 `public/assets/admin`） | cedar2025/xboard-admin-dist | RHCloud1/xboard-admin-dist | `.gitmodules` |
| 构建镜像时 clone 的源码 | cedar2025/Xboard | RHCloud1/Xboard | `Dockerfile`（`REPO_URL`） |
| Docker 镜像 | ghcr.io/cedar2025/xboard | ghcr.io/rhcloud1/xboard | `compose.sample.yaml`、`compose.host.sample.yaml`、`compose.1panel.sample.yaml`、`compose.split.sample.yaml` |
| 后台“检查更新” | api.github.com/repos/cedar2025/xboard | api.github.com/repos/RHCloud1/Xboard | `app/Services/UpdateService.php` |
| 机器节点一键安装脚本 | cedar2025/xboard-node | RHCloud1/Xboard-Node | `app/Http/Controllers/V2/Admin/Server/MachineController.php` |
| 默认 sing-box 订阅模板的规则文件 | SagerNet/sing-geosite、sing-geoip | RHCloud1/RHCloud-V2BX 的 `rule-set` 分支 | `resources/rules/default.sing-box.json` |
| 安装文档里的 clone 地址 | cedar2025/Xboard | RHCloud1/Xboard | `README.md`、`docs/en/installation/*.md` |

**compose 分支**：`compose.yaml` 和几个 sample 的镜像改为 `ghcr.io/rhcloud1/xboard`。

不用改的：README 底部的 Star 统计图（纯展示）。

## 相关的 RHCloud1 仓库

| 仓库 | 原仓库 | 有无改动 |
|---|---|---|
| RHCloud1/Xboard（本仓库） | cedar2025/Xboard | 有，见上 |
| RHCloud1/xboard-admin-dist | cedar2025/xboard-admin-dist | 无 |
| RHCloud1/Xboard-Node（节点、一键安装、二进制 release） | cedar2025/Xboard-Node | 有，见它的 RHCLOUD-FORK.md |
| RHCloud1/sing-box、RHCloud1/Xray-core（Xboard-Node 用的内核） | cedar2025/sing-box、cedar2025/Xray-core | 无 |

Docker 镜像由 `.github/workflows/docker-publish.yml` 在 push 到 master 时构建（amd64 + arm64），按 `latest`、`new` 和短 commit 打标签。

## 部署

与原版相同，见 README 的 Quick Start（`compose` 分支已指向 ghcr.io/rhcloud1/xboard）。

## 如果把这个项目备份到其他账号或位置

假设新账号叫 `NEWOWNER`：

1. **复制仓库**：上表 5 个仓库都要复制，所有分支和标签都要推。Xboard-Node 的 release 二进制不会跟着仓库复制，要单独下载再上传（见 Xboard-Node 的说明）。
2. **改地址**：在本仓库 master、new-dev 分支，把上表“文件”一列里的 `RHCloud1` 换成 `NEWOWNER`。镜像地址必须全小写：`ghcr.io/newowner/xboard`。
3. **compose 分支**：`compose.yaml` 和几个 sample 的镜像地址同样替换。
4. **构建镜像**：推送 master 后由 `docker-publish.yml` 自动构建到 `ghcr.io/newowner/xboard`，第一次构建后要到 GitHub 的 Packages 页面把镜像设成 Public，否则别人拉不下来。
5. **Xboard-Node** 按它自己的 RHCLOUD-FORK.md 改。
6. 检查有没有漏改（每个分支都查）：`git grep -n -i rhcloud1`

## 同步原作者更新

```bash
git remote add upstream https://github.com/cedar2025/Xboard
git fetch upstream
git merge upstream/master   # 冲突只会出现在上表这几处地址，保留 RHCloud1 的写法
git grep -n -i cedar2025    # 新代码可能带进新的原作者地址，查到就改掉
git push origin master      # 触发镜像构建；不想构建就在提交信息里写 [skip ci]
```

不要在 GitHub 页面上点 “Sync fork” 的 “Discard commits”，那会丢掉上表的地址修改；用上面的命令在本地合并。

后台前端（xboard-admin-dist 没有改动，可直接快进）：

```bash
git clone https://github.com/RHCloud1/xboard-admin-dist && cd xboard-admin-dist
git remote add upstream https://github.com/cedar2025/xboard-admin-dist
git fetch upstream && git merge --ff-only upstream/main && git push origin main
```

再在本仓库执行 `git submodule update --remote public/assets/admin` 并提交。
