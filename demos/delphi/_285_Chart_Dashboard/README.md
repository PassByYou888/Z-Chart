# 285 - Eleven small multiples

`_285_Chart_Dashboard` is a flat-type sampler: eleven real `TChart` instances on
one 4 x 3 grid, one for each flat chart type. The twelfth cell is a small
readme plate, not an empty panel. The four solid `*3d` types live in demo 289.

## Grid

- **01** — Type: line; Mini data / parameters: eight steps, circular markers
- **02** — Type: area; Mini data / parameters: eight steps, semi-transparent fill
- **03** — Type: bar; Mini data / parameters: five buckets, bordered bars
- **04** — Type: scatter; Mini data / parameters: eight numeric X/Y pairs, diamond markers
- **05** — Type: pie; Mini data / parameters: five slices, donut, percentage labels
- **06** — Type: histogram; Mini data / parameters: twenty samples, automatic bins
- **07** — Type: candle; Mini data / parameters: ten sessions with open/high/low columns and mixed colours
- **08** — Type: errorbar; Mini data / parameters: six estimates with y error and caps
- **09** — Type: roc; Mini data / parameters: seven points, fill and diagonal; the AUC caption is switched off for space
- **10** — Type: box; Mini data / parameters: three groups, Tukey whiskers, outliers, mean diamonds
- **11** — Type: heatmap; Mini data / parameters: 3 x 3 prediction matrix with in-cell values
- **12** — Type: readme; Mini data / parameters: names the two render paths and the R / H shortcut

## What this page demonstrates

- All eleven sampled types are registered by `Z.DrawEngine.Chart.All` and built
  through the same `TChart` facade; none of them is a static icon or a bitmap.
- Every mini chart owns an independent `TChartDataTable`. One list owns all
  eleven charts and frees them together.
- Compact card mode drops the detail line so each mini chart keeps enough plot
  height at small size; the caption row alone identifies the cell.
- Legends are off on the minis, category labels and card captions carry the
  naming instead.
- The page is the proof that the facade, the theme registry, the axis code and
  the data model scale down to small multiples, not only to full-page charts.

## Files

- **`_285_Chart_Dashboard.dpr`** — Purpose: FMX entry point
- **`_285_Chart_Dashboard.dproj`** — Purpose: relative search paths, `..\Binary` output, `..\Temp` DCUs
- **`DashboardForm.pas` / `DashboardForm.fmx`** — Purpose: minimal FMX form
- **`ChartDemo.Page.Dashboard.pas`** — Purpose: page identity, eleven mini charts, grid layout
- **`..\Common\ChartDemo.Common.pas`** — Purpose: `TDemoPage`, theme registry, drawing helpers
- **`..\Common\ChartDemo.Host.pas`** — Purpose: chrome, backends, keys, exit artefacts

## Run

```bat
_285_Chart_Dashboard.exe
_285_Chart_Dashboard.exe --auto=40 --mode=raster --theme=light
```

Keys: `T` / `Shift+T` cycle themes, the footer THEME / RASTER / HARDWARE / SNAP / CLOSE buttons do the same with a mouse, `R` and
`H` switch backend, `S` writes the PNG and log on demand, `Esc` closes and
writes the exit artefacts. Build instructions, the data file format and the
thirty-theme table live in `..\Common\README.md`.

## Expected result

`charts=11` and `ok=true`. No caption may be clipped inside a cell, and the
readme plate must stay legible on a light theme.
