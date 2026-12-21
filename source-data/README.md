# source-data — 代码导出配置、洁净改写覆盖层与改名任务单留档

本目录保存把 Z-Chart 从母体工作盘 `<core-lib>\Render` 与 `<core-lib>` 导出为独立开源仓库时使用的工具配置、洁净版覆盖文件和任务单，
用于复查“每个文件从哪来、为什么在仓库里、许可如何处理”。

## codebuilder/

- `Z-Chart.code_cfg` — SourceCodeBuilderTool（2026-12-20 版）的导出配置，10 条规则（Index 1–10）。
  - 规则 1：`<core-lib>\Render` 根 `*.pas;*.inc;*.RES;*.rc;*.zFont` → `\src`（排除 `MemoryRaster_DefaultFont_build.bat`）。
  - 规则 2–5：`DrawInterfaceInFMX`、`DrawInterfaceInVCL`、`LCL_Opengl`（`*.pas;*.lpk`）、`LCLDrawEngineControl`、`LCLDrawEngineImage` → `\src`。
  - 规则 6：覆盖层 `<core-lib>\zAI_Key\SourceCodeBuilderTool\Z-Chart_ReplaceCode\` → `\dep`（优先于 `<core-lib>` 根同名文件）。
  - 规则 7：`<core-lib>` 根 `*.pas;*.inc;*.asm;*.obj` → `\dep`。
  - 规则 8：`<core-lib>\ObjectData` 的 5 个文件（`Z.MediaCenter.pas`、`Z.ZDB.HashField_LIB.pas`、`Z.ZDB.HashItem_LIB.pas`、`Z.ZDB2.Thread.pas`、`Z.ZDB2.Thread.Queue.pas`）→ `\dep`。
  - 规则 9：`<core-lib>\Learn` 的 7 个单元及 `Z.Learn.*.inc` → `\dep`。
  - 规则 10：收尾统一换行、include 名称与相对路径规范化、写入 `.scb_manifest`。
  - 配置中的 `Output_Path` 是当时构建机的暂存目录 `<temp>\zchart_stage`；复现时请改成自己的空目录，
    `--check-config` 与 `--dry-run` 可先校验再执行。
  - 本次运行摘要：`files selected 523 / unchanged 523 / verified 336 / directives ok 284 bad 0 / RESULT SUCCESS`（幂等）。
- `Z-Chart_ReplaceCode/Z.AES.pas` — Z-H265 洁净版 AES（FIPS-197），加 Delphi 37 兼容性修补。
- `Z-Chart_ReplaceCode/Z.Int128.pas` — Z-H265 洁净版 128 位整数，加 Delphi 37 兼容性修补。
- 修补明细见根目录 [`THIRD_PARTY_NOTICES.md`](../THIRD_PARTY_NOTICES.md) §1.4；两份文件在仓库中的导出副本位于 `dep/`。

## pascal-unit-rewriter/

- `job.json` — `pascal-unit-rewrite/v1` 任务单，`units` / `symbols` / `custom` 均为空（空规则）。
  用户本轮没有要求新的命名空间前缀，因此按 Z 系发布规则保持 `Z.*` 原文件名与原类名，不自行改名。
- 如实说明：本次在 TestHost-3 构建机上未找到 `PascalRewriteModelCli.exe` / `PRP.exe` 可执行文件，
  因此没有生成 `Z-Chart_Model.OX2`，也没有运行 `PRP.exe` 改写；仓库单元路径与类名保持 100% 原名，
  与空规则模型的预期结果一致。`job.json` 留档以便在装有 PRP 的机器上补跑：
  `PascalRewriteModelCli.exe build --spec pascal-unit-rewriter\job.json`，再
  `PRP.exe -M:Z-Chart_Model.OX2 -D:<仓库目录>`。

## 与母体的差异

- `src/`：523 个导出文件中的 360 个（`src/` 下 286 pas + 67 inc + 2 rc + 2 RES + 2 zFont + 1 lpk），
  无删除、无改名；仅由 CodeBuilder 做换行与 include 规范化。
- `dep/`：163 个文件（66 pas + 93 inc + 2 asm + 2 obj），其中 `Z.AES.pas` 与 `Z.Int128.pas` 被替换为上述洁净修补版；
  其余为母体原文件的逐字节副本。
- `demos/`：从 `<demos>\Chart_Demo`（Delphi，17 工程）和 `<demos>\Chart_Demo`（Lazarus，18 工程）复制，
  仅去掉 `Binary/`、`Temp/` 构建产物；演示 README 中的表格改为平铺列表；新增 `demos/pmmake.pms`。
- 未纳入：H.264/H.265、FFmpeg、音频编解码器、BASS、Nav、RULE 及母体其它非 Chart 模块。