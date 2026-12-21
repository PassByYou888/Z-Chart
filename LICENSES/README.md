# LICENSES — 第三方许可全文与索引

本目录保存 Z-Chart 仓库中非作者原创部分所对应的许可全文或标准许可文本。
根目录 `LICENSE` 是项目整体的 GPL-3.0-or-later 许可；本目录不改变任何上游许可。
逐文件归属、派生关系和兼容性说明见根目录 [`THIRD_PARTY_NOTICES.md`](../THIRD_PARTY_NOTICES.md)。

- `LGPL-3.0.txt` — MD5 x64 汇编（`dep/Z.MD5_64.obj` 等，MPL-2.0 或 LGPL-3.0-or-later 双许可，本仓库按 LGPL-3.0-or-later 使用）。
- `Apache-2.0.txt` — mbed TLS Blowfish 移植（`dep/Z.Cipher.imp_TBlowfish.inc`，Apache-2.0）。
- `BSD-3-Clause-libwebp.txt` — libwebp 参考实现派生部分（`src/Z.MemoryRaster.WEBP.*`，BSD-3-Clause）。
- `BSD-3-Clause-CharLS.txt` — JPEG-LS 算术编码缓存逻辑参考（CharLS，BSD-3-Clause）。
- `MIT.txt` — pascal_jls（`src/Z.JLS.*`，MIT）与 JsonDataObjects（`dep/Z.Delphi.JsonDataObjects.pas`，MIT）。
- `IJG.txt` — Independent JPEG Group JPEG 代码（`src/Z.MemoryRaster.JPEG.*`，IJG License）。
- `AGG-2.4.txt` — Anti-Grain Geometry 2.4 / AggPasMod（`src/Z.Agg.*`，AGG 2.4 Public License）。

如果未来新增或替换依赖，请同步更新本目录和 `THIRD_PARTY_NOTICES.md`。