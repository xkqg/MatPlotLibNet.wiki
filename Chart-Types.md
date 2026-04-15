# Chart Types

MatPlotLibNet includes **63 series types** across 10 categories (new in v1.1.4: `PlanarBar3DSeries` — flat translucent 3-D bars in Y planes).

---

## Gallery

Each of these renders is produced by the MatPlotLibNet fidelity suite and diffed pixel-for-pixel against a matplotlib reference. Click any tile to open the full-resolution PNG.

| | | |
|---|---|---|
| [![Line chart — KDE](images/gallery_kde.png)](images/gallery_kde.png) **KDE** (Gaussian kernel density) | [![Violin plot](images/gallery_violin.png)](images/gallery_violin.png) **Violin** (3 groups) | [![Box plot](images/gallery_box.png)](images/gallery_box.png) **Box** (4 groups) |
| [![Hexbin density](images/gallery_hexbin.png)](images/gallery_hexbin.png) **Hexbin** (2-D binning) | [![Stem plot](images/gallery_stem.png)](images/gallery_stem.png) **Stem** (sampled signal) | [![Waterfall chart](images/gallery_waterfall.png)](images/gallery_waterfall.png) **Waterfall** (finance) |
| [![Sankey diagram](images/gallery_sankey.png)](images/gallery_sankey.png) **Sankey** (flow) | [![Radar chart](images/gallery_radar.png)](images/gallery_radar.png) **Radar** (5 axes) | [![Streamplot](images/gallery_streamplot.png)](images/gallery_streamplot.png) **Streamplot** (vector field) |
| [![Polar scatter](images/gallery_polar_scatter.png)](images/gallery_polar_scatter.png) **Polar scatter** | [![Treemap](images/gallery_treemap.png)](images/gallery_treemap.png) **Treemap** (squarified) | [![Pie chart](images/gallery_pie.png)](images/gallery_pie.png) **Pie** (with labels) |

Every one of these chart types is available via a single fluent call — see the sections below for the builder signatures.

---

## Basic

![Bar and line charts](images/bar_labels.png)

### Line — `Plot()`
```csharp
Plt.Create().Plot(x, y).Save("line.svg");
Plt.Create().Plot(x, y, s => { s.Color = Color.Blue; s.LineWidth = 2; s.Label = "Series A"; }).Save("line.svg");
```

### Scatter — `Scatter()`
```csharp
Plt.Create().Scatter(x, y).Save("scatter.svg");
Plt.Create().Scatter(x, y, s => { s.MarkerStyle = MarkerStyle.Circle; s.MarkerSize = 8; }).Save("scatter.svg");
```

### Bar — `Bar()`
```csharp
Plt.Create().Bar(["Q1", "Q2", "Q3", "Q4"], [100, 200, 150, 250]).Save("bar.svg");
```

### Histogram — `Hist()`
```csharp
double[] data = /* ... */;
Plt.Create().Hist(data, bins: 20).Save("hist.svg");
```

### Pie / Donut
```csharp
Plt.Create().Pie(["A", "B", "C"], [40, 35, 25]).Save("pie.svg");
Plt.Create().Donut(["A", "B", "C"], [40, 35, 25]).Save("donut.svg");
```

### Step, Fill, Error Bars, Stem, Box, Violin
```csharp
Plt.Create().Step(x, y).Save("step.svg");
Plt.Create().Fill(x, y1, y2).Save("fill.svg");       // fill between two lines
Plt.Create().ErrorBar(x, y, yErr).Save("errbar.svg");
Plt.Create().Stem(x, y).Save("stem.svg");
Plt.Create().Box(groups).Save("box.svg");             // groups: double[][]
Plt.Create().Violin(groups).Save("violin.svg");
```

### SignalSeries / SignalXYSeries — High-Performance Large Datasets

For data ≥ 100 k points. Uses O(1) viewport slicing (uniform) or O(log n) binary search (non-uniform) + LTTB downsampling. Zero gen-2 GC allocation on the render path.

```csharp
// Uniform sample rate (e.g. audio, sensor data) — O(1) IndexRangeFor
Plt.Create().Signal(samples, sampleRate: 44100).Save("audio.svg");

// Non-uniform ascending X — O(log n) binary search
Plt.Create().SignalXY(xNonUniform, y).Save("signal_xy.svg");

// One-liner shortcuts
QuickPlot.Signal(samples, sampleRate: 44100, title: "Audio").Save("audio.svg");
QuickPlot.SignalXY(x, y).Save("xy.svg");
```

