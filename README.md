# Z-Chart

> **Z 系开源项目导航**：本项目属于 Z 系开源生态。项目入口 [zpascal.net/capability/chart-overview.html](https://zpascal.net/capability/chart-overview.html) · 能力与下载总览 [zpascal.net](https://zpascal.net/) · 桌面工作台 [Z-Studio](https://zpascal.net/zstudio.html) · 开源主页 [GitHub @PassByYou888](https://github.com/PassByYou888) · 问题反馈 [Issues](https://github.com/PassByYou888/Z-Chart/issues)

> 中文版：[README.md](README.md) | English version: [README_en.md](README_en.md)

> **开发理念：以人类为中心，借助 AI 的力量。** 老张的所有项目都坚持这一原则：离开 AI 之后，人类仍然可以胜任并接手现有的开发。例如，你现在使用一个仓库的代码继续开发，可以完全脱离 AI，依靠源码、文档和常规工程流程独立完成；AI 只是加速开发的力量，不是接手项目的门槛。

**纯 Pascal 的图表与脚本图表引擎**——把「图表引擎 + ScriptChart 流程图/图表文档 + 矢量渲染引擎 + 光栅引擎 + Z 基础库」整理为一个可编译、可运行、可发布的独立仓库，面向 **Delphi 37** 与 **Free Pascal 3.2.2 / Lazarus 4.8**（Windows x64），全部演示走纯软件光栅即可出图。

- 仓库：<https://github.com/PassByYou888/Z-Chart>
- 中文文档即本页；英文对应 [`README_en.md`](README_en.md)；机器可读摘要 [`llms.txt`](llms.txt)
- 许可：GPL-3.0-or-later（第三方组件见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) 与 [`LICENSES/`](LICENSES/)）

---

## 这是什么

Z-Chart 来自 Z 系图形栈的图表分支。它不是一个只有折线柱状的封装，而是一整套自底向上的纯 Pascal 绘制栈：

- **Chart 图表引擎**：33 个单元，覆盖折线/面积/柱/堆叠/箱线/蜡烛/饼/环/散点/直方图/热力图/层级/ROC/误差棒/复合图等 2D 图表，以及立体 3D、深度 3D、曲面 3D、投影装饰和 2D/3D 效果系列。
- **ScriptChart 脚本图表**：3 个单元 + 10 个实现片段，用文本脚本描述流程图（`flowchart` / `userflow` / `block`，形状、边型、子图、备注、中文标签、自动布局与回路路由）或图表文档（`chart` 块，数据可内联、可读 CSV，带主题、警告容错与 Markdown 导出）。
- **DrawEngine 渲染引擎**：2D/3D 矢量绘制、图层与字体缓存，带 Delphi FMX、VCL、Lazarus LCL 与 OpenGL 接口，以及 12 个单元的 UI 体系。
- **MemoryRaster 光栅引擎**：77 个单元 + 33 个片段，含 PNG/JPEG/JPEG-LS/WebP 编解码、字体渲染、形态学、运动估计、文档文本检测和 60 个 CV 工具箱单元。
- **Agg + JLS**：AggPasMod 移植的 Anti-Grain Geometry 2.4（158 个文件）与 pascal_jls 的 JPEG-LS 编解码（10 个单元）。
- **Z 基础库闭包**：`dep/` 中的 163 个文件，提供字符串、流、容器、ZDB/ZDB2、密码摘要、JSON，以及 Chart.Learn 需要的统计学习子集。

> 命名说明：本轮发布**保持母体 `Z.*` 单元名与原类名不变**，没有改名，也没有发明新前缀。

![Delphi 280 总览：四张卡片共用 TChart 门面](demos/screenshots/delphi_chart_280_Chart_Overview.jpg)

![Delphi 289 立体 3D 画廊](demos/screenshots/delphi_chart_289_Chart_Solid3D.jpg)

![Delphi 296 ScriptChart 第 1 页：订单履约流程图](demos/screenshots/delphi_scriptchart_296_01_flow_td.jpg)

![Lazarus 297 图表相机实验室：同一相机记录下的两种镜头、剖切与仪表](demos/screenshots/lazarus_chart_297_Chart_CameraLab.jpg)

---

## 模块矩阵

