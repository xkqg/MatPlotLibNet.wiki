# Chart Types

> **Try it live:** Open the [Playground](https://xkqg.github.io/MatPlotLibNet/playground/) to experiment with charts in your browser. Browse the [Cookbook](https://xkqg.github.io/MatPlotLibNet/cookbook/) (25 pages) for copy-paste code examples with rendered output.

MatPlotLibNet has **83 series types** across 14 categories — four of them streaming — plus 13 map projections and geographic polygon rendering via `MatPlotLibNet.Geo`. The count is pinned by a test that reads the assembly (`SeriesCountContractTests`), so adding a series turns it red rather than leaving this line quietly wrong. See [Geographic / Maps](#geographic--maps--matplotlibnetgeo) below for the full geo surface.

---

## Gallery

Rendered by the fidelity suite and diffed pixel-for-pixel against matplotlib. Click a tile for the full-resolution PNG.

| | | |
|---|---|---|
| [![Line chart — KDE](images/gallery_kde.png)](images/gallery_kde.png) **KDE** (Gaussian kernel density) | [![Violin plot](images/gallery_violin.png)](images/gallery_violin.png) **Violin** (3 groups) | [![Box plot](images/gallery_box.png)](images/gallery_box.png) **Box** (4 groups) |
| [![Hexbin density](images/gallery_hexbin.png)](images/gallery_hexbin.png) **Hexbin** (2-D binning) | [![Stem plot](images/gallery_stem.png)](images/gallery_stem.png) **Stem** (sampled signal) | [![Waterfall chart](images/gallery_waterfall.png)](images/gallery_waterfall.png) **Waterfall** (finance) |
| [![Sankey diagram](images/gallery_sankey.png)](images/gallery_sankey.png) **Sankey** (flow) | [![Radar chart](images/gallery_radar.png)](images/gallery_radar.png) **Radar** (5 axes) | [![Streamplot](images/gallery_streamplot.png)](images/gallery_streamplot.png) **Streamplot** (vector field) |
| [![Polar scatter](images/gallery_polar_scatter.png)](images/gallery_polar_scatter.png) **Polar scatter** | [![Treemap](images/gallery_treemap.png)](images/gallery_treemap.png) **Treemap** (squarified) | [![Pie chart](images/gallery_pie.png)](images/gallery_pie.png) **Pie** (with labels) |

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

For data ≥ 100 k points. O(1) viewport slicing (uniform) or O(log n) binary search (non-uniform) + LTTB downsampling. Zero gen-2 GC allocation on the render path.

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

`FigureTemplates.FinancialDashboard` produces a 3-panel layout (price 60 %, volume 15 %, oscillator 25 %) with grid lines, bar-center-aligned tick labels, and optional indicator overlays. Each indicator resolves against the **most recently added price series** — so `.BollingerBands(20)` followed by `.Sma(5)` computes the SMA over the raw close, not the Bollinger middle band.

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

**Twelve 3-D series** with perspective camera, per-face lighting, numeric tick marks along the bounding-box edges, and interactive SVG rotation. A shared cross-series depth queue composites multiple 3-D series on one axes correctly regardless of add order.

```csharp
// Original 6
Plt.Create().Surface3D(x, y, z).Save("surface.svg");
Plt.Create().Wireframe3D(x, y, z).Save("wireframe.svg");
Plt.Create().Scatter3D(x, y, z).Save("scatter3d.svg");
Plt.Create().Bar3D(x, y, heights).Save("bar3d.svg");
Plt.Create().PlanarBar3D(x, y, heights).Save("planar_bars.svg");
Plt.Create().Stem3D(x, y, z).Save("stem3d.svg");

// v1.3.0 — 6 new series
Plt.Create().Plot3D(x, y, z).Save("line3d.svg");            // projected polyline
Plt.Create().Trisurf(x, y, z).Save("trisurf.svg");          // Delaunay triangulated surface
Plt.Create().Contour3D(x, y, z).Save("contour3d.svg");      // marching-squares contour lines
Plt.Create().Quiver3D(x, y, z, u, v, w).Save("quiver3d.svg"); // 3D vector field
Plt.Create().Voxels(filled).Save("voxels.svg");              // face-culled cubes
Plt.Create().Text3D(x, y, z, "label").Save("text3d.svg");   // 3D annotation
```

### Bar3D — solid cuboid bars

![Bar3D single series](images/threed_bar3d_interactive.png)

Matplotlib's `ax.bar3d(...)` equivalent — rectangular prisms with matplotlib-exact per-face shading (`0.65 + 0.35·dot(n̂, l̂)`), depth-sorted across all bars for correct occlusion at any camera angle. Multiple `Bar3D` calls on one axes stack into a grid:

![Bar3D grouped — 5 rows](images/threed_bar3d_grouped.png)

```csharp
record Row(double Y, Color Color);
Row[] rows = [new(0, Colors.Red), new(1, Colors.Green),
    new(2, Colors.Blue), new(3, Colors.Cyan), new(4, Colors.Gold)];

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

Matplotlib's `ax.bar(xs, heights, zs=y, zdir='y')` equivalent — a "skyscraper plot". Each bar is a flat translucent rectangle in the XZ plane at a fixed Y, so bars are readable through the rear planes. Good for comparing many series stacked on planes.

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

`PlanarBar3DSeries.Colors` is a parallel `Color[]?` array (same convention as `ScatterSeries.Colors` / `PieSeries.Colors`). Set, it overrides the per-series `Color` per bar — three lookup modes from one API:

- **Per Y / per plane** — set `s.Color = planeColor` on each series
- **Per X** — set `s.Colors = xs.Select(x => lookup(x)).ToArray()`
- **Combined** — set both: `Colors[i]` wins where defined, `Color` is the fallback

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

See [[Advanced]] for the full multi-series depth-compositing story.

### Camera, lighting, and rotation

Applies to every 3-D series:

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

`distance` controls perspective (orthographic when omitted). `SetZLabel`/`SetZLim` write to `Axes.ZAxis` (`Axis3D`), like `SetXLabel`/`SetYLabel` on 2-D charts. `With3DRotation()` embeds JS for mouse-drag and keyboard rotation (arrow keys + Home reset).

> **Builder placement (v1.1.4+)** — call `WithCamera` / `WithLighting` inside the `AddSubPlot(..., ax => ax...)` lambda. At the `Plt.Create().WithCamera(...)` level they only configure the unused figure-level default axes on multi-subplot figures.

### Line3D — projected polyline (v1.3.0)

![Line3D helix](images/threed_line3d_helix.png)

3-D polyline through arbitrary `(x, y, z)` points, depth-sorted and projected through `Projection3D`.

```csharp
double[] t = Enumerable.Range(0, 200).Select(i => i * 0.1).ToArray();
double[] x = t.Select(v => Math.Cos(v)).ToArray();
double[] y = t.Select(v => Math.Sin(v)).ToArray();
double[] z = t;

Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot3D(x, y, z, s => { s.Color = Colors.Blue; s.Label = "Helix"; })
        .WithCamera(elevation: 25, azimuth: -60)
        .With3DRotation())
    .Save("line3d.svg");
```

### Trisurf3D — Delaunay triangulated surface (v1.3.0)

![Trisurf3D](images/threed_trisurf.png)

Triangulates unstructured `(x, y, z)` point clouds via Delaunay triangulation; each face is depth-sorted and shaded via `Vec3.FaceNormal` + `Color.Shade()`.

```csharp
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Trisurf(x, y, z, s => { s.Color = Colors.Teal; s.Alpha = 0.8; })
        .WithCamera(elevation: 30, azimuth: -45)
        .With3DRotation())
    .Save("trisurf.svg");
