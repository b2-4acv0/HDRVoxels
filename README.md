# HDRVoxels

**HDRVoxels** is a shader pack based on **BetterVoxels v1.8** (a modified version of Complementary Reimagined) that integrates the **RenoDX HDR pipeline**, completes the Simplified Chinese localization, and adapts the **Super Resolution** mod interface.

## Attribution

- **Original Pack: Complementary Reimagined** — Complementary Development (lead developer EminGT)
  Official website: <https://www.complementary.dev/>
- **Base modified pack: BetterVoxels v1.8** — developer FASTDROPX (see the in-game Credits option for acknowledgements)
- **Voxel tracing technology: Rethinking Voxels** — lead developer gri573
- **RenoDX HDR pipeline source:** [rrtt217/ComplementaryReimagined-hdr](https://github.com/rrtt217/ComplementaryReimagined-hdr)
- **Simplified Chinese localization:** based on the Chinese language file from Complementary Reimagined r5.10.1 VoxelTracing, with the remaining strings translated
- **Super Resolution interface:** [Super Resolution mod](https://github.com/187J3X1-114514/superresolution) (this pack only contains the interface configuration and shader adaptation; it does not include the mod itself or its code)

## License

This pack is distributed as a **Modified Pack** under **Complementary License Agreement 1.6**. The original license text is in `License.txt` at the root (identical to the copy included in the base pack BetterVoxels v1.8, unmodified).

When redistributing, please note:

- Keep `License.txt` verbatim along with all attribution and license notices; do not remove or alter them;
- The modified pack's name must not contain "Complementary" and must differ from the original pack's name by at least 3 letters;
- Do not add any other license agreements or terms to the modified pack beyond this agreement (new code, translations and configuration are likewise distributed under this agreement only);
- The header of `shaders/lib/post/tonemappers.glsl` retains the third-party license notices from the base pack (the file is unmodified):
  - ACES Fitted (MJP BakingLab, MIT, Copyright (c) 2016 MJP)
  - AgX sigmoid (Benjamin Wrensch / Missing Deadlines, MIT, Copyright (c) 2024)
  - Khronos PBR Neutral (Khronos Group, Apache License 2.0)
  Under clause 2.1 of License 1.6, pre-existing files carrying other license notices are excepted from "All Rights Reserved" and should be preserved as-is; these notices apply only to the corresponding third-party code and do not mean that the pack as a whole is licensed under any other license.

## Features

- Retains all BetterVoxels v1.8 features and settings, including volumetric clouds, volumetric fog, voxel tracing, SDF/GI, etc.;
- Ports the RenoDX HDR pipeline (`HDR_RENODX` toggle, enabled by default; can switch back to BetterVoxels' original post-processing);
- Complete Simplified Chinese language file (`shaders/lang/zh_CN.lang`, covering all screens, options and tooltips);
- Super Resolution mod interface adaptation (Schema v3, see below).

## Installation and Usage

1. Place this folder into `minecraft/shaderpacks/` (or install the Release archive directly);
2. Select **HDRVoxels** under "Video Settings → Shaders";
3. For the Simplified Chinese interface, set the game language to "简体中文" (Simplified Chinese);
4. HDR parameters can be adjusted under "Color Correction → RenoDX" (`HDR_RENODX = 0` disables the HDR pipeline);
5. For true HDR output, set `RENODX_INTER_MODE` to HDR10, or use the HDR Mod (rrtt169 HDR Mod); the default sRGB mode is compatible with standard monitors.

## Super Resolution Support

- Requires the [Super Resolution mod](https://github.com/187J3X1-114514/superresolution) to be installed separately (Iris only).
- The configuration file is `shaders/superresolution.v3.json` (Schema v3; the mod looks for it in the `shaders/` directory).
- Trigger point: `AFTER composite5`; inputs: `colortex3` (color), `depthtex` (depth), `colortex16` (motion vectors); output back to `colortex3`.
- When SR is enabled, the pack's own TAA camera jitter is automatically disabled; volumetric clouds keep temporal accumulation denoising.

Known limitations:

- Rendering-resolution scaling (`SR_RENDER_SCALE_FACTOR`) is not implemented yet; super resolution runs at native input resolution;
- With temporal algorithms such as FSR2, motion vectors for Distant Horizons LOD regions are still computed from the main camera matrices and may cause slight ghosting;
- Without the Super Resolution mod installed, its configuration file is ignored and the shader pack runs normally.

For more detailed notes (in Chinese), see `MERGED_HDR_README.txt`.
