---
title: Linx Toolchain 多仓版本管理方案
---

[← 返回首页](../)

# Linx Toolchain 多仓版本管理方案

| 仓库 | 角色 |
| --- | --- |
| `linx-toolchain-build` | build repo— 编排组件、构建并发布工具链 |
| `llvm-project` | component repo — LLVM（Linx V5 后端 + Flang） |
| `linx-musl` | component repo — musl libc |
| `jemalloc` | component repo  — jemalloc |
| `linux` | component repo — Linux 内核 |
| `Linx-TileOP-API` | component repo — TileOP API |

## 1. 核心规则

1. 工具链的唯一对外版本号是构建仓的 tag，如 `v26.1.0`。
2. 构建 tag 锁定构建脚本与各组件的 commit，打包按这些 commit 拉源码，保证可追溯、可复现。
3. 发布的 tag 不可修改，重发必须用新版本号。

![构建 tag 附注](1.PNG)

## 2. 构建线与组件分支

每条构建线 = 构建仓的一个分支（如 `main`、`0.59`），该分支的 `scripts/init-src.sh` 用 `sync_repo` 声明「组件 → 仓库 → 分支」的映射。发版选哪条线，就用哪条线的映射；组件分支对用户透明、无需填写。

以 `main` 线为例（`scripts/init-src.sh`）：

```sh
sync_repo "llvm-project"    "https://github.com/LinxISA/llvm-project.git"    "dev-llvm15_56"
sync_repo "musl"            "https://github.com/LinxISA/linx-musl.git"        "linx"
sync_repo "jemalloc"        "https://github.com/LinxISA/jemalloc.git"         "linx"
sync_repo "linux-linxisa"   "https://github.com/LinxISA/linux.git"            "main"
sync_repo "Linx-TileOP-API" "https://github.com/LinxISA/Linx-TileOP-API.git"  "linx"
```

发版与分支策略：

- 发版时从主干拉 release 分支（如 `release/26.1`），在该分支打 tag 出版本；主干继续下个版本开发，发完后回合主干。
- tag 永久保留；release 分支发完后可删除，不影响追溯。

## 3. 组件仓要准备什么

- 要发布的代码已推送，且该构建线映射的组件分支存在。
- 仓库公开（发版工作流不带凭据 clone）。
- 想固定组件版本 → 在该组件仓打 tag。组件仓无需建 Release、无需传文件、无需打与构建仓同名的 tag。

## 4. 发版步骤

1. 选构建线（如 main / 0.59），确认该分支脚本已推送。
2. 定版本号（见 [版本号规则](#6-版本号规则)，不与已有 tag 重复）。
3. 在构建仓 Actions 运行 **Cut Release**，填 `build_tag`（必填）与组件 tag（选填）。

![Run workflow 表单](2.PNG)

4. 工作流解析各组件 commit 并打 tag、触发构建；解析结果可在 Job Summary 确认。

![Job Summary 预览表](3.PNG)

5. 到 Releases 页面核对产物与 commit 清单。

![Releases 页面](4.PNG)

输入项填法：

| 输入 | 填法 |
| --- | --- |
| build_tag | 必填，v 开头的新版本号 |
| 5 个组件 tag | 选填。留空=组件默认分支最新 commit；填写=组件仓中同名 tag（须在该构建线映射的组件仓中存在，否则报错）|

## 5. 权限

构建仓维护者需申请一个 PAT（Personal Access Token），赋予 `contents: write` 权限（能推 tag），存入构建仓 **Settings → Secrets and variables → Actions**，命名为 `BUILD_TAG_TOKEN`。Cut Release 工作流用它推送发版 tag。

## 6. 版本号规则

本规则适用于构建仓 tag。组件仓 tag 建议也按 `v<年>.<序号>.<补丁>` 命名，但不强制统一（各组件仓发版节奏不同）；组件仓 tag 作为固定某个 commit 的锚点。

`v.<年(2 位)>.<本年第几版>.<补丁号>`，如 `v26.1.0`。

| 位 | 规则 |
| --- | --- |
| 年 | 2 位，发布年份（26 = 2026） |
| 第几版 | 全年统一递增，每次发版 +1，各构建线共用 |
| 补丁 | 从 0 起，仅修同一版本重发时 +1 |

示例：`v26.1.0` → 修复重发 `v26.1.1` → 下个版本 `v26.2.0`。
