# 单元地图（src 与 dep）

本页按职责列出 `src/` 的 353 个源码文件（286 `.pas` + 67 `.inc`，另有 2 `.rc` / 2 `.RES` / 2 `.zFont` / 1 `.lpk`）与 `dep/` 的 163 个闭包文件，方便按需引用。
所有单元保留母体 `Z.*` 原名。

## 1. 图表引擎 `Z.DrawEngine.Chart.*`（33 个 `.pas`）

- 总入口与公共层：`Z.DrawEngine.Chart.pas`（`TChart` 门面）、`Z.DrawEngine.Chart.All.pas`（全类型注册）、`Z.DrawEngine.Chart.Base.pas`、`Z.DrawEngine.Chart.Data.pas`、`Z.DrawEngine.Chart.Canvas.pas`、`Z.DrawEngine.Chart.Axis.pas`、`Z.DrawEngine.Chart.Legend.pas`、`Z.DrawEngine.Chart.Reference.pas`、`Z.DrawEngine.Chart.Series.pas`、`Z.DrawEngine.Chart.Window.pas`、`Z.DrawEngine.Chart.Scene.pas`、`Z.DrawEngine.Chart.Space.pas`、`Z.DrawEngine.Chart.Composite.pas`、`Z.DrawEngine.Chart.ScriptBoard.pas`。
- 平面图表：`Line`、`Area`、`Bar`、`Box`、`Candle`、`Pie`、`Scatter`、`Histogram`、`Heatmap`、`Hierarchy`、`Roc`、`ErrorBar`。
- 三维与立体装饰：`Depth3D`、`Project3D`、`ProjectDisc`、`Solid3D`、`Disc3D`、`Surface3D`。
- 统计学习辅助：`Z.DrawEngine.Chart.Learn.pas`（依赖 `dep/` 中的 `Z.Learn.*` 与 `Z.Industry.*` 子集）。

## 2. 脚本图表 `Z.DrawEngine.ScriptChart.*`（3 个 `.pas` + 10 个 `.inc`）

- `Z.DrawEngine.ScriptChart.pas` — 对外入口：`TScriptChart`（流程图）与图表脚本文档渲染。
- `Z.DrawEngine.ScriptChart.ChartDoc.pas` — 图表文档（`chart` 块）解析与出图。
- `Z.DrawEngine.ScriptChart.Markdown.pas` — Markdown 导出辅助。
- 内部实现（`.inc`）：`Common`（类型/工具）、`Model`（节点/边/子图）、`Parse`（流程图语法：flowchart/userflow/block、形状、边型、subgraph、note）、`Layout`（分层布局、环路由、& 扇入扇出）、`Render`（节点剪影、边标签、主题）、`Pick`（命中测试）、`Access`、`Diagnostics`（容错与警告收集）、`Data`（CSV 读取与列映射）、`Theme`（脚本侧主题）。
- 演示见 `demos/*/_296_ScriptChart_Overview`，支持 `--snapshot-all` / `--export-all` 分页出图。

## 3. 渲染引擎与接口

- 核心：`Z.DrawEngine.pas`（2D/3D 矢量绘制、图层、字体缓存、位图输出）、`Z.DrawEngine.BoxListTool.pas`、`Z.DrawEngine.Coord3D.pas`、`Z.DrawEngine.Coord3D.Scene.pas`、`Z.DrawEngine.Node.pas`、`Z.DrawEngine.PictureViewer.pas`。
- Delphi FMX/VCL 接口：`Z.DrawEngine.FMX.pas`、`Z.DrawEngine.FMXCharacterMapBuilder.pas`、`Z.DrawEngine.SlowFMX.pas`、`Z.DrawEngine.ControlBoxForFMX.pas`、`Z.DrawEngine.VCL.pas`（位于 `src/DrawInterfaceInFMX/`、`src/DrawInterfaceInVCL/` 同名单元）。
- Lazarus LCL / OpenGL 接口：`Z.DrawEngine.LCL.Control.pas`、`Z.DrawEngine.LCL.Image.pas`、`Z.DrawEngine.LCL.OpenGL.pas`（位于 `src/LCLDrawEngineControl/`、`src/LCLDrawEngineImage/`），另附 `ZDrawEngineLCLOpenGL.pas` 与 `ZDrawEngineLCLOpenGL.lpk` 包。
- UI 体系 `Z.DrawEngine.UI.*`（12 个 `.pas`）：`Types`、`Core`、`Theme`、`Anim`、`Text`、`Image`、`Widgets`、`Window`、`List`、`Combo`、`Popup`、`App`。

## 4. 光栅库 `Z.MemoryRaster.*`（77 个 `.pas` + 33 个 `.inc`，其中 CVTOOL 60 个 `.pas`）

- 核心与格式：`Z.MemoryRaster.pas`、`RasterClass.inc`、`SequenceClass.inc`、`API.inc`、`Vertex.inc`、`Agg.inc`、`PNG.pas` + 8 个 `PNG.*.inc`、`JPEG.pas` + 10 个 `JPEG.*.pas`、`WEBP.pas` + 11 个 `WEBP.*.inc`（另见 `Z.JLS.*` 10 个 `.pas` 提供 JPEG-LS）。
- 字体：`Z.MemoryRaster.Font.inc`、`Z.MemoryRaster.Font.Data.inc`，配套 4 个资源文件（`MemoryRaster_DefaultFont`、`MemoryRaster_LargeFont` 的 `.rc/.RES` 与 `.zFont`）。
- 图像处理：`Z.MemoryRaster.MorphologyBinaryzation.inc`、`MorphologyExpression.pas`、`MorphologyRCLines.inc`、`MorphologySegmentation*.inc`、`Morphomatics.inc`、`SigmaGaussian.inc`、`Motion.pas`、`DocumentTextDetector.pas`、`Z.MemoryRaster.CVTOOL.*`（60 个 `.pas`，计算机视觉工具箱）。

