<!-- nav-links -->
> 📦 相关项目：**本仓库 = OPPO K9 Pro 5G（mt6893）· 4.19 内核** ｜ 另一个：[红米 K50 Ultra（diting）· GKI 5.10 内核 →](https://github.com/gfddty/diting-kernel-5.10)

# OPPO K9 Pro 5G（mt6893）4.19 内核构建项目

为 **OPPO K9 Pro 5G（codename / DTB `oplus6893_20827`，SoC MediaTek mt6893，Android 12 / 内核 4.19）** 构建自定义内核：把内核里的 ReSukiSU 换成 **BakaSU**（或保留 **ReSukiSU+KPM**），集成 **SUSFS**，用 **AnyKernel3** 打成 TWRP/Fastboot 可刷的 zip。构建走 **GitHub Actions**（无需本地 Linux）。

## 两条线（KPM 与 BakaSU 互斥，各出一包）

| 包 | 组件 | 说明 |
|---|---|---|
| **ReSukiSU + KPM** | ReSukiSU（分支 `resukisu-susfs-kpm` 原生）+ SUSFS + **KPM** | KPM 只有 ReSukiSU/KernelPatch 系支持；含全套优化 |
| **BakaSU** | BakaSU（放 `KernelSU/`）+ SUSFS（Manual Hook）+ 内核优化 | KPM 与 BakaSU 不兼容，本包不含 KPM |

- 内核树：`DivitMittal/android_kernel_oplus_mt6893` 分支 `resukisu-susfs-kpm`（4.19.325）
- 工具链：proton-clang（GitHub runner 上）/ 手机本机为 clang-14 + `CROSS_COMPILE=aarch64-linux-gnu-`
- 产物：`out/arch/arm64/boot/Image.gz-dtb` → AnyKernel3 → 刷机 zip

> 刷机包见本仓库 **Releases**（`ReSukiSU-KPM-OP6893-AnyKernel3.zip`、`BakaSU-OP6893-AnyKernel3.zip`）。

## 关键事实（务必了解）
- 这份公开树是 **4.19.325**，手机原厂是 **4.19.191**；若刷回原厂/同版本 ROM，vendor 分区里的 `.ko` 是 191 的 vermagic，可能加载失败（Wi-Fi/相机/充电异常）。要么在已适配 325 的 ROM 上用，要么用 191 同源树重编。
- **刷前务必先备份原厂 `boot.img`**，确认能进 fastboot / 有救砖包。
- KPM 与 BakaSU **二选一**（BakaSU 仓库无 KPM 支持）。

## 构建（GitHub Actions）
`workflows/` 内含可直接用的工作流：
- `build-bakasu.yml`：BakaSU（含 SUSFS 尝试；4.19 上 SUSFS 若报 inline-hook 错则改 `use_susfs=false` 回退）
- `build-resukisu.yml`：ReSukiSU 原生 + KPM + SUSFS
- `build-bakasu-opt-only.yml`：BakaSU 仅优化（SUSFS 关）回退版
- `main.yaml.upstream`：上游自带 CI（参考）

用法：fork `DivitMittal/android_kernel_oplus_mt6893`（分支 `resukisu-susfs-kpm`），把工作流放 `.github/workflows/`，Actions 里 workflow_dispatch 运行，产物在 Artifacts。

## 目录
- `docs/迁移报告.md`：项目来龙去脉（从手机 DSH Go 对话迁移、解码、还原、上云构建全过程）
- `docs/对话全文.md`：原始对话完整记录（含每一步工具调用，供追溯）
- `docs/编译说明-GitHub Actions.md`：网页操作步骤（fork / 放工作流 / 运行 / 取产物）
- `workflows/`：可复现的构建工作流

## 免责
自定义内核有刷机风险，务必先备份 boot。仅供本人设备自用研究。
