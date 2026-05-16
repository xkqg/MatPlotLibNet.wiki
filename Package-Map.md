# Package Map

All packages target **.NET 10** unless noted. The two core packages (`MatPlotLibNet` and `MatPlotLibNet.Skia`) also support **.NET 8**.

---

## MatPlotLibNet _(core)_

```bash
dotnet add package MatPlotLibNet
```

The foundation. Everything else depends on this.

- Models: `Figure`, `Axes`, all 74 series records
- Fluent builder API: `Plt.Create()`, `FigureBuilder`, `AxesBuilder`
- Built-in SVG renderer (zero native dependencies)
- JSON serialization / deserialization (round-trip)
- Coordinate transforms, tick locators, tick formatters
- Themes, colormaps, rcParams, PropCycler
- Math text parser (`$\alpha$`, superscripts, subscripts)
- Constrained layout engine / tight layout
- Animation frame model (`AnimationBuilder`)
- Date axis: `AutoDateLocator`, `AutoDateFormatter`

---

## MatPlotLibNet.DataFrame

```bash
dotnet add package MatPlotLibNet.DataFrame
```

Extension methods that bring `Microsoft.Data.Analysis.DataFrame` column names directly into the charting, indicator, and regression APIs. No new logic â€” pure plumbing on top of the core library.

**Charting** (`DataFrameFigureExtensions`):

```csharp
df.Line("date", "close", hue: "ticker")
df.Scatter("age", "income", hue: "segment")
df.Hist("returns", bins: 40, hue: "sector")
```

**Financial indicators** (`DataFrameIndicatorExtensions`) â€” resolves named columns to `double[]` and delegates to core indicator types:

| Group | Methods |
|---|---|
| Price | `Sma`, `Ema`, `Rsi`, `BollingerBands`, `Obv`, `Macd`, `DrawDown` |
| Candle | `Adx`, `AdxFull`, `Atr`, `Cci`, `WilliamsR`, `Stochastic`, `ParabolicSar`, `KeltnerChannels`, `Vwap` |

**Polynomial regression** (`DataFrameNumericsExtensions`):

```csharp
double[]       coeffs = df.PolyFit("x", "y", degree: 1);
double[]       fitY   = df.PolyEval("x", coeffs);
ConfidenceBand band   = df.ConfidenceBand("x", "y", coeffs, evalX: xVals);
```

Column name resolution throws `ArgumentException` (with the column name) when a column is not found.

See the [DataFrame package README](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.DataFrame/README.md) for the full API reference and code examples.

---

## MatPlotLibNet.Skia

```bash
dotnet add package MatPlotLibNet.Skia
```

Adds raster and vector export via **SkiaSharp**.

- `PngTransform` â€” renders `Figure` to PNG bytes
- `PdfTransform` â€” renders `Figure` to PDF bytes
- `GifEncoder` â€” encodes `AnimationBuilder` frames to animated GIF (LZW, NETSCAPE2.0 loop)
- Register at startup:

```csharp
FigureExtensions.RegisterTransform(".png", new PngTransform());
FigureExtensions.RegisterTransform(".pdf", new PdfTransform());
```

---

## MatPlotLibNet.Avalonia

```bash
dotnet add package MatPlotLibNet.Avalonia
```

Native Avalonia 12 chart control backed by **SkiaSharp**.

- `MplChartControl : Control` â€” `Figure` and `IsInteractive` styled properties
- Renders via `SkiaRenderContext` through Avalonia's `ISkiaSharpApiLeaseFeature`
- `IsInteractive = true` wires the managed interaction layer (pan / zoom / reset / brush-select)
- `InvalidateVisual()` fired automatically after each mutation event
- Targets .NET 10 + .NET 8; Avalonia 12 with Skia backend (the default on all platforms)

```xml
<local:MplChartControl Figure="{Binding MyFigure}" IsInteractive="True" />
```

| Gesture | Action |
|---|---|
| Left-drag | Pan |
| Scroll wheel | Zoom (cursor-centred) |
| Double-click | Reset |
| Home / Escape | Reset |
| Shift + left-drag | Brush-select |

See the [Avalonia package README](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Avalonia/README.md) for full examples.

---

## MatPlotLibNet.Uno

```bash
dotnet add package MatPlotLibNet.Uno
```

Uno Platform (WinUI 3) chart element backed by **SkiaSharp**. Runs on Windows, Android, iOS, and macCatalyst from one codebase.

- `MplChartElement : SKCanvasElement` â€” `Figure` and `IsInteractive` dependency properties
- `RenderOverride(SKCanvas, Size)` hands the canvas directly to `SkiaRenderContext`
- `IsInteractive = true` wires the same managed interaction layer as the Avalonia control
- Targets `net10.0-windows10.0.19041.0`, `net10.0-android`, `net10.0-ios`, `net10.0-maccatalyst`
- Requires Uno.WinUI 5.2+ and SkiaSharp.Views.Uno.WinUI

```xml
<local:MplChartElement Figure="{x:Bind MyFigure, Mode=OneWay}" IsInteractive="True" />
```

See the [Uno package README](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Uno/README.md) for full examples.

---

## MatPlotLibNet.Blazor

```bash
dotnet add package MatPlotLibNet.Blazor
```

Razor component library for Blazor Server and Blazor WebAssembly.

- `<MplChart Figure="fig" />` â€” static chart component
- `<MplLiveChart ChartId="id" HubUrl="/charts-hub" />` â€” live SignalR-driven component
- Auto-updates when the publisher pushes a new figure

---

## MatPlotLibNet.AspNetCore

```bash
dotnet add package MatPlotLibNet.AspNetCore
```

Server-side infrastructure for serving, pushing, **and receiving** chart interactions.

