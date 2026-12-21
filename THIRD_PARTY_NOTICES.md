# THIRD_PARTY_NOTICES — 第三方来源、版权与许可说明

本文档记录 `Z-Chart` 仓库（GitHub: `PassByYou888/Z-Chart`）中不属于作者
（老张 / PassByYou888）完全原创的代码、表格、算法移植、二进制与资源，以及它们各自的版权和许可。
**本文档与 `LICENSES/` 一起构成仓库的第三方许可合规材料；不是法律意见。**

## 0. 总体结论

- 本仓库以 **GPL-3.0-or-later** 分发；根目录 [`LICENSE`](LICENSE) 为带项目归属头的完整 GPLv3 全文。
- 下列第三方组件中，能够核实的许可（LGPL-3.0-or-later、MIT、BSD-3-Clause、
  Apache-2.0、IJG、AGG 2.4 Public License）均与 GPL-3.0-or-later 兼容；
  许可全文已放在 [`LICENSES/`](LICENSES/)。
- `src/` 保留母体 `Z.*` 单元名（本次发布没有改名），其中既有作者原创的渲染引擎、UI、
  Chart 图表引擎、ScriptChart 脚本图表、光栅库与图像编解码，也有多个第三方组件
  （AGG / AggPasMod、pascal_jls、CharLS 参考、IJG JPEG、libwebp 派生）。
  **`src/` 不是全部作者原创。**
- `dep/` 是编译与演示本库所必需的 **Z 底座闭包**（保留 `Z.*` 原名）：66 个 `.pas`
  + 93 个 `.inc` + 2 个 `.asm` + 2 个 `.obj`，共 163 个文件。其中包含 Z 主库根目录的
  基础单元，以及 `Z.DrawEngine.Chart.Learn.pas` 与 `Z.Sound.pas` 等所需的 5 个
  ObjectData 单元、7 个 Learn/Industry 单元和全部 `Z.Learn.*.inc`。
- **本仓库不包含 H.264/H.265 编解码器、FFmpeg 源码或共享库、MiniAudio、MP3/AAC/FLAC/Opus
  音频编解码器、BASS 专有库**；`src/Z.Sound.pas` 只是不带后端实现的音频门面（无 demo 引用）。
- 在合规整改中，`dep/Z.AES.pas` 与 `dep/Z.Int128.pas` 采用 Z-H265 合规整改后的洁净实现
  （FIPS-197 AES 与 128 位整数，明确声明不使用第三方 AES / Int128 代码），并在本仓库中
  做了 Delphi 37 兼容性修补（详见 §1.8）；不再包含来源未留档的第三方实现。
  `dep/` 中 `Z.Cipher.imp_TSerpent.inc`、内置位图字体资源等残余边界见 §2。

## 1. 逐项归属与许可

### 1.1 Z-Chart 本体（`src/Z.DrawEngine.*`、`src/Z.MemoryRaster.*`、`demos/`、`docs/`、`source-data/`、根文档）

- **文件**: `src/Z.DrawEngine.Chart.*` 33 个 `.pas`（图表引擎：Line、Area、Bar、Box、Candle、Pie、
  Scatter、Histogram、Heatmap、Hierarchy、ROC、ErrorBar、Composite、Solid3D、Depth3D、Surface3D、
  Project3D、Effects 系列、Dashboard/Scene、Canvas、Axis、Legend、Reference、Data 等）；
  `src/Z.DrawEngine.ScriptChart.*` 3 个 `.pas` + 10 个 `.inc`（流程图与图表脚本文档的解析、布局、
  渲染、Markdown、诊断与数据）；`src/Z.DrawEngine.*` 核心引擎与 3D 坐标/节点/图片查看器；
  `src/Z.DrawEngine.UI.*` 12 个 `.pas`（UI 体系）；FMX/VCL/LCL + OpenGL 接口 8 个文件；
  `src/Z.MemoryRaster.*` 50 个光栅单元（含 60 个 `Z.MemoryRaster.CVTOOL.*` 计算机视觉单元）；
  `demos/` 35 台演示工程（Delphi 17 + Lazarus 18）；`source-data/`；`docs/`；根文档。
