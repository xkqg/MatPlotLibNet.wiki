# Styling

---

## Themes

MatPlotLibNet ships with built-in themes that mirror matplotlib style sheets.

```csharp
Plt.Create().WithTheme(Theme.Default).Plot(x, y).Save("default.svg");
Plt.Create().WithTheme(Theme.Dark).Plot(x, y).Save("dark.svg");
Plt.Create().WithTheme(Theme.Solarized).Plot(x, y).Save("solarized.svg");
```

### Custom Theme

```csharp
var theme = Theme.CreateFrom(Theme.Dark)
    .WithBackground(Color.FromHex("#1a1a2e"))
    .WithFont(f => f with { Family = "Consolas", Size = 14 })
    .Build();

Plt.Create().WithTheme(theme).Plot(x, y).Save("custom.svg");
```

---

## PropCycler

![PropCycler — four series cycling color and line style](images/prop_cycler.png)

Cycle Color, LineStyle, MarkerStyle, and LineWidth simultaneously across series. Properties cycle at their own lengths; the series index wraps modulo the LCM. When `PropCycler` is null the original `Theme.CycleColors[]` path is used (fully backward compatible).

```csharp
using MatPlotLibNet.Styling;

var cycler = new PropCyclerBuilder()
    .WithColors(Color.Blue, Color.Orange, Color.Green, Color.Red)
    .WithLineStyles(LineStyle.Solid, LineStyle.Dashed)
    .WithMarkerStyles(MarkerStyle.Circle, MarkerStyle.Square)
    .WithLineWidths(2.0, 1.5)
    .Build();

// Apply to a figure
Plt.Create()
    .WithPropCycler(cycler)
    .AddSubPlot(1, 1, 1, ax =>
    {
        for (int i = 0; i < 4; i++)
            ax.Plot(x, y[i], s => s.Label = $"Series {i + 1}");
        ax.WithLegend();
    })
    .Save("cycler.svg");

// Embed in a theme for reuse across figures
var theme = Theme.CreateFrom(Theme.Dark)
    .WithPropCycler(cycler)
    .Build();
```

---

## Color Maps

52 built-in colormaps across four families:

![Colormap comparison](images/colormap_comparison.png)

| Family | Examples |
|---|---|
| Sequential | `viridis`, `plasma`, `inferno`, `magma`, `cividis`, `blues`, `greens` |
| Diverging | `rdbu`, `rdylgn`, `bwr`, `seismic`, `coolwarm` |
| Qualitative | `tab10`, `tab20`, `set1`, `set2`, `set3`, `paired` |
| Cyclic | `hsv`, `twilight` |

```csharp
using MatPlotLibNet.Styling.ColorMaps;

// Apply to a heatmap
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Heatmap(data)
        .WithColorMap("plasma")
        .WithColorBar(cb => cb with { Label = "Intensity" }))
    .Save("heatmap.svg");

// Registry lookup — case-insensitive, append _r for reversed variant
var map      = ColorMapRegistry.Get("rdylgn");
var reversed = ColorMapRegistry.Get("viridis_r");
```

### Normalizers

```csharp
new LogNormalizer()                     // log scale mapping
new TwoSlopeNormalizer(center: 0.0)    // diverging, center at value
new BoundaryNormalizer(double[] bounds) // discrete boundaries
```

---

## Axis Formatting

### Log Scale

```csharp
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .SetYScale(AxisScale.Log)
        .SetYTickFormatter(new LogTickFormatter())
        .Plot(x, y))
    .Save("logscale.svg");
```

### Date Axis (manual override)

```csharp
ax.SetXTickLocator(new AutoDateLocator())
  .SetXTickFormatter(new AutoDateFormatter());
```

See [[Advanced#date-axes]] for the automatic date axis workflow.

---

## Spines

```csharp
// Hide top and right (publication style)
ax.HideTopSpine().HideRightSpine();

// Move x-axis to y = 0
ax.WithSpines(s => s with
{
    Bottom = s.Bottom with { Position = SpinePosition.Data(0) }
});
```

---

## Grid Lines

Grid lines are **on by default** with all built-in themes, matching matplotlib's default: solid `#B0B0B0` lines at width 0.8. The theme's `DefaultGrid` propagates automatically to every axes even when `Axes.Grid.Visible` is not explicitly set.

```csharp
// Default — major grid on both axes, solid, theme color (#B0B0B0)
ax.Plot(x, y);  // grid is already there

// Customize
ax.WithGrid(g => g with
{
    MajorX        = true,
    MajorY        = true,
    MinorX        = false,
    MinorY        = false,
    MajorColor    = Color.FromHex("#444444"),
    MajorLineStyle = LineStyle.Dashed,
    MajorLineWidth = 0.5
});

// Add minor grid lines (pair with minor ticks)
ax.WithMinorTicks()
  .WithGrid(g => g with { MinorX = true, MinorY = true,
                           MinorColor = Color.FromHex("#333333"),
                           MinorLineWidth = 0.3 });

// Turn off entirely
ax.WithNoGrid();
```

Grid styling is inherited from the active `Theme` — changing `Theme.GridColor` or `Theme.GridLineStyle` via `Theme.CreateFrom()` applies globally to all axes in the figure.
