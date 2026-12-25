# Z-Chart

> **Z-series open-source navigation**: this project is part of the Z-series open-source ecosystem. Project entry [zpascal.net/capability/chart-overview.html](https://zpascal.net/capability/chart-overview.html) · Capability and download overview [zpascal.net](https://zpascal.net/) · Desktop workbench [Z-Studio](https://zpascal.net/zstudio.html) · GitHub [@PassByYou888](https://github.com/PassByYou888) · Feedback [Issues](https://github.com/PassByYou888/Z-Chart/issues)

> Chinese version: [README.md](README.md) | English version: [README_en.md](README_en.md)

> **Development philosophy: human-centered, AI-assisted.** All of Lao Zhang's projects follow this principle: without AI, people can still competently take over and continue the existing development. For example, you can take a repository's code and carry on development completely independently of AI, relying on the source code, documentation and standard engineering workflows; AI is a force that accelerates development, not a barrier to taking over a project.

**A pure-Pascal charting and script-charting engine** that packages the chart engine, ScriptChart flow diagrams / chart documents, the vector render engine, the raster engine and the Z foundation closure into one buildable, runnable repository for **Delphi 37** and **Free Pascal 3.2.2 / Lazarus 4.8** on Windows x64. Every demo can render in pure software raster mode.

- Repository: <https://github.com/PassByYou888/Z-Chart>
- Chinese main document: [`README.md`](README.md); machine-readable summary: [`llms.txt`](llms.txt)
- License: GPL-3.0-or-later (third-party components: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) and [`LICENSES/`](LICENSES/))

---

## What this is

Z-Chart is the chart branch of the Z graphics stack, built bottom-up in pure Object Pascal:

- **Chart engine** — 33 units covering 12 flat chart types (line, area, bar/stacked, box, candle, pie/donut, scatter, histogram, heatmap, hierarchy, ROC, error bar) plus composite charts, solid/depth/surface 3D decorators and 2D/3D effect series, behind a single `TChart` facade with a 30-theme registry.
- **ScriptChart** — 3 units + 10 include fragments. A text script drives flowcharts (`flowchart` / `userflow` / `block`: nine node shapes, edge styles, subgraphs, notes, CJK labels, automatic layered layout and cycle routing) or chart documents (`chart` blocks with inline or CSV data, themes, warning diagnostics and Markdown export).
- **DrawEngine** — 2D/3D vector drawing, layers and font cache, with Delphi FMX, VCL, Lazarus LCL and OpenGL interfaces, plus a 12-unit UI system.
- **MemoryRaster** — 77 units + 33 fragments: PNG / JPEG / JPEG-LS / WebP codecs, bitmap fonts, morphology, motion estimation, document text detection and 60 CV toolbox units.
- **Agg + JLS** — AggPasMod port of Anti-Grain Geometry 2.4 (158 files) and pascal_jls JPEG-LS codec (10 units).
- **Z foundation closure** — 163 files in `dep/`: strings, streams, containers, ZDB/ZDB2, ciphers/digests, JSON, and the minimal Learn/Industry subset needed by `Z.DrawEngine.Chart.Learn.pas`.

> Naming: this release **keeps every original `Z.*` unit name and class name unchanged**. No namespace rename was requested or performed.

![Delphi 280 overview: four cards sharing the TChart facade](demos/screenshots/delphi_chart_280_Chart_Overview.jpg)

![Delphi 289 solid 3D gallery](demos/screenshots/delphi_chart_289_Chart_Solid3D.jpg)

![Delphi 296 ScriptChart page 1: order fulfilment flowchart](demos/screenshots/delphi_scriptchart_296_01_flow_td.jpg)

![Lazarus 297 Chart Camera Lab: two lenses, a cutaway and gauges from one camera record](demos/screenshots/lazarus_chart_297_Chart_CameraLab.jpg)

---

## Module matrix