- **版权**: Copyright (C) 2026 老张 (PassByYou888)。
- **许可**: GPL-3.0-or-later（与根许可相同）。
- **说明**: 上述渲染引擎、UI、图表、脚本图表、光栅库为作者编写的纯 Pascal 代码，面向 Delphi 与
  Free Pascal/Lazarus 双编译器，运行在 Windows x64（FMX / VCL / LCL-GL 接口）。OpenGL 后端通过
  `OpenGLContext` 包（Lazarus）或 FMX 原生上下文（Delphi）获取 GL 上下文，不内嵌 GL 库本体。

### 1.2 AGG / AggPasMod 与光栅库闭包（`src/Z.Agg.*`、`src/Z.MemoryRaster.*`、`src/Z.JLS.*`）

- **AGG / AggPasMod**: `src/Z.Agg.*`（134 个 `.pas` + 24 个 `.inc`）。Copyright (C) 2002-2005
  Maxim Shemanarev；Pascal port Copyright (c) 2005-2006 Milan Marusinec；AggPasMod fork
  Copyright (c) 2012-2017 Christian-W. Budde。Anti-Grain Geometry 2.4 Public License，
  全文 [`LICENSES/AGG-2.4.txt`](LICENSES/AGG-2.4.txt)。原版权头保留。
- **pascal_jls**: `src/Z.JLS.*`（10 个 `.pas`）与 `src/Z.MemoryRaster.pas` 的 JPEG-LS 兼容路径。
  Copyright (c) 2018 zekiguven（<https://github.com/zekiguven/pascal_jls>），MIT，见 [`LICENSES/MIT.txt`](LICENSES/MIT.txt)。
- **CharLS 参考**: `src/Z.JLS.BitIO.pas` 等中的 JPEG-LS 缓存算术逻辑参照 CharLS
  （<https://github.com/team-charls/charls>，BSD-3-Clause，Copyright (c) 2007, Jan de Vaan and Victor Derks），
  全文 [`LICENSES/BSD-3-Clause-CharLS.txt`](LICENSES/BSD-3-Clause-CharLS.txt)。
- **Independent JPEG Group (IJG)**: `src/Z.MemoryRaster.JPEG.*.pas`（`BitStream`、`Coder`、
  `ColorTransforms`、`DICT`、`Huffman`、`Image_LIB`、`Lossless`、`MapIterator`、`Marker`、`Type_LIB` 等）。
  Copyright (C) 1991-1998, Thomas G. Lane；Pascal 翻译/整理含 Nils Haeck（SIMDesign）记录。
  IJG License，全文 [`LICENSES/IJG.txt`](LICENSES/IJG.txt)。
- **libwebp 参考实现派生**: `src/Z.MemoryRaster.WEBP.pas` 及 `Z.MemoryRaster.WEBP.*.inc`。
  Copyright (c) 2010, Google Inc. All rights reserved. BSD-3-Clause，全文
  [`LICENSES/BSD-3-Clause-libwebp.txt`](LICENSES/BSD-3-Clause-libwebp.txt)。不得使用 Google 名称背书。
- **PNG/Morphology/CVTool 及其它 `Z.MemoryRaster.*` 单元**: 作者编写的纯 Pascal 光栅与图像处理代码
  （PNG 编解码、形态学分割、字体渲染、运动估计、文档文本检测、QR/模板匹配/滤波等），除上述派生部分外
  为作者原创，按 GPL-3.0-or-later 分发。
- **内置位图字体资源**: `src/MemoryRaster_DefaultFont.RES`、`src/MemoryRaster_LargeFont.RES`、
  `src/MemoryRasterFont.zFont`、`src/MemoryRasterLargeFont.zFont`、`src/Z.MemoryRaster.Font.inc`
  及其 `.inc` 数据。来源边界见 §2.1。

### 1.3 Z 底座闭包（`dep/Z.*`，保留原名）

- **文件**: 66 个 `.pas` + 93 个 `.inc` + 2 个 `.asm` + 2 个 `.obj`（`Z.MD5_32.obj`、`Z.MD5_64.obj`）。
- **作者原创单元**: `Z.Core`（含 20 个 `Z.Core.*.inc`）、`Z.PascalStrings`、`Z.UPascalStrings`、
  `Z.UnicodeMixedLib`、`Z.Status`、`Z.Json`、`Z.ZDB2`、`Z.ZDB.*`、`Z.MemoryStream`、`Z.MediaCenter`、
  `Z.Geometry2D`、`Z.Geometry3D`、`Z.Cadencer`、`Z.Expression`、`Z.Parsing`、`Z.OpCode`、`Z.Number`、
  `Z.Compress`、`Z.LZ4_Pas`、`Z.Snappy_Pas`、`Z.UReplace`、`Z.IOThread`、`Z.Notify`、`Z.ListEngine`、
  `Z.HashList.Templet`、`Z.TextDataEngine`、`Z.Instance.Tool`、`Z.DFE`、`Z.FragmentBuffer`、
  `Z.MovementEngine`、`Z.BulletMovementEngine`、`Z.Line2D.Templet`、`Z.FPC.GenericList`、
  `Z.Status.Exception_Helper` 等 —— 老张（PassByYou888）编写，GPL-3.0-or-later。