```

### Contour3D — 3-D contour lines (v1.3.0)

![Contour3D](images/threed_contour3d.png)

Computes contour lines on a grid via marching squares and projects them into 3-D space at their Z level.

```csharp
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Contour3D(x, y, z, s => { s.Levels = 10; })
        .WithCamera(elevation: 35, azimuth: -55)
        .With3DRotation())
    .Save("contour3d.svg");
```

### Quiver3D — 3-D vector field (v1.3.0)

![Quiver3D](images/threed_quiver3d.png)

Arrows in 3-D space, each with a shaft and a cone head. For electromagnetic fields, fluid flow, or gradient vectors.

```csharp
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Quiver3D(x, y, z, u, v, w, s => { s.Color = Colors.Red; s.ArrowLength = 0.3; })
        .WithCamera(elevation: 25, azimuth: -60)
        .With3DRotation())
    .Save("quiver3d.svg");
```

### Voxels — volumetric cubes (v1.3.0)

![Voxels](images/threed_voxels.png)

Renders a `bool[,,]` voxel grid as face-culled cubes; adjacent filled voxels suppress shared faces. Visible faces are depth-sorted through `DepthQueue3D`.

```csharp
var filled = new bool[5, 5, 5];
// fill some voxels...
filled[2, 2, 2] = true;
filled[2, 2, 3] = true;

Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Voxels(filled, s => { s.Color = Colors.Orange; s.Alpha = 0.8; })
        .WithCamera(elevation: 30, azimuth: -50)
        .With3DRotation())
    .Save("voxels.svg");