- `src/Z.DrawEngine.Chart.*` — 33 `.pas`: facade, 14 shared/layout units, 12 flat chart types, 6 3D/projection units, 1 Learn helper.
- `src/Z.DrawEngine.ScriptChart.*` — 3 `.pas` + 10 `.inc`: `TScriptChart` flow diagrams, `ChartDoc` chart documents, Markdown export, parser, layout, routing, picking, diagnostics, CSV data, theme.
- Other `src/Z.DrawEngine.*` — 6 core units, 12 UI units, 5 Delphi FMX/VCL interface files, 3 Lazarus LCL interface files, plus the LCL-OpenGL package `.lpk`.
- `src/Z.MemoryRaster.*` — 110 files (77 `.pas` + 33 `.inc`), of which 60 `.pas` are `Z.MemoryRaster.CVTOOL.*`; plus 2 `.rc`, 2 `.RES` and 2 `.zFont` font resources.
- `src/Z.Agg.*` — 158 files (134 `.pas` + 24 `.inc`), AggPasMod.
- `src/Z.JLS.*` — 10 `.pas`, pascal_jls JPEG-LS.
- Remaining `src/` — `Z.Sound.pas` (backend-less facade), `Z.ZDB2.Raster.pas`, `ZDrawEngineLCLOpenGL.pas`, `ZDrawEngineLCLOpenGL.lpk`.
- `dep/` — 163 files (66 `.pas` + 93 `.inc` + 2 `.asm` + 2 `.obj`); `Z.AES.pas` and `Z.Int128.pas` are the clean-room builds.
- `demos/` — 17 Delphi projects + 18 Lazarus projects (35 demos, numbered 280–297), one `pmmake.pms`, 62 real screenshots.
- `docs/`, `source-data/`, `LICENSES/` — build/verification record, unit map, screenshot index, CodeBuilder config and overlay, rewrite job spec, third-party license texts.

---

## Upstream and curation work

- **Source export**: SourceCodeBuilderTool with 10 rules exported `<core-lib>\Render` (and its interface subfolders), the `<core-lib>` root, five `<core-lib>\ObjectData` units and seven `<core-lib>\Learn` units plus `Z.Learn.*.inc`. Final run: `files selected 523 / unchanged 523 / directives ok 284 bad 0 / RESULT SUCCESS` (idempotent).
- **Compliance fix**: the old `<core-lib>` root `Z.AES.pas` and `Z.Int128.pas` claimed third-party origins without a license; they were dropped in favour of the Z-H265 clean-room implementations, then patched for Delphi 37 (operators, casts, `inline`, `POINTERMATH` and `TAESBuffer` parameters). Both compilers pass 35/35 afterwards. Details in `THIRD_PARTY_NOTICES.md` §1.4.
- **Dependency closure**: only 10 units outside `<core-lib>` root + Render are referenced, all copied into `dep/`. No H.264/H.265/FFmpeg/audio codec/MiniAudio/BASS dependency exists.
- **Demos**: `<demos>\Chart_Demo` (17 Delphi) and `<demos>\Chart_Demo` (18 Lazarus) merged without old `Binary/`; `demos/pmmake.pms` regenerated all 35 project files with 0 warnings and no absolute paths; 298 table rows in 18 Delphi demo READMEs were converted to flat lists.
- **Build and run**: full rebuild Delphi 17/17 (58.8 s) and Lazarus 18/18 (100.8 s); 34 demos exited cleanly with `--auto=8`; Delphi 296 was verified via its 14-page snapshot; 62 PNGs were converted to JPG (quality 50) and every image is 1440×900.

Size notes: `src/` has 353 source files (286 `.pas` + 67 `.inc`, 214,001 lines); `dep/` `.pas`+`.inc` total 242,892 lines; `demos/delphi` 126 files (8,109 lines); `demos/lazarus` 96 files (9,144 lines).

---

## Ready to use

- Open any project under `demos/delphi/` or `demos/lazarus/` to see complete API usage; there is no package manager and no external dependency outside `src/` and `dep/`.
- Add `src/` and `dep/` to your compiler search path (Delphi `DCC_UnitSearchPath`, Lazarus Other Unit Files) and `uses Z.DrawEngine.Chart, Z.DrawEngine.Chart.All;`; `Z.Define.inc` comes from `dep/`.
- `Z.DrawEngine.ScriptChart` renders flowcharts or chart documents from text; see the 14-page demo `_296_ScriptChart_Overview`.
- `--mode=raster --theme=learn` renders without a GPU or OpenGL driver, suitable for headless servers and automated screenshots.

---

## Repository layout

- `src/` — chart, ScriptChart, render engine, UI, raster, AGG, JLS and interface units (360 files).
- `dep/` — Z foundation closure and clean-room `Z.AES.pas` / `Z.Int128.pas` (163 files).
- `demos/delphi/`, `demos/lazarus/`, `demos/screenshots/`, `demos/pmmake.pms` — 35 demos, 62 screenshots, shared build script.
- `docs/` — `build-and-verify.md`, `module-map.md`, `screenshots.md`.
- `source-data/` — `codebuilder/` config and overlay, `pascal-unit-rewriter/job.json` (identity spec).
- `LICENSES/`, `LICENSE`, `THIRD_PARTY_NOTICES.md` — license texts, project license, third-party notices and risk disclosure.
- `.scb_manifest` — per-file export manifest for the 523 source files.