- `src/Z.DrawEngine.Chart.*` — 33 个 `.pas`：`TChart` 门面、14 个公共/布局单元、12 种平面图表、6 个 3D 投影与立体装饰单元、1 个统计学习辅助单元。
- `src/Z.DrawEngine.ScriptChart.*` — 3 个 `.pas` + 10 个 `.inc`：`TScriptChart` 流程图、`ChartDoc` 图表文档、Markdown 导出；解析、分层布局、回路路由、命中测试、诊断、CSV 数据、主题。
- `src/Z.DrawEngine.*` 其余 — 核心引擎 6 个（`Z.DrawEngine`、`BoxListTool`、`Coord3D`、`Coord3D.Scene`、`Node`、`PictureViewer`）+ UI 12 个 + Delphi FMX/VCL 接口 5 个 + Lazarus LCL 接口 3 个，另附 LCL-OpenGL 包 `.lpk`。
- `src/Z.MemoryRaster.*` — 110 个文件（77 `.pas` + 33 `.inc`），其中 `Z.MemoryRaster.CVTOOL.*` 占 60 个 `.pas`；另含 2 `.rc`、2 `.RES`、2 `.zFont` 字体资源。
- `src/Z.Agg.*` — 158 个文件（134 `.pas` + 24 `.inc`），AGG 2.4 的 Pascal 移植 AggPasMod。
- `src/Z.JLS.*` — 10 个 `.pas`，pascal_jls 的 JPEG-LS 编解码。
- `src/` 其它 — `Z.Sound.pas`（无后端门面）、`Z.ZDB2.Raster.pas`、`ZDrawEngineLCLOpenGL.pas`、`ZDrawEngineLCLOpenGL.lpk`。
- `dep/` — 163 个文件（66 `.pas` + 93 `.inc` + 2 `.asm` + 2 `.obj`）：Z 主库根目录基础闭包、5 个 ObjectData 单元、7 个 Learn/Industry 单元与全部 `Z.Learn.*.inc`；`Z.AES.pas` 与 `Z.Int128.pas` 为洁净修补版。
- `demos/` — 17 个 Delphi 工程 + 18 个 Lazarus 工程（共 35 台，编号 280–297），统一 `pmmake.pms`，62 张实拍截图。
- `docs/`、`source-data/`、`LICENSES/` — 构建验证记录、单元地图、截图索引、CodeBuilder 配置与覆盖层、改名任务单、第三方许可全文。

---

## 上游来源与整理工作量

本仓库由母体工作盘导出后整理为独立发行树，所有源文件保留原名，整理过程可复核：

- 源码导出：用 SourceCodeBuilderTool 按 10 条规则从 `<core-lib>\Render` 根与子接口目录、`<core-lib>` 根、`<core-lib>\ObjectData`（5 文件）、`<core-lib>\Learn`（7 单元 + 片段）导出，最终 `files selected 523 / unchanged 523 / directives ok 284 bad 0 / RESULT SUCCESS`。
- 合规整改：母体 `<core-lib>` 根的同名 `Z.AES.pas`、`Z.Int128.pas` 文件头声明源自第三方且未附许可，本次弃用；改用 Z-H265 的洁净实现，并为 Delphi 37 做了运算符、类型转换、`inline`、`POINTERMATH` 与 `TAESBuffer` 参数等兼容性修补（详见 `THIRD_PARTY_NOTICES.md` §1.4），修补后两套编译器全量通过。
- 依赖闭包：Render 引用到 `<core-lib>` 根与 Render 之外的单元仅 10 个，已全部加入 `dep/`；确认不含 H.264/H.265/FFmpeg/音频编解码/MiniAudio/BASS。
- 演示整理：`<demos>\Chart_Demo` 17 台 Delphi、`<demos>\Chart_Demo` 18 台 Lazarus 去掉旧 `Binary/` 后合并；用 `demos/pmmake.pms` 统一生成/修复 35 个工程文件（0 警告，无绝对路径）；Delphi 侧 18 份 README 中 298 行表格全部改成平铺列表。
- 构建与运行：全量重建 Delphi 17/17（58.8 秒）与 Lazarus 18/18（100.8 秒）；35 台逐一运行，34 台 `--auto` 正常退出，Delphi 296 用 14 页快照验证；62 张 PNG 转 JPG（质量 50）并核对尺寸全部 1440×900。

统计口径：`src/` 353 个源码文件（286 `.pas` + 67 `.inc`）共 214,001 行；`dep/` 的 `.pas`+`.inc` 共 242,892 行；`demos/delphi` 126 个文件（8,109 行），`demos/lazarus` 96 个文件（9,144 行）；全树不含构建产物与中间目录共 834 个文件、81.7 MB（其中截图 4.2 MB）。

---

## 拿来就能用

- **直接编译演示**：克隆后打开 `demos/delphi/` 或 `demos/lazarus/` 下任意工程即可看到完整 API 用法；无需第三方包管理器，全部依赖都在 `src/` 与 `dep/`。
- **接入自己的工程**：把仓库的 `src/` 与 `dep/` 两个目录加入编译器搜索路径（Delphi 用 `DCC_UnitSearchPath`，Lazarus 用 Other Unit Files），`uses Z.DrawEngine.Chart, Z.DrawEngine.Chart.All;` 即可开始；`Z.Define.inc` 由 `dep/` 提供。
- **脚本出图**：`Z.DrawEngine.ScriptChart` 接受文本脚本（流程图或 `chart` 文档）渲染成图，参考 `demos/*/_296_ScriptChart_Overview` 的 14 页样例、数据文件与导出参数。
- **纯软光栅输出**：`--mode=raster --theme=learn` 不依赖 GPU 与 OpenGL 驱动，适合服务器/虚拟机离线出图与自动化截图。

---

## 仓库结构

- `src/` — 图表、ScriptChart、渲染引擎、UI、光栅、AGG、JLS 与接口单元（360 个文件）。
- `dep/` — Z 基础库依赖闭包与洁净修补版 `Z.AES.pas` / `Z.Int128.pas`（163 个文件）。
- `demos/delphi/`、`demos/lazarus/`、`demos/screenshots/`、`demos/pmmake.pms` — 35 台演示、62 张截图、统一工程脚本。
- `docs/` — `build-and-verify.md`（构建验证）、`module-map.md`（单元地图）、`screenshots.md`（截图索引）。
- `source-data/` — `codebuilder/`（配置与覆盖层）、`pascal-unit-rewriter/job.json`（空规则身份任务单）。
- `LICENSES/`、`LICENSE`、`THIRD_PARTY_NOTICES.md` — 许可全文、项目许可、第三方归属与风险披露。
- `.scb_manifest` — SourceCodeBuilderTool 导出的逐文件清单（供复核 523 个源文件）。

