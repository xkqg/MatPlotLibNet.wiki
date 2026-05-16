# MatPlotLibNet â€” Overview

This page is the canonical overview of the **MatPlotLibNet** core package.
For installation and usage, see [[Getting Started]].

---

## What It Does

`MatPlotLibNet` is the **core NuGet package** that all other packages depend on. It provides:

- The full **model layer** â€” `Figure`, `Axes`, and all 60 series records
- The **fluent builder API** â€” `Plt.Create()`, `FigureBuilder`, `AxesBuilder`
- A **built-in SVG renderer** with zero native dependencies
- **JSON round-trip** serialization (save and reload any figure)
- The **coordinate transform** pipeline (data â†’ pixel space)
- Tick **locators** and **formatters** (numeric, log, date, custom)
- **Themes**, **colormaps**, `rcParams`, **PropCycler**
- **Math text parser** â€” LaTeX-like inline math in any text element
- **Constrained layout engine** â€” auto-computes margins from text extents
- **Animation frame model** â€” `AnimationBuilder`

---

## Design Principles

| Principle | How it shows up |
|---|---|
| **Fluent API** | Every builder method returns `this` â€” chain without intermediate variables |
| **Immutable data** | Series, themes, and colormaps are C# records â€” safe to share across threads |
| **No `Build()` for simple use** | `Save()`, `ToSvg()`, and `ToJson()` call `Build()` internally |
| **DI-friendly** | `IChartRenderer` and `IChartPublisher` are interfaces you wire into `IServiceCollection` |
| **Extensible renders** | Register custom format transforms via `FigureExtensions.RegisterTransform()` |
| **Backward compatible** | New features (PropCycler, constrained layout) are opt-in â€” existing code is unaffected |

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
    .Plot(x, y, s => { s.Color = Color.Blue; s.Label = "Data"; })
    .WithLegend()
    .Save("chart.svg");
```

---

## Key Types

| Type | Role |
|---|---|
| `Plt` | Static entry point â€” `Plt.Create()` returns a `FigureBuilder` |
| `FigureBuilder` | Fluent builder for `Figure` â€” size, theme, subplots, layout |
| `AxesBuilder` | Fluent builder for `Axes` â€” series, labels, ticks, spines |
| `Figure` | Immutable root model â€” holds all `Axes` and rendering metadata |
| `Axes` | One subplot â€” holds a list of `ISeries` and axis config |
| `ISeries` | Marker interface for all 60 series records |
| `Theme` | Colors, fonts, grid style, PropCycler â€” applied at the figure level |
| `PropCycler` | Cycles Color / LineStyle / MarkerStyle / LineWidth across series |
| `ColorMapRegistry` | Lookup by name (case-insensitive), reversed variants via `_r` suffix |
| `AutoDateLocator` | Selects optimal date tick interval (years â†’ seconds) |
| `AutoDateFormatter` | Formats date ticks to match the chosen interval |
| `AnimationBuilder` | Defines frames for browser animation or GIF export |

---

## Supported Output Formats

| Format | How |
|---|---|
| SVG | Built-in â€” `figure.ToSvg()` or `figure.Save("chart.svg")` |
| JSON | Built-in â€” `figure.ToJson()` or `figure.Save("chart.json")` |
| PNG | Via `MatPlotLibNet.Skia` â€” register `PngTransform` |
| PDF | Via `MatPlotLibNet.Skia` â€” register `PdfTransform` |
| GIF | Via `MatPlotLibNet.Skia` â€” `animation.SaveGif()` |