---

## Quick start

Requirements: Windows x64; Delphi 37 (Studio 37.0) or Lazarus 4.8 / FPC 3.2.2; pmmake 1.1 only when regenerating project files. The 35 checked-in `.dproj` / `.lpi` files open directly.

1. `git clone https://github.com/PassByYou888/Z-Chart.git`
2. Full rebuild (optional):
   - Lazarus: `pmmake --build-tree=demos\lazarus --jobs=8 --mode=Release --rebuild`
   - Delphi: `call "<Studio>\bin\rsvars.bat"` then `pmmake --build-tree=demos\delphi --jobs=6 --mode=Release --rebuild`
3. Run `demos/lazarus/Binary/*.exe` or `demos/delphi/Binary/*.exe`; for unattended screenshots use `xxx.exe --auto=8 --mode=raster --theme=learn` (`--auto=<frames>`).
4. Demo 296 needs the two files from `_296_ScriptChart_Overview/data/` copied next to the exe. Delphi uses `--snapshot-all <dir>`, Lazarus uses `--export-all=<dir>` to dump its 14 pages.

---

## Unit map

- Chart engine `Z.DrawEngine.Chart.*`: facade `Chart`, registry `All`, shared units `Base/Data/Canvas/Axis/Legend/Reference/Series/Window/Scene/Space/Composite/ScriptBoard`, types `Line/Area/Bar/Box/Candle/Pie/Scatter/Histogram/Heatmap/Hierarchy/Roc/ErrorBar`, 3D `Depth3D/Project3D/ProjectDisc/Solid3D/Disc3D/Surface3D`, helper `Learn`.
- ScriptChart `Z.DrawEngine.ScriptChart.*`: `ScriptChart`, `ChartDoc`, `Markdown` and `Common/Model/Parse/Layout/Render/Pick/Access/Diagnostics/Data/Theme` includes.
- Rendering & UI: 6 `Z.DrawEngine` core units, 12 `Z.DrawEngine.UI.*` units, FMX / VCL / LCL / OpenGL interface units.
- Raster: `Z.MemoryRaster.pas`, `PNG.pas` + includes, 11 `JPEG.*` units, `WEBP.*`, font resources, morphology and 60 `CVTOOL.*` units.
- Dependencies: Z core/containers/streams/ZDB/ZDB2/JSON/Cipher/MD5 plus the Learn/Industry subset. Full per-unit map: [`docs/module-map.md`](docs/module-map.md).

---

## Demo catalogue

35 demos numbered 280–297; per-demo notes in [`demos/README.md`](demos/README.md) (Chinese), per-screenshot notes in [`docs/screenshots.md`](docs/screenshots.md). Highlights: 280 overview, 281 trends/gaps/stacking, 282 distribution/uncertainty, 283 classifier evidence (ROC/confusion/PRF), 284 financial views, 285 eleven small multiples, 286 thirty-theme lab, 287 dense-data stress lab, 288 analytics workbench, 289–290 solid and depth 3D, 291–295 2D/3D effect galleries, 296 ScriptChart 14 pages, 297 Chart Camera Lab (Lazarus only).

---

## Build verification

- Export: 523 source files, second run `unchanged 523`, 284 directives ok / 0 bad.
- Projects: pmmake generated 35 projects (17 dproj + 18 lpi), `warnings=0`, no absolute paths.
- Compile: Delphi 37 Win64 **17/17** (58.8 s, 6 jobs); Lazarus 4.8 / FPC 3.2.2 Win64 **18/18** (100.8 s, 8 jobs).
- Run: 34 demos exited cleanly with `--auto=8`; Delphi 296 exported 14 pages all `STATUS=OK`; CSV page read 4 rows / 2 series; warning-tolerance page logged 3 warnings and still rendered.
- Screenshots: 62 PNG → JPG q50, 8,593,993 B → 4,185,608 B, all 62 images 1440×900.
- Evidence and reproduction: [`docs/build-and-verify.md`](docs/build-and-verify.md).

---

## Naming and migration

- **No rename, no namespace migration**: all `Z.*` unit and class names stay as in the mother tree. `source-data/pascal-unit-rewriter/job.json` is an empty-rule `pascal-unit-rewrite/v1` spec (`units` / `symbols` / `custom` empty) recording the identity decision.
- `PascalRewriteModelCli.exe` / `PRP.exe` were not available on the build machine, so no model was generated and no rewrite was executed; the tree remains 100% original names.
- `dep/Z.AES.pas` and `dep/Z.Int128.pas` are the Z-H265 clean-room implementations with Delphi 37 compatibility patches, not the old `<core-lib>` root versions.