---

## 快速开始

环境要求：Windows x64；Delphi 37（Studio 37.0）或 Lazarus 4.8 / FPC 3.2.2；重新生成工程需要 pmmake 1.1。已有的 `.dproj` 与 `.lpi` 可直接打开，不强制使用 pmmake。

1. 克隆仓库：`git clone https://github.com/PassByYou888/Z-Chart.git`。
2. 全量构建（可选，仓库已带 35 个工程文件）：
   - Lazarus：`pmmake --build-tree=demos\lazarus --jobs=8 --mode=Release --rebuild`
   - Delphi：先 `call "<Studio>\bin\rsvars.bat"`，再 `pmmake --build-tree=demos\delphi --jobs=6 --mode=Release --rebuild`
3. 运行：`demos/lazarus/Binary/*.exe` 或 `demos/delphi/Binary/*.exe`；无人值守截图用 `xxx.exe --auto=8 --mode=raster --theme=learn`（`--auto=<帧数>`）。
4. 296 专属：把 `_296_ScriptChart_Overview/data/` 下两个数据文件复制到 exe 同目录；Delphi 用 `--snapshot-all <目录>`、Lazarus 用 `--export-all=<目录>` 导出 14 页。

---

## 单元地图

- 图表引擎 `Z.DrawEngine.Chart.*`：`Chart`（门面）、`All`（注册）、`Base/Data/Canvas/Axis/Legend/Reference/Series/Window/Scene/Space/Composite/ScriptBoard`，图表类型 `Line/Area/Bar/Box/Candle/Pie/Scatter/Histogram/Heatmap/Hierarchy/Roc/ErrorBar`，三维 `Depth3D/Project3D/ProjectDisc/Solid3D/Disc3D/Surface3D`，以及 `Learn`。
- ScriptChart `Z.DrawEngine.ScriptChart.*`：`ScriptChart`、`ChartDoc`、`Markdown` 与 `Common/Model/Parse/Layout/Render/Pick/Access/Diagnostics/Data/Theme` 片段。
- 渲染与 UI：`Z.DrawEngine` 核心 6 单元、`Z.DrawEngine.UI.*` 12 单元、`DrawInterfaceInFMX` / `DrawInterfaceInVCL` / `LCL_Opengl` / `LCLDrawEngineControl` / `LCLDrawEngineImage` 接口。
- 光栅：`Z.MemoryRaster.pas`、`PNG.pas` + 片段、`JPEG.*` 11 单元、`WEBP.*`、字体资源、形态学与 `CVTOOL.*` 60 单元。
- 依赖：Z 核心/容器/流/ZDB/ZDB2/JSON/Cipher/MD5 + Learn/Industry 子集（完整逐单元清单见 [`docs/module-map.md`](docs/module-map.md)）。

---

## Demo 清单

35 台演示覆盖 280–297；逐台说明见 [`demos/README.md`](demos/README.md)，62 张截图逐张说明见 [`docs/screenshots.md`](docs/screenshots.md)。

- 280 总览 — 四张卡片共用 `TChart` 门面，页眉打印已注册类型清单（Delphi / Lazarus）。
- 281 趋势、缺口与堆叠 — 缺失样本、平滑/阶梯曲线、堆叠带、密集团环标签（Delphi / Lazarus）。
- 282 分布与不确定性 — 直方图、四组箱线图、二维误差棒、两簇散点（Delphi / Lazarus）。
- 283 分类器证据 — ROC、混淆矩阵热图、各类精确率/召回率/F1 分组柱（Delphi / Lazarus）。
- 284 金融视图 — OHLC 蜡烛+均线、堆叠成交量、权益带、负回撤面积（Delphi / Lazarus）。
- 285 十一宫格 — 11 种平面图表各一台 `TChart`（Delphi / Lazarus）。
- 286 主题实验室 — 30 套主题注册表的视觉验证（Delphi / Lazarus）。
- 287 压力实验室 — 四组大样本 + 实测渲染耗时（Delphi / Lazarus）。
- 288 分析工作台 — 收入对计划、队列留存、渠道构成、延迟分位数（Delphi / Lazarus）。
- 289–290 立体 3D / 深度 3D — 轴测立体装饰与 Z 作为数据维度的深度投影（Delphi / Lazarus）。
- 291–295 效果画廊 — 2D/3D 效果系列 I–III：小提琴、桑基带、旭日层级、坡度、排名变化、密度分箱、体素、瀑布帘、拉伸圆环等（Delphi / Lazarus）。
- 296 ScriptChart 总览 — 流程图与图表文档共 14 页：TD/LR、9 种形状、block 扇入扇出、中文标签、柱线组合、堆叠、饼/环、散点、log10、热力图、CSV 读入、3 条警告容错、中文图表主题（Delphi / Lazarus）。
- 297 Chart Camera Lab — 一条相机记录、两种镜头角（pie3dproj 30°/78°）、donut3dproj 剖切与 gauge3dproj 仪表（仅 Lazarus）。