- `IChartPublisher` â€” push SVG/JSON to connected clients (group broadcast)
- **`ICallerPublisher`** (v1.2.2) â€” per-connection send pattern, used for hover tooltip responses
- `IChartRenderer` â€” render figures on-demand
- SignalR hub (`/charts-hub`):
  - v1.2.0 mutation events: `OnZoom` / `OnPan` / `OnReset` / `OnLegendToggle`
  - **v1.2.2 notification events**: `OnBrushSelect` (fire-and-forget) / `OnHover` (caller-only response)
- **`FigureRegistry`** (v1.2.0, extended in v1.2.2) â€” per-chart channel-based pub/sub pipeline. `Register(chartId, figure)` installs a background reader task that drains interaction events through `FigureInteractionEvent.ApplyTo` and re-publishes via `IChartPublisher.PublishSvgAsync`. Single-reader semantics = structurally serial mutation, no locks, no semaphores, natural burst coalescing.
  - **`Register(chartId, figure, configure)`** (v1.2.2) â€” new overload for attaching brush-select and hover handlers per chart via `ChartSessionOptions`.
- **`ChartSessionOptions`** (v1.2.2) â€” fluent handler bag: `.OnBrushSelect(evt => ...)` (fire-and-forget selection observation), `.OnHover(evt => ValueTask.FromResult<string?>(...))` (request-response tooltip HTML delivered to the originating client only).
- REST endpoint: `GET /charts/{id}.svg`
- DI registration â€” registers `FigureRegistry`, `ICallerPublisher`, and `IChartPublisher` as singletons:

```csharp
builder.Services.AddMatPlotLibNetSignalR();
```

**Bidirectional interaction quick start (v1.2.2):**

```csharp
var figure = Plt.Create()
    .Plot(xs, ys)
    .WithServerInteraction("live-1", i => i.All())  // all six events: Zoom, Pan, Reset, LegendToggle, BrushSelect, Hover
    .Build();

var registry = app.Services.GetRequiredService<FigureRegistry>();
registry.Register("live-1", figure, opts => opts
    .OnBrushSelect(evt => {
        Console.WriteLine($"Selected [{evt.X1}..{evt.X2}] Ã— [{evt.Y1}..{evt.Y2}]");
        return default;
    })
    .OnHover(async evt => $"<b>{await LookupValueAtAsync(evt.X, evt.Y):F2}</b>"));
```

Full docs in [[Bidirectional SignalR]].

---

## MatPlotLibNet.Interactive

```bash
dotnet add package MatPlotLibNet.Interactive
```

Opens the default browser with a self-hosted mini server. No external infrastructure needed.

```csharp
var handle = await figure.ShowAsync();
await handle.UpdateAsync();   // push a new figure version
```

Ideal for scripts, notebooks, and local tools.

---

## MatPlotLibNet.GraphQL

```bash
dotnet add package MatPlotLibNet.GraphQL
```

Exposes charts via **HotChocolate** GraphQL.

- Query: `chart(id: "sensor-1") { svg }` 
- Subscription: `onChartUpdated(id: "sensor-1") { svg }`
- DI registration mirrors AspNetCore â€” works alongside or standalone

---

## MatPlotLibNet.Maui

```bash
dotnet add package MatPlotLibNet.Maui
```

Native MAUI control rendered via `Microsoft.Maui.Graphics`.

- `MplChartView` â€” drop into any MAUI layout
- Updates by setting the `Figure` bindable property
- No WebView â€” rendered directly by the graphics canvas

---

## MatPlotLibNet.Notebooks

```csharp
#r "nuget: MatPlotLibNet.Notebooks"
```

Inline SVG rendering for **Polyglot Notebooks** (VS Code) and **Jupyter**.

```csharp
Plt.Create().Plot(x, y).Display();   // renders inline in the notebook cell
```

---

## MatPlotLibNet.Wpf

```bash
dotnet add package MatPlotLibNet.Wpf
```

Native WPF chart control via SkiaSharp. `MplChartControl : SKElement` with `Figure` and `IsInteractive` dependency properties. All 9 interaction modifiers work: pan, zoom, 3D rotation, rectangle zoom, brush select, span select, legend toggle, crosshair, hover. Targets `net8.0-windows`.

---

## MatPlotLibNet.Geo

```bash
dotnet add package MatPlotLibNet.Geo
```

Geographic map projections and rendering. 13 projections (PlateCarree, Mercator, Robinson, Orthographic, LambertConformal, Mollweide, Sinusoidal, AlbersEqualArea, AzimuthalEquidistant, Stereographic, TransverseMercator, NaturalEarth, EqualEarth). Embeds Natural Earth 110m coastlines (134 features), countries (177 features), and lakes. GeoJSON parser, edge handling (dateline, NaN, clipping), `GeoPolygonSeries` for self-rendering projected polygons.

---

## JavaScript Clients

All three packages provide a **TypeScript SignalR client** that connects to `MatPlotLibNet.AspNetCore` and renders received SVG.

| Package | Install | Framework |
|---|---|---|
| `@matplotlibnet/angular` | `npm install @matplotlibnet/angular` | Angular 17+ |
| `@matplotlibnet/react` | `npm install @matplotlibnet/react` | React 18+ |
| `@matplotlibnet/vue` | `npm install @matplotlibnet/vue` | Vue 3 |

```tsx
// React example
<MplLiveChart chartId="sensor-1" hubUrl="/charts-hub" />

// Angular example
<mpl-live-chart chartId="sensor-1" hubUrl="/charts-hub"></mpl-live-chart>

// Vue example
<MplLiveChart chart-id="sensor-1" hub-url="/charts-hub" />
```