---

## License and legal risk self-assessment

The repository is released under **GPL-3.0-or-later**. Author-written code (Chart, ScriptChart, DrawEngine, UI, original MemoryRaster units, independently written parts of CVTOOL, demos, docs, author-written Z closure units) is Copyright (C) 2026 Lao Zhang (PassByYou888). Third-party parts — including the 57 CVTOOL units whose headers cite OpenCV source paths and the `Z.Learn.*` numerical kernels — keep their upstream copyrights and licenses.

- **Verified compatible licenses**: AGG 2.4 / AggPasMod (AGG 2.4 Public License), pascal_jls (MIT), CharLS reference (BSD-3-Clause), IJG JPEG (IJG License), libwebp-derived code (BSD-3-Clause), JsonDataObjects (MIT), mbed TLS Blowfish port (Apache-2.0), MD5 x64 assembly (MPL-2.0 or LGPL-3.0-or-later, used here under LGPL-3.0-or-later). Texts in `LICENSES/`.
- **OpenCV provenance (60 CVTool units)**: 57 of the 60 `Z.MemoryRaster.CVTOOL.*` units cite OpenCV `modules/...` paths or say `Ported from` in their headers; OpenCV 4.x **Apache-2.0** (earlier 3.x: BSD-3-Clause) applies, so retain OpenCV copyright, NOTICE, modification statements and the full license text (`LICENSES/Apache-2.0.txt` contains Apache-2.0). CVTOOL cannot be described wholesale as original independent work.
- **ALGLIB and NLopt**: `Z.Learn.*.inc` and related numerical kernels share provenance with ALGLIB Free Edition, which is **GPL-2.0-or-later** (a separate commercial license is required for commercial use), with Cephes/Moshier special functions carrying Stephen L. Moshier's copyright; `Z.Learn.NLOPT.*` is a port of NLopt 2.8.0 (MIT main body; Luksan PLIP/PLIS/PNET subalgorithms are LGPL-2.1-or-later), so retain copyright, license texts and modification notices.
- **Fixed**: old `Z.AES.pas` (header claimed EldoS / Alexander Ionov origin) and old `Z.Int128.pas` (header claimed eStreamSoftware/delphi-int128 origin requiring a commercial license) are replaced by clean-room versions.
- **Residual risk 1 — bundled bitmap fonts**: the four `.RES`/`.zFont` files and font data includes came from `<core-lib>\zAI\FontBuild` without archived original font names/licenses. Add license proof or regenerate with clearly licensed fonts before commercial release.
- **Residual risk 2 — other ciphers**: `dep/Z.Cipher.imp_TSerpent.inc` notes reference to the Serpent reference implementation without a separate license note; MARS/Twofish/RC6 are historical Z units not individually traced. `Z.AES` and core digests are clear.
- **Residual risk 3 — mother-tree path comments**: a few source comments still mention `<core-lib>` paths (non-include, not compiled).
- **Excluded**: no H.264/H.265, FFmpeg, MiniAudio, MP3/AAC/FLAC/Opus, BASS or other non-chart modules; `Z.Sound.pas` is a backend-less facade unused by demos.
- **Not legal advice**: this is not a legal opinion and includes no patent FTO analysis; assess residual risks with your own counsel before commercial distribution.

---

## Algorithms, copyright, patents, licenses

- Copyright: original source, documentation, demos and screenshots belong to Lao Zhang (PassByYou888); third-party derivative files keep upstream notices.
- No endorsement: libwebp-derived parts must not use Google endorsement; AGG, pascal_jls, CharLS, IJG, JsonDataObjects and mbed TLS authors do not endorse Z-Chart.
- Patents: no video/audio codec standards are included; image libraries and the chart engine are provided as general graphics/math code with no express or implied patent grant. Chart.Learn helpers come with no accuracy or fitness warranty.
- Compatibility: MIT / BSD-3-Clause / Apache-2.0 / IJG / AGG 2.4 and LGPL-3.0-or-later components are combined into the GPL-3.0-or-later work; LGPL components ship as relinkable objects together with source. Details in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

---

## Related Z projects