```

### Text3D — 3-D annotations (v1.3.0)

![Text3D](images/threed_text3d.png)

Places text labels at arbitrary `(x, y, z)` positions, projected to 2-D pixel space.

```csharp
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Surface3D(x, y, z)
        .Text3D(0, 0, 1.0, "Peak", s => { s.Color = Colors.Red; })
        .WithCamera(elevation: 35, azimuth: -55)
        .With3DRotation())
    .Save("text3d.svg");
```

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

### Dendrogram <a id="dendrogram"></a>

Hierarchical-clustering visualisation as the canonical "U"-shape segments — each internal node is a merge whose vertical position equals the merge distance (`TreeNode.Value`). Matches SciPy's `scipy.cluster.hierarchy.dendrogram` convention.

```csharp
Plt.Create()
    .Dendrogram(tree, s =>
    {
        s.Orientation = DendrogramOrientation.Top;   // Top, Bottom, Left, Right
        s.CutHeight = 1.5;                           // dashed reference line + cluster colours
        s.CutLineColor = Colors.Red;
        s.ColorByCluster = true;                     // qualitative IColorMap (default Tab10)
    })
    .Save("dendrogram.svg");
```

`CutHeight` uses strict less-than (`node.Value < cut`), matching SciPy's `color_threshold` convention. Single-leaf trees render the lone label at plot centre; all-zero merge distances collapse to the leaf baseline (a unit `maxMerge` fallback avoids division by zero). See the [cookbook entry](../docs/cookbook/dendrograms.md).

### Clustermap <a id="clustermap"></a>

Composites a heatmap with optional row and column dendrograms in one subplot — the seaborn `sns.clustermap` idiom. When trees are provided, rows/columns are reordered to match dendrogram leaf traversal so cells align with the tree.

```csharp
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax.Clustermap(data, s =>
    {
        s.RowTree = rowTree;           // leaf Value = original row index
        s.ColumnTree = colTree;        // leaf Value = original column index
        s.RowDendrogramWidth = 0.15;   // fraction of width, default 0.15, clamped [0, 0.9]
        s.ColumnDendrogramHeight = 0.15;
        s.ColorMap = ColorMaps.RdBu;
        s.ShowLabels = true;
        s.LabelFormat = "F2";
    }))
    .ToSvg();
```

Leaf `TreeNode.Value` must be the zero-based original row/column index; internal nodes carry the merge distance. Malformed trees fall back to identity order silently. See the [cookbook entry](../docs/cookbook/clustermap.md).

### Pair Grid <a id="pair-grid"></a>

N×N matrix of subplots from N variables — the seaborn `pairplot` idiom. Diagonal cells show univariate distributions (histogram or KDE); off-diagonal cells show bivariate `(i, j)` scatters, optionally coloured by hue group.

```csharp
double[][] vars = [petalLength, petalWidth, sepalLength, sepalWidth];
int[]      hue  = species.Select(s => (int)s).ToArray();
string[]   hLab = ["Setosa", "Versicolor", "Virginica"];

Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax.PairGrid(vars, s =>
    {
        s.Labels       = ["Petal L", "Petal W", "Sepal L", "Sepal W"];
        s.HueGroups    = hue;
        s.HueLabels    = hLab;
        s.DiagonalKind = PairGridDiagonalKind.Kde;     // Histogram (default), Kde, None
        s.Triangular   = PairGridTriangle.LowerOnly;   // Both (default), LowerOnly, UpperOnly
    }))
    .ToSvg();
