---
title: Linx Toolchain 多仓版本管理方案
---

[← 返回首页](../)

# Linx Toolchain 多仓版本管理方案

| 仓库 | 角色 |
| --- | --- |
| `linx-toolchain-build` | build repo — 编排组件、构建并发布工具链 |
| `llvm-project` | component repo — LLVM（Linx V5 后端 + Flang） |
| `linx-musl` | component repo — musl libc |
| `jemalloc` | component repo — jemalloc |
| `linux` | component repo — Linux 内核 |
| `Linx-TileOP-API` | component repo — TileOP API |

---

## 一、工具链版本管理

### 1. 核心规则

1. 工具链的唯一对外版本号是构建仓的 tag，如 `v26.1.0`。
2. 构建 tag 锁定构建脚本与各组件的 commit，打包按这些 commit 拉源码，保证可追溯、可复现。
3. 发布的 tag 不可修改，重发必须用新版本号。

![构建 tag 附注](1.PNG)

### 2. 构建线与组件分支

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

### 3. 组件仓要准备什么

- 要发布的代码已推送，且该构建线映射的组件分支存在。
- 仓库公开（发版工作流不带凭据 clone）。
- llvm 与 TileOP 需固定版本（打 tag）；musl / jemalloc / linux 始终跟随其默认分支最新 commit。
- 组件仓无需建 Release、无需传文件、无需打与构建仓同名的 tag。

### 4. 发版步骤