## 5. 矢量光栅化 `Z.Agg.*`（134 个 `.pas` + 24 个 `.inc`）与 `Z.JLS.*`（10 个 `.pas`）

- `Z.Agg.*` 是 AggPasMod（AGG 2.4 的 Pascal 移植）完整源码：基础/数学、路径存储、变换（仿射/透视/双线性/视口）、扫描线光栅化（AA/复合/轮廓）、Span 生成器（渐变、图像滤波、重采样、图案、Gouraud）、像素格式 `.inc` 模板、渲染器与自适应顶点生成。
- `Z.JLS.*` 是 pascal_jls（MIT）的 JPEG-LS 编解码单元：`BaseCodec`、`BitIO`、`Codec`、`Decoder`、`Encoder`、`Global`、`Jpegmark`、`Lossless`、`Lossy`、`Melcode`。

## 6. 其它 `src/` 文件

- `Z.Sound.pas` — 音频门面桩（不含 MiniAudio/BASS 等后端，无 demo 引用）。
- `Z.ZDB2.Raster.pas` — ZDB2 与光栅的桥接单元。
- `ZDrawEngineLCLOpenGL.pas` + `ZDrawEngineLCLOpenGL.lpk` — Lazarus 包与注册。
- `MemoryRaster_DefaultFont.rc/.RES`、`MemoryRaster_LargeFont.rc/.RES`、`MemoryRasterFont.zFont`、`MemoryRasterLargeFont.zFont` — 内置字体资源。
- `.zFont` / `.RES` 为二进制资源，仓库原样保留；来源边界见 `THIRD_PARTY_NOTICES.md` §2.1。

## 7. 依赖闭包 `dep/`（66 个 `.pas` + 93 个 `.inc` + 2 个 `.asm` + 2 个 `.obj`）

- 核心底座：`Z.Core.pas`（+ 20 个 `Z.Core.*.inc`）、`Z.PascalStrings.pas`、`Z.UPascalStrings.pas`、`Z.UnicodeMixedLib.pas`、`Z.Status.pas`、`Z.MemoryStream.pas`、`Z.Expression.pas`、`Z.Number.pas`、`Z.Geometry2D.pas`、`Z.Geometry3D.pas`、``Z.Cadencer.pas`、`Z.Parsing.pas`、`Z.OpCode.pas`、`Z.IOThread.pas`、`Z.Notify.pas`、`Z.ListEngine.pas`、`Z.HashList.Templet.pas`、`Z.TextDataEngine.pas`、`Z.Instance.Tool.pas`、`Z.DFE.pas`、`Z.FragmentBuffer.pas`、`Z.MovementEngine.pas`、`Z.BulletMovementEngine.pas`、`Z.Line2D.Templet.pas`、`Z.FPC.GenericList.pas`、`Z.Compress.pas`、`Z.LZ4_Pas.pas`、`Z.Snappy_Pas.pas`、`Z.UReplace.pas`、`Z.Status.Exception_Helper.pas`。
- 数据与存储：`Z.ZDB2.pas`、`Z.ZDB.pas`、`Z.ZDB.*` 系列、`Z.Json.pas`、`Z.Delphi.JsonDataObjects.pas`、`Z.MediaCenter.pas`、`Z.ZDB2.Thread.pas`、`Z.ZDB2.Thread.Queue.pas`、`Z.ZDB.HashField_LIB.pas`、`Z.ZDB.HashItem_LIB.pas`。
- 数学/统计子集（因 Chart.Learn 纳入）：`Z.Learn.pas`、`Z.Learn.KDTree.pas`、`Z.Learn.KM.pas`、`Z.Learn.Survival.pas`、`Z.Learn.Type_LIB.pas`、`Z.Industry.Common.pas`、`Z.Industry.SPC.pas` 及 `Z.Learn.*.inc`。
- 密码与摘要：`Z.Cipher.pas` 及 `Z.Cipher*.inc`（含 `imp_TBlowfish.inc`、`imp_TSerpent.inc` 等）、`Z.MD5.pas`、`Z.MD5_32.asm` / `Z.MD5_64.asm`、`Z.MD5_32.obj`、`Z.MD5_64.obj`、`Z.AES.pas`、`Z.Int128.pas`（洁净修补版）。
- 其它 `Z.*.inc`：平台与条件编译片段（`Z.Define.inc`、`Z.Core.FPCParallelFor.inc`、`Z.Json_fpc.inc`、`Z.Cipher.imp_BaseDefine.inc`、`Z.Cipher.imp_THashMD5.inc` 等）随各单元就近引用。

## 8. 编译搜索路径

- Delphi：`demos/delphi/<工程>` 的 `DCC_UnitSearchPath` 为 `..\..;..\Common;..\..\..\src;..\..\..\dep;$(DCC_UnitSearchPath)`。
- Lazarus：`demos/lazarus/<工程>` 的 unit path 为 `.`、`lazarus/Common`、`..\src`、`..\dep`，requires `LazOpenGLContext`。
- 自己建工程：把 `src/` 与 `dep/` 两个目录加入 search path，`{$I Z.Define.inc}` 由 `dep/` 提供；FMX/VCL/LCL 接口单元各自只需要对应平台的搜索目录。