```

Diagonal histograms stack per hue group at `Alpha = 0.6`; KDE draws one curve per group. Off-diagonal dot radius follows `MarkerSize`. `OffDiagonalKind = None` gives a diagonal-only marginals view; `= Hexbin` renders density grids for high-cardinality EDA (hue ignored, v1.10). `CellSpacing` (default `0.02`) is clamped to `[0, 0.2]`. See the [cookbook entry](../docs/cookbook/pairplot.md).

### Treemap drilldown (v1.1.4, rewritten in v1.7.2 Phase P, default flipped in v1.7.2 Phase W) <a id="treemap-drilldown"></a>

![Treemap drilldown](images/treemap_drilldown.png)

**Steady-pictures UX (v1.7.2 Phase W).** The initial interactive view is pixel-identical to the static SVG — every node at every depth is visible on first paint. Children paint over parents, so the deepest visible label is what shows in overlapping regions. Clicking a parent rectangle collapses its subtree (an ancestry-walk visibility model that preserves descendants' own collapse state); click again to restore. Multiple subtrees collapse independently. Leaves are not clickable.

Keyboard-accessible via `tabindex="0"` and ARIA roles. The interactive script is embedded when `WithTreemapDrilldown()` is called; every rect is tagged with `data-treemap-node` / `-depth` / `-parent` so the script can navigate without re-parsing. For static SVG output with deep trees, call `.WithAutoSize(root)` so the canvas fits every label.

```csharp
Plt.Create()
    .WithTreemapDrilldown()
    .AddSubPlot(1, 1, 1, ax => ax.Treemap(catalogue, s => s.ShowLabels = true))
    .Save("treemap_drilldown.svg");
```

### Tree grid <a id="tree-grid"></a>

Indented rows with right-aligned numeric columns — htop's process tree, and the shape the ARIA spec actually
names (`treegrid`; a treemap has no role at all).

**Why beside the treemap and not instead of it.** A treemap answers *who is big* pre-attentively and stops
there: NN/g puts its useful depth at two or three levels, and a rectangle too small for its label has to fall
back to a tooltip. Measured on a live fleet, two lanes of twenty-three carried every message in an hour — as
area that is two rectangles and twenty-one slivers; as rows it is a column of numbers you can compare exactly.
**Composition in the map, comparison in the grid.**

```csharp
TreeGridRow[] rows =
[
    new("Cortex.Ingest", ["56.0%", "1450 MB", "34"]) { Depth = 0, Expanded = true, Url = "/?process=cortex" },
    new("obs-ingest",    ["31.2%",  "—",      "12"]) { Depth = 1 },
    new("metrics-fold",  ["18.7%",  "—",       "9"]) { Depth = 1, Accent = Colors.Orange },
    new("Ldr.Binance",   ["46.0%",  "920 MB", "27"]) { Depth = 0, Expanded = false, Url = "/?process=binance" },
];

Plt.Create()
   .AddSubPlot(1, 1, 1, ax =>
   {
       ax.TreeGrid(rows, g =>
       {
           g.ColumnHeaders = ["load", "working set", "threads"];
           g.RowHeight = 22;
           g.IndentWidth = 18;
       });
       ax.HideAllAxes();
   })
   .Save("tree_grid.svg");
```

The **caller owns the flattening**: only the caller knows which subtrees are open, so the series draws the rows
it is handed and nothing else. A row's `Url` wraps it in an SVG `<a href>`, which is why expanding a subtree is a
URL and needs no script — the same reason the control-room descent is keyboard-reachable. `Expanded` drives the
chevron (▾ open, ▸ closed) and the row's `aria-expanded`; `null` means a leaf, which discloses nothing. `Depth`
becomes `aria-level`, so the grid is navigable rather than merely visible. `Accent` colours a row's ink — on
deviation only, as everywhere else on a wall.

The grid carries no data of its own and contributes no axes range: it fills the region it is given.

### Nested pie (v1.1.4) <a id="nested-pie"></a>

![Nested pie](images/nested_pie.png)

A two-level `TreeNode` rendered as an inner pie + outer breakdown ring. Wraps `Sunburst(...)` with `InnerRadius = 0`.

```csharp
var departments = new TreeNode
{
    Label = "Revenue",
    Children = [
        new() { Label = "Electronics", Children = [
            new() { Label = "Phones",  Value = 40 },
            new() { Label = "Laptops", Value = 35 },
            new() { Label = "Audio",   Value = 25 }] },
        /* more departments... */
    ]
};
Plt.Create()
    .WithTitle("Revenue by department and product")
    .AddSubPlot(1, 1, 1, ax => ax.NestedPie(departments))
    .Save("nested_pie.svg");