---

## 构建验证记录

- 导出：523 个源文件，二次运行 `unchanged 523`，幂等；284 条编译指令全部正常、0 条坏指令。
- 工程：pmmake 生成 35 个工程（17 dproj + 18 lpi），`warnings=0`，工程内无绝对路径。
- 编译：Delphi 37 Win64 **17/17 通过**（58.8 秒，6 并发）；Lazarus 4.8 / FPC 3.2.2 Win64 **18/18 通过**（100.8 秒，8 并发）。
- 运行：34 台 `--auto=8` 正常退出并写日志；Delphi 296 以 14 页 `--snapshot-all` 全部 `STATUS=OK`；CSV 页读出 4 行 2 序列，容错页记录 3 条警告仍正常出图。
- 截图：62 张 PNG → JPG q50，8,593,993 B → 4,185,608 B，62/62 尺寸 1440×900。
- 证据与复现：见 [`docs/build-and-verify.md`](docs/build-and-verify.md)。

---

## 命名与迁移说明

- 本轮发布**未改名、未迁移命名空间**：`src/` 与 `dep/` 保留母体 `Z.*` 原名（`Z.DrawEngine.*`、`Z.MemoryRaster.*`、`Z.Agg.*`、`Z.JLS.*` 等），用户未指定新前缀，按 Z 系发布规则命名权归人类。
- `source-data/pascal-unit-rewriter/job.json` 是 `pascal-unit-rewrite/v1` 的空规则任务单（`units` / `symbols` / `custom` 均为空），记录「本轮不发生改名」。构建机上未找到 `PascalRewriteModelCli.exe` / `PRP.exe`，因此未生成执行模型、未运行改写；仓库内容保持原名，与空规则预期一致。
- `dep/` 中 `Z.AES.pas` 与 `Z.Int128.pas` 不是母体旧版：前者来自 Z-H265 洁净实现并加 Delphi 37 兼容修补，后者同样；文件头许可声明已核对，详见第三方说明 §1.4。
- 若将来需要改名，可在装有 PRP 的机器上对 `source-data/pascal-unit-rewriter/job.json` 填入新前缀规则后重新生成模型执行；本仓库未预置任何改名后代码。

---

## 授权与法律风险自评清单

**总体**：本仓库按 GPL-3.0-or-later 发布。作者原创部分（Chart、ScriptChart、DrawEngine、UI、MemoryRaster 原创单元、CVTOOL 中独立编写的部分、demos、docs、Z 基础库闭包中的作者单元）版权归老张（PassByYou888）所有；第三方部分（包括 CVTOOL 中引用 OpenCV 源码路径的 57 个单元与 `Z.Learn.*` 数值核）保留原版权与许可。

- **已核实的第三方许可（均与 GPL-3.0-or-later 兼容）**：AGG 2.4 / AggPasMod（AGG 2.4 Public License）、pascal_jls（MIT）、CharLS 参考（BSD-3-Clause）、IJG JPEG（IJG License）、libwebp 派生（BSD-3-Clause）、JsonDataObjects（MIT）、mbed TLS Blowfish 移植（Apache-2.0）、MD5 x64 汇编（MPL-2.0 或 LGPL-3.0-or-later，按 LGPL-3.0-or-later 使用）。许可全文在 `LICENSES/`。
- **OpenCV 归属（CVTool 60 单元）**：仓库内 60 个 `Z.MemoryRaster.CVTOOL.*` 单元中有 57 个文件头引用 OpenCV `modules/...` 路径或标注 `Ported from`；适用 OpenCV 4.x **Apache-2.0**（早期 3.x 为 BSD-3-Clause），应保留 OpenCV 版权、NOTICE、修改声明与许可全文（`LICENSES/Apache-2.0.txt` 已收录 Apache-2.0 文本）。不能将 CVTOOL 全部声称为作者独立原创。
- **ALGLIB 与 NLopt**：`Z.Learn.*.inc` 等数值核与 ALGLIB Free Edition 同源，适用 **GPL-2.0-or-later**（商业授权需另行取得），其中 Cephes/Moshier 特殊函数保留 Stephen L. Moshier 的版权；`Z.Learn.NLOPT.*` 为 NLopt 2.8.0 移植（主体 MIT，Luksan PLIP/PLIS/PNET 子算法为 LGPL-2.1-or-later），应保留版权、许可文本与修改声明。
- **已整改**：母体旧版 `Z.AES.pas`（文件头称基于 EldoS / Alexander Ionov）与旧版 `Z.Int128.pas`（文件头称基于 eStreamSoftware/delphi-int128，需商业许可）已替换为 Z-H265 洁净实现；本仓库不含这两份旧文件。
- **残余风险 1 — 内置位图字体资源**：4 个 `.RES`/`.zFont` 文件与字体数据片段由母体 `<core-lib>\zAI\FontBuild` 生成，未留原字体名称与许可记录。正式商业发布前需补充授权证明或换用许可明确的开源字体重新生成。
- **残余风险 2 — 其它密码算法**：`dep/Z.Cipher.imp_TSerpent.inc` 注释称参考 Serpent 官方实现，原参考代码未附单独许可；MARS/Twofish/RC6 等为历史整理，未逐一追溯。`Z.AES` 与核心摘要已不含此类问题。
- **残余风险 3 — 母体路径注释**：源码注释中残留少量母体工作盘路径（非 include、不参与编译），不影响构建，但对外阅读时可忽略。
- **已排除项**：本仓库不含 H.264/H.265、FFmpeg、MiniAudio、MP3/AAC/FLAC/Opus、BASS 及其它非 Chart 模块；`Z.Sound.pas` 只是无后端门面，不被 demo 引用。
- **未做的声明**：本清单不是法律意见，也不提供专利 FTO（自由实施）分析；商业分发前请结合自己的法务流程评估上述残余风险。

