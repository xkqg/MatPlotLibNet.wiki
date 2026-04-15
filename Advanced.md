# Advanced

---

## Date Axes

![Date axis with auto ticks](images/date_axis.png)

Plot time-series data with automatic tick placement. The `DateTime[]` overload auto-sets the X axis to `AxisScale.Date`.

```csharp
DateTime[] dates = Enumerable.Range(0, 365)
    .Select(i => new DateTime(2025, 1, 1).AddDays(i))
    .ToArray();
double[] values = dates.Select((_, i) => Math.Sin(i / 30.0)).ToArray();

Plt.Create()
    .Plot(dates, values)
    .WithXLabel("Date")
    .Save("dates.svg");   // ticks: "Jan 2025", "Feb 2025", …
```

Sub-day data:

```csharp
DateTime[] hours = Enumerable.Range(0, 48)
    .Select(i => DateTime.Today.AddHours(i))
    .ToArray();

Plt.Create().Plot(hours, measurements).Save("hourly.svg");
// ticks: "00:00", "06:00", "12:00", …
```

`AutoDateLocator` selects tick intervals across: Years → Months → Weeks → Days → Hours → Minutes → Seconds. Manual override:

```csharp
ax.SetXTickLocator(new AutoDateLocator())
  .SetXTickFormatter(new AutoDateFormatter());
```

---

## Math Text Labels

![Math text labels with Greek letters and super/subscript](images/math_text.png)

Use mini-LaTeX syntax in any title, axis label, annotation, or legend entry. Wrap math in `$...$`.

```csharp
Plt.Create()
    .WithTitle("$\alpha$ vs $\beta$ correlation")
    .AddSubPlot(1, 1, 1, ax =>
    {
        ax.WithTitle("R$^{2}$ = 0.97");
        ax.SetYLabel("$\sigma$ (Pa)");
        ax.SetXLabel("Time $\Delta t$ (ms)");
        ax.Plot(x, y);
    })
    .Save("math.svg");
```

**Quick reference:**

| Syntax | Renders as |
|---|---|
| `$\alpha$` | α |
| `$\sigma^{2}$` | σ² |
| `$x_{i}$` | xᵢ |
| `$\pm$` | ± |
| `$\infty$` | ∞ |
| `$\leq$` | ≤ |
| `$\degree$C` | °C |

Text outside `$...$` renders as-is. SVG backends emit `<tspan baseline-shift="super/sub">`. Non-SVG backends (Skia, MAUI) use plain-text Unicode substitution as fallback.

---

## Constrained Layout

Automatically compute margins from actual text extents instead of hardcoded defaults.

```csharp
// TightLayout() and ConstrainedLayout() are equivalent
Plt.Create()
    .TightLayout()
    .AddSubPlot(2, 2, 1, ax => { ax.SetYLabel("Population (millions)"); ax.Plot(x, y1); })
    .AddSubPlot(2, 2, 2, ax => { ax.SetYLabel("GDP ($\times 10^{9}$)");  ax.Plot(x, y2); })
    .Save("constrained.svg");
```

The engine measures Y-tick label widths, axis label sizes, and subplot title heights, then computes exact `SubPlotSpacing` margins clamped to sensible ranges. When neither flag is set, fixed defaults (`MarginLeft=60`, `MarginBottom=50`, …) are used.

---

## Layouts

![GridSpec layout](images/gridspec_layout.png)

### GridSpec — Unequal Subplot Sizes

```csharp
Plt.Create()
    .WithGridSpec(2, 2, heightRatios: [2.0, 1.0], widthRatios: [3.0, 1.0])
    .AddSubPlot(GridPosition.Single(0, 0), ax => ax.Plot(x, y).WithTitle("Main"))
    .AddSubPlot(GridPosition.Single(0, 1), ax => ax.Scatter(x, y))
    .AddSubPlot(GridPosition.Span(1, 2, 0, 2), ax => ax.Bar(cats, vals))
    .Save("gridspec.svg");
```

### Shared Axes

```csharp
.AddSubPlot(2, 1, 1, ax => ax.ShareX("group1").Plot(x, y1))
.AddSubPlot(2, 1, 2, ax => ax.ShareX("group1").Plot(x, y2))
```