- **Z-H265** — HEVC codec; source of the clean-room `Z.AES.pas` / `Z.Int128.pas`.
- **zGameWare** — Z game/rendering release under the `GW.*` namespace; template for README sections, compliance docs and pmmake conventions.
- **Z-Raster** — raster/rendering release; **Z-NLP** — NLP release and template for the empty-rule PRP job spec; **Z-CVTool** — computer-vision toolbox sharing the CVTOOL unit family.

---

## Known limitations and exclusions

- Verified only on **Windows x64** with Delphi 37 and Lazarus 4.8 / FPC 3.2.2; Linux/macOS need interface adjustments and are untested.
- Demos use FMX on Delphi and LCL on Lazarus; VCL and hardware OpenGL paths exist in source but are not exercised by all 35 demos (`--mode=raster` avoids GPU dependency).
- Delphi 296 has no `--auto` switch (use `--snapshot-all`); demo 297 exists only in the Lazarus suite.
- `Z.Sound.pas` has no audio backend; the `Z.Learn.*` / `Z.Industry.*` subset is only the closure required by `Z.DrawEngine.Chart.Learn.pas`.
- Not included: H.264/H.265, FFmpeg, MiniAudio, MP3/AAC/FLAC/Opus, BASS, Nav, RULE, other non-chart modules; no prebuilt binaries in the source tree.
- Missing license record for bundled bitmap fonts (see residual risk 1).

---

## Dependencies

- This repository is a standalone project and declares no mandatory dependency on other repositories in the family; toolchains, third-party components, models and other build/runtime requirements are described in the corresponding sections above.

---

## Technology Systems

Classified by source files:

- Rendering & Graphics (S09)
- Algorithms (S10)
- Core Library (S01)

---

## Code Statistics

- Code lines (non-empty, non-comment): 418,489
- Physical lines: 533,590
- Code files: 630
- Language breakdown: Pascal 418,074 (99.9%); ASM 415 (0.1%)
- Counting rules: code lines are non-empty, non-comment lines; binaries and form/project descriptor files are excluded.

---

## Hypothetical AI Regeneration Cost Estimate

> Note: This repository was not necessarily written entirely by AI; much of the code may be human-written. The figures below are only a hypothetical budget for regenerating the entire codebase with AI from scratch, not actual expenses. Based on December 2026 API list prices (1 USD ≈ 7.1 CNY), assuming daytime work (no DeepSeek off-peak discount) and, based on statistical estimates, an average of 3 or more failed attempts per project; here we conservatively assume 3 failures (1 success + 3 failed retries = 4 attempts in total), with 5x source tokens for input and 2x for output per attempt, excluding caching and Batch discounts.
>
> No project is conjured out of thin air: every project is built through repeated failures, setbacks, and retries, which is the normal way an AI agent develops software. Before agents and the AI era became mainstream, the author also frequently overturned his own designs and architectures; each overturn was a step forward, and each overturn meant starting over from scratch. Traces of this evolution can be seen in projects such as ZServer4D and in the path from ZNet to ZNetV2.

- Source size: about 5,015,573 tokens (estimated at 3.34 characters/token)
- Estimated token consumption: about 100,311,460 input tokens, about 40,124,584 output tokens
- DeepSeek (deepseek-v4-pro daytime): about ¥1,986 ($280)
- Claude (Claude Sonnet 5.5/5.6): about ¥4,273 ($602)
- GPT (GPT-6.2 Sol): about ¥4,273 ($602)

---

## Screenshot gallery (62 images, 1440×900)

All screenshots were captured from binaries freshly built from this repository in `--mode=raster --theme=learn`; PNGs were converted to JPG at quality 50 and every image is 1440×900. File-by-file notes: [`docs/screenshots.md`](docs/screenshots.md).

### Delphi suite · chart demos (16 images)

![Delphi Overview](demos/screenshots/delphi_chart_280_Chart_Overview.jpg)

Overview: four representative cards share one TChart facade; the header prints the registered-type inventory.

![Delphi Trends, gaps and stacking](demos/screenshots/delphi_chart_281_Chart_Trends.jpg)

Trends, gaps and stacking: missing sample, smooth vs step curves, stacked bands, dense donut labels.

![Delphi Distribution and uncertainty](demos/screenshots/delphi_chart_282_Chart_Distribution.jpg)

Distribution and uncertainty: histogram, four-group box plot, 2D error bars, numeric scatter.

![Delphi Classifier evidence](demos/screenshots/delphi_chart_283_Chart_Classifier.jpg)

Classifier evidence: ROC curve, confusion-matrix heatmap, per-class precision/recall/F1 grouped bars.

![Delphi Financial views](demos/screenshots/delphi_chart_284_Chart_Financial.jpg)