1. 选构建线（如 main / 0.59），确认该分支脚本已推送。
2. 定版本号（见 [版本号规则](#6-版本号规则)，不与已有 tag 重复）。
3. 在构建仓 Actions 运行 **Cut Release**，填 `build_tag`（必填）与 `llvm_tag` / `tileop_tag`（选填）。

![Run workflow 表单](7.PNG)

4. 工作流解析各组件 commit 并打 tag、触发构建；解析结果可在 Job Summary 确认。

![Job Summary 预览表](3.PNG)

5. 到 Releases 页面核对产物与 commit 清单。

![Releases 页面](4.PNG)

输入项填法：

| 输入 | 填法 |
| --- | --- |
| build_tag | 必填，v 开头的新版本号 |
| llvm_tag | 选填。留空=llvm 默认分支最新 commit；填写=llvm 仓中同名 tag |
| tileop_tag | 选填。留空=TileOP 默认分支最新 commit；填写=TileOP 仓中同名 tag |

musl / jemalloc / linux 不再提供 tag 固定，始终取各自默认分支最新 commit；发版清单仍记录全部组件 commit，保证可追溯复现。

### 5. 权限

构建仓维护者需申请一个 PAT（Personal Access Token），赋予 `contents: write` 权限（能推 tag），存入构建仓 **Settings → Secrets and variables → Actions**，命名为 `BUILD_TAG_TOKEN`。Cut Release 工作流用它推送发版 tag。

### 6. 版本号规则

本规则适用于构建仓 tag。组件仓 tag 建议也按 `v<年>.<序号>.<补丁>` 命名，但不强制统一（各组件仓发版节奏不同）；组件仓 tag 作为固定某个 commit 的锚点。

`v.<年(2 位)>.<本年第几版>.<补丁号>`，如 `v26.1.0`。

| 位 | 规则 |
| --- | --- |
| 年 | 2 位，发布年份（26 = 2026） |
| 第几版 | 全年统一递增，每次发版 +1，各构建线共用 |
| 补丁 | 从 0 起，仅修同一版本重发时 +1 |

示例：`v26.1.0` → 修复重发 `v26.1.1` → 下个版本 `v26.2.0`。

---

## 二、ABI 版本管理

**问题**：工具链与 TileOP 头文件独立发布，二者共享的跨仓库二进制契约（builtin 签名/语义、内联汇编约束、编译约定）在分开编译时无法被编译器校验，可能静默不兼容。

**方案**：以单调递增整数 `ABI_VERSION` 标识契约版本，编译期硬校验：

- 编译器预定义宏声明实现区间 `__linx_tileop_abi_min__` / `__linx_tileop_abi_max__`；
- TileOP 头文件声明所需版本 `TILEOP_REQUIRED_ABI_VERSION`；
- 编译期校验「所需 ∈ [min, max]」，不满足则 `#error` 中止编译（预处理阶段报错，编译失败）；
- 编译器必须声明完整区间宏，否则视为不兼容 **（老编译器 / 非 Linx 编译器）**。

### 1. 实现

**编译器侧**：`llvm-project/clang/lib/Basic/Targets/LinxV5.cpp` 为 `linx64v5-linux-musl` 目标预定义宏：

```cpp
Builder.defineMacro("__linx_tileop_abi_min__", "1");
Builder.defineMacro("__linx_tileop_abi_max__", "1");
```

**TileOP 侧**：`include/common/pto_tileop_abi.hpp`（由 `pto_tileop.hpp` 引入），核心校验逻辑：

```cpp
// The exact ABI version TileOP requires, fixed by TileOP maintainers.
#define TILEOP_REQUIRED_ABI_VERSION 1

// The compiler must advertise a full ABI range; otherwise it predates the
// mechanism (or is not a Linx compiler), and this header cannot verify the ABI.
#if !defined(__linx_tileop_abi_min__) || !defined(__linx_tileop_abi_max__)
#error "Linx compiler does not advertise the TileOP ABI range"
#elif TILEOP_REQUIRED_ABI_VERSION < __linx_tileop_abi_min__ || \
      TILEOP_REQUIRED_ABI_VERSION > __linx_tileop_abi_max__
#error "Incompatible Linx compiler and TileOP ABI versions"
#endif
```

### 2. 校验

- **用户编译**：clang 编译用户代码时，预处理阶段执行 `pto_tileop_abi.hpp` 内的 `#if` 校验；clang 声明的区间与头文件声明的所需版本不匹配则 `#error` 中止编译，无需额外操作。
- **发布打包（CI）**：构建后用刚 build 的 clang 编译一个临时测试源文件，确认编译器区间与打包的 TileOP 头文件所需版本一致，依赖两样东西：
  - 产物 clang：`output/linx_blockisa_llvm_musl/bin/clang`（`LinxV5.cpp` 的宏已编译进二进制）；
  - TileOP 头文件：打包时安装到 clang 资源目录 `include/tileop-api/`，由 `clang -print-resource-dir` 定位。

结果：

- **正常**：编译器区间与 TileOP 所需版本一致，测试源文件编译通过。

  ![CI Check TileOP ABI compatibility 步骤通过](5.PNG)

- **异常**：编译器区间与 TileOP 所需版本不匹配（如把区间上限压到 0），`#error` 中止编译并报 `Incompatible Linx compiler and TileOP ABI versions`。

  ![触发 error: Incompatible 的日志](6.PNG)

### 3. 维护规则

| 宏 | 何时变化 | 由谁决定 |
| --- | --- | --- |
| `TILEOP_REQUIRED_ABI_VERSION`（TileOP 所需） | TileOP 开始依赖新的跨仓库编译契约时 +1 | TileOP 维护者 |
| `__linx_tileop_abi_max__`（编译器支持上限） | 编译器新增契约支持时上升 | LLVM Linx 后端维护者 |
| `__linx_tileop_abi_min__`（编译器支持下限） | 编译器移除对旧契约的支持时上升 | LLVM Linx 后端维护者 |

- bug 修复与内部重构不改变任何版本号。
- 区间必须真实覆盖其内每个版本；编译器可先抬升 `MAX`，TileOP 再逐步跟上（保持 `MIN ≤ 所需 ≤ MAX`）。
- release notes 记录本次发布的编译器区间与 TileOP 所需版本。

**防遗漏**：

- PR 模板加 checklist：「本 PR 是否改变跨仓库编译契约？若是，须同步 bump 版本号」；
- 审查规范：reviewer 对后端 builtin / 内联汇编 / 编译约定的改动，须确认版本号已同步；
