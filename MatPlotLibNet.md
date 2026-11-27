# MatPlotLibNet — Overview

This page is the canonical overview of the **MatPlotLibNet** core package.
For installation and usage, see [[Getting Started]].

---

## What It Does

`MatPlotLibNet` is the **core NuGet package** that all other packages depend on. It provides:

- The full **model layer** — `Figure`, `Axes`, and all 91 series types
- The **fluent builder API** — `Plt.Create()`, `FigureBuilder`, `AxesBuilder`
- A **built-in SVG renderer** with zero native dependencies
- **JSON round-trip** serialization (save and reload any figure)
- The **coordinate transform** pipeline (from data space to pixel space)
- Tick **locators** and **formatters** (numeric, log, date, custom)
- **Themes**, **colormaps**, `rcParams`, **PropCycler**
- **Math text parser** — LaTeX-like inline math in any text element
- **Constrained layout engine** — auto-computes margins from text extents
- **Animation frame model** — `AnimationBuilder`

---

## Design Principles

| Principle | How it shows up |
|---|---|
| **Fluent API** | Every builder method returns `this` — chain without intermediate variables |
| **Immutable data** | Series, themes, and colormaps are C# records — safe to share across threads |
| **No `Build()` for simple use** | `Save(path)`, `ToSvg()`, and `ToJson()` call `Build()` internally |
| **DI-friendly** | `IChartRenderer` and `IChartPublisher` are interfaces you wire into `IServiceCollection` |
| **Extensible renders** | Register custom format transforms via `FigureExtensions.RegisterTransform(extension, transform)` |
| **Backward compatible** | New features (PropCycler, constrained layout) are opt-in — existing code is unaffected |

---

## Quick Example

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[] x = [1, 2, 3, 4, 5];
double[] y = [2, 4, 3, 5, 1];

Plt.Create()
    .WithTitle("My First Chart")
    .WithTheme(Theme.Dark)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(x, y, s => { s.Color = Colors.Blue; s.Label = "Data"; })
        .WithLegend())
    .Save("chart.svg");
```

---

## Key Types

| Type | Role |
|---|---|
| `Plt` | Static entry point — `Plt.Create()` returns a `FigureBuilder` |
| `FigureBuilder` | Fluent builder for `Figure` — size, theme, subplots, layout |
| `AxesBuilder` | Fluent builder for `Axes` — series, labels, ticks, spines |
| `Figure` | Immutable root model — holds all `Axes` and rendering metadata |
| `Axes` | One subplot — holds a list of `ISeries` and axis config |
| `ISeries` | Marker interface for all 91 series types |
| `Theme` | Colors, fonts, grid style, PropCycler — applied at the figure level |
| `PropCycler` | Cycles Color / LineStyle / MarkerStyle / LineWidth across series |
| `ColorMapRegistry` | Lookup by name (case-insensitive), reversed variants via `_r` suffix |
| `AutoDateLocator` | Selects optimal date tick interval (from years down to seconds) |
| `AutoDateFormatter` | Formats date ticks to match the chosen interval |
| `AnimationBuilder` | Defines frames for browser animation or GIF export |

---

## Supported Output Formats

| Format | How |
|---|---|
| SVG | Built-in — `figure.ToSvg()` or `figure.Save("chart.svg")` |
| JSON | Built-in — `figure.ToJson()` or `figure.Save("chart.json")` |
| PNG | Via `MatPlotLibNet.Skia` — register `PngTransform` |
| PDF | Via `MatPlotLibNet.Skia` — register `PdfTransform` |
| GIF | Via `MatPlotLibNet.Skia` — `animation.SaveGif(path)` |