---

## Statistical

```csharp
Plt.Create().Kde(data).Save("kde.svg");
Plt.Create().Ecdf(data).Save("ecdf.svg");
Plt.Create().Rugplot(data).Save("rug.svg");
Plt.Create().Stripplot(groups, labels).Save("strip.svg");
Plt.Create().Swarmplot(groups, labels).Save("swarm.svg");
Plt.Create().Pointplot(groups, labels).Save("point.svg");
Plt.Create().Eventplot(events).Save("event.svg");
Plt.Create().Regression(x, y).Save("regression.svg");   // with LeastSquares fit line
Plt.Create().Residual(x, y, yFit).Save("residual.svg");
Plt.Create().Count(categories).Save("count.svg");
```

---

## Financial

![Financial dashboard](images/financial_dashboard.png)

`FigureTemplates.FinancialDashboard` produces a 3-panel layout (price 60 %, volume 15 %, oscillator 25 %) with grid lines on every panel, bar-center-aligned tick labels, and optional indicator overlays. Each indicator resolves against the **most recently added price series** — so `.BollingerBands(20)` followed by `.Sma(5)` computes the SMA over the raw close (not over the Bollinger middle band) because both draw their input from the underlying OHLC series; chained indicators that want to operate on a prior indicator's output pass the output array explicitly.

### Financial dashboard (3-panel)
```csharp
FigureTemplates.FinancialDashboard(open, high, low, close, volume,
    title: "ACME Corp",
    configurePricePanel: ax => {
        ax.BollingerBands(20);   // BB(20, 2σ) with semi-transparent fill
        ax.Sma(5);
    },
    configureOscillatorPanel: ax => {
        ax.Rsi(close, 14);
        ax.AxHLine(70, rl => { rl.Color = Color.FromHex("#E24A33"); rl.LineStyle = LineStyle.Dashed; });
        ax.AxHLine(30, rl => { rl.Color = Color.FromHex("#E24A33"); rl.LineStyle = LineStyle.Dashed; });
    })
    .WithSize(1200, 700)
    .Save("financial_dashboard.svg");
```

### Candlestick
```csharp
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Candlestick(open, high, low, close)
        .Sma(period: 20)
        .WithLegend())
    .Save("candlestick.svg");
```

### OHLC
```csharp
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax.Ohlc(open, high, low, close))
    .Save("ohlc.svg");
```

---

## Grid / Field

![Heatmap with colormap](images/heatmap_colormap.png)

### Heatmap
```csharp
double[,] data = /* 2-D array */;
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Heatmap(data)
        .WithColorMap("plasma")
        .WithColorBar(cb => cb with { Label = "Intensity" }))
    .Save("heatmap.svg");
```

### Contour & Filled Contour
```csharp
Plt.Create().Contour(x, y, z).Save("contour.svg");
Plt.Create().Contourf(x, y, z).Save("contourf.svg");
```

### Others
```csharp
Plt.Create().Image(bitmap).Save("image.svg");
Plt.Create().Hexbin(x, y).Save("hexbin.svg");
Plt.Create().Pcolormesh(x, y, z).Save("pcolor.svg");
Plt.Create().Tricontour(x, y, z).Save("tricontour.svg");
Plt.Create().Tripcolor(x, y, z).Save("tripcolor.svg");
```

---

## 3-D

**Six 3-D series** with perspective camera, per-face lighting, numeric tick marks along the bounding-box edges, and interactive SVG rotation. 3-D axes now share a single cross-series depth queue — multiple 3-D series on the same axes composite correctly regardless of the order in which you add them.

```csharp
Plt.Create().Surface3D(x, y, z).Save("surface.svg");
Plt.Create().Wireframe3D(x, y, z).Save("wireframe.svg");
Plt.Create().Scatter3D(x, y, z).Save("scatter3d.svg");
Plt.Create().Bar3D(x, y, heights).Save("bar3d.svg");
Plt.Create().PlanarBar3D(x, y, heights).Save("planar_bars.svg");
Plt.Create().Stem3D(x, y, z).Save("stem3d.svg");
```

### Bar3D — solid cuboid bars

![Bar3D single series](images/threed_bar3d_interactive.png)