### Inset Axes

```csharp
ax.Plot(x, y)
  .AddInset(0.6, 0.6, 0.35, 0.35, inset => inset
      .Plot(xZoom, yZoom).WithTitle("Detail"));
```

### Custom Spacing

```csharp
Plt.Create()
    .WithSubPlotSpacing(s => s with { MarginLeft = 80, HorizontalGap = 20 })
    .AddSubPlot(1, 2, 1, ax => ax.Plot(x, y))
    .AddSubPlot(1, 2, 2, ax => ax.Bar(["A"], [10]))
    .Save("spacing.svg");
```

---

## Animations (Browser / SignalR)

```csharp
using MatPlotLibNet.Animation;

var animation = new AnimationBuilder(frameCount: 60, frame =>
    Plt.Create()
        .WithTitle($"t = {frame * 0.1:F1}")
        .Plot(x, x.Select(v => Math.Sin(v + frame * 0.1)).ToArray())
        .Build())
{
    Interval = TimeSpan.FromMilliseconds(50),
    Loop = true
};

var handle = await Plt.Create().Plot(x, y).Build().ShowAsync();
await handle.AnimateAsync(animation);

// Stop after 10 seconds
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(10));
await handle.AnimateAsync(animation, cts.Token);
```

---

## GIF Export

Export frames directly to an animated GIF (requires `MatPlotLibNet.Skia`).

```csharp
using MatPlotLibNet.Animation;
using MatPlotLibNet.Skia;

var animation = new AnimationBuilder(60, frame =>
    Plt.Create()
        .WithTitle($"t = {frame * 0.1:F1} s")
        .Plot(x, x.Select(v => Math.Sin(v + frame * 0.2)).ToArray())
        .Build())
{
    Interval = TimeSpan.FromMilliseconds(80),
    Loop = true
};

animation.SaveGif("wave.gif");          // save to file
byte[] gif = animation.ToGif();         // or get bytes (e.g. for Blazor download)
```

The encoder writes GIF89a with a NETSCAPE2.0 loop extension, 252-color uniform quantization (6×7×6 RGB cube), and LZW-compressed per-frame image data. No FFmpeg dependency.

---

## 3-D Charts — Camera, Lighting, and Rotation

MatPlotLibNet renders 3-D charts as SVG using a perspective camera with depth-sorted polygons.

### Cross-series depth composition

Every 3-D axes runs a single **shared depth queue** (`DepthQueue3D`) across all 3-D series on that axes. Each series — `Bar3D`, `PlanarBar3D`, `Surface3D`, and the others — pushes its drawable primitives into the queue as closures with a centroid depth. After all series have rendered, the axes renderer sorts the queue back-to-front in one pass and invokes the closures in depth order.

**Why this matters:** matplotlib's `ax.bar3d(...)` has a well-known limitation — adding rows in the wrong order (front-to-back instead of back-to-front) visibly breaks compositing because each call sorts only its own faces and draws immediately. MatPlotLibNet lifts that restriction: you can call `ax.Bar3D(...)` or `ax.PlanarBar3D(...)` any number of times in any order and the shared depth queue interleaves the faces from every series correctly before painting. Insertion order doesn't affect the output.

```csharp
// These two samples produce the SAME output regardless of loop order —
// the shared depth queue handles cross-series sort.
Plt.Create()
    .AddSubPlot(1, 1, 1, ax =>
    {
        ax.PlanarBar3D(xs, ysRow0, zs0, s => s.Color = Colors.Red);     // front
        ax.PlanarBar3D(xs, ysRow1, zs1, s => s.Color = Colors.Green);
        ax.PlanarBar3D(xs, ysRow4, zs4, s => s.Color = Colors.Gold);    // back
    })
    .Save("planar_bars.svg");
```

### Matplotlib face shading

3-D series with `WithLighting(...)` use matplotlib's **exact** `_shade_colors` formula: `k = 0.65 + 0.35 · dot(n̂, l̂)`, mapping the raw signed dot product from `[−1, 1]` to `[0.3, 1.0]`. No Lambertian `max(0, dot)` clamp — back-facing faces darken to 0.3× base brightness instead of going to zero, hue is preserved, and the full shade range matches matplotlib's `art3d._shade_colors` output pixel-for-pixel.

