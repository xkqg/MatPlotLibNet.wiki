# MatPlotLibNet Wiki

> **Matplotlib-inspired charting for .NET** — SVG/PNG/PDF output, 60+ series types, fluent API, and first-class support for Blazor, MAUI, ASP.NET Core, and JS frameworks.

**Current version: 0.8.1** · [NuGet](https://www.nuget.org/profiles/xkqg) · [Changelog](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md) · [License: LGPL-3.0](https://github.com/xkqg/MatPlotLibNet/blob/main/LICENSE)

---

## What is MatPlotLibNet?

MatPlotLibNet is a **pure-.NET charting library** that brings the matplotlib workflow to C#. Charts are described with a **fluent builder API** and rendered to **SVG** (zero dependencies) or **PNG/PDF** (via SkiaSharp). The same chart definition can be served from ASP.NET Core, embedded in a Blazor component, displayed in MAUI, or pushed as a live update over SignalR.

```csharp
Plt.Create()
   .Plot(x, y)
   .WithTitle("Hello MatPlotLibNet")
   .Save("chart.svg");
```

---

## Wiki Pages

| Page | Contents |
|---|---|
| [[Getting Started]] | Installation, quick start, output formats (SVG/PNG/PDF/JSON/GIF) |
| [[Chart Types]] | All 60 series types with code examples |
| [[Styling]] | Themes, colors, colormaps, rcParams, PropCycler |
| [[Advanced]] | Layouts, date axes, math text, animations, real-time charts |
| [[Package Map]] | All 8 NuGet packages + 3 JS packages explained |
| [[Roadmap]] | Version history and planned phases B–G |
| [[Contributing]] | How to build, test, and contribute |

---

## At a Glance

| | |
|---|---|
| **Series types** | 60 — line, scatter, bar, financial, statistical, 3D, polar, hierarchical, vector |
| **Output formats** | SVG (built-in), PNG, PDF, JSON, animated GIF |
| **Platforms** | .NET 10 / .NET 8, Blazor, MAUI, ASP.NET Core, Angular, React, Vue, Jupyter |
| **Real-time** | SignalR push to any connected client |
| **Math text** | LaTeX-like inline math: `$\alpha$`, `x^{2}`, `H_{2}O` |
| **Date axes** | Auto tick selection from years down to seconds |
| **Layout** | Constrained layout engine — auto-computes margins from text extents |
| **Tests** | 2,430+ xUnit v3 tests |
