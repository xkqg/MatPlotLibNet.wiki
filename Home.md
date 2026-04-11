# MatPlotLibNet Wiki

> **Matplotlib-inspired charting for .NET** — SVG/PNG/PDF output, 60+ series types,
> fluent API, and first-class support for Blazor, MAUI, ASP.NET Core, and JS frameworks.

---

## Table of Contents

1. [What is MatPlotLibNet?](#1-what-is-matplotlibnet)
2. [Quick Start](#2-quick-start)
3. [Package Map](#3-package-map)
4. [Series Types (60)](#4-series-types-60)
5. [Key Features](#5-key-features)
6. [Roadmap](#6-roadmap)
7. [Contributing](#7-contributing)
8. [Links](#8-links)

---

## 1. What is MatPlotLibNet?

MatPlotLibNet is a **pure-.NET charting library** that brings the matplotlib
workflow to C#. Charts are described with a **fluent builder API** and rendered
to **SVG** (zero dependencies) or **PNG / PDF** (via SkiaSharp). The same chart
definition can be served from ASP.NET Core, embedded in a Blazor component,
displayed in MAUI, or pushed as a live update over SignalR.

**Current version: 0.8.1** · [NuGet](https://www.nuget.org/profiles/xkqg) ·
[Changelog](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md)

---

## 2. Quick Start

```bash
dotnet add package MatPlotLibNet
```

```csharp
using MatPlotLibNet;

double[] x = [1, 2, 3, 4, 5];
double[] y = [2, 5, 3, 8, 4];

Plt.Create()
   .Plot(x, y)
   .Title("Hello MatPlotLibNet")
   .XLabel("x")
   .YLabel("y")
   .Save("chart.svg");
```

See [howTo.md](https://github.com/xkqg/MatPlotLibNet/blob/main/howTo.md) for
the full 14-section guide covering themes, colormaps, annotations, animations,
date axes, math text, and GIF export.

---

## 3. Package Map

| Package | Purpose | Target |
|---|---|---|
| `MatPlotLibNet` | Core models, fluent API, SVG renderer, JSON | net10.0 / net8.0 |
| `MatPlotLibNet.Skia` | PNG & PDF export via SkiaSharp | net10.0 / net8.0 |
| `MatPlotLibNet.Blazor` | Razor components + SignalR live charts | net10.0 |
| `MatPlotLibNet.AspNetCore` | REST endpoints, SignalR hub, `IChartPublisher` | net10.0 |
| `MatPlotLibNet.Interactive` | `ShowAsync()` browser popup (no server needed) | net10.0 |
| `MatPlotLibNet.GraphQL` | GraphQL queries/subscriptions (HotChocolate) | net10.0 |
| `MatPlotLibNet.Maui` | Native MAUI controls via Microsoft.Maui.Graphics | net10.0 |
| `MatPlotLibNet.Notebooks` | Polyglot / Jupyter inline rendering | net10.0 |

**JavaScript clients** (TypeScript + SignalR):
`@matplotlibnet/angular` · `@matplotlibnet/react` · `@matplotlibnet/vue`

---

## 4. Series Types (60)

### Basic
`LineSeries` · `ScatterSeries` · `BarSeries` · `HistogramSeries` ·
`PieSeries` · `DonutSeries` · `StepSeries` · `FillSeries` · `ErrorBarSeries` ·
`StemSeries` · `BoxSeries` · `ViolinSeries`

### Statistical
`KdeSeries` · `EcdfSeries` · `RugplotSeries` · `StripplotSeries` ·
`PointplotSeries` · `SwarmplotSeries` · `EventplotSeries` ·
`RegressionSeries` · `ResidualSeries` · `CountSeries`

### Financial
`CandlestickSeries` · `OhlcSeries`

### Grid / Field
`HeatmapSeries` · `ImageSeries` · `ContourfSeries` · `ContourSeries` ·
`HexbinSeries` · `PcolormeshSeries` · `TricontourSeries` · `TripcolorSeries`

### 3-D
`Surface3DSeries` · `Wireframe3DSeries` · `Scatter3DSeries` ·
`Bar3DSeries` · `Stem3DSeries`

### Polar
`PolarLineSeries` · `PolarScatterSeries` · `PolarBarSeries`

### Hierarchical / Flow
`TreemapSeries` · `SunburstSeries` · `SankeySeries`

### Vector / Flow
`QuiverSeries` · `QuiverKeySeries` · `BarbsSeries` · `StreamplotSeries`

### Specialty
`RadarSeries` · `WaterfallSeries` · `FunnelSeries` · `GaugeSeries` ·
`ProgressBarSeries` · `SparklineSeries` · `TableSeries` ·
`SpectrogramSeries` · `BrokenBarSeries`

---

## 5. Key Features

| Feature | Detail |
|---|---|
| **Fluent API** | Chainable builder — `Plt.Create().Plot(…).Title(…).Save(…)` |
| **Zero-dep SVG** | Built-in renderer, no third-party dependency for SVG output |
| **PNG / PDF** | `MatPlotLibNet.Skia` adds SkiaSharp-backed raster & PDF export |
| **GIF Animation** | `AnimationBuilder` renders frames to animated GIF (LZW compressed) |
| **Math Text** | LaTeX-like inline math in titles/labels: `$\alpha$`, `x^{2}`, `H_{2}O` |
| **Date Axes** | `AutoDateLocator` / `AutoDateFormatter` — years to milliseconds, automatic tick selection |
| **Constrained Layout** | Measures text extents and auto-computes margins so nothing clips |
| **PropCycler** | Cycles color + line style + marker + width across series automatically |
| **Themes & rcParams** | Global style sheets (`plt.style.use(…)`) mirroring matplotlib conventions |
| **Colormaps** | Full matplotlib colormap catalogue; sequential, diverging, qualitative |
| **JSON transport** | Charts serialise to/from JSON for cross-process or cross-language pipelines |
| **DI friendly** | `IChartPublisher`, `IChartRenderer` — wire into `IServiceCollection` naturally |
| **SignalR live** | Push chart updates in real time to Blazor, Angular, React, or Vue clients |
| **2,430+ tests** | xUnit v3 test suite run with `dotnet run` in each test project |

---

## 6. Roadmap

### Done ✅
- **v0.8.1** — GIF animation, math text, constrained layout, auto date ticks, PropCycler
- **v0.8.0** — 17 new series (43 → 60), FFT/Delaunay/HierarchicalClustering helpers, PairPlot/FacetGrid/Clustermap templates
- **v0.7.0** — rcParams/style sheets, KDE, Regression+LeastSquares, Hexbin+HexGrid, JointPlotBuilder, interactive SVG (legend toggle, tooltip, selection)

### Planned

| Phase | Focus | Status |
|---|---|---|
| B | Full colormap engine (perceptually uniform, custom stops, discrete) | Next |
| C | Layout engine v2 — subplot grids, inset axes, twin axes | Pending |
| D | Annotation system — arrows, callouts, spans, axlines | Pending |
| E | Accessibility — alt text, ARIA labels, high-contrast palettes | Pending |
| F | Geo / map projections | Pending |
| G | True 3-D (perspective camera, lighting, rotation) | Pending |

---

## 7. Contributing

1. **Fork** the repo and create a feature branch.
2. Mirror the `Src/X` → `Tst/X` layout — every new class gets a matching test file.
3. Run tests: `dotnet run` inside the relevant `Tst/` project (xUnit v3 / .NET 10 exe runner).
4. Follow the coding style — records preferred, no `Base` suffix, DRY generics, intuitive fluent chaining.
5. Open a PR against `main`. CI must be green before merge.

Report bugs or ideas via [GitHub Issues](https://github.com/xkqg/MatPlotLibNet/issues).

---

## 8. Links

- [NuGet profile](https://www.nuget.org/profiles/xkqg)
- [howTo.md](https://github.com/xkqg/MatPlotLibNet/blob/main/howTo.md) — full guide
- [CHANGELOG.md](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md)
- [GitHub Issues](https://github.com/xkqg/MatPlotLibNet/issues)