---

## 算法、著作权、专利与许可

- **著作权**：作者原创源码、文档、演示与截图归老张（PassByYou888）；第三方派生文件在文件头或 `THIRD_PARTY_NOTICES.md` 标明上游作者。
- **商标/背书**：libwebp 派生部分不得使用 Google 名称背书；AGG、pascal_jls、CharLS、IJG、JsonDataObjects、mbed TLS 等均不得暗示原作者为 Z-Chart 背书。
- **专利**：本仓库不包含视频/音频编解码标准；图像库（AGG、IJG、libwebp、pascal_jls）与图表引擎按通用图形/数学算法提供，不附带任何明示或暗示的专利授权。Chart.Learn 的统计与学习算法只作绘图辅助，不附带准确性或适销性担保。
- **许可兼容性**：MIT / BSD-3-Clause / Apache-2.0 / IJG / AGG 2.4 与 LGPL-3.0-or-later 组件并入 GPL-3.0-or-later 组合作品；LGPL 组件以可重新链接的汇编/对象形式随源码分发，源码同时提供。逐项见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。

---

## 已知限制与未纳入项

- 平台：本仓库只在 **Windows x64** 上验证过 Delphi 37 与 Lazarus 4.8 / FPC 3.2.2；Linux/macOS 需要自行调整接口单元，未验证。
- 接口：Delphi 侧演示使用 FMX（`-mode=raster` 时不依赖 GPU）；VCL 与 Lazarus LCL/OpenGL 接口在源码中提供，35 台演示未逐一覆盖 VCL 窗口与硬件 GL 路径。
- Delphi 296 没有 `--auto` 参数，自动化验证需用 `--snapshot-all`；Lazarus 297 Camera Lab 仅存在于 Lazarus 套件。
- `Z.Sound.pas` 无音频后端；`Z.DrawEngine.Chart.Learn.pas` 依赖的 `Z.Learn.*` / `Z.Industry.*` 只是最小闭包，不代表完整 Z-Learn 发行。
- 未纳入 H.264/H.265、FFmpeg、MiniAudio、MP3/AAC/FLAC/Opus、BASS、Nav、RULE 及母体其它非 Chart 模块；无 Linux 二进制与预编译包（本轮 Release 如需预编译 exe 另行附件发布）。
- 内置字体资源的许可记录缺失（见上节残余风险 1）。

---

## 相关 Z 系项目

- **Z-H265** — HEVC 编解码；本仓库洁净版 `Z.AES.pas` / `Z.Int128.pas` 的来源。
- **zGameWare** — Z 系游戏/渲染发行仓库（GW.* 命名空间，由 Z.* 改名）；本仓库的 README 章节结构、合规文档模板与 pmmake 约定参考了它。
- **Z-Raster** — 光栅与渲染相关发行。
- **Z-NLP** — Z 系自然语言处理发行；`source-data/pascal-unit-rewriter/` 的空规则任务单格式参考了它。
- **Z-CVTool** — 计算机视觉工具箱；本仓库 `src/Z.MemoryRaster.CVTOOL.*` 为其同源单元。

---

## 技术体系构成

按项目源码文件归类：

- 渲染与图形体系（S09）
- 算法体系（S10）
- 基础库体系（S01）

---

## 代码量统计

- 代码行（非空、非注释）：418,489 行
- 物理行：533,590 行
- 代码文件：630 个
- 语言构成：Pascal 418,074 行（99.9%）；ASM 415 行（0.1%）
- 统计口径：代码行为非空且非注释行，不统计二进制、窗体与工程描述文件。

---

## AI 重生成成本假设估算

> 说明：本仓库代码不一定是全部由 AI 生成，很多可能由人工编写；以下仅为“如果本项目全部代码由 AI 从零重新生成”的假设性估算，不代表实际发生费用。价格按 2026 年 12 月 API 标价（1 美元 ≈ 7.1 元人民币）；假设白天工作（不使用 DeepSeek 夜间空闲折扣），按统计学估算，平均每个项目会失败 3 次以上；这里按 3 次失败保守计算（1 次成功 + 3 次失败重试，共 4 次尝试），每轮尝试按源码 token 的输入 5 倍、输出 2 倍计算，不含缓存与 Batch 折扣。
>
> 所有项目都不是凭空造出来的，而是在反反复复的失败、跌倒与重试中不断尝试做出来的，这也是 AI 智能体开发项目的常态。在智能体与 AI 时代普及之前，作者经常推翻自己的设计与架构；每一次推翻都是一次进步，每一次推翻也都是从头再来。大家可以从 ZServer4D，以及从 ZNet 到 ZNetV2 等项目的演进中看到这种蛛丝马迹。

