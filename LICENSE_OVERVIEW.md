# Z-Chart 许可协议统一说明

> 适用项目：`Z-Chart`（GitHub：`PassByYou888/Z-Chart`）
> 规范版本：Z 系 GitHub 开源项目《许可协议统一规范》v1.0（2026-12-21）
> 整理基线：`main` 分支提交 `2e24bab`（整理前 HEAD）；本文件只汇总许可事实，不替代根 `LICENSE` 与第三方许可原文，也不构成法律意见。

## 1. 结论速览

- 项目定位：Object Pascal 图表引擎 + ScriptChart + 矢量/光栅渲染
- 根许可：**GPL-3.0-or-later**
- SPDX 标识：`GPL-3.0-or-later`
- 版权归属：Copyright (C) 2026 老张（PassByYou888）；第三方版权归各权利人
- 根许可全文：`LICENSE`（带项目归属头的 GPLv3 全文）
- 第三方材料登记：`THIRD_PARTY_NOTICES.md` 逐项清单 + `LICENSES/` 许可全文
- 许可结构：GPL-3.0-or-later 主许可 + 第三方组件各自许可（已登记并附全文）
- 商业分发关注度：**中**。第三方许可已集中登记并附全文；仍有 Serpent、内置位图字体、CVTool 的 OpenCV 派生与专利等残余边界。

## 2. 原创部分与许可范围

`src/` 中的图表引擎、ScriptChart、渲染引擎、UI、光栅库（含 CVTool 单元）及 demos、docs 由作者编写或整理，按 GPL-3.0-or-later 发布；`src/` 并非全部作者原创，第三方组件不因根 GPL 改变许可。

## 3. 第三方组件与派生来源

- AGG 2.4 / AggPasMod（AGG 2.4 Public License）、pascal_jls（MIT）、CharLS 参考（BSD-3-Clause）、IJG JPEG（IJG License）、libwebp 派生（BSD-3-Clause，Google）。
- CVTool 60 单元：57 个文件头引用 OpenCV 源码路径或 `Ported from`，按 OpenCV 4.x（Apache-2.0；早期 3.x BSD-3-Clause）保留归属、NOTICE 与修改声明。
- JsonDataObjects（MIT，Andreas Hausladen）、mbed TLS Blowfish（Apache-2.0，ARM Limited）、FastMD5 / MD5_Transform-x64（MPL-2.0 或 LGPL-3.0-or-later；本仓库按 LGPL-3.0-or-later 使用）、Serpent 参考实现（上游未附明确许可）。
- `Z.AES.pas` 与 `Z.Int128.pas` 采用 Z-H265 洁净实现并做 Delphi 37 兼容修补，不再包含历史第三方 AES/Int128 代码。
- 更多逐项文件范围、上游版权与修改声明见 `THIRD_PARTY_NOTICES.md`；许可全文见 `LICENSES/`（AGG-2.4、Apache-2.0、BSD-3-Clause-CharLS、BSD-3-Clause-libwebp、IJG、LGPL-3.0、MIT）。

## 4. 非代码资产、预编译产物与外部依赖

- 内置位图字体资源（`Z.MemoryRaster.Font.*` 等）来源未逐项留档（残余边界，见 notices §2）。
- 62 张演示截图由本仓库演示生成，按质量 50 JPG 保存；演示数据自包含。

## 5. 专利、标准与名称

- OpenCV 派生算子、SIFT/SURF 等图像算法可能涉及专利；GPLv3 仅授予著作权，不提供专利许可或 FTO。
- 第三方名称与商标仅用于说明来源，不得暗示背书。

## 6. 分发义务与使用前自评

- 分发源码或二进制前：保留 `LICENSE`、版权声明与源文件头归属；随分发附带仓库现有 `THIRD_PARTY_NOTICES.md` 与 `LICENSES/` 中的第三方声明与全文。如项目为 GPL 许可，须按 GPLv3 提供对应源码并沿用同一许可。
- 修改第三方文件时：保留原版权头与许可声明，并注明修改内容与日期。
- 商业分发、闭源集成、应用商店或硬件内置前：逐项核对第 3、4、5 节的第三方条款与专利状态；GPL 项目不得把衍生作品改为闭源专有许可。
- 不接受任一残余风险时：先替换相关组件或取得授权，否则不要使用或分发。

## 7. 残余风险与待办

- `Z.Cipher.imp_TSerpent.inc` 与内置位图字体资源等残余边界见 `THIRD_PARTY_NOTICES.md` §2。
- CVTool 中 OpenCV 派生单元需在分发时保留 Apache-2.0 NOTICE、修改声明与许可全文；不得声称为完全独立重写。
- 仅在 Windows x64 验证；Linux/macOS 需要自行调整接口单元，未验证。

## 8. 维护规则

- 根 `LICENSE` 是根许可的唯一权威文本；本文件只做汇总，冲突时以根许可与第三方原文为准。
- 新增或升级第三方代码、资源、预编译产物时，同步更新 `THIRD_PARTY_NOTICES.md`、`LICENSES/`、源文件头与本文件。
- 第三方许可不得被根许可覆盖或重写；不得删除上游版权头与许可文本。
- 修改本文件须更新整理日期与基线提交。

## 9. 声明

本文件不构成法律意见，不提供专利 FTO 分析，也不构成权利无瑕疵担保。采用前请按自身使用场景核对全部许可原文；有商业或合规疑问时咨询专业律师。
