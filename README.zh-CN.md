# HDRVoxels

**HDRVoxels** 是基于 **BetterVoxels v1.8**（Complementary Reimagined 的修改版）整合 **RenoDX HDR 管线**、补全简体中文，并适配 **Super Resolution** 模组接口的光影包。

## 来源与署名（Attribution）

- **Original Pack：Complementary Reimagined** — Complementary Development（主开发者 EminGT）
  官方网址：<https://www.complementary.dev/>
- **基底修改版：BetterVoxels v1.8** — 开发者 FASTDROPX（致谢信息见游戏内 Credits 选项）
- **体素追踪技术：Rethinking Voxels** — 主要开发者 gri573
- **RenoDX HDR 管线来源：** [rrtt217/ComplementaryReimagined-hdr](https://github.com/rrtt217/ComplementaryReimagined-hdr)
- **简体中文：** 以 Complementary Reimagined r5.10.1 VoxelTracing 的中文语言文件为基础，补齐其余译文
- **Super Resolution 接口：** [Super Resolution 模组](https://github.com/187J3X1-114514/superresolution)（本包仅包含接口配置与着色器适配，不包含模组本体或其代码）

## 许可证

本包依据 **Complementary License Agreement 1.6** 以 **Modified Pack（修改版）** 形式分发。许可证原文见根目录 `License.txt`（与基底包 BetterVoxels v1.8 中附带的原文一致，未作改动）。

再分发时请注意：

- 保留 `License.txt` 原文与全部署名、许可声明，不得移除或改动；
- 修改版名称不得包含 "Complementary"，且与原版名称至少相差 3 个字母；
- 除本协议外不得为修改版添加其他许可协议或条款（新增的代码、翻译与配置同样仅按本协议分发）；
- 包内 `shaders/lib/post/tonemappers.glsl` 头部保留了基底包原有的第三方许可声明（该文件未作改动）：
  - ACES Fitted（MJP BakingLab，MIT，Copyright (c) 2016 MJP）
  - AgX sigmoid（Benjamin Wrensch / Missing Deadlines，MIT，Copyright (c) 2024）
  - Khronos PBR Neutral（Khronos Group，Apache License 2.0）
  按 1.6 第 2.1 条，带有其他许可声明的既有文件属于“All Rights Reserved”的例外，应原样保留；这些声明仅适用于对应的第三方代码，不代表本包整体适用其他许可。

## 主要特性

- 保留 BetterVoxels v1.8 的体积云、体积雾、体素追踪、SDF/GI 等全部特性与设置；
- 移植 RenoDX HDR 管线（`HDR_RENODX` 开关，默认开启；可切回 BetterVoxels 原后期）；
- 完整简体中文语言文件（`shaders/lang/zh_CN.lang`，覆盖全部界面/选项/说明）；
- Super Resolution 模组接口适配（Schema v3，见下）。

## 安装与使用

1. 将本目录放入 `minecraft/shaderpacks/`（或直接安装 Release 压缩包）；
2. 在「视频设置 → 着色器」中选择 **HDRVoxels**；
3. 简体中文界面需游戏语言为“简体中文”；
4. 「色彩校正 → RenoDX」中可调整 HDR 参数（`HDR_RENODX = 0` 可关闭 HDR 管线）；
5. 真正的 HDR 输出可将 `RENODX_INTER_MODE` 设为 HDR10，或配合 HDR Mod（rrtt169 HDR Mod）；默认 sRGB 模式兼容普通显示器。

## Super Resolution 支持

- 需要单独安装 [Super Resolution 模组](https://github.com/187J3X1-114514/superresolution)（Iris 专用）。
- 配置文件位于 `shaders/superresolution.v3.json`（Schema v3，由模组在 `shaders/` 目录查找）。
- 触发点：`AFTER composite5`；输入 `colortex3`（颜色）、`depthtex`（深度）、`colortex16`（运动向量）；输出回 `colortex3`。
- 启用 SR 时自动禁用光影自带的 TAA 相机抖动；体积云保留时域累积降噪。

已知限制：

- 目前未实现按 SR 渲染分辨率的缩放（`SR_RENDER_SCALE_FACTOR`），超分辨率以原生分辨率输入运行；
- FSR2 等时域算法下 Distant Horizons LOD 区域的运动向量仍按主相机矩阵计算，可能存在轻微重影；
- 不安装 Super Resolution 模组时，其配置文件会被忽略，光影包正常运行。

更详细的中文说明见 `MERGED_HDR_README.txt`。