Matplotlib's `ax.bar3d(...)` equivalent — rectangular prisms rising from the XY plane with matplotlib-exact per-face shading (`0.65 + 0.35·dot(n̂, l̂)`). Each bar has six shaded faces; the renderer depth-sorts all faces from all bars so occlusion is correct regardless of camera angle. **Add multiple `Bar3D` calls on one axes** for a stacked grid — the shared 3-D depth queue handles compositing:

![Bar3D grouped — 5 rows](images/threed_bar3d_grouped.png)

```csharp
(double Y, Color Color)[] rows = [(0, Colors.Red), (1, Colors.Green),
    (2, Colors.Blue), (3, Colors.Cyan), (4, Colors.Gold)];

Plt.Create()
    .WithTitle("3D Bar Chart — Grouped rows")
    .WithSize(780, 620)
    .AddSubPlot(1, 1, 1, ax =>
    {
        ax.WithCamera(elevation: 25, azimuth: -60)
          .WithLighting(dx: -0.4, dy: -0.8, dz: 0.45);
        foreach (var (y, color) in rows)
        {
            double[] ys = Enumerable.Repeat(y, 20).ToArray();
            double[] zs = /* ... */;
            ax.Bar3D(xs, ys, zs, s => { s.Color = color; s.BarWidth = 0.4; });
        }
    })
    .Save("bar3d_grouped.svg");
```

### PlanarBar3D — flat translucent 3-D bars

![PlanarBar3D skyscraper](images/threed_planar_bars.png)

Matplotlib's `ax.bar(xs, heights, zs=y, zdir='y')` equivalent — also known as a **"skyscraper plot"** or *"2D bars in different planes"*. Each bar is a **single flat translucent rectangle** in the XZ plane at a fixed Y value (no cuboid, no shading), so you can read bars through the rear planes. Great for comparing many time-series or categorical distributions stacked on planes.

```csharp
Plt.Create()
    .WithTitle("Planar 3D Bars")
    .WithSize(780, 620)
    .AddSubPlot(1, 1, 1, ax =>
    {
        ax.WithCamera(elevation: 25, azimuth: -60)
          .SetXLabel("X").SetYLabel("Y").SetZLabel("Z");
        foreach (var (y, color) in rows)
        {
            double[] ys = Enumerable.Repeat(y, 20).ToArray();
            double[] zs = /* ... */;
            ax.PlanarBar3D(xs, ys, zs, s =>
            {
                s.Color    = color;
                s.BarWidth = 0.8;
                s.Alpha    = 0.8;   // translucency
            });
        }
    })
    .Save("planar_bars.svg");
```

#### Per-bar colour override via `Colors[]`

`PlanarBar3DSeries.Colors` is a parallel `Color[]?` array (same convention as `ScatterSeries.Colors` / `PieSeries.Colors`). When set, it overrides the per-series `Color` on a per-bar basis — enabling three colour lookup modes from one API:

- **Per Y / per plane** — set `s.Color = planeColor` on each series
- **Per X** — set `s.Colors = xs.Select(x => lookup(x)).ToArray()`
- **Combined** — set both: `Colors[i]` wins where defined, `Color` is the fallback

The sample below highlights every bar at `x = 0` in dark cyan, regardless of which plane it sits on:

![PlanarBar3D x=0 highlight](images/threed_planar_bars_x0_highlight.png)

```csharp
var darkCyan = Color.FromHex("#008B8B");
ax.PlanarBar3D(xs, ys, zs, s =>
{
    s.Color    = planeColor;
    s.BarWidth = 0.8;
    s.Alpha    = 0.8;
    // Per-X override: every bar at x == 0 is dark cyan.
    s.Colors = xs.Select(x => x == 0 ? darkCyan : planeColor).ToArray();
});
```

No callbacks, no new API surface — one `Color[]?` array handles all three modes. See [[Advanced]] for the full multi-series depth-compositing story.

### Camera, lighting, and rotation

Camera, lighting, Z-axis label/range, and interactive rotation — applies to every 3-D series:

```csharp
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Surface3D(x, y, z)
        .SetXLabel("x").SetYLabel("y").SetZLabel("sin(r)/r")
        .SetZLim(-0.3, 1.0)
        .WithCamera(elevation: 35, azimuth: -55, distance: 8)
        .WithLighting(ambient: 0.4, diffuse: 0.6, dirX: 1.0)
        .With3DRotation())
    .Save("surface3d.svg");
```