Financial views: OHLC candles with MA, stacked volume, equity band around a base, negative drawdown area.

![Delphi Eleven small multiples](demos/screenshots/delphi_chart_285_Chart_Dashboard.jpg)

Eleven small multiples: eleven flat chart types on real TChart instances; the twelfth cell is a readme plate.

![Delphi Chart theme laboratory](demos/screenshots/delphi_chart_286_Chart_ThemeLab.jpg)

Chart theme laboratory: proof page for the 30-theme registry, three charts and one audit panel reacting live.

![Delphi Dense data stress lab](demos/screenshots/delphi_chart_287_Chart_StressLab.jpg)

Dense data stress lab: four large synthetic datasets through one facade, measured render time in the footer.

![Delphi Analytics workbench](demos/screenshots/delphi_chart_288_Chart_AnalyticsLab.jpg)

Analytics workbench: revenue vs plan, cohort retention, channel mix, latency percentiles.

![Delphi Solid 3D gallery](demos/screenshots/delphi_chart_289_Chart_Solid3D.jpg)

Solid 3D gallery: axonometric solid decorators drawing a front face plus displaced top/side faces.

![Delphi Depth 3D gallery](demos/screenshots/delphi_chart_290_Chart_Depth3D.jpg)

Depth 3D gallery: Z used as a real data dimension for depth projection.

![Delphi 2D effect gallery](demos/screenshots/delphi_chart_291_Chart_Effects2D.jpg)

2D effect gallery: six flat effect series.

![Delphi 3D effect gallery](demos/screenshots/delphi_chart_292_Chart_Effects3D.jpg)

3D effect gallery: four depth-effect series reusing the oblique projection with new marks.

![Delphi 2D effect gallery II](demos/screenshots/delphi_chart_293_Chart_Effects2D_More.jpg)

2D effect gallery II: violin distribution, weighted Sankey ribbons, radial sunburst hierarchy, slopes etc..

![Delphi 2D effect gallery III](demos/screenshots/delphi_chart_294_Chart_Effects2D_Flow.jpg)

2D effect gallery III: rank changes, non-overlapping samples, hexagonal density bins, multi-axis profiles.

![Delphi 3D effect gallery II](demos/screenshots/delphi_chart_295_Chart_Effects3D_More.jpg)

3D effect gallery II: solid matrix voxels, filled waterfall curtains, extruded rings, 3D pyramids etc..

### Delphi suite · ScriptChart 296 pages (14 images)

![Delphi 296 01 Order fulfilment (flowchart TD)](demos/screenshots/delphi_scriptchart_296_01_flow_td.jpg)

01 Order fulfilment (flowchart TD): diamonds, cylinders, subgraph, edge labels, note.

![Delphi 296 02 Onboarding path (userflow LR)](demos/screenshots/delphi_scriptchart_296_02_userflow_lr.jpg)

02 Onboarding path (userflow LR): rounded nodes, thick and dotted edges, cycle routing.

![Delphi 296 03 Every node silhouette (block TD)](demos/screenshots/delphi_scriptchart_296_03_shapes.jpg)

03 Every node silhouette (block TD): nine shapes and chain edges.

![Delphi 296 04 Media pipeline (block LR)](demos/screenshots/delphi_scriptchart_296_04_pipeline_block.jpg)

04 Media pipeline (block LR): & fan in/out, bidirectional edge, cylinder nodes.

![Delphi 296 05 Chinese labels (flowchart TD)](demos/screenshots/delphi_scriptchart_296_05_cjk_diagram.jpg)

05 Chinese labels (flowchart TD): CJK labels and a caption note.

![Delphi 296 06 Revenue trajectory (chart)](demos/screenshots/delphi_scriptchart_296_06_chart_combo.jpg)

06 Revenue trajectory (chart): bar + line + markers + reference line + annotation + category axis.

![Delphi 296 07 Channel contribution (stacked bar)](demos/screenshots/delphi_scriptchart_296_07_chart_stacked.jpg)

07 Channel contribution (stacked bar): stacked bars, stack group, category axis, reference line.

![Delphi 296 08 Portfolio mix (pie/donut)](demos/screenshots/delphi_scriptchart_296_08_chart_pie.jpg)

08 Portfolio mix (pie/donut): start angle, percent labels, outside legend.

![Delphi 296 09 Latency against payload (scatter/line)](demos/screenshots/delphi_scriptchart_296_09_chart_scatter.jpg)

09 Latency against payload (scatter/line): scatter, connecting line, marker size, linear axes.

