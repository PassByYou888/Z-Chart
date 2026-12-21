# 构建与验证记录（2026-12-21）

本页记录 Z-Chart 发布前在构建机 TestHost-3（Windows，PowerShell）上对仓库快照做的全量导出、编译、运行与截图验证。
所有数字来自当次命令输出与日志；二进制与日志未入库，只在本页留档。

## 1. 源码导出（SourceCodeBuilderTool）

- 工具：`SourceCodeBuilderTool.exe`（2026-12-20 版，位于 `<core-lib>\zAI_Key\SourceCodeBuilderTool\Win64\Release\`）。
- 配置：`source-data/codebuilder/Z-Chart.code_cfg`，10 条规则；覆盖层 `Z-Chart_ReplaceCode` 放入洁净修补版 `Z.AES.pas` 与 `Z.Int128.pas`（Index 6，优先于 `<core-lib>` 根同名文件）。
- 命令：`SourceCodeBuilderTool.exe --check-config`、`--dry-run`、正式运行（输出到空目录 `<temp>\zchart_stage`，连续两次运行验证幂等）。
- 结果：`files selected 523 / unchanged 523 / verified 336 / directives ok 284 bad 0 / RESULT SUCCESS`。
- 产物：`src/` 360 个文件（286 `.pas` + 67 `.inc` + 2 `.rc` + 2 `.RES` + 2 `.zFont` + 1 `.lpk`，65,482,330 字节，`.pas`+`.inc` 共 214,001 行）；`dep/` 163 个文件（66 `.pas` + 93 `.inc` + 2 `.asm` + 2 `.obj`，8,255,790 字节，242,892 行）；根目录同时生成 `.scb_manifest`。
- 依赖闭包核查：`<core-lib>\Render` 引用到 `<core-lib>` 根与 Render 之外的单元只有 10 个（`Z.Learn.*` 5 个、`Z.Industry.Common`、`Z.Industry.SPC`、`Z.MediaCenter`、`Z.ZDB.HashField_LIB`、`Z.ZDB2.Thread.Queue`，外加 `Z.Learn.*.inc`），已全部纳入 `dep/`；无 H.264/H.265/FFmpeg/MP3/MiniAudio/BASS 依赖。

## 2. 演示工程整理（pmmake 1.1）

- Delphi 演示来自 `<demos>\Chart_Demo`（去掉 `Binary/`），共 17 个工程 + `Common/`（`ChartDemo.Common.pas`、`ChartDemo.Host.pas`）。
- Lazarus 演示来自 `<demos>\Chart_Demo`（去掉 `binary/`），共 18 个工程 + `Common/`（`ChartDemo.Base.pas`、`ChartDemo.Host.pas`）；比 Delphi 多出 `_297_Chart_CameraLab`。
- 统一脚本 `demos/pmmake.pms`：`defaults` 为 `optimize=2 debuginfo=on modes=Debug,Release defaultmode=Release platforms=win64 scan=off`；`discover 'delphi'` 生成/修复 17 个 `.dproj`（kind auto，unitpath `delphi\Common`、`..\src`、`..\dep`，输出 `delphi\Binary`，中间目录 `..\Temp\dcu\${project}`）；`discover 'lazarus'` 生成/修复 18 个 `.lpi`（kind lcl，requires `LazOpenGLContext`，输出 `lazarus\Binary`）。
- 生成检查：`pmmake` 统计 `projects=35 / dproj=17 / lpi=18 / warnings=0`；工程文件中没有绝对路径（Delphi `DCC_UnitSearchPath` 为 `..\..;..\Common;..\..\..\src;..\..\..\dep;$(DCC_UnitSearchPath)`）。

## 3. 编译门禁（全量重建）

- Lazarus 4.8 / FPC 3.2.2 Win64：`pmmake --build-tree=demos\lazarus --jobs=8 --mode=Release --rebuild` → `tree=18 ok=18 failed=0 skipped=0 elapsed=100.8s`。
- Delphi 37 Win64（Studio 37.0，rsvars + msbuild）：`pmmake --build-tree=demos\delphi --jobs=6 --mode=Release --rebuild` → `tree=17 ok=17 failed=0 skipped=0 elapsed=58.8s`。

说明：最终源码是修补后的洁净版 `Z.AES.pas` / `Z.Int128.pas`。修补前 Delphi 曾因洁净版 `Z.Int128.pas` 使用了 FPC 可接受但 Delphi 拒绝的写法而 17/17 失败；按 `THIRD_PARTY_NOTICES.md` §1.4 修补后，Delphi 17/17 与 Lazarus 18/18 全部通过。产物计数：Delphi `Binary/` 17 个 exe、Lazarus `Binary/` 18 个 exe，均不提交。

## 4. 运行验证

- 统一参数：`--auto=8 --mode=raster --theme=learn`（`--auto=<frames>` 表示绘制 N 帧后自动关闭），每台写出 `_screen.png`（1440×900）、`_run.log`、`_data.json`。
- 结果：34 台以 `--auto` 正常结束并写入 `ok=true`；`_296_ScriptChart_Overview` 的 Delphi 版没有 `--auto` 开关（启动后会停在交互窗口），改用 `--snapshot-all <目录> --theme learn --mode raster` 导出 14 页，逐页 `_learn.log` 均为 `STATUS=OK`。
- Lazarus 版 `_296` 先以 `--auto` 跑出单张主界面图，再以 `--export-all=<目录> --theme learn --mode raster` 导出 14 页 PNG + 日志 + `script.txt`。
- 296 的数据文件：`_296_ScriptChart_Overview_sales.csv`（65 字节，中文表头 `季度,营收,目标`）与 `_296_ScriptChart_Overview_sales.chart`（318 字节）须放在 exe 同目录；两套 `Binary/` 中已复制，仓库归档在 `demos/delphi/_296_ScriptChart_Overview/data/` 与 `demos/lazarus/_296_ScriptChart_Overview/data/`。
- 容错验证：第 12 页 CSV 读取 `STATUS=OK`、4 行 2 序列；第 13 页故意写错列名/类型/关键字，`WARNINGS=3`、`STATUS=OK`，图表仍完成渲染。

## 5. 截图处理

- 源 PNG 共 62 张（8,593,993 字节）：Delphi 自动运行 16 张 + Delphi 296 分页 14 张 + Lazarus 自动运行 18 张 + Lazarus 296 分页 14 张。
- 用 `png2jpg`（`<docs-kb>\_tools\png2jpg`）按质量 50 转成 JPG，存入 `demos/screenshots/`：62 张，4,185,608 字节（约为 PNG 的 48.7%）。
- 尺寸核对：逐张解析 PNG IHDR 与 JPEG SOF，62/62 均为 1440×900。
- 截图全部来自本次新编译的 35 个可执行文件，没有使用 S/图形 Demo 目录旧输出目录里的旧图。

## 6. 复现步骤

1. 在装有 Delphi 37 或 Lazarus 4.8 的 Windows x64 机器上克隆仓库。
2. 首次使用可执行 `pmmake --projects=demos\pmmake.pms --discover-only`（或直接 build，`missing generate` 会自动补全缺失工程）。
3. Delphi：先 `call "<Studio>\bin\rsvars.bat"`，再 `pmmake --build-tree=demos\delphi --jobs=6 --mode=Release --rebuild`。
4. Lazarus：`pmmake --build-tree=demos\lazarus --jobs=8 --mode=Release --rebuild`（或用 `lazbuild` 逐个打开 `.lpi`）。
5. 运行 `Binary\*.exe`；在目标输出目录下执行 `xxx.exe --auto=8 --mode=raster --theme=learn` 可做无人值守截图（`_screen.png` 写到当前目录）。