- **Learn / Industry 子集**: `Z.Learn.pas`、`Z.Learn.KDTree.pas`、`Z.Learn.KM.pas`、
  `Z.Learn.Survival.pas`、`Z.Learn.Type_LIB.pas`、`Z.Industry.Common.pas`、`Z.Industry.SPC.pas`
  及其 `Z.Learn.*.inc` —— 老张编写，GPL-3.0-or-later。仅因 `Z.DrawEngine.Chart.Learn.pas` 被引用而纳入。
- **ObjectData 子集**: `Z.MediaCenter.pas`、`Z.ZDB.HashField_LIB.pas`、`Z.ZDB.HashItem_LIB.pas`、
  `Z.ZDB2.Thread.pas`、`Z.ZDB2.Thread.Queue.pas` —— 老张编写，GPL-3.0-or-later。
- **JsonDataObjects**: `dep/Z.Delphi.JsonDataObjects.pas`。Copyright (c) 2015-2016 Andreas Hausladen，
  MIT，见 [`LICENSES/MIT.txt`](LICENSES/MIT.txt)。
- **mbed TLS Blowfish**: `dep/Z.Cipher.imp_TBlowfish.inc`。F 函数逐字移植自 mbed TLS（ARM Limited），
  Apache-2.0，全文 [`LICENSES/Apache-2.0.txt`](LICENSES/Apache-2.0.txt)；文件头已保留归属与许可提示。
- **FastMD5 / MD5_Transform-x64**: `dep/Z.MD5.pas`、`dep/Z.MD5_32.obj`、`dep/Z.MD5_64.obj`。
  32 位算法 Peter Sawatzki；64 位与 Rtlabs 版本 Copyright (C) 2018-2020 Ritlabs, SRL；
  Copyright (C) 2020-2025 Maxim Masiutin。MD5_Transform-x64 为 MPL-2.0 或 LGPL-3.0-or-later 双许可；
  本仓库按 LGPL-3.0-or-later 使用，全文 [`LICENSES/LGPL-3.0.txt`](LICENSES/LGPL-3.0.txt)。文件头已保留归属提示。
- **Z.Cipher 其它算法**: `dep/Z.Cipher*.inc` 中的 DES/RC6/XXTEA/MARS/Twofish/Serpent/SHA 系列等
  为 Z 系历史整理代码，Serpent 的边界见 §2.2。

### 1.4 OpenCV、ALGLIB 与 NLopt 相关算法口径

- **OpenCV**: 部分图像/视觉辅助算子参考 OpenCV 4.x（Apache-2.0；早期 3.x 为 BSD-3-Clause）的算法与接口口径重写，不包含完整 OpenCV 工程；再分发时须保留 OpenCV 归属与 NOTICE。
- **ALGLIB**: 数值/拟合辅助代码按 ALGLIB（GPL-2.0-or-later）口径使用或参考；与本仓库 GPL-3.0-or-later 组合时须遵守其 GPL 条款。
- **NLopt**: 优化封装参考 NLopt（MIT）及 Luksan 子程序（LGPL-2.1-or-later）；对应许可文本应随分发保留。
- 上述组件的完整许可与修改说明以本仓库 `LICENSES/` 及源文件头注释为准；发布前请复核是否已随仓附上对应许可全文。

### 1.5 洁净版 Z.AES / Z.Int128（`dep/Z.AES.pas`、`dep/Z.Int128.pas`）

- **来源**: 取自 Z-H265 仓库 `dep/` 的独立洁净实现（文件头写明 “Independent clean-room Pascal
  implementation written for Z-H265 … No third-party AES / Int128 code is used”），随本仓库按
  GPL-3.0-or-later 分发。母体 `<core-lib>` 根目录的同名旧版（文件头称基于 EldoS / Alexander Ionov 与
  eStreamSoftware/delphi-int128，未附许可）**没有**进入本仓库。