- 源码规模：约 5,015,573 tokens（按 3.34 字符/token 抽样换算）
- 假设 token 消耗：输入约 100,311,460 tokens、输出约 40,124,584 tokens
- DeepSeek（deepseek-v4-pro 白天价）：约 ¥1,986（$280）
- Claude（Claude Sonnet 5.5/5.6）：约 ¥4,273（$602）
- GPT（GPT-6.2 Sol）：约 ¥4,273（$602）

---

## 截图图库（62 张，1440×900）

全部截图由本次新编译的 35 个演示在 `--mode=raster --theme=learn` 下实拍；原始 PNG 经质量 50 转 JPG，尺寸均核对为 1440×900。文件名与逐张说明另见 [`docs/screenshots.md`](docs/screenshots.md)。

### Delphi 套件 · 图表演示（16 张）

![Delphi 280 总览](demos/screenshots/delphi_chart_280_Chart_Overview.jpg)

280 总览：四张卡片共用一个 `TChart` 门面，页眉列印已注册图表类型清单。

![Delphi 281 趋势、缺口与堆叠](demos/screenshots/delphi_chart_281_Chart_Trends.jpg)

281 趋势、缺口与堆叠：缺失样本、平滑与阶梯曲线、堆叠带、密集的圆环标签。

![Delphi 282 分布与不确定性](demos/screenshots/delphi_chart_282_Chart_Distribution.jpg)

282 分布与不确定性：直方图、四组箱线图、二维误差棒估计、两簇数值散点。

![Delphi 283 分类器证据](demos/screenshots/delphi_chart_283_Chart_Classifier.jpg)

283 分类器证据：ROC 曲线、混淆矩阵热图、各类别精确率/召回率/F1 分组柱。

![Delphi 284 金融视图](demos/screenshots/delphi_chart_284_Chart_Financial.jpg)

284 金融视图：OHLC 蜡烛与均线、堆叠成交量、围绕基准的权益带、负回撤面积。

![Delphi 285 十一宫格](demos/screenshots/delphi_chart_285_Chart_Dashboard.jpg)

285 十一宫格：十一种平面图表各占一格真实 `TChart`，第十二格是一块说明牌。

![Delphi 286 主题实验室](demos/screenshots/delphi_chart_286_Chart_ThemeLab.jpg)

286 主题实验室：30 套主题注册表的视觉证明，三张图加一块审计面板随主题联动。

![Delphi 287 密集数据压力实验室](demos/screenshots/delphi_chart_287_Chart_StressLab.jpg)

287 密集数据压力实验室：四组大样本数据走同一图表门面，页脚给出实测渲染耗时。

![Delphi 288 分析工作台](demos/screenshots/delphi_chart_288_Chart_AnalyticsLab.jpg)

288 分析工作台：收入对计划、队列留存、渠道构成、延迟分位数。

![Delphi 289 立体 3D 画廊](demos/screenshots/delphi_chart_289_Chart_Solid3D.jpg)

289 立体 3D 画廊：轴测立体装饰器，每个系列绘制正面与偏移的顶面/侧面。

![Delphi 290 深度 3D 画廊](demos/screenshots/delphi_chart_290_Chart_Depth3D.jpg)

290 深度 3D 画廊：Z 作为真实数据维度的深度投影。

![Delphi 291 2D 效果画廊](demos/screenshots/delphi_chart_291_Chart_Effects2D.jpg)

291 2D 效果画廊：六种平面效果系列。

![Delphi 292 3D 效果画廊](demos/screenshots/delphi_chart_292_Chart_Effects3D.jpg)

292 3D 效果画廊：四种深度效果系列，复用斜投影但改变标记造型。

![Delphi 293 2D 效果画廊 II](demos/screenshots/delphi_chart_293_Chart_Effects2D_More.jpg)

293 2D 效果画廊 II：小提琴分布、加权桑基带、径向旭日层级、坡度/棒棒糖等。

![Delphi 294 2D 效果画廊 III](demos/screenshots/delphi_chart_294_Chart_Effects2D_Flow.jpg)

294 2D 效果画廊 III：排名变化、无重叠样本、六边形密度分箱、多轴剖面。

![Delphi 295 3D 效果画廊 II](demos/screenshots/delphi_chart_295_Chart_Effects3D_More.jpg)

295 3D 效果画廊 II：实心矩阵体素、填充瀑布帘、拉伸圆环、3D 金字塔等。

### Delphi 套件 · ScriptChart 296 分页（14 张）

![Delphi 296 第 1 页 订单履约](demos/screenshots/delphi_scriptchart_296_01_flow_td.jpg)

01 订单履约（flowchart TD）：菱形判定、圆柱数据、subgraph、边标签、note 备注。

![Delphi 296 第 2 页 新手引导路径](demos/screenshots/delphi_scriptchart_296_02_userflow_lr.jpg)

02 新手引导路径（userflow LR）：圆角节点、粗边与点线边、回路路由。

![Delphi 296 第 3 页 节点剪影](demos/screenshots/delphi_scriptchart_296_03_shapes.jpg)

03 节点剪影大全（block TD）：九种形状与链式边。

![Delphi 296 第 4 页 媒体流水线](demos/screenshots/delphi_scriptchart_296_04_pipeline_block.jpg)

04 媒体流水线（block LR）：& 扇入扇出、双向粗边、圆柱节点。

