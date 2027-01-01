HDRVoxels（BetterVoxels v1.8 + RenoDX HDR 合并版）
=================================================

来源与许可
----------
- Original Pack：Complementary Reimagined（Complementary Development，主开发者 EminGT）
  官方网址：https://www.complementary.dev/
- 基底：BetterVoxels v1.8（开发者 FASTDROPX）；体素追踪技术：Rethinking Voxels（gri573）
- RenoDX HDR 管线来源：rrtt217/ComplementaryReimagined-hdr
  https://github.com/rrtt217/ComplementaryReimagined-hdr
- 本包按根目录 License.txt 中的 Complementary License Agreement 1.6 原文以 Modified Pack（修改版）形式分发（与基底包 BetterVoxels v1.8 中的原文一致）。
- 完整署名、第三方许可与再分发要求见 README.md。

基底：§1§lBetter§f§lVoxels_v1.8（保留其体积云、体积雾、体素追踪、SDF/GI、全部 BetterVoxels 设置与 profiles）
移植：ComplementaryReimagined-hdr-main (2) 的 RenoDX HDR 管线

合并内容
--------
1. 新增 shaders/renodx.glsl（原样来自 HDR 版）。
2. shaders/lib/common.glsl：新增开关 HDR_RENODX（默认 1）。
   - HDR_RENODX = 1：启用 RenoDX HDR 管线。
   - HDR_RENODX = 0：回到 BetterVoxels 原有的色调映射、锐化与显示路径。
3. shaders/program/composite5.glsl：
   - 保留 BetterVoxels 的 bloom、体积雾、自动曝光更新、场景白平衡/夜视、镜头光晕等前置处理。
   - 在色调映射处接入 RenoDX 的 ToneMapPass：保留未映射的场景线性色，先做曝光与 BetterVoxels 的 BSL 饱和度，再交给 RenoDX HDR 色调映射，最后 sRGB 编码写入 colortex3。
   - 启用 HDR 时不再使用 BetterVoxels 的 SDR 专用显示级调色（bvGradeDisplay），避免裁切 HDR 高光；关闭 HDR 时原逻辑完整保留。
4. shaders/program/final.glsl：
   - 开头用 RenoDX RCAS 取代原 SDR 锐化（关闭 HDR 时仍用原 SharpenImage）。
   - 末尾用 RenoDX RenderIntermediatePass 做最终显示编码（sRGB / scRGB / HDR10）。
   - 暗角使用 RenoDX 的 Reinhard 感知版本；关闭 HDR 时仍为原公式。
   - BetterVoxels 的后期特效（滤镜、低血量、镜头污渍、CRT/VHS、2KS、ASCII、水下模糊等）仍保留在中间。
5. shaders/lib/pipelineSettings.glsl：
   - colortex3 由 RGBA8 改为 RGBA16F。原因：RenoDX 需要浮点缓冲保留超过 1 的 HDR 高光，同时 BetterVoxels 的材质准备阶段仍使用 alpha 通道，故不能改成 RGB16F。
6. shaders/shaders.properties 与 shaders/lang/en_US.lang：
   - 加入 RenoDX 配置文件与界面（位于 色彩校正 COLOR_CORRECTION_SETTINGS -> RenoDX）。
   - 界面中可调 HDR 色调映射类型、峰值亮度、色彩分级、RCAS、显示编码格式等。

使用提示
--------
- 在视频设置 -> 着色器中选择 HDRVoxels。
- 进入 色彩校正 -> RenoDX 可调整 HDR 参数；HDR_RENODX 可一键切回原 BetterVoxels 后期。
- 真正的 HDR 输出需要配合支持 HDR 的显示/游戏环境：可将 RENODX_INTER_MODE 设为 HDR10，或使用 HDR 版所依赖的 HDR Mod（rrtt169 HDR Mod，若已安装会被自动识别）。默认 sRGB 模式则保持普通显示器兼容。
- 体积云与体素追踪相关设置仍位于 BetterVoxels 原有菜单中，未做删改。