`distance` controls perspective (orthographic when omitted). `SetZLabel` / `SetZLim` configure the Z-axis just like `SetXLabel` / `SetYLabel` do on 2-D charts — they write to the `Axes.ZAxis` (`Axis3D`) model property. `With3DRotation()` embeds JS for mouse-drag and keyboard rotation (arrow keys + Home reset). See [[Advanced]] for more.

> **Note on builder placement (v1.1.4+)** — call `WithCamera` / `WithLighting` inside the `AddSubPlot(..., ax => ax...)` lambda so they apply to the actual 3-D subplot. Calling them at the `Plt.Create().WithCamera(...)` level only configures the (unused) figure-level default axes on multi-subplot figures.

---

## Geo / Map

```csharp
using MatPlotLibNet.Geo;

// Load GeoJSON from file or string
var geoDoc = GeoJsonReader.FromFile("world.geojson");

// Basic map — renders polygons using equirectangular projection
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Map(geoDoc)
        .SetXLabel("Longitude").SetYLabel("Latitude"))
    .Save("world.svg");

// Choropleth — fill each feature by data value via colormap
double[] gdp = /* one value per feature */;
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Choropleth(geoDoc, gdp)
        .WithColorMap("YlOrRd")
        .WithColorBar(cb => cb with { Label = "GDP (USD bn)" }))
    .Save("choropleth.svg");
```

`IMapProjection` options: `MapProjections.Equirectangular()` (default), `MapProjections.Mercator()`.
`GeoJsonReader` reads `FeatureCollection`, `Feature`, and all geometry types including `MultiPolygon`. See [[GeoProjections]] for full reference.

---

## Polar

```csharp
double[] r = [1, 2, 3, 4, 5];
double[] theta = Enumerable.Range(0, 5).Select(i => i * Math.PI / 2.5).ToArray();

Plt.Create().PolarPlot(r, theta).Save("polar_line.svg");
Plt.Create().PolarScatter(r, theta).Save("polar_scatter.svg");

// Wind rose / radar bar
double[] speeds = [5, 10, 8, 3, 7, 12, 6, 9];
double[] dirs   = Enumerable.Range(0, 8).Select(i => i * Math.PI / 4).ToArray();
Plt.Create().PolarBar(speeds, dirs, b => b.BarWidth = 0.7).Save("windrose.svg");
```

---

## Hierarchical / Flow

### Treemap & Sunburst
```csharp
var tree = new TreeNode
{
    Label = "Revenue",
    Children =
    [
        new TreeNode { Label = "Products",  Value = 400 },
        new TreeNode { Label = "Services",  Value = 300 },
        new TreeNode { Label = "Licensing", Value = 200 }
    ]
};

Plt.Create().Treemap(tree).Save("treemap.svg");
Plt.Create().Sunburst(tree).Save("sunburst.svg");
```

### Sankey
```csharp
SankeyNode[] nodes = [new("Coal"), new("Gas"), new("Electricity"), new("Heat")];
SankeyLink[] links = [new(0, 2, 50), new(1, 2, 30), new(1, 3, 20)];

Plt.Create().Sankey(nodes, links).Save("sankey.svg");
```

---

## Vector / Flow

```csharp
Plt.Create().Quiver(x, y, u, v).Save("quiver.svg");
Plt.Create().Barbs(x, y, u, v).Save("barbs.svg");
Plt.Create().Streamplot(x, y, u, v).Save("stream.svg");
```

---

## Specialty

![Sparkline dashboard](images/sparkline_dashboard.png)

```csharp
Plt.Create().Radar(categories, values).Save("radar.svg");
Plt.Create().Waterfall(labels, deltas).Save("waterfall.svg");
Plt.Create().Funnel(labels, values).Save("funnel.svg");
Plt.Create().Gauge(value: 0.72, min: 0, max: 1).Save("gauge.svg");
Plt.Create().ProgressBar(value: 0.65).Save("progress.svg");
Plt.Create().Sparkline(timeSeries).Save("sparkline.svg");
Plt.Create().Table(headers, rows).Save("table.svg");
Plt.Create().Spectrogram(signal, sampleRate: 44100).Save("spec.svg");
Plt.Create().BrokenBar(yranges, xranges).Save("brokenbar.svg");
```
