# demos — 35 台图表与脚本图表演示

本目录收录 Chart 引擎与 ScriptChart 脚本图表的完整可运行演示，分 Delphi FMX 与 Lazarus LCL 两套，共用同一份 `src/` 与 `dep/`。

## 目录结构

- `demos/pmmake.pms` — pmmake 1.1 工程脚本：统一 Release/Debug 模式、Win64 平台，自动发现并生成/修复 35 个工程文件（17 个 `.dproj` + 18 个 `.lpi`），unit 搜索路径指向 `demos/*/Common`、`..\src`、`..\dep`。
- `demos/delphi/` — 来自 `<demos>\Chart_Demo` 的 17 个 Delphi FMX/VCL 工程，`Common/` 下是 `ChartDemo.Common.pas` 与 `ChartDemo.Host.pas`。编号 280–296。
- `demos/lazarus/` — 来自 `<demos>\Chart_Demo` 的 18 个 Lazarus LCL 工程，`Common/` 下是 `ChartDemo.Base.pas` 与 `ChartDemo.Host.pas`，requires `LazOpenGLContext`。编号 280–297（比 Delphi 多出 297 CameraLab）。
- `demos/screenshots/` — 62 张实拍 JPG（1440×900，见 `docs/screenshots.md`）。截图来自本次新编译的 35 个可执行文件，原始 PNG 已压缩，不单独入库。
- 不提交 `Binary/`、`Temp/` 等构建产物；`demos/*/_296_ScriptChart_Overview/data/` 保存 296 运行所需的数据文件副本。

## 构建

在仓库根目录执行（需要 pmmake 1.1；Delphi 需先加载 `rsvars.bat` 环境）：

```
pmmake --build-tree=demos\lazarus --jobs=8 --mode=Release --rebuild
pmmake --build-tree=demos\delphi  --jobs=6 --mode=Release --rebuild
```

- 产物输出到 `demos/lazarus/Binary/`（18 个 exe）与 `demos/delphi/Binary/`（17 个 exe），中间文件进 `Temp/`。
- 2026-12-21 在 TestHost-3 实测：Lazarus 4.8 / FPC 3.2.2 Win64 18/18 通过（100.8 秒）；Delphi 37 Win64 17/17 通过（58.8 秒）。
- 也可以直接用 Lazarus IDE 打开任意 `.lpi`，或在 Delphi 中打开任意 `.dproj` 编译；工程内的搜索路径均为相对路径。

## 运行与截图参数

- 交互运行：直接双击 `Binary\*.exe`。
- 无人值守自动截图（除 Delphi 296 外都支持）：在输出目录执行 `xxx.exe --auto=8 --mode=raster --theme=learn`，会在当前目录写出 `_screen.png`（1440×900）、`_run.log`、`_data.json`。
- `--mode=raster` 走纯软件光栅输出（不依赖 GPU），`--theme=learn` 选用 Learn 主题；`--auto=8` 表示绘制完 8 帧后自动关闭。
- 296 的 ScriptChart 分页快照：
  - Delphi：`_296_ScriptChart_Overview.exe --snapshot-all <输出目录> --theme learn --mode raster`（Delphi 版没有 `--auto`，会弹交互窗口；`--snapshot-all` 导出 14 页 PNG 与日志后退出）。
  - Lazarus：`_296_ScriptChart_Overview.exe --export-all=<输出目录> --theme learn --mode raster`（导出 14 页）；也支持 `--auto` 截取主窗口单张图。
- 真值核对：296 第 12 页读取 CSV 的日志为 `STATUS=OK`、4 行 2 序列；第 13 页故意触发 3 条警告，`STATUS=OK` 仍完成出图。

## 296 的数据文件

`_296_ScriptChart_Overview` 需要 exe 同目录存在两个小文件：

- `_296_ScriptChart_Overview_sales.csv`（65 字节，中文表头 `季度,营收,目标`，4 行数据）。
- `_296_ScriptChart_Overview_sales.chart`（318 字节，ScriptChart 图表脚本文档）。

