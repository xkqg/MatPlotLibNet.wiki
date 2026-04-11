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

65 built-in colormaps (130 including reversed `_r` variants) across five families:

![Colormap comparison](images/colormap_comparison.png)

| Family | Examples |
|---|---|
| Sequential | `viridis`, `plasma`, `inferno`, `magma`, `cividis`, `blues`, `greens`, `gray`, `hot`, `spring`, `summer`, `autumn`, `winter`, `cool`, `afmhot` |
| Diverging | `rdbu`, `rdylgn`, `bwr`, `seismic`, `coolwarm`, `prgn`, `rdgy` |
| Qualitative | `tab10`, `tab20`, `set1`, `set2`, `set3`, `paired`, `dark2`, `accent` |
| Cyclic | `hsv`, `twilight`, `twilight_shifted` |
| Misc | `rainbow`, `ocean`, `terrain`, `cmrmap`, `jet`, `turbo` |

```csharp
using MatPlotLibNet.Styling.ColorMaps;

// Apply to a heatmap
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Heatmap(data)
        .WithColorMap("plasma")
        .WithColorBar(cb => cb with { Label = "Intensity", Extend = ColorBarExtend.Both }))
    .Save("heatmap.svg");

// Registry lookup — case-insensitive, append _r for reversed variant
var map      = ColorMapRegistry.Get("rdylgn");
var reversed = ColorMapRegistry.Get("viridis_r");

// Custom gradient with positioned stops
var custom = LinearColorMap.FromPositions("my_map",
[
    (0.0, Color.FromHex("#000080")),
    (0.3, Color.FromHex("#FFFFFF")),
    (1.0, Color.FromHex("#800000")),
]);

// Discrete categorical colormap (no interpolation)
var discrete = new ListedColorMap("my_cat", [Color.Blue, Color.Red, Color.Green]);
```

### Colormappable Series

All series that support `IColorMap` (via `IColormappable`): `HeatmapSeries`, `ImageSeries`, `Histogram2DSeries`, `ContourSeries`, `ContourfSeries`, `SurfaceSeries`, `ScatterSeries`, `PcolormeshSeries`, `HexbinSeries`, `SpectrogramSeries`, `TripcolorSeries`, `TricontourSeries`, `HierarchicalSeries`.

`ScatterSeries` supports per-point colormap coloring via the `C` scalar array:

```csharp
ax.Scatter(x, y, s =>
{
    s.C        = values;          // scalar per point
    s.ColorMap = ColorMaps.Viridis;
    s.VMin     = 0;
    s.VMax     = 100;
    s.Normalizer = new PowerNormNormalizer(gamma: 0.5);
});
```

### Normalizers

```csharp
LinearNormalizer.Instance               // (v - min) / (max - min) — default
new LogNormalizer()                     // log scale mapping
new TwoSlopeNormalizer(center: 0.0)    // diverging, center at value
new BoundaryNormalizer(double[] bounds) // discrete boundaries
new SymLogNormalizer(linthresh: 1.0)   // symmetric log — linear near zero, log beyond
new PowerNormNormalizer(gamma: 0.5)    // power-law: gamma < 1 expands low values
new CenteredNormNormalizer(vcenter: 0) // maps chosen center to 0.5
NoNormNormalizer.Instance              // pass-through — data already in [0, 1]
```

### Extreme Values (Under / Over / Bad)

```csharp
var cm = new LinearColorMap("custom", stops)
{
    UnderColor = Color.FromHex("#222222"),  // values below VMin
    OverColor  = Color.FromHex("#FFFFFF"),  // values above VMax
    BadColor   = Color.FromHex("#FF00FF"),  // NaN / masked values
};

// ColorBar extension slots show under/over colors
.WithColorBar(cb => cb with { Extend = ColorBarExtend.Both })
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

Grid lines are **on by default** with all built-in themes, matching matplotlib's default: solid `#B0B0B0` lines at width 0.8.

```csharp
// Default — major grid on both axes
ax.Plot(x, y);

// Customize color and style
ax.WithGrid(g => g with
{
    Color     = Color.FromHex("#444444"),
    LineStyle = LineStyle.Dashed,
    LineWidth = 0.5
});

// Only X-axis grid lines
ax.WithGrid(g => g with { Axis = GridAxis.X });

// Add minor grid lines
ax.WithGrid(g => g with { Which = GridWhich.Both });

// Turn off entirely
ax.ShowGrid(false);
```

`GridWhich` controls tick level: `Major` (default), `Minor`, `Both`. `GridAxis` controls which axis: `X`, `Y`, `Both` (default).

---

## Chrome Configuration (v0.8.5)

### TextStyle

`TextStyle` is a nullable partial font override. Apply it to a theme `Font` via `ApplyTo(Font)`:

```csharp
var style = new TextStyle { FontSize = 18, FontWeight = FontWeight.Bold, Color = Colors.Navy };
var font = style.ApplyTo(Theme.DefaultFont);
```

### Title and Axis Label Styling

```csharp
ax.WithTitle("Revenue 2026", ts => ts with { FontSize = 22, Color = Colors.DarkBlue })
  .SetXLabel("Quarter", ts => ts with { FontSize = 14 })
  .SetYLabel("USD (M)", ts => ts with { FontSize = 14, FontSlant = FontSlant.Italic });

// Title alignment
ax.TitleLoc = TitleLocation.Left;   // Left / Center (default) / Right
```

### Legend Configuration

```csharp
ax.WithLegend(l => l with
{
    NCols       = 2,
    Title       = "Series",
    FontSize    = 11,
    FrameOn     = true,
    FrameAlpha  = 0.9,
    FancyBox    = true,
    Shadow      = true,
    EdgeColor   = Colors.Gray,
    MarkerScale = 1.2,
    Position    = LegendPosition.LowerRight
});
```

### Tick Customization

```csharp
ax.XAxis.MajorTicks = ax.XAxis.MajorTicks with
{
    Direction  = TickDirection.In,   // In / Out (default) / InOut
    Length     = 8,
    Width      = 1.2,
    Color      = Colors.DarkGray,
    LabelSize  = 11,
    LabelColor = Colors.DimGray,
    Pad        = 5
};
```

### Spine Styling

```csharp
ax.WithSpines(s => s with
{
    Top   = s.Top   with { Visible = false },
    Right = s.Right with { Visible = false },
    Left  = s.Left  with { Color = Colors.Navy, LineStyle = LineStyle.Solid },
    Bottom = s.Bottom with { LineWidth = 1.5 }
});
```

### ColorBar Orientation and Shrink

```csharp
ax.WithColorBar(cb => cb with
{
    Orientation = ColorBarOrientation.Horizontal,
    Shrink      = 0.8,
    DrawEdges   = true,
    Label       = "Intensity"
});
```
