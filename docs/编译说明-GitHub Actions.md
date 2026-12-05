# 用 GitHub Actions 编译 BakaSU 内核（OPPO K9 Pro 5G · mt6893）

> 手机跑包慢，改用 GitHub 免费 Linux 服务器编。工作流已备好：`bakasu-op6893-kbuild/.github/workflows/build-bakasu.yml`
> 依据手机实测配方（`BUILD_NOTES_本地实编.md`）+ 上游仓库自带 CI 的工具链（proton-clang）。

## 一次性准备（网页操作，5 分钟）

1. **Fork 内核仓库**
   打开 <https://github.com/DivitMittal/android_kernel_oplus_mt6893> → 右上 **Fork** → 建到你自己的账号下。
   Fork 默认只带默认分支，**去你 fork 的 Settings → Branches 确认有 `resukisu-susfs-kpm`**；没有的话在 fork 页面切到该分支再 Fork，或直接 Clone 后建分支。

2. **放入工作流**
   在你的 fork 里切到分支 `resukisu-susfs-kpm` → **Add file → Create new file** →
   文件名填 `.github/workflows/build-bakasu.yml` → 把本目录下的 `build-bakasu.yml` 内容整段粘进去 →
   提交到 `resukisu-susfs-kpm` 分支。

3. **运行**
   仓库顶部 **Actions** → 左侧选 **Build BakaSU Kernel (OPPO K9 Pro 5G · mt6893)** →
   **Run workflow** → 分支选 `resukisu-susfs-kpm` → Run。

4. **取产物**
   约 40–60 分钟后，进入该次运行 → 页面底部 **Artifacts**：
   - `BakaSU-OP6893-AnyKernel3` ← **刷机 zip（要这个）**
   - `Image-artifact` ← 内核 Image + build.log（排查用）

## 工作流做了什么

1. 检出内核树 `resukisu-susfs-kpm`（含 NoMount 子模块）
2. 把 `KernelSU` 子模块（ReSukiSU）换成 **BakaSU**，并给目录补 `git init`（BakaSU 的 Kbuild 强制要求 `.git` 存在）
3. 装依赖 + 拉 **proton-clang** 工具链（x86_64 runner 可跑）
4. 基于 `mt6893_defconfig` 生成 `bakasu_mt6893_defconfig`：
   去掉 ReSukiSU 的 `CONFIG_KSU*`，加 `CONFIG_KSU=y` + `CONFIG_KSU_MANUAL_HOOK=y` +
   `CONFIG_KALLSYMS_ALL=y`、关 `CONFIG_IKHEADERS`、关 `CONFIG_KSU_TRACEPOINT_HOOK`
5. `make` 编出 `Image.gz-dtb`
6. 用 `DivitMittal/AnyKernel3`（分支 `cupida-denniz`）打包成 `BakaSU_OP6893_K9Pro5G_*.zip`

## 刷机前必读

- 手机原包是 **4.19.191**，这份公开树是 **4.19.325**。刷回**原厂/同版本 ROM** 时，vendor 分区里的 `.ko` 是 191 的 vermagic，会加载失败（WiFi/相机/充电异常）。
  - 想刷原厂：需要你那份 **4.19.191 同源树**，命令完全一样，只换内核树。
  - 或在已适配 325 的 ROM 上用。
- 刷之前**务必备份 boot.img**、确保能进 fastboot / 有救砖包，先留回滚。

## 首次运行可能失败

内核移植第一次跑红很正常。**把失败的那一步日志发我**（或整段 `build.log` 作为 artifact 下载给我），我按报错改工作流。常见点：
- BakaSU 版本号/Kbuild 校验
- defconfig 里 KSU 相关符号冲突（`CONFIG_KSU_TRACEPOINT_HOOK` 等）
- SUSFS 与 BakaSU 不兼容（如需 SUSFS 再单独开）