![Delphi 296 第 5 页 中文标签流程图](demos/screenshots/delphi_scriptchart_296_05_cjk_diagram.jpg)

05 中文标签流程图（flowchart TD）：CJK 标签与说明备注。

![Delphi 296 第 6 页 收入轨迹](demos/screenshots/delphi_scriptchart_296_06_chart_combo.jpg)

06 收入轨迹（chart）：柱 + 线 + 标记点 + 参考线 + 注释 + 分类轴。

![Delphi 296 第 7 页 渠道贡献](demos/screenshots/delphi_scriptchart_296_07_chart_stacked.jpg)

07 渠道贡献（stacked bar）：堆叠柱、堆叠分组、分类轴、参考线。

![Delphi 296 第 8 页 投资组合构成](demos/screenshots/delphi_scriptchart_296_08_chart_pie.jpg)

08 投资组合构成（pie / donut）：起始角、百分比标签、外置图例。

![Delphi 296 第 9 页 延迟与载荷](demos/screenshots/delphi_scriptchart_296_09_chart_scatter.jpg)

09 延迟与载荷（scatter / line）：散点、连线、标记大小、线性轴。

![Delphi 296 第 10 页 请求量](demos/screenshots/delphi_scriptchart_296_10_chart_log.jpg)

10 请求量跨越五个数量级（line）：log10 轴、刻度控制、整数格式。

![Delphi 296 第 11 页 活跃度热力图](demos/screenshots/delphi_scriptchart_296_11_chart_heatmap.jpg)

11 时段与地区活跃度（heatmap）：长表数据、渐变停靠点、打印单元格数值。

![Delphi 296 第 12 页 CSV 读入](demos/screenshots/delphi_scriptchart_296_12_chart_csv.jpg)

12 从 CSV 文件读营收（data: file）：CSV 读取、中文表头、相对路径；4 行 2 序列，STATUS=OK。

![Delphi 296 第 13 页 容错](demos/screenshots/delphi_scriptchart_296_13_chart_warnings.jpg)

13 容错（warnings）：未知列名、未知类型、未知关键字共 3 条警告，仍然完成出图。

![Delphi 296 第 14 页 中文图表文档](demos/screenshots/delphi_scriptchart_296_14_cjk_chart.jpg)

14 中文图表文档（CJK）：脚本侧主题、分类轴、内置图例。

### Lazarus 套件 · 图表演示（18 张）

![Lazarus 280 总览](demos/screenshots/lazarus_chart_280_Chart_Overview.jpg)

280 总览（LCL 版）：四张卡片共用一个 `TChart` 门面，页眉列印已注册图表类型清单。

![Lazarus 281 趋势、缺口与堆叠](demos/screenshots/lazarus_chart_281_Chart_Trends.jpg)

281 趋势、缺口与堆叠（LCL 版）：缺失样本、平滑与阶梯曲线、堆叠带、密集的圆环标签。

![Lazarus 282 分布与不确定性](demos/screenshots/lazarus_chart_282_Chart_Distribution.jpg)

282 分布与不确定性（LCL 版）：直方图、四组箱线图、二维误差棒估计、两簇数值散点。

![Lazarus 283 分类器证据](demos/screenshots/lazarus_chart_283_Chart_Classifier.jpg)

283 分类器证据（LCL 版）：ROC 曲线、混淆矩阵热图、各类别精确率/召回率/F1 分组柱。

![Lazarus 284 金融视图](demos/screenshots/lazarus_chart_284_Chart_Financial.jpg)

284 金融视图（LCL 版）：OHLC 蜡烛与均线、堆叠成交量、围绕基准的权益带、负回撤面积。

![Lazarus 285 十一宫格](demos/screenshots/lazarus_chart_285_Chart_Dashboard.jpg)

285 十一宫格（LCL 版）：十一种平面图表各占一格真实 `TChart`，第十二格是一块说明牌。

![Lazarus 286 主题实验室](demos/screenshots/lazarus_chart_286_Chart_ThemeLab.jpg)

286 主题实验室（LCL 版）：30 套主题注册表的视觉证明，三张图加一块审计面板随主题联动。

![Lazarus 287 密集数据压力实验室](demos/screenshots/lazarus_chart_287_Chart_StressLab.jpg)

287 密集数据压力实验室（LCL 版）：四组大样本数据走同一图表门面，页脚给出实测渲染耗时。

![Lazarus 288 分析工作台](demos/screenshots/lazarus_chart_288_Chart_AnalyticsLab.jpg)

288 分析工作台（LCL 版）：收入对计划、队列留存、渠道构成、延迟分位数。

![Lazarus 289 立体 3D 画廊](demos/screenshots/lazarus_chart_289_Chart_Solid3D.jpg)

289 立体 3D 画廊（LCL 版）：轴测立体装饰器，每个系列绘制正面与偏移的顶面/侧面。

![Lazarus 290 深度 3D 画廊](demos/screenshots/lazarus_chart_290_Chart_Depth3D.jpg)

290 深度 3D 画廊（LCL 版）：Z 作为真实数据维度的深度投影。

![Lazarus 291 2D 效果画廊](demos/screenshots/lazarus_chart_291_Chart_Effects2D.jpg)

291 2D 效果画廊（LCL 版）：六种平面效果系列。

