# MatPlotLibNet Wiki

**Matplotlib-inspired charting for .NET** â€” server-rendered SVG / PNG / PDF / animated-GIF output across 79 series types (line, scatter, bar, 3D, streaming, polar, financial, statistical, hierarchical, Sankey, vector, rotation-graph), 13 map projections with embedded Natural Earth data, 26 themes, LaTeX-style MathText, O(1) streaming with **53 technical indicators** (classical + volatility / momentum / trend / cycle / microstructure / entropy / change-point / cross-asset), financial drawing tools (trendlines, Fibonacci retracements, horizontal levels), frame-based animation with 6 easing curves + Pause/Resume playback, native UI controls for **Blazor / WPF / MAUI / Avalonia / Uno Platform / ASP.NET Core**, and TypeScript clients for **Angular / React / Vue**. Fluent API, DI-friendly, zero JavaScript framework, zero WebView, zero SaaS.

**Current version: 1.11.2** Â· [NuGet](https://www.nuget.org/profiles/xkqg) Â· [Changelog](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md) Â· [License: MIT](https://github.com/xkqg/MatPlotLibNet/blob/main/LICENSE)

## ðŸ§­ What's next

**v1.11.2 is the RelativeRotationSeries (RRG) release + overlay extensions** â€” JdK-style 2D scatter of (RS-Ratio, RS-Momentum) per asset vs a benchmark with fading tail, 100/100 quadrant grid (Leading / Weakening / Lagging / Improving), three formulas (`DualEma`, `ZScore`, `LogReturn`), new `Roc` indicator (Tier-3 #53), and two overlay properties: `AbsorptionRatioPerBar` (greenâ†’red dot fill via absorption ratio) + `EnbPerBar` (dot radius âˆ Effective Number of Bets). Future releases are **community-driven**:

- ðŸ—ºï¸ **Phase 1 â€” Annotated & triangular-mask heatmaps**: four new `HeatmapSeries` properties (`ShowLabels`, `LabelFormat`, `MaskMode`, `CellValueColor`) + `HeatmapMaskMode` enum; unblocks every realistic correlation-matrix figure.
- ðŸŒ² **Phase 2 â€” `DendrogramSeries`**: hierarchical-clustering tree as canonical "U"-shape segments. Four `DendrogramOrientation` values; optional `CutHeight` draws a dashed reference line and recolours each cluster below the cut from a qualitative `IColorMap` (default `Tab10`).
- ðŸ”¥ **Phase 3 â€” `ClustermapSeries`**: composite heatmap with optional row/column dendrograms (the seaborn `clustermap` idiom). Automatic data-matrix reordering to align cells visually with the leaf order.
- ðŸ“Š **Phase 4 â€” `PairGridSeries`**: multi-panel scatter matrix (the seaborn `pairplot` idiom). NÃ—N grid: histogram or KDE on the diagonal, scatter or hexbin on the off-diagonal, optional hue groups + `string[]?` `HueLabels` for category-aware EDA.
- ðŸ”· **Phase 5 â€” Hexbin off-diagonal**: activates `PairGridOffDiagonalKind.Hexbin = 2` for high-cardinality EDA where scatter overplots (~1000+ samples per cell).
- ðŸ•¸ï¸ **Phase 6 â€” `NetworkGraphSeries`**: nodes-and-edges-in-2D for correlation networks (Pearson edge weights), lead-lag flow (TransferEntropy directed edges), Louvain community visualisation. Four `GraphLayout` values: `Manual`, `Circular`, `Hierarchical` (BFS top-down with cycle handling), `ForceDirected` (Fruchtermanâ€“Reingold spring-embedder with seeded RNG + optional convergence-mode early-stop). DataFrame extension `df.NetworkGraph(edgeFromCol, edgeToCol, weightCol:, directedCol:)` derives nodes from the union of source/target columns.
- ðŸ› **Bug fixes & coverage** â€” driven by community use and the strict `â‰¥90/90` per-class coverage gate.
- ðŸŒ± **Listening** â€” Open a [Discussion](https://github.com/xkqg/MatPlotLibNet/discussions) or [Issue](https://github.com/xkqg/MatPlotLibNet/issues) with what's missing for your use case. The next direction will be guided by what real users need, not by a feature checklist.

For release history, see the [full CHANGELOG](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md) or the [Roadmap](Roadmap).

---

## Who Should Use This?

MatPlotLibNet is built for **.NET developers** who need charting that fits naturally into their existing stack â€” no JavaScript framework, no third-party SaaS, no extra runtime.

| You areâ€¦ | MatPlotLibNet gives youâ€¦ |
|---|---|
| **Blazor / ASP.NET Core developer** | Drop-in `<MplChart>` and `<MplLiveChart>` components; SignalR push; REST endpoint â€” all wired with standard DI |
| **Avalonia developer** | Native `MplChartControl` via SkiaSharp â€” `IsInteractive="True"` for pan / zoom / reset / brush-select, no WebView |
| **Uno Platform developer** | Native `MplChartElement` via SkiaSharp â€” Windows, Android, iOS, macCatalyst from one codebase |
| **MAUI developer** | Native `MplChartView` control via Microsoft.Maui.Graphics â€” no WebView |
| **Data scientist / analyst** | Inline SVG in Polyglot Notebooks or Jupyter; 79 series types; `MatPlotLibNet.DataFrame` for plotting, **53 technical indicators** (classical MAs + volatility / momentum / trend / cycle / microstructure / entropy / change-point / cross-asset families), and polynomial regression directly from `Microsoft.Data.Analysis.DataFrame` column names |
| **Financial / trading app developer** | Candlestick, OHLC, **52 technical indicators** (SMA, EMA, RSI, MACD, Bollinger, Stochastic, ADX, Ichimoku â€” plus v1.8.0: Garman-Klass, Yang-Zhang, VPIN, BOCPD, Ehlers MAMA/FAMA, Laguerre RSI, Squeeze Momentum, wavelet entropy â€” plus v1.9.0: Supertrend, Klinger, Twiggs MF, Ease of Movement, VWAP Z-Score, CG Oscillator, Inverse Fisher, Ehlers iTrend, Decycler, SuperSmoother, Transfer Entropy), backtesting panels |
| **Full-stack .NET + JS developer** | TypeScript clients for Angular, React, and Vue â€” same SignalR hub, same chart definitions |
| **Backend / headless pipeline** | Render SVG, PNG, PDF, or animated GIF server-side with zero UI dependencies |

---

## Why MatPlotLibNet?

### vs. ScottPlot / OxyPlot / LiveCharts2
These are excellent **WinForms / WPF / MAUI** renderers. MatPlotLibNet targets the **web and server** first: SVG rendered on the server, pushed to any browser client over SignalR. No canvas, no WebAssembly boot cost, no browser rendering differences.

### vs. Plotly.NET
Plotly.NET emits JavaScript that runs in the browser. MatPlotLibNet renders entirely in .NET â€” the browser receives finished SVG. That means **no JS dependency**, consistent output, inline SVG in the DOM (CSS-styleable, accessible, print-quality), and rendering that scales with your server hardware.

### vs. SciChart / Syncfusion
Commercial libraries with per-developer or per-app licensing. MatPlotLibNet is **MIT** â€” free for any use, open-source or commercial, with no copyleft conditions.

### Key differentiators at a glance

| | MatPlotLibNet |
|---|---|
| Rendering | Server-side SVG â€” zero client cost |
| Output | SVG, PNG, PDF, JSON, animated GIF |
| Native controls | `MplChartControl` (Avalonia 12), `MplChartElement` (Uno Platform) â€” SkiaSharp, no WebView |
| Real-time | SignalR push + streaming series with ring buffers, 11 incremental indicators, throttled re-rendering |
| Series types | 78 â€” including 12 3D, 4 streaming, polar, financial, hierarchical, Sankey, vector, network graph |
| Math text | `$\frac{a}{b}$`, `$\sqrt{x}$`, `$\hat{y}$`, `$\mathbb{R}$` â€” 96 symbol mappings |
| Performance | AVX SIMD coordinate transform, parallel subplot rendering |
| License | MIT â€” no copyleft, free for any use |
| Dependencies | Zero for SVG; SkiaSharp opt-in for PNG/PDF/GIF/native controls |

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

## Documentation

| Resource | Contents |
|---|---|
| [Playground](https://xkqg.github.io/MatPlotLibNet/playground/) | **Try charts live in your browser** â€” pick an example, change theme/size, see the SVG update instantly |
| [Cookbook](https://xkqg.github.io/MatPlotLibNet/cookbook/) | Code examples with rendered images â€” copy, paste, chart |
| [API Reference](https://xkqg.github.io/MatPlotLibNet/api/) | Full API documentation generated from XML doc comments |

## Wiki Pages

| Page | Contents |
|---|---|
| [[Getting Started]] | Installation, quick start, output formats (SVG/PNG/PDF/JSON/GIF) |
| [[Fluent Cheatsheet]] | One-page reference for `Plt` / `FigureBuilder` / `AxesBuilder` â€”  |
| [[Package Map]] | All 13 NuGet packages + 3 JS packages explained |
| [[Notebooks]] | Polyglot Notebooks + Jupyter â€” inline SVG, Display(), tips |
| [[Chart Types]] | All 79 series types with code examples |
| [[Styling]] | Themes, colors, colormaps, rcParams, PropCycler |
| [[Advanced]] | Layouts, date axes, math text, animations, real-time charts |
| [[Streaming]] | ring buffers, StreamingFigure, axis scaling, 11 streaming indicators, platform controls |
| [[Interactive Controls]] | Avalonia + Uno native controls, managed interaction layer, server mode |
| [[Bidirectional SignalR]] | server-authoritative interactive charts, event hierarchy, `FigureRegistry`, hub wiring |
| [[Benchmarks]] | SVG rendering, SIMD transforms, indicators, JSON, PNG/PDF |
| [[Roadmap]] | Version history; v1.10.0 complete |
| [[Contributing]] | How to build, test, and contribute |

---

## At a Glance

| | |
|---|---|
| **Series types** | 79 â€” line, scatter, bar, financial, statistical, 12 3D, 4 streaming, polar, hierarchical, Sankey, vector, pair-selection |
| **Output formats** | SVG (built-in), PNG, PDF, JSON, animated GIF |
| **Platforms** | .NET 10 / .NET 8, Blazor, Avalonia, Uno Platform, MAUI, ASP.NET Core, Angular, React, Vue, Jupyter |
| **Native controls** | `MplChartControl` (Avalonia 12), `MplChartElement` (Uno/WinUI 3) â€” SkiaSharp, no WebView |
| **Real-time** | SignalR push + bidirectional interaction (zoom, pan, reset, legend toggle, brush-select, hover) |
| **Math text** | LaTeX-like inline math: `$\frac{a}{b}$`, `$\sqrt{x}$`, `$\hat{y}$`, `$\mathbb{R}$`, `$\alpha^{2}$` â€” 96 symbol mappings |
| **Date axes** | Auto tick selection from years down to seconds |
| **Layout** | Constrained layout engine â€” auto-computes margins from text extents |
| **Transform** | AVX SIMD single-pass coordinate transform â€” up to 11.8Ã— faster than naive |
| **Packages** | 13 NuGet + 3 npm â€” core, Skia, Blazor, AspNetCore, Avalonia, Uno, MAUI, DataFrame, Interactive, GraphQL, Notebooks |
| **Tests** | **5 385 tests across 9 test projects** (post-1.7.1 uplift wave + Phase-9 dedup + 13-phase interaction-hardening behavioural harness + matplotlib-parity follow-on + Phase L defect closure + Phase M marker-renderer & new-tab wrap + Phase N magic-string elimination + enum contract tests + Phase O enum ordinal hardening + Phase P treemap expand/collapse + theme-distinctness consolidation) â€” including 146 dual-theme matplotlib fidelity tests pixel-verified against matplotlib 3.10.8 |