```

### Network Graph <a id="network-graph"></a>

Nodes-and-edges in 2D for correlation networks (Pearson edge weights), lead-lag flow (TransferEntropy directed edges), Louvain community visualisation (node colour = community ID), and minimum spanning trees. Three deterministic layouts ship in v1.10 PR 1 (`Manual` / `Circular` / `Hierarchical`); `ForceDirected` (Fruchterman–Reingold) follows in PR 2.

```csharp
GraphNode[] nodes =
[
    new("AAPL", ColorScalar: 0.2),
    new("MSFT", ColorScalar: 0.2),
    new("GOOG", ColorScalar: 0.7),
];
GraphEdge[] edges =
[
    new("AAPL", "MSFT", Weight: 0.85),
    new("AAPL", "GOOG", Weight: 0.42, IsDirected: true),
    new("MSFT", "GOOG", Weight: 0.55, IsDirected: true),
];

Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax.NetworkGraph(nodes, edges, s =>
    {
        s.Layout = GraphLayout.Circular;     // Manual / Circular / Hierarchical
        s.ColorMap = ColorMaps.Viridis;
        s.ShowNodeLabels = true;
        s.NodeRadiusScale = 8.0;
    }))
    .ToSvg();
```

`IsDirected` edges get an arrowhead at the target end (`ArrowHeadBuilder.FancyArrow`). `EdgeThicknessScale` multiplies per-edge `Weight` to stroke width; `NodeRadiusScale` multiplies per-node `SizeScalar` to circle radius. DataFrame extension: `df.NetworkGraph("source", "target", weightCol: "weight", directedCol: "directed")` derives nodes from the union of source/target columns.

### Relative Rotation Graph (RRG) <a id="relative-rotation-graph"></a>

JdK-style 2D scatter of (RS-Ratio, RS-Momentum) per asset relative to a benchmark, with a fading tail per asset and a 100/100 quadrant grid (Leading / Weakening / Lagging / Improving). Three RS formulas: `DualEma` (default, trending markets), `ZScore` (mean-reversion), `LogReturn` (high-volatility). Introduced in v1.11.0; overlay support in v1.11.2.

```csharp
// Basic — three alts vs BTC benchmark
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .SetXLabel("RS-Ratio")
        .SetYLabel("RS-Momentum")
        .RelativeRotation(
            new[] { ethCloses, bnbCloses, solCloses },
            btcCloses,
            new[] { "ETH", "BNB", "SOL" },
            s => { s.TailLength = 12; s.ColorMap = ColorMaps.Plasma; }))
    .ToSvg();

// With absorption + ENB overlays (Layer 3 → Layer 2 feedback)
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .RelativeRotation(assetCloses, bench, labels, s =>
        {
            s.AbsorptionRatioPerBar = absorptionPerBar;  // double[]  [0..1], green→red fill
            s.EnbPerBar             = enbPerBar;         // double[], radius ∝ ENB
        }))
    .ToSvg();
```

See [RelativeRotationSeries](RelativeRotationSeries) for the full property reference, formula details, and minimum bar requirements.

### Sankey <a id="sankey"></a>

![Process distribution Sankey](images/sankey_process_distribution.png)

The v1.1.4 renderer: an 8-step pipeline (column assignment, node alignment, iterative vertical relaxation, gradient link colour modes, sub-labels, inside-labels, hover emphasis, vertical orientation). Sample gallery in `images/sankey_*.png`:

- **`sankey_process_distribution.svg`** — 5-column process cascade, tonnage sub-labels, gradient links, hover emphasis
- **`sankey_income_statement.svg`** — J&J Q1 FY25 income statement, green/red node colouring, "+2% Y/Y" sub-label deltas
- **`sankey_customer_journey.svg`** — 4-timestep alluvial where `Home` reappears across columns via explicit `SankeyNode.Column` pinning
- **`sankey_un_expenses.svg`** — 2-column baseline, outside labels, `HideAllAxes()` canvas
- **`sankey_severity_cascade.svg`** — 4-column patient severity transitions, 24 relaxation iterations
- **`sankey_vertical.svg`** — vertical (top-to-bottom) conversion funnel

Minimal example:

```csharp
SankeyNode[] nodes = [
    new("Coal",        Color.FromHex("#6B8E23")),
    new("Gas",         Color.FromHex("#4682B4")),
    new("Electricity", Color.FromHex("#FFD700"), SubLabel: "80 TWh"),
    new("Heat",        Color.FromHex("#D2691E"), SubLabel: "40 TWh")];