- **本仓库的 Delphi 37 兼容性修补**（保持 API 与语义不变）：
  - `Z.Int128.pas`：把实现体内的 `<<` / `>>` 运算符调用改为显式 `ShlU` / `ShrU` 辅助函数；
    为 `ShrU` 加前置声明；`PtrUInt` → `NativeUInt`；去掉 `StrToInt128` 的 `inline` 修饰
    （Delphi 不允许 interface 段 inline 函数引用 implementation 段私有例程）。
  - `Z.AES.pas`：加入 `{$POINTERMATH ON}` 以允许 `PCardinal` 索引；内部状态参数由开放数组
    `array of Byte` 统一为 `TAESBuffer`；去掉带开放数组参数的 `inline`。
- **复现**: 修补后的两份文件随 `source-data/codebuilder/Z-Chart_ReplaceCode/` 一并归档，
  由 CodeBuilder 规则 7 覆盖母体同名文件导出。Z-H265 上游文件本身无需修改。

### 1.6 未纳入的组件

- H.264 / H.265、FFmpeg、MiniAudio、MP3/AAC/FLAC/Opus、BASS、Nav、RULE、Render_Demo 等
  母体其它模块不在本仓库范围内；本仓库不包含其源码、二进制或预编译库。

## 2. 仍需注意的来源/合规边界

1. **内置默认位图字体资源**
   - 文件：`src/MemoryRaster_DefaultFont.RES`、`src/MemoryRaster_LargeFont.RES`、
     `src/MemoryRasterFont.zFont`、`src/MemoryRasterLargeFont.zFont`、`src/Z.MemoryRaster.Font.inc`
     与 `src/Z.MemoryRaster.Font.Data.inc`。
   - 现状：由母体 `<core-lib>\zAI\FontBuild` 生成/整理，仓库内未记录原始字体名称与许可。
     商业发布前应补充原字体许可证明，或改用许可明确的开源字体重新生成替换。
2. **Serpent / MARS / Twofish 等候选密码算法的参考实现提示**
   - `dep/Z.Cipher.imp_TSerpent.inc` 注释写明 S-box/数据路径取自 Anderson、Biham、Knudsen 的
     Serpent 官方参考实现；Serpent 参考代码在原文件内没有单独许可声明，正式商业发布前
     应向上游确认或改写。`Z.Cipher.imp_TBlowfish.inc` 已按 mbed TLS Apache-2.0 归属。
     Mars/Twofish/RC6 等为 Z 系历史整理，未逐一追溯上游许可，使用前请自行评估。
3. **Chart.Learn 与 Z.Learn 子集**
   - `Z.DrawEngine.Chart.Learn.pas` 依赖 `Z.Learn.*` / `Z.Industry.Common` / `Z.Industry.SPC`；
     这些单元本身为作者原创，但其数值算法（SVD/KDTree/统计分布等）属通用数学方法，不附带任何
     准确性或适配性担保，也不构成统计/投资建议。
4. **标准与专利**
   - 本仓库不包含视频/音频编解码标准实现；AGG、IJG、libwebp、pascal_jls 等属于图像处理库，
     不提供专利授权或 FTO 分析。商业使用前请按实际业务自行评估。
5. **同源仓库的许可说明**
   - Z-H265、Z-Raster、zGameWare 等 Z 系仓库按 GPL-3.0-or-later 发布；本仓库复用的洁净版
     Z.AES / Z.Int128 与它们同源、同为 GPL-3.0-or-later。
6. **母体来源与未改名声明**
   - `src/` 与 `dep/` 直接保留母体 `Z.*` 单元名，本次发布未使用 PascalUnitRewriteTool 改名
     （用户未指定新的命名空间前缀）；`source-data/pascal-unit-rewriter/` 记录身份保持结论。

## 3. 维护规则

- 新增任何第三方代码、表、资源或二进制时，必须同时更新本文件和 `LICENSES/`，并在对应源文件保留
  原作者版权与许可提示。
- 禁止把来源不明或许可不兼容的代码粘贴进本仓库。
- `dep/` 与 `src/` 为导出时计算出的依赖闭包快照，不从 Z 主库自动升级；升级需重算闭包并重新核对本文档。
- 本文档最后更新：2026-12-21。