仓库副本在 `demos/delphi/_296_ScriptChart_Overview/data/` 与 `demos/lazarus/_296_ScriptChart_Overview/data/`；用 pmmake 或 IDE 重新编译后，请把这两个文件复制到 `Binary/` 再运行 296（否则 CSV 页会报找不到文件）。

## 演示清单（280–297）

- `_280_Chart_Overview` — 套件入口：四张代表性卡片共用 `TChart` 门面，页眉打印已注册图表类型清单。Delphi / Lazarus。
- `_281_Chart_Trends` — 趋势、缺口与堆叠：缺失样本、平滑 vs 阶梯曲线、堆叠带、密集圆环标签。Delphi / Lazarus。
- `_282_Chart_Distribution` — 分布与不确定性：直方图、四组箱线图、二维误差棒估计、两簇数值散点。Delphi / Lazarus。
- `_283_Chart_Classifier` — 分类器证据：ROC 曲线、混淆矩阵热图、各类别精确率/召回率/F1 分组柱。Delphi / Lazarus。
- `_284_Chart_Financial` — 金融视图：OHLC 蜡烛+均线、堆叠成交量、围绕基准的权益带、负回撤面积。Delphi / Lazarus。
- `_285_Chart_Dashboard` — 十一宫格：11 种平面图表各一台 `TChart`，第 12 格为说明牌。Delphi / Lazarus。
- `_286_Chart_ThemeLab` — 主题实验室：30 套主题注册表的视觉验证页，三图一面板随主题联动。Delphi / Lazarus。
- `_287_Chart_StressLab` — 密集数据压力实验室：四组大样本走同一门面并显示实测渲染耗时。Delphi / Lazarus。
- `_288_Chart_AnalyticsLab` — 分析工作台：收入对计划、队列留存、渠道构成、延迟分位数。Delphi / Lazarus。
- `_289_Chart_Solid3D` — 立体 3D 画廊：轴测立体装饰器（正面+偏移顶面/侧面）。Delphi / Lazarus。
- `_290_Chart_Depth3D` — 深度 3D 画廊：Z 作为真实数据维度的深度投影。Delphi / Lazarus。
- `_291_Chart_Effects2D` — 2D 效果画廊：六种平面效果系列。Delphi / Lazarus。
- `_292_Chart_Effects3D` — 3D 效果画廊：四种深度效果系列。Delphi / Lazarus。
- `_293_Chart_Effects2D_More` — 2D 效果画廊 II：小提琴分布、加权桑基带、径向旭日层级、坡度/棒棒糖等。Delphi / Lazarus。
- `_294_Chart_Effects2D_Flow` — 2D 效果画廊 III：排名变化、无重叠样本、六边形密度分箱、多轴剖面。Delphi / Lazarus。
- `_295_Chart_Effects3D_More` — 3D 效果画廊 II：实心矩阵体素、填充瀑布帘、拉伸圆环、3D 金字塔等。Delphi / Lazarus。
- `_296_ScriptChart_Overview` — ScriptChart 总览：一个窗口演示 `Z.DrawEngine.ScriptChart` 全家族——流程图脚本经 `TScriptChart` 变成节点与边图，图表文档 `chart` 块变成真实图表，共 14 页（含中文标签、CSV 读入、警告容错与脚本主题）。Delphi / Lazarus；数据文件见上节。
- `_297_Chart_CameraLab` — Chart Camera Lab（仅 Lazarus）：一条相机记录、两种镜头（`pie3dproj` 30° 与 78°）、一个 `donut3dproj` 剖切和一行 `gauge3dproj` 仪表。Lazarus。

Delphi 侧 17 个工程（280–296）各带一份 `README.md`，其中卡片清单已按平铺列表排版；Lazarus 侧页面说明内嵌在源码 `Title / SubTitle / Description / ReadmeLine` 中。