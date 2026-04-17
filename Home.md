# MatPlotLibNet Wiki

> **Matplotlib-inspired charting for .NET** — SVG/PNG/PDF output, 67 series types, fluent API, and first-class support for Blazor, MAUI, Avalonia, Uno Platform, ASP.NET Core, and JS frameworks.

**Current version: 1.3.0** · [NuGet](https://www.nuget.org/profiles/xkqg) · [Changelog](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md) · [License: MIT](https://github.com/xkqg/MatPlotLibNet/blob/main/LICENSE)

> **v1.3.0 — Cross-platform native UI controls + MathText completion + 3-D round 2.**
>
> - **Native controls** — [`MplChartControl`](Interactive-Controls) (Avalonia 12) and [`MplChartElement`](Interactive-Controls) (Uno Platform) render charts natively via SkiaSharp — no browser, no WebView, no SignalR required. `IsInteractive="True"` enables local pan / zoom / reset / brush-select with rubber-band overlay, legend-toggle hit-testing, and hover tooltips. `.WithServerInteraction(hubConnection)` bridges native controls to a SignalR hub. Two new NuGet packages: `MatPlotLibNet.Avalonia` and `MatPlotLibNet.Uno`.
> - **MathText completion** — `\frac{a}{b}`, `\sqrt{x}`, `\sqrt[n]{x}`, accents (`\hat`, `\bar`, `\vec`, `\tilde`, `\dot`), font variants (`\mathrm`, `\mathbf`, `\mathit`, `\mathcal`, `\mathbb`), `\text{}`, spacing, scaling delimiters, and 96 symbol mappings total (Greek, math operators, arrows, set/logic, blackboard bold).
> - **3-D round 2** — six new series: `Line3D`, `Trisurf3D` (Delaunay), `Contour3D` (marching squares), `Quiver3D` (vector field), `Voxels` (face-culled cubes), `Text3D` (3D annotations). Series count: 61 → 67.
>
> **Two new NuGet packages** — [`MatPlotLibNet.Avalonia`](https://www.nuget.org/packages/MatPlotLibNet.Avalonia) and [`MatPlotLibNet.Uno`](https://www.nuget.org/packages/MatPlotLibNet.Uno) bring the total to 11 NuGet + 3 npm packages. This is the primary deliverable of v1.3.0: desktop .NET developers can now render and interact with charts natively without any browser, JavaScript, or SignalR dependency.
>
> **4 028 tests green** across 11 test projects.

For earlier releases, see the [full CHANGELOG](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md) or the [Roadmap](Roadmap).

---

## Who Should Use This?

MatPlotLibNet is built for **.NET developers** who need charting that fits naturally into their existing stack — no JavaScript framework, no third-party SaaS, no extra runtime.

| You are… | MatPlotLibNet gives you… |
|---|---|
| **Blazor / ASP.NET Core developer** | Drop-in `<MplChart>` and `<MplLiveChart>` components; SignalR push; REST endpoint — all wired with standard DI |
| **Avalonia developer** | Native `MplChartControl` via SkiaSharp — `IsInteractive="True"` for pan / zoom / reset / brush-select, no WebView |
| **Uno Platform developer** | Native `MplChartElement` via SkiaSharp — Windows, Android, iOS, macCatalyst from one codebase |
| **MAUI developer** | Native `MplChartView` control via Microsoft.Maui.Graphics — no WebView |
| **Data scientist / analyst** | Inline SVG in Polyglot Notebooks or Jupyter; 67 series types; `MatPlotLibNet.DataFrame` for plotting, 16 financial indicators, and polynomial regression directly from `Microsoft.Data.Analysis.DataFrame` column names |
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
| Real-time | SignalR push to Blazor, Angular, React, Vue; bidirectional interaction |
| Series types | 67 — including 12 3D, polar, financial, hierarchical, Sankey, vector |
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
| [[Fluent Cheatsheet]] | One-page reference for `Plt` / `FigureBuilder` / `AxesBuilder` — ships with v1.1.4 |
| [[Package Map]] | All 11 NuGet packages + 3 JS packages explained |
| [[Notebooks]] | Polyglot Notebooks + Jupyter — inline SVG, Display(), tips |
| [[Chart Types]] | All 67 series types with code examples |
| [[Styling]] | Themes, colors, colormaps, rcParams, PropCycler |
| [[Advanced]] | Layouts, date axes, math text, animations, real-time charts |
| [[Interactive Controls]] | **New in v1.3.0** — Avalonia + Uno native controls, managed interaction layer, server mode |
| [[Bidirectional SignalR]] | **New in v1.2.0** — server-authoritative interactive charts, event hierarchy, `FigureRegistry`, hub wiring |
| [[Benchmarks]] | SVG rendering, SIMD transforms, indicators, JSON, PNG/PDF |
| [[Roadmap]] | Version history; v1.3.0 complete |
| [[Contributing]] | How to build, test, and contribute |

---

## At a Glance

| | |
|---|---|
| **Series types** | 67 — line, scatter, bar, financial, statistical, 12 3D, polar, hierarchical, Sankey, vector |
| **Output formats** | SVG (built-in), PNG, PDF, JSON, animated GIF |
| **Platforms** | .NET 10 / .NET 8, Blazor, Avalonia, Uno Platform, MAUI, ASP.NET Core, Angular, React, Vue, Jupyter |
| **Native controls** | `MplChartControl` (Avalonia 12), `MplChartElement` (Uno/WinUI 3) — SkiaSharp, no WebView |
| **Real-time** | SignalR push + bidirectional interaction (zoom, pan, reset, legend toggle, brush-select, hover) |
| **Math text** | LaTeX-like inline math: `$\frac{a}{b}$`, `$\sqrt{x}$`, `$\hat{y}$`, `$\mathbb{R}$`, `$\alpha^{2}$` — 96 symbol mappings |
| **Date axes** | Auto tick selection from years down to seconds |
| **Layout** | Constrained layout engine — auto-computes margins from text extents |
| **Transform** | AVX SIMD single-pass coordinate transform — up to 11.8× faster than naive |
| **Packages** | 11 NuGet + 3 npm — core, Skia, Blazor, AspNetCore, Avalonia, Uno, MAUI, DataFrame, Interactive, GraphQL, Notebooks |
| **Tests** | **4,028 tests across 11 test projects** — including 146 dual-theme matplotlib fidelity tests pixel-verified against matplotlib 3.10.8 |