SankeyLink[] links = [new(0, 2, 50), new(1, 2, 30), new(1, 3, 20)];

Plt.Create()
    .WithSankeyHover()                          // v1.1.4 hover emphasis script
    .AddSubPlot(1, 1, 1, ax => ax
        .HideAllAxes()
        .Sankey(nodes, links, s =>
        {
            s.NodeWidth = 24;
            s.Iterations = 20;                  // vertical relaxation passes
            s.LinkColorMode = SankeyLinkColorMode.Gradient;
            s.Orient = SankeyOrientation.Horizontal;  // or Vertical
        }))
    .Save("sankey.svg");
```

**Key properties** (v1.1.4):

| Property | Meaning |
|---|---|
| `SankeyNode.SubLabel` / `SubLabelColor` | Secondary label drawn one line below at 80 % font size; useful for "$13.9B +2%" metric/delta pairs |
| `SankeyNode.Column` | Explicit column override; pins node to a semantic column regardless of BFS topology (alluvial / time-step Sankeys) |
| `SankeySeries.NodeAlignment` | `Justify` (default) / `Left` / `Right` / `Center` — matches D3 `sankey*` modes |
| `SankeySeries.Iterations` | Vertical relaxation passes (default 6); higher for denser topologies |
| `SankeySeries.LinkColorMode` | `Source` / `Target` / `Gradient` (default). Gradient emits an SVG `<linearGradient>` per link. |
| `SankeySeries.Orient` | `Horizontal` (default) / `Vertical` — top-to-bottom flow |
| `SankeySeries.InsideLabels` | Draw labels centred inside the node rect (when `NodeWidth` is wide enough) |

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

---

## Control room

One screen for an operator: KPI tiles, state timelines, and a shared trend panel, all pinned to one caller-supplied
time window (the library never reads the wall clock). The 1.14 line is built around this screen — `Plt.OpsDashboard()`
arrived with it, and the releases since are the fixes and extensions a live wall asked for.

[![Control room](images/control_room.png)](images/control_room.png)

The picture is the output of the code below, at 1200×630.

```csharp
Plt.OpsDashboard()
   .WithTitle("Fleet — control room")
   .WithWindow(now, TimeSpan.FromMinutes(5))
   .WithNormalBand(0, 250)                             // the band the trend panel is judged against

   // A plain reading: no threshold, just the count and what it is out of.
   .AddTile(9, t => { t.Label = "Processes"; t.Format = "0"; t.Caption = "of 9 · 25 lanes"; })

   // A cost per message, inside its threshold. The caption carries the DENOMINATOR the number
   // was measured over — 3.8 µs over what? — and the sparkline shows which way it is moving.
   .AddTile(3.8, t =>
   {
       t.Label   = "Nexus (µs/msg)";
       t.Format  = "0.0";
       t.Target  = 6;                                  // the comparative: a number alone cannot be judged
       t.Caption = "threshold 6" + Environment.NewLine + "2 148 msg · 1 s";
       t.Trend   = decideHistory;                      // inline Tufte sparkline: no axis, no frame, no ticks
   })

   // The same tile, breached: the caption states the overshoot and colour appears — ONLY because
   // it is out of band, and it comes from the theme's alarm palette, never the series cycle.
   .AddTile(312, t =>
   {
       t.Label       = "Bus latency (µs)";
       t.Format      = "0";
       t.Target      = 250;
       t.Caption     = "threshold 250 · +62" + Environment.NewLine + "2 148 msg · 1 s";
       t.Trend       = latencyTail;
       t.AccentColor = Theme.OpsNight.Alarm.Warning;
   })

   // A loss counter that is SUPPOSED to read zero. A measured zero is a real answer.
   .AddTile(0, t => { t.Label = "Sent offline (msg)"; t.Format = "0"; t.Target = 0; t.Caption = "threshold 0"; })

   // No signal: the hatch says "no information", and the format's ZERO section prints a dash, so the
   // tile never shows a number it did not measure.
   .AddTile(0, t =>
   {
       t.Label   = "Exchange feed";
       t.Format  = "0.0;-0.0;—";
       t.Caption = "no signal";
       t.Hatch   = HatchPattern.ForwardDiagonal;
   })

   .AddTimeline(services, l => l.Label = "Bus")        // up / degraded / no data / up
   .AddTrend(clock, latency, s => s.Label = "latency µs")
   .Build()
   .WithTheme(Theme.OpsNight)
   .Build()
   .SaveSvg("control_room.svg");