简体中文本地化
--------------
- 新增 shaders/lang/zh_CN.lang，完整翻译 BetterVoxels v1.8 的全部界面/选项/说明（共 4945 条），并翻译了 RenoDX HDR 相关条目。
- 只要 Minecraft 语言为“简体中文”，Iris 会自动加载 zh_CN.lang；若仍显示英文，请在游戏语言设置中切换为简体中文并重新加载光影包。
- 原版英文与法文语言文件保持不变。

Super Resolution (超分辨率) 支持
-----------------------------
适用模组：Super Resolution（https://github.com/187J3X1-114514/superresolution ，Iris 专用，需单独安装）。
已按模组 0.9.3-alpha.2 的 Schema v3 规范完成接口配置。

配置文件（由模组在 shaders 目录内自动查找）：
- shaders/superresolution.v3.json  —— Schema v3
- 注意：模组读取的是 shaders/ 子目录（与 shaders.properties 同级），不是光影包根目录。

接口内容：
- 触发点：AFTER composite5（此时色调映射已完成，结果写入 colortex3）。
- 输入：color=colortex3、depth=depthtex、motion_vectors=colortex16（RG16F，UV 空间）。
- 输出：upscaled_color → colortex3，屏幕分辨率区域 [0,0,-2,-2]。
- internal_format=rgba16f；auto_exposure=false；hdr=false；motion_jittered=false。
- 运动向量由 prepare1/prepare2 阶段写入 colortex16（RG 通道，previous_uv - current_uv），
  colortex16 每帧自动清零，未覆盖像素为 0 运动向量。

与 TAA 的关系：
- SR 启用时（模组注入 SR_ENABLE=1），TAA 仍保持编译，但 lib/antialiasing/taa.glsl 的 DoTAA 会：
  - 对天空/体积云像素（VC_CLOUD_TAA 的 vcSky 路径）保留 TAA 时域累积，用于体积云噪点降噪（避免云层闪烁）；
  - 对非天空/非云像素跳过 TAA 混合，只写回当前颜色，交由 SR 负责抗锯齿，避免双重处理。
- 相机抖动（lib/antialiasing/jitter.glsl 的 TAAJitter）：SR 启用时直接返回原始坐标，
  完全禁用光影自带的 8 步 TAA 相机抖动；所有 pass（包括 Distant Horizons 的
  dh_terrain / dh_water LOD 渲染）保持一致、无抖动。
  - 不使用 SR 模组的 SRJitterOffset：该 uniform 的声明未注入到 Distant Horizons 程序中，
    FSR2 等支持 jitter 的算法下引用它会报 'SRJitterOffset' : undeclared identifier。
  - 因此 FSR2/DLSS/XeSS 等时域算法目前以“无相机抖动”方式运行，依赖运动向量做时域累积。
- 未安装 SR 或 SR 未启用时，TAA 与抖动行为与原版 BetterVoxels 一致。

如何启用：
- 进入游戏的 Super Resolution 模组配置界面（默认打开配置界面的按键可自行绑定），
  确认「启用超分辨率」为开启（本说明已将 config/super_resolution/config.toml 的 enable_upscale 改为 true），
  选择算法并调整「超分辨率比例」（建议 1.4~1.8）。
- 光影包选项菜单里不再提供 SR 选项（避免与模组注入的 SR_* 宏冲突），SR 全部由模组配置界面控制。
- 改完模组配置后需重启游戏或重载光影包。

重要说明：
- 当前光影管线尚未实现按 SR_RENDER_SCALE_FACTOR / SRJitterOffset 的渲染分辨率缩放与相机抖动，
  因此超分辨率目前运行在“原生分辨率输入”状态，可用于验证配置被识别并脱离兼容模式；
  若追求真正的性能提升，需要进一步对 gbuffer/后处理链做渲染缩放适配。
- 未安装 Super Resolution 模组时，这些配置文件会被忽略，光影包正常运行。
