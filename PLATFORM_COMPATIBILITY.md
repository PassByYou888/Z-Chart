# Z-Chart 平台、编译器与兼容性统一规范

> 适用项目：`Z-Chart`（GitHub：`PassByYou888/Z-Chart`）
> 规范版本：Z 系 GitHub 开源项目《平台与编译器兼容性统一规范》v1.0（2026-12-21）
> 整理基线：`main` 分支提交 `2e24bab`（整理前 HEAD）；证据来自仓库 README、`docs/`、`THIRD_PARTY_NOTICES.md` 与本次文件扫描。

## 1. 规范摘要

- 项目定位：Object Pascal 图表引擎 + ScriptChart + 矢量/光栅渲染
- 实现语言：Object Pascal（Delphi 与 FPC Delphi 模式）
- 已验证平台与编译器：见第 3 节（只列仓库有记录者）。
- 源码设计或可移植目标：1 条，见第 4 节。
- 明确不支持或未实测：2 条，见第 4 节。
- 统一结论：Windows x64 上 Delphi 37 17/17 与 Lazarus 18/18 编译并运行/快照验证；Linux/macOS 未验证。

## 2. 兼容性分级图例

- L1 运行级验证：已在目标 OS/CPU 上编译并实际运行测试、演示或自测通过。
- L2 编译级验证：已在目标 OS/CPU 上编译链接通过，但未运行或仅少量运行。
- L3 源码可用、未记录实测：源码或构建脚本面向该目标，但仓库内没有可核实的构建/运行记录；对外不宣称已支持。
- L4 明确不支持/不适用：编译期拒绝、文档明确不支持或不在项目职责范围。

## 3. 已验证环境

- Windows x64：Delphi 37（Studio 37.0）17/17 演示编译通过（58.8 秒，6 并发）；Lazarus 4.8 / FPC 3.2.2 18/18 编译通过（100.8 秒，8 并发）。
- 运行：35 台逐一运行，34 台 `--auto` 正常退出；Delphi 296 用 14 页快照验证；62 张 PNG 转 JPG 并核对 1440×900。
- 全部演示走纯软件光栅即可出图；工程由 10 个 pmmake 脚本生成/矫正。

## 4. 源码设计目标、未验证平台与不支持项

源码设计或可移植目标：

- 源码按 Delphi / FPC 双编译器维护，UI 接口含 FMX/VCL/LCL-GL；其他 OS 未验证。

未验证或明确不支持：

- Linux、macOS：未验证，需要自行调整接口单元。
- Delphi 296 无 `--auto` 参数，自动化验证需用 `--snapshot-all`；Lazarus 297 Camera Lab 仅存在于 Lazarus 套件。

## 5. 编译器、语言模式与构建链

- Delphi 37（Studio 37.0）与 Lazarus 4.8 / FPC 3.2.2；工程已随仓，可直接用 IDE 打开，不强制 pmmake 1.1。
- OpenGL 后端通过 Lazarus `OpenGLContext` 包或 Delphi FMX 原生上下文获取 GL 上下文，不内嵌 GL 库本体。

## 6. 运行时与外部依赖

- Windows x64 桌面环境；FMX/VCL 或 LCL 控件库与系统 OpenGL。
- 无 FFmpeg、无音视频编解码器、无 BASS；`src/Z.Sound.pas` 只是无后端门面。

## 7. 兼容性边界与已知限制

- 只支持 Windows x64 的 FMX / VCL / LCL 目标；跨平台未验证。
- 平台与第三方风险边界以 README §构建验证记录与 notices §2 为准。

## 8. 构建与验证入口

- 直接打开 `demos\delphi` 下 `.dproj` 或 `demos\lazarus` 下 `.lpi`，用 Delphi 37 或 Lazarus 4.8 构建。
- 或执行 `pmmake demos\pmmake.pms` 重建工程，再用 `pmmake --build-tree=... --mode=Release` 整树构建。

## 9. 复核记录与维护规则

- 本文件整理日期：2026-12-21；整理前基线提交：`2e24bab`。
- 本次整理只新增说明文档，不改动源码、工程文件或构建脚本，不把 L2/L3 结论升级为运行级验证。
- 若在目标平台完成真实运行验证，请补充：OS 与版本、CPU 架构、编译器与版本、构建命令、运行或自测结果、日期，再把相应目标从 L2/L3 上调。
- 新增目标平台、编译器版本或条件编译分支时，须同步更新本文件与 README；若只记录理论可移植性，必须明确标注 L3 而非“已支持”。