```

### The tile

| Property | What it does |
|---|---|
| `Format` | the headline's number format. Three sections (`positive;negative;zero`) let an unknown reading print a dash instead of a zero it never measured |
| `Target` | the comparative the reader judges against — without one, "68" is neither good nor bad |
| `Caption` | the line(s) under the label: the threshold, and what the number was measured over. Newlines stack; a line wider than the tile wraps at word boundaries |
| `Trend` | an inline sparkline inside the tile — no axis, no frame, no ticks, and it never drags the headline's scale |
| `Hatch` | *no information* — a pattern, never a colour, because a silent source is not a broken one |
| `AccentColor` | colour ONLY when something is wrong; take it from `Theme.Alarm` so it never collides with a series colour |

### Thresholds on a chart

A threshold line marks which side is the breach; the legend carries the live reading beside the series name.

```csharp
Plt.Create()
   .Plot(hours, load, s => s.Label = "CPU load %")
   .Threshold(80.0, Orientation.Horizontal, ThresholdBreach.Above, color: Colors.Red, label: "Alarm")
   .SetXLabel("Hour")
   .SetYLabel("Load %")
   .WithLegend()          // NOTE: WithLegend replaces the legend record wholesale — call it BEFORE
   .WithLegendValues()    // WithLegendValues, or the values silently switch off again
   .Save("load.svg");
```

| Piece | What it is |
|---|---|
| `StatTileSeries` | the tile above: headline, label, caption, `Target`, inline `Trend`, `Hatch` |
| `StateSegment` timeline | a band per state over the window; a gap state carries the same "no information" meaning |
| `BulletGraphSeries` | Stephen Few's bar-plus-target-plus-bands — the honest replacement for a radial gauge |
| `Theme.Alarm` / `AlarmPalette` | a theme names its `Resting` / `Warning` / `Critical` / `Unknown` colours |
| `OpsNight` / `OpsPanel` / `OpsWarm` / `OpsContrast` | operator backgrounds built for a wall, not a report |

See [[Styling#operator-themes-and-the-alarm-palette]] for the palette and the themes.

### The runnable one: `MatPlotLibNet.Samples.ControlRoom`

```bash
dotnet run --project Samples/MatPlotLibNet.Samples.ControlRoom
```

A sample of its own, because it is not an example of a control but a reference implementation of a SCREEN: a
simulated 15-bus federation with its own domain (bus → process → lane, alarm conditioning, a staleness clock)
and a background simulator that keeps running whether or not a browser is looking.

**It descends** — fleet → bus → process → lanes — and nothing is ever replaced: the level you leave becomes the
rail on the left, still coloured, so a sibling is one click away and you never lose sight of what stands next to
the thing you are reading. That is the piece three earlier attempts were missing; each drew one level well and
then had nowhere to go.

Two gestures, which is why either alone always felt stuck:

| gesture | what it does |
|---|---|
| click a **block** | drill-DOWN — one level down the hierarchy |
| click the **max** or **min** in the strip | drill-THROUGH — leave the aggregate for the member that produced it (the *exemplar*), which is the reason an aggregate is worth clicking at all |

At the bottom both stop being doorways, because a door that opens onto nothing is worse than no door.

A block is **one size** at every level and at every count — a fixed track, never a fraction of the row. Two buses
are two blocks with an empty row beside them; the emptiness is itself the information, where a stretched pair
claims a width the fleet does not have.

Lanes are **rows, not cards**, because they are the bottom and they answer a different question: a bus and a
process are asked how hard they are working, and load answers that; a lane is asked whether it is KEEPING UP,
which load cannot answer at all — a lane that has stopped delivering burns none. So a lane row carries backlog,
latency and errors with a status chip.

The whole state is the URL (`?bus=`, `?process=`): it survives every redraw, every block is an anchor so the
descent is keyboard-reachable with no script, and it can be pasted to a colleague mid-incident.

---

## Geographic / Maps — `MatPlotLibNet.Geo`

Adds **13 map projections**, **`GeoPolygonSeries`** (renders any closed ring as a styled polygon — choropleth, ocean fill, land fill, custom shapes), and **embedded Natural Earth 110m data** (coastlines + countries, no external download).

```csharp
using MatPlotLibNet.Geo.Projections;

Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .WithProjection(new Mercator())
        .Ocean(new Mercator(), new Color(180, 220, 255))
        .Land(new Mercator(), new Color(240, 230, 200))
        .Coastlines(new Mercator(), Colors.Black, lineWidth: 0.5)
        .Borders(new Mercator(), Colors.Gray, lineWidth: 0.3))
    .Save("worldmap.svg");
