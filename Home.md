# MatPlotLibNet Wiki

> **Matplotlib-inspired charting for .NET** — SVG/PNG/PDF output, 63+ series types, fluent API, and first-class support for Blazor, MAUI, ASP.NET Core, and JS frameworks.

**Current version: 1.1.4** · [NuGet](https://www.nuget.org/profiles/xkqg) · [Changelog](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md) · [License: MIT](https://github.com/xkqg/MatPlotLibNet/blob/main/LICENSE)

> **v1.1.4** — Deep-dive layout + 3-D rendering round: new `PlanarBar3DSeries` chart type (matplotlib's *"2D bars in different planes"* / skyscraper plot) with full `Color + Colors[]` per-bar colour API; cross-series `DepthQueue3D` so multiple 3-D series composite correctly regardless of insertion order; matplotlib-exact Bar3D face shading via the new `LightingHelper.ShadeColor`; `IFontMetrics` + `IGlyphPathProvider` abstractions that make SVG and PNG output byte-identical in layout (SVG now emits text as `<path>` with real glyph outlines, matching matplotlib's default `svg.fonttype='path'`); sticky-edge clamp guard so overlay series like Bollinger bands no longer clip the underlying candlestick X range; `ChartRenderer.PrepareSpacing` shared between SVG and PNG render paths so `TightLayout` / `ConstrainedLayout` figures are identical in both outputs; `BuildUniformTickFormatter` across every axis renderer so ticks like `0.5 / 1.0 / 1.5` no longer collapse to `0.5 / 1 / 1.5`; 3-D cube edges trimmed from 12 → 9 to remove the front-silhouette diagonals; minor-tick grid lines dropped from 3-D wall panes (matplotlib behaviour). Plus the three v1.1.3 matplotlib fidelity fixes carried over: sticky x-edges on categorical series, `Axis3D` + `RenderAxisEdgeTicks` DRY tick helper, and the ghost 2-D axes no longer rendering under 3-D plots.

> **v1.1.3** — Dual-theme matplotlib fidelity sweep: every chart now has **146 pixel-verified fidelity tests** running against pinned matplotlib 3.10.8 references under both `Theme.MatplotlibClassic` and `Theme.MatplotlibV2`. Three latent multi-subplot rendering bugs fixed (legend mathtext, interior y-label gutter, dynamic suptitle height) plus three pre-existing rendering bugs caught by pixel-by-pixel inspection (swapped y-tick mark coordinates, missing Skia text rotation, wrong layout reservation for rotated y-labels).

---

## Who Should Use This?

MatPlotLibNet is built for **.NET developers** who need charting that fits naturally into their existing stack — no JavaScript framework, no third-party SaaS, no extra runtime.

| You are… | MatPlotLibNet gives you… |
|---|---|
| **Blazor / ASP.NET Core developer** | Drop-in `<MplChart>` and `<MplLiveChart>` components; SignalR push; REST endpoint — all wired with standard DI |
| **MAUI developer** | Native `MplChartView` control via Microsoft.Maui.Graphics — no WebView |
| **Data scientist / analyst** | Inline SVG in Polyglot Notebooks or Jupyter; 62 series types; `MatPlotLibNet.DataFrame` for plotting, 16 financial indicators, and polynomial regression directly from `Microsoft.Data.Analysis.DataFrame` column names |
| **Financial / trading app developer** | Candlestick, OHLC, 13 technical indicators (SMA, EMA, RSI, MACD, Bollinger, Stochastic, …), backtesting panels |
| **Full-stack .NET + JS developer** | TypeScript clients for Angular, React, and Vue — same SignalR hub, same chart definitions |
| **Backend / headless pipeline** | Render SVG, PNG, PDF, or animated GIF server-side with zero UI dependencies |

---

## Why MatPlotLibNet?

### vs. ScottPlot / OxyPlot / LiveCharts2
These are excellent **WinForms / WPF / MAUI** renderers. MatPlotLibNet targets the **web and server** first: SVG rendered on the server, pushed to any browser client over SignalR. No canvas, no WebAssembly boot cost, no browser rendering differences.

### vs. Plotly.NET
Plotly.NET emits JavaScript that runs in the browser. MatPlotLibNet renders entirely in .NET — the browser receives finished SVG. That means **no JS dependency**, consistent output, inline SVG in the DOM (CSS-styleable, accessible, print-quality), and rendering that scales with your server hardware.

### vs. SciChart / Syncfusion
Commercial libraries with per-developer or per-app licensing. MatPlotLibNet is **MIT** — free for any use, open-source or commercial, with no copyleft conditions.

### Key differentiators at a glance

| | MatPlotLibNet |
|---|---|
| Rendering | Server-side SVG — zero client cost |
| Output | SVG, PNG, PDF, JSON, animated GIF |
| Real-time | SignalR push to Blazor, Angular, React, Vue |
| Series types | 62 — including 3D, polar, financial, hierarchical, geo/maps |
| Math text | LaTeX-like inline math in any label or title |
| Performance | AVX SIMD coordinate transform, parallel subplot rendering |
| License | MIT — no copyleft, free for any use |
| Dependencies | Zero for SVG; SkiaSharp opt-in for PNG/PDF/GIF |

---

## Quick Start

```csharp
dotnet add package MatPlotLibNet
```

```csharp
Plt.Create()
   .WithTitle("Hello MatPlotLibNet")
   .Plot(x, y, s => { s.Color = Color.Blue; s.Label = "Data"; })
   .WithLegend()
   .Save("chart.svg");
```

![MatPlotLibNet dashboard](images/financial_dashboard.png)

---

## Wiki Pages

| Page | Contents |
|---|---|
| [[Getting Started]] | Installation, quick start, output formats (SVG/PNG/PDF/JSON/GIF) |
| [[Package Map]] | All 9 NuGet packages + 3 JS packages explained |
| [[Notebooks]] | Polyglot Notebooks + Jupyter — inline SVG, Display(), tips |
| [[Chart Types]] | All 62 series types with code examples |
| [[Styling]] | Themes, colors, colormaps, rcParams, PropCycler |
| [[Advanced]] | Layouts, date axes, math text, animations, real-time charts |
| [[Benchmarks]] | SVG rendering, SIMD transforms, indicators, JSON, PNG/PDF |
| [[GeoProjections]] | Map projections, GeoJSON reader/writer, MapSeries, ChoroplethSeries |
| [[Roadmap]] | Version history; v1.1.5 complete |
| [[Contributing]] | How to build, test, and contribute |

---

## At a Glance

| | |
|---|---|
| **Series types** | 62 — line, scatter, bar, financial, statistical, 3D, polar, hierarchical, geo/maps, vector |
| **Output formats** | SVG (built-in), PNG, PDF, JSON, animated GIF |
| **Platforms** | .NET 10 / .NET 8, Blazor, MAUI, ASP.NET Core, Angular, React, Vue, Jupyter |
| **Real-time** | SignalR push to any connected client |
| **Math text** | LaTeX-like inline math: `$\alpha$`, `x^{2}`, `H_{2}O` |
| **Date axes** | Auto tick selection from years down to seconds |
| **Layout** | Constrained layout engine — auto-computes margins from text extents |
| **Transform** | AVX SIMD single-pass coordinate transform — up to 11.8× faster than naive |
| **Tests** | 3,378 unit tests + **146 dual-theme matplotlib fidelity tests** (73 fixtures × `MatplotlibClassic` + `MatplotlibV2`) — every chart pixel-verified against matplotlib 3.10.8 |