![Lazarus 292 3D 效果画廊](demos/screenshots/lazarus_chart_292_Chart_Effects3D.jpg)

292 3D 效果画廊（LCL 版）：四种深度效果系列，复用斜投影但改变标记造型。

![Lazarus 293 2D 效果画廊 II](demos/screenshots/lazarus_chart_293_Chart_Effects2D_More.jpg)

293 2D 效果画廊 II（LCL 版）：小提琴分布、加权桑基带、径向旭日层级、坡度/棒棒糖等。

![Lazarus 294 2D 效果画廊 III](demos/screenshots/lazarus_chart_294_Chart_Effects2D_Flow.jpg)

294 2D 效果画廊 III（LCL 版）：排名变化、无重叠样本、六边形密度分箱、多轴剖面。

![Lazarus 295 3D 效果画廊 II](demos/screenshots/lazarus_chart_295_Chart_Effects3D_More.jpg)

295 3D 效果画廊 II（LCL 版）：实心矩阵体素、填充瀑布帘、拉伸圆环、3D 金字塔等。

![Lazarus 296 ScriptChart 总览主界面](demos/screenshots/lazarus_chart_296_ScriptChart_Overview.jpg)

296 ScriptChart 总览窗口主界面（LCL 版，`--auto` 单张截图）。

![Lazarus 297 图表相机实验室](demos/screenshots/lazarus_chart_297_Chart_CameraLab.jpg)

297 Chart Camera Lab（仅 Lazarus 套件）：一条相机记录、两种镜头（pie3dproj 30° 与 78°）、一个 donut3dproj 剖切和一行 gauge3dproj 仪表。

### Lazarus 套件 · ScriptChart 296 分页（14 张）

![Lazarus 296 第 1 页 订单履约](demos/screenshots/lazarus_scriptchart_296_01_flow_td.jpg)

01 订单履约（flowchart TD，LCL 版）：菱形判定、圆柱数据、subgraph、边标签、note 备注。

![Lazarus 296 第 2 页 新手引导路径](demos/screenshots/lazarus_scriptchart_296_02_userflow_lr.jpg)

02 新手引导路径（userflow LR，LCL 版）：圆角节点、粗边与点线边、回路路由。

![Lazarus 296 第 3 页 节点剪影](demos/screenshots/lazarus_scriptchart_296_03_shapes.jpg)

03 节点剪影大全（block TD，LCL 版）：九种形状与链式边。

![Lazarus 296 第 4 页 媒体流水线](demos/screenshots/lazarus_scriptchart_296_04_pipeline_block.jpg)

04 媒体流水线（block LR，LCL 版）：& 扇入扇出、双向粗边、圆柱节点。

![Lazarus 296 第 5 页 中文标签流程图](demos/screenshots/lazarus_scriptchart_296_05_cjk_diagram.jpg)

05 中文标签流程图（flowchart TD，LCL 版）：CJK 标签与说明备注。

![Lazarus 296 第 6 页 收入轨迹](demos/screenshots/lazarus_scriptchart_296_06_chart_combo.jpg)

06 收入轨迹（chart，LCL 版）：柱 + 线 + 标记点 + 参考线 + 注释 + 分类轴。

![Lazarus 296 第 7 页 渠道贡献](demos/screenshots/lazarus_scriptchart_296_07_chart_stacked.jpg)

07 渠道贡献（stacked bar，LCL 版）：堆叠柱、堆叠分组、分类轴、参考线。

![Lazarus 296 第 8 页 投资组合构成](demos/screenshots/lazarus_scriptchart_296_08_chart_pie.jpg)

08 投资组合构成（pie / donut，LCL 版）：起始角、百分比标签、外置图例。

![Lazarus 296 第 9 页 延迟与载荷](demos/screenshots/lazarus_scriptchart_296_09_chart_scatter.jpg)

09 延迟与载荷（scatter / line，LCL 版）：散点、连线、标记大小、线性轴。

![Lazarus 296 第 10 页 请求量](demos/screenshots/lazarus_scriptchart_296_10_chart_log.jpg)

10 请求量跨越五个数量级（line，LCL 版）：log10 轴、刻度控制、整数格式。

![Lazarus 296 第 11 页 活跃度热力图](demos/screenshots/lazarus_scriptchart_296_11_chart_heatmap.jpg)

11 时段与地区活跃度（heatmap，LCL 版）：长表数据、渐变停靠点、打印单元格数值。

![Lazarus 296 第 12 页 CSV 读入](demos/screenshots/lazarus_scriptchart_296_12_chart_csv.jpg)

12 从 CSV 文件读营收（data: file，LCL 版）：CSV 读取、中文表头、相对路径；4 行 2 序列，STATUS=OK。

![Lazarus 296 第 13 页 容错](demos/screenshots/lazarus_scriptchart_296_13_chart_warnings.jpg)

13 容错（warnings，LCL 版）：未知列名、未知类型、未知关键字共 3 条警告，仍然完成出图。

![Lazarus 296 第 14 页 中文图表文档](demos/screenshots/lazarus_scriptchart_296_14_cjk_chart.jpg)

14 中文图表文档（CJK，LCL 版）：脚本侧主题、分类轴、内置图例。

---

## 作者

老张（PassByYou888）— 2026。仓库与问题反馈：<https://github.com/PassByYou888/Z-Chart>。