### SVG vs PNG rendering parity

A 3-D axes rendered to SVG is byte-identical in layout to the same axes rendered to PNG:

- **Text measurement** is unified: both `SvgRenderContext` and `SkiaRenderContext` delegate to `ChartServices.FontMetrics` → `SkiaFontMetrics` (bundled DejaVu Sans glyph widths). No more font-fallback drift.
- **Glyph rendering** in SVG: text elements are emitted as `<path>` with real glyph outlines from Skia (matches matplotlib's default `svg.fonttype='path'` behaviour). The SVG renders identically in any viewer regardless of installed fonts.
- **Figure-level spacing** (`TightLayout` / `ConstrainedLayout`) runs once via a shared `ChartRenderer.PrepareSpacing` helper called by both the SVG and PNG transform paths. No state mutation on the figure.


### Camera

```csharp
Plt.Create()
    .AddSubPlot(1, 1, 1, ax =>
    {
        ax.Surface3D(x, y, z);
        ax.WithCamera(elevation: 35, azimuth: -55, distance: 8);
    })
    .Save("surface3d.svg");
```

- `elevation` — camera tilt in degrees (default 30°)
- `azimuth` — camera rotation in degrees (default −60°)
- `distance` — perspective distance ≥ 2.0 (omit for orthographic)

### Lighting

```csharp
ax.WithLighting(ambient: 0.4, diffuse: 0.6, dirX: 1.0, dirY: 0.5, dirZ: -1.0);
```

Uses Lambertian (ambient + diffuse) shading. Face normals are computed per-quad; shaded color replaces the series fill color per face.

### Interactive SVG Rotation

```csharp
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax.Surface3D(x, y, z))
    .With3DRotation()
    .Save("interactive.svg");
```

Embeds a small inline JS block (`Svg3DRotationScript`). Mouse drag re-computes elevation + azimuth and re-sorts polygons by depth. Keyboard: arrow keys (±5°), Home resets to initial view. No framework dependency — works in any browser or HTML email viewer that allows SVG scripts.

---

## Geo / Map Projections

See also [[GeoProjections]] for the full API reference.

```csharp
using MatPlotLibNet.Geo;

var geoDoc = GeoJsonReader.FromFile("world.geojson");

// Map with Mercator projection
Plt.Create()
    .AddSubPlot(1, 1, 1, ax =>
    {
        ax.Map(geoDoc, m => m.Projection = MapProjections.Mercator());
        ax.SetXLabel("Longitude").SetYLabel("Latitude");
    })
    .Save("world.svg");

// Choropleth — data value per feature via colormap
double[] values = /* one per feature */;
Plt.Create()
    .AddSubPlot(1, 1, 1, ax =>
    {
        ax.Choropleth(geoDoc, values)
          .WithColorMap("YlOrRd")
          .WithColorBar(cb => cb with { Label = "Value" });
    })
    .Save("choropleth.svg");
```

`GeoJsonReader.FromFile()` / `FromJson()` reads any valid GeoJSON `FeatureCollection`. `GeoJsonWriter.ToJson()` writes back. Both `MapSeries` and `ChoroplethSeries` support all geometry types (`Polygon`, `MultiPolygon`, `LineString`, `MultiLineString`, `GeometryCollection`).

---

## Real-Time Charts

### ASP.NET Core + SignalR

**Server:**
```csharp
builder.Services.AddMatPlotLibNetSignalR();

// Push update anywhere in your app
await publisher.PublishSvgAsync("sensor-1", figure);
```

**Blazor client:**
```razor
<MplLiveChart ChartId="sensor-1" HubUrl="/charts-hub" />
```

**React client:**
```tsx
<MplLiveChart chartId="sensor-1" hubUrl="/charts-hub" />
```

### Interactive Popup (no server)

```csharp
using MatPlotLibNet.Interactive;

var handle = await Plt.Create().Plot(x, y).Build().ShowAsync();
// Recalculate and push update
await handle.UpdateAsync();
```