```

### Projections (13)

| Family | Projection | Notes |
|---|---|---|
| Cylindrical | `PlateCarree` | Equirectangular — the simplest 1:1 lat/lon mapping |
| Cylindrical | `Mercator` | Conformal — preserves angles (web maps) |
| Cylindrical | `TransverseMercator` | Mercator rotated 90° — UTM zones |
| Pseudo-cylindrical | `Mollweide` | Equal-area; world maps |
| Pseudo-cylindrical | `Robinson` | Compromise; common in atlases |
| Pseudo-cylindrical | `Sinusoidal` | Equal-area; meridian-true |
| Pseudo-cylindrical | `EqualEarth` | Modern equal-area (Šavrič et al. 2018) |
| Pseudo-cylindrical | `NaturalEarthProjection` | Compromise; aesthetic for global view |
| Conic | `AlbersEqualArea` | Equal-area conic — ideal for mid-latitude regions (US, Europe) |
| Conic | `LambertConformal` | Conformal conic — aviation charts |
| Azimuthal | `Orthographic` | "View from space" — globe rendering |
| Azimuthal | `Stereographic` | Conformal azimuthal — polar regions |
| Azimuthal | `AzimuthalEquidistant` | Distances from centre preserved |

All projections implement `IGeoProjection`, round-tripping `Forward(latitude, longitude)` → `ProjectedPoint` and `Inverse(x, y)` → `GeoCoordinate?` (v1.13.0: record structs, were tuples — `readonly record struct ProjectedPoint(double X, double Y)` / `readonly record struct GeoCoordinate(double Latitude, double Longitude)`; deconstruction call sites are unaffected). `Bounds` returns `GeoBounds(XMin, XMax, YMin, YMax)` (also now a record struct, was a 4-tuple).

### `GeoPolygonSeries` — render any closed ring

```csharp
// Choropleth: colour countries by a metric.
var ax = Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax.WithProjection(new Robinson()));

foreach (var (country, value) in countryData)
{
    var poly = NaturalEarth110m.Countries.First(c => c.Properties["NAME"] == country);
    ax.AddSeries(new GeoPolygonSeries(poly, new Robinson())
    {
        FillColor = ColorMaps.Viridis.GetColor(value / maxValue),
        EdgeColor = Colors.White,
        EdgeWidth = 0.3,
    });
}
```

### `NaturalEarth110m` — embedded reference data

Bundled GeoJSON for [Natural Earth 110m](https://www.naturalearthdata.com/) cultural and physical datasets. No HTTP fetch, no download, no external dependency.

| Property | Contents |
|---|---|
| `NaturalEarth110m.Coastlines` | World coastline rings (134 features) |
| `NaturalEarth110m.Countries` | World countries with `Properties["NAME"]`, `["ISO_A2"]`, etc. (177 features) |

### Convenience extensions

```csharp
.WithProjection(IGeoProjection)            // Sets axes coordinate transform
.Coastlines(projection, color, lineWidth)  // Adds Natural Earth 110m coastlines
.Borders(projection, color, lineWidth)     // Adds Natural Earth 110m country borders
.Ocean(projection, color)                  // Fills entire map background
.Land(projection, color)                   // Fills land masses
```

Each is built on `GeoPolygonSeries` — the lowest-level primitive — so they mix freely with hand-rolled `GeoPolygonSeries` for choropleth or custom-shape rendering in the same axes.
