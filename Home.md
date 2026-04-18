# MatPlotLibNet Wiki

> **Matplotlib-inspired charting for .NET** — SVG/PNG/PDF output, 74 series types, fluent API, streaming & realtime, and first-class support for Blazor, MAUI, Avalonia, Uno Platform, ASP.NET Core, and JS frameworks.

**Current version: 1.7.1** · [NuGet](https://www.nuget.org/profiles/xkqg) · [Changelog](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md) · [License: MIT](https://github.com/xkqg/MatPlotLibNet/blob/main/LICENSE)

> **v1.7.1 — Bug fixes + coverage gate + playground polish + 8-phase coverage uplift + post-tag uplift wave + Phase-9 dedup.**
>
> - **9 silent-failure bugs fixed** — geo extensions silently dropped series, broken-axis didn't compress data, symlog didn't transform data, playground grid toggle was inverted, `SymlogTransform.Forward/Inverse` threw on NaN, `Robinson.Forward` threw on NaN, `AreaSeries`/`BarSeries`/`XYSeries.ComputeDataRange` threw on empty input.
> - **`WithBrowserInteraction()` now actually exists** — was documented in v1.7.0 but never implemented.
> - **Coverage gate** — ≥90% line + ≥90% branch enforced via CI per class with baseline regression protection. See [`COVERAGE.md`](https://github.com/xkqg/MatPlotLibNet/blob/main/docs/COVERAGE.md). Sub-90/90 class count went from 241 → **154** after the 6-batch post-tag uplift wave; default-mode regression check stays green.
> - **Playground SOLID refactor** — `PlaygroundOptions` + `PlaygroundExamples` registry. Save SVG / PNG / Code buttons, "Open in new tab", browser-interactive toggle, all 26 themes, 15 examples.
> - **Cookbook enriched** — every page (25 of 25) gained full fluent API options sections + property tables. 13 new rendered images.
> - **Coverage uplift** (Phases 2-8 at the v1.7.1 tag, then post-tag Batches A-F + Phase-9 dedup): math primitives, all 13 geo projections, renderers, series models, animation/interaction, builders, indicators, 5 streaming indicators, 22 SeriesRenderers via direct invocation, 16 series added to the central `AllSeriesTests` Theory pool, 78 per-series duplicate `[Fact]`s removed and folded into the Theory pattern. Two real bugs surfaced for follow-up (`BaselineHelper.ComputeWiggle/ComputeWeightedWiggle` empty-input crash; `SymLogNormalizer.Normalize(NaN)` throws).
>
> **5 468 tests green** across 9 test projects covering 13 NuGet packages (was 4 275 at the v1.7.1 tag, 3 967 in v1.7.0).

For earlier releases, see the [full CHANGELOG](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md) or the [Roadmap](Roadmap).

---

## 🧭 Stabilisation phase

After eleven feature releases (v1.0 → v1.7.1) MatPlotLibNet now covers the **practical 90% of matplotlib's surface**: 74 series types, 13 map projections with embedded Natural Earth data, 26 themes, MathText with operator limits and matrices, streaming with O(1) indicators, native UI controls for Blazor / Avalonia / Uno / WPF / MAUI, fidelity tests against a pinned matplotlib reference, and 13 NuGet packages.

**v1.7.1 marks the start of a stabilisation period.** The focus shifts from "ship more features" to:

- 🐛 **Bug fixes only** (no new public API), driven by community use and the `≥90/90` coverage gate
- 🧪 **Test coverage uplift** (the eight-phase plan in [`COVERAGE.md`](https://github.com/xkqg/MatPlotLibNet/blob/main/docs/COVERAGE.md), now in its post-tag wave) — coverage moved from 85.2% / 68.4% (v1.7.0 baseline) to **≈90.9% line / 76.5% branch** with **5 468 tests** across 9 test projects. 154 classes still below absolute 90/90 (was 241); strict-mode flip is the next coverage milestone.
- 📚 **Documentation polish** — cookbook examples, API XML doc completeness
- 🌱 **Listening** — what should v2 be? Open a [Discussion](https://github.com/xkqg/MatPlotLibNet/discussions) or [Issue](https://github.com/xkqg/MatPlotLibNet/issues) with what's missing for your use case. The next major direction will be guided by what real users need, not by a feature checklist.

No timeline for v1.8.0 yet — when it ships, it will be community-driven.

---

## Who Should Use This?

MatPlotLibNet is built for **.NET developers** who need charting that fits naturally into their existing stack — no JavaScript framework, no third-party SaaS, no extra runtime.

| You are… | MatPlotLibNet gives you… |
|---|---|
| **Blazor / ASP.NET Core developer** | Drop-in `<MplChart>` and `<MplLiveChart>` components; SignalR push; REST endpoint — all wired with standard DI |
| **Avalonia developer** | Native `MplChartControl` via SkiaSharp — `IsInteractive="True"` for pan / zoom / reset / brush-select, no WebView |
| **Uno Platform developer** | Native `MplChartElement` via SkiaSharp — Windows, Android, iOS, macCatalyst from one codebase |
| **MAUI developer** | Native `MplChartView` control via Microsoft.Maui.Graphics — no WebView |
| **Data scientist / analyst** | Inline SVG in Polyglot Notebooks or Jupyter; 74 series types; `MatPlotLibNet.DataFrame` for plotting, 16 financial indicators, and polynomial regression directly from `Microsoft.Data.Analysis.DataFrame` column names |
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
| Native controls | `MplChartControl` (Avalonia 12), `MplChartElement` (Uno Platform) — SkiaSharp, no WebView |
| Real-time | SignalR push + streaming series with ring buffers, 11 incremental indicators, throttled re-rendering |
| Series types | 74 — including 12 3D, 4 streaming, polar, financial, hierarchical, Sankey, vector |
| Math text | `$\frac{a}{b}$`, `$\sqrt{x}$`, `$\hat{y}$`, `$\mathbb{R}$` — 96 symbol mappings |
| Performance | AVX SIMD coordinate transform, parallel subplot rendering |
| License | MIT — no copyleft, free for any use |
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
| [Playground](https://xkqg.github.io/MatPlotLibNet/playground/) | **Try charts live in your browser** — pick an example, change theme/size, see the SVG update instantly |
| [Cookbook](https://xkqg.github.io/MatPlotLibNet/cookbook/) | Code examples with rendered images — copy, paste, chart |
| [API Reference](https://xkqg.github.io/MatPlotLibNet/api/) | Full API documentation generated from XML doc comments |

## Wiki Pages

| Page | Contents |
|---|---|
| [[Getting Started]] | Installation, quick start, output formats (SVG/PNG/PDF/JSON/GIF) |
| [[Fluent Cheatsheet]] | One-page reference for `Plt` / `FigureBuilder` / `AxesBuilder` —  |
| [[Package Map]] | All 13 NuGet packages + 3 JS packages explained |
| [[Notebooks]] | Polyglot Notebooks + Jupyter — inline SVG, Display(), tips |
| [[Chart Types]] | All 74 series types with code examples |
| [[Styling]] | Themes, colors, colormaps, rcParams, PropCycler |
| [[Advanced]] | Layouts, date axes, math text, animations, real-time charts |
| [[Streaming]] | ring buffers, StreamingFigure, axis scaling, 11 streaming indicators, platform controls |
| [[Interactive Controls]] | Avalonia + Uno native controls, managed interaction layer, server mode |
| [[Bidirectional SignalR]] | server-authoritative interactive charts, event hierarchy, `FigureRegistry`, hub wiring |
| [[Benchmarks]] | SVG rendering, SIMD transforms, indicators, JSON, PNG/PDF |
| [[Roadmap]] | Version history; v1.3.0 complete |
| [[Contributing]] | How to build, test, and contribute |

---

## At a Glance

| | |
|---|---|
| **Series types** | 74 — line, scatter, bar, financial, statistical, 12 3D, 4 streaming, polar, hierarchical, Sankey, vector |
| **Output formats** | SVG (built-in), PNG, PDF, JSON, animated GIF |
| **Platforms** | .NET 10 / .NET 8, Blazor, Avalonia, Uno Platform, MAUI, ASP.NET Core, Angular, React, Vue, Jupyter |
| **Native controls** | `MplChartControl` (Avalonia 12), `MplChartElement` (Uno/WinUI 3) — SkiaSharp, no WebView |
| **Real-time** | SignalR push + bidirectional interaction (zoom, pan, reset, legend toggle, brush-select, hover) |
| **Math text** | LaTeX-like inline math: `$\frac{a}{b}$`, `$\sqrt{x}$`, `$\hat{y}$`, `$\mathbb{R}$`, `$\alpha^{2}$` — 96 symbol mappings |
| **Date axes** | Auto tick selection from years down to seconds |
| **Layout** | Constrained layout engine — auto-computes margins from text extents |
| **Transform** | AVX SIMD single-pass coordinate transform — up to 11.8× faster than naive |
| **Packages** | 13 NuGet + 3 npm — core, Skia, Blazor, AspNetCore, Avalonia, Uno, MAUI, DataFrame, Interactive, GraphQL, Notebooks |
| **Tests** | **5 468 tests across 9 test projects** (post-1.7.1 uplift wave + Phase-9 dedup) — including 146 dual-theme matplotlib fidelity tests pixel-verified against matplotlib 3.10.8 |