![Delphi 296 10 Request volume across five decades (line)](demos/screenshots/delphi_scriptchart_296_10_chart_log.jpg)

10 Request volume across five decades (line): log10 axis, tick control, integer format.

![Delphi 296 11 Activity by hour and region (heatmap)](demos/screenshots/delphi_scriptchart_296_11_chart_heatmap.jpg)

11 Activity by hour and region (heatmap): long-form data, gradient stops, printed cell values.

![Delphi 296 12 Revenue from a CSV file (data](demos/screenshots/delphi_scriptchart_296_12_chart_csv.jpg)

12 Revenue from a CSV file (data: file): CSV reader, CJK headers, relative path; 4 rows / 2 series, STATUS=OK.

![Delphi 296 13 Fault tolerance (warnings)](demos/screenshots/delphi_scriptchart_296_13_chart_warnings.jpg)

13 Fault tolerance (warnings): unknown column, unknown type and unknown keyword — 3 warnings, chart still renders.

![Delphi 296 14 Chinese chart document (CJK)](demos/screenshots/delphi_scriptchart_296_14_cjk_chart.jpg)

14 Chinese chart document (CJK): script-side theme, category axis, legend inside.

### Lazarus suite · chart demos (18 images)

![Lazarus Overview](demos/screenshots/lazarus_chart_280_Chart_Overview.jpg)

Overview: four representative cards share one TChart facade; the header prints the registered-type inventory (LCL build).

![Lazarus Trends, gaps and stacking](demos/screenshots/lazarus_chart_281_Chart_Trends.jpg)

Trends, gaps and stacking: missing sample, smooth vs step curves, stacked bands, dense donut labels (LCL build).

![Lazarus Distribution and uncertainty](demos/screenshots/lazarus_chart_282_Chart_Distribution.jpg)

Distribution and uncertainty: histogram, four-group box plot, 2D error bars, numeric scatter (LCL build).

![Lazarus Classifier evidence](demos/screenshots/lazarus_chart_283_Chart_Classifier.jpg)

Classifier evidence: ROC curve, confusion-matrix heatmap, per-class precision/recall/F1 grouped bars (LCL build).

![Lazarus Financial views](demos/screenshots/lazarus_chart_284_Chart_Financial.jpg)

Financial views: OHLC candles with MA, stacked volume, equity band around a base, negative drawdown area (LCL build).

![Lazarus Eleven small multiples](demos/screenshots/lazarus_chart_285_Chart_Dashboard.jpg)

Eleven small multiples: eleven flat chart types on real TChart instances; the twelfth cell is a readme plate (LCL build).

![Lazarus Chart theme laboratory](demos/screenshots/lazarus_chart_286_Chart_ThemeLab.jpg)

Chart theme laboratory: proof page for the 30-theme registry, three charts and one audit panel reacting live (LCL build).

![Lazarus Dense data stress lab](demos/screenshots/lazarus_chart_287_Chart_StressLab.jpg)

Dense data stress lab: four large synthetic datasets through one facade, measured render time in the footer (LCL build).

![Lazarus Analytics workbench](demos/screenshots/lazarus_chart_288_Chart_AnalyticsLab.jpg)

Analytics workbench: revenue vs plan, cohort retention, channel mix, latency percentiles (LCL build).

![Lazarus Solid 3D gallery](demos/screenshots/lazarus_chart_289_Chart_Solid3D.jpg)

Solid 3D gallery: axonometric solid decorators drawing a front face plus displaced top/side faces (LCL build).

![Lazarus Depth 3D gallery](demos/screenshots/lazarus_chart_290_Chart_Depth3D.jpg)

Depth 3D gallery: Z used as a real data dimension for depth projection (LCL build).

![Lazarus 2D effect gallery](demos/screenshots/lazarus_chart_291_Chart_Effects2D.jpg)

2D effect gallery: six flat effect series (LCL build).

![Lazarus 3D effect gallery](demos/screenshots/lazarus_chart_292_Chart_Effects3D.jpg)

3D effect gallery: four depth-effect series reusing the oblique projection with new marks (LCL build).

![Lazarus 2D effect gallery II](demos/screenshots/lazarus_chart_293_Chart_Effects2D_More.jpg)

2D effect gallery II: violin distribution, weighted Sankey ribbons, radial sunburst hierarchy, slopes etc. (LCL build).

![Lazarus 2D effect gallery III](demos/screenshots/lazarus_chart_294_Chart_Effects2D_Flow.jpg)

2D effect gallery III: rank changes, non-overlapping samples, hexagonal density bins, multi-axis profiles (LCL build).

![Lazarus 3D effect gallery II](demos/screenshots/lazarus_chart_295_Chart_Effects3D_More.jpg)

3D effect gallery II: solid matrix voxels, filled waterfall curtains, extruded rings, 3D pyramids etc. (LCL build).

![Lazarus 296 ScriptChart overview window](demos/screenshots/lazarus_chart_296_ScriptChart_Overview.jpg)

296 ScriptChart overview window (LCL build, single `--auto` screenshot).

![Lazarus 297 Chart Camera Lab](demos/screenshots/lazarus_chart_297_Chart_CameraLab.jpg)

297 Chart Camera Lab (Lazarus only): one camera record, two lens pitches (pie3dproj 30° and 78°), a donut3dproj cutaway and a gauge3dproj row.

### Lazarus suite · ScriptChart 296 pages (14 images)

![Lazarus 296 01 Order fulfilment (flowchart TD)](demos/screenshots/lazarus_scriptchart_296_01_flow_td.jpg)

01 Order fulfilment (flowchart TD): diamonds, cylinders, subgraph, edge labels, note (LCL build).

![Lazarus 296 02 Onboarding path (userflow LR)](demos/screenshots/lazarus_scriptchart_296_02_userflow_lr.jpg)

02 Onboarding path (userflow LR): rounded nodes, thick and dotted edges, cycle routing (LCL build).

![Lazarus 296 03 Every node silhouette (block TD)](demos/screenshots/lazarus_scriptchart_296_03_shapes.jpg)

03 Every node silhouette (block TD): nine shapes and chain edges (LCL build).

![Lazarus 296 04 Media pipeline (block LR)](demos/screenshots/lazarus_scriptchart_296_04_pipeline_block.jpg)

04 Media pipeline (block LR): & fan in/out, bidirectional edge, cylinder nodes (LCL build).

![Lazarus 296 05 Chinese labels (flowchart TD)](demos/screenshots/lazarus_scriptchart_296_05_cjk_diagram.jpg)

05 Chinese labels (flowchart TD): CJK labels and a caption note (LCL build).

![Lazarus 296 06 Revenue trajectory (chart)](demos/screenshots/lazarus_scriptchart_296_06_chart_combo.jpg)

06 Revenue trajectory (chart): bar + line + markers + reference line + annotation + category axis (LCL build).

![Lazarus 296 07 Channel contribution (stacked bar)](demos/screenshots/lazarus_scriptchart_296_07_chart_stacked.jpg)

07 Channel contribution (stacked bar): stacked bars, stack group, category axis, reference line (LCL build).

![Lazarus 296 08 Portfolio mix (pie/donut)](demos/screenshots/lazarus_scriptchart_296_08_chart_pie.jpg)

08 Portfolio mix (pie/donut): start angle, percent labels, outside legend (LCL build).

![Lazarus 296 09 Latency against payload (scatter/line)](demos/screenshots/lazarus_scriptchart_296_09_chart_scatter.jpg)

09 Latency against payload (scatter/line): scatter, connecting line, marker size, linear axes (LCL build).

![Lazarus 296 10 Request volume across five decades (line)](demos/screenshots/lazarus_scriptchart_296_10_chart_log.jpg)

10 Request volume across five decades (line): log10 axis, tick control, integer format (LCL build).

![Lazarus 296 11 Activity by hour and region (heatmap)](demos/screenshots/lazarus_scriptchart_296_11_chart_heatmap.jpg)

11 Activity by hour and region (heatmap): long-form data, gradient stops, printed cell values (LCL build).

![Lazarus 296 12 Revenue from a CSV file (data](demos/screenshots/lazarus_scriptchart_296_12_chart_csv.jpg)

12 Revenue from a CSV file (data: file): CSV reader, CJK headers, relative path; 4 rows / 2 series, STATUS=OK (LCL build).

![Lazarus 296 13 Fault tolerance (warnings)](demos/screenshots/lazarus_scriptchart_296_13_chart_warnings.jpg)

13 Fault tolerance (warnings): unknown column, unknown type and unknown keyword — 3 warnings, chart still renders (LCL build).

![Lazarus 296 14 Chinese chart document (CJK)](demos/screenshots/lazarus_scriptchart_296_14_cjk_chart.jpg)

14 Chinese chart document (CJK): script-side theme, category axis, legend inside (LCL build).

---

## Author

Lao Zhang (PassByYou888) — 2026. Repository: <https://github.com/PassByYou888/Z-Chart>.
