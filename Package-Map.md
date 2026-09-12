# Package Map

All packages target **.NET 10** unless noted. The two core packages (`MatPlotLibNet` and `MatPlotLibNet.Skia`) also support **.NET 8**.

---

## MatPlotLibNet _(core)_

```bash
dotnet add package MatPlotLibNet
```

Everything else depends on this package.

- Models: `Figure`, `Axes`, all 83 series types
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

## MatPlotLibNet.Mcp

```bash
dnx MatPlotLibNet.Mcp
```

A [Model Context Protocol](https://modelcontextprotocol.io) server: a .NET tool an MCP host starts over stdio, so
an AI agent can render charts from a JSON spec. Five tools — `render_chart`, `save_chart`, `chart_data_table`
(the numbers behind the picture, as markdown), `list_chart_types`, `describe_chart_schema`. Targets **.NET 10**
only (a tool is resolved through the .NET 10 SDK). See [[MCP Server]].

---

## MatPlotLibNet.DataFrame

```bash
dotnet add package MatPlotLibNet.DataFrame
```

Extension methods resolving `Microsoft.Data.Analysis.DataFrame` column names into the charting, indicator, and regression APIs.

**Charting** (`DataFrameFigureExtensions`):

```csharp
df.Line("date", "close", hue: "ticker")
df.Scatter("age", "income", hue: "segment")
df.Hist("returns", bins: 40, hue: "sector")
```

**Financial indicators** (`DataFrameIndicatorExtensions`) — resolves named columns to `double[]` and delegates to core indicator types:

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

Unresolved column names throw `ArgumentException` naming the column.

Full API reference: [DataFrame package README](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.DataFrame/README.md).

---

## MatPlotLibNet.Skia

```bash
dotnet add package MatPlotLibNet.Skia
```

Raster and vector export via **SkiaSharp**.

- `PngTransform` — renders `Figure` to PNG bytes
- `PdfTransform` — renders `Figure` to PDF bytes
- `GifEncoder` — encodes `AnimationBuilder` frames to animated GIF (LZW, NETSCAPE2.0 loop)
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

- `MplChartControl : Control` — `Figure` and `IsInteractive` styled properties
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

Full examples: [Avalonia package README](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Avalonia/README.md).

---

## MatPlotLibNet.Uno

```bash
dotnet add package MatPlotLibNet.Uno
```

Uno Platform (WinUI 3) chart element backed by **SkiaSharp**. Windows, Android, iOS, macCatalyst from one codebase.

- `MplChartElement : SKCanvasElement` — `Figure` and `IsInteractive` dependency properties
- `RenderOverride(SKCanvas, Size)` hands the canvas directly to `SkiaRenderContext`
- `IsInteractive = true` wires the same managed interaction layer as the Avalonia control
- Targets `net10.0-windows10.0.19041.0`, `net10.0-android`, `net10.0-ios`, `net10.0-maccatalyst`
- Requires Uno.WinUI 5.2+ and SkiaSharp.Views.Uno.WinUI

```xml
<local:MplChartElement Figure="{x:Bind MyFigure, Mode=OneWay}" IsInteractive="True" />
```

Full examples: [Uno package README](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Uno/README.md).

---

## MatPlotLibNet.Blazor

```bash
dotnet add package MatPlotLibNet.Blazor
```

Razor component library for Blazor Server and Blazor WebAssembly.

- `<MplChart Figure="fig" />` — static chart component
- `<MplChart Figure="fig" ShowDataTable="true" />` — the same chart with its data table in a `<details>`
  disclosure after it, in every display mode (off by default). See [[Accessibility]]
- `<MplLiveChart ChartId="id" HubUrl="/charts-hub" />` — live SignalR-driven component
- Auto-updates when the publisher pushes a new figure

---

## MatPlotLibNet.AspNetCore

```bash
dotnet add package MatPlotLibNet.AspNetCore
```

Server-side infrastructure for serving, pushing, **and receiving** chart interactions.

- `IChartPublisher` — push SVG/JSON to connected clients (group broadcast)
- **`ICallerPublisher`** (v1.2.2) — per-connection send pattern, used for hover tooltip responses
- `IChartRenderer` — render figures on-demand
- SignalR hub (`/charts-hub`):
  - v1.2.0 mutation events: `OnZoom` / `OnPan` / `OnReset` / `OnLegendToggle`
  - **v1.2.2 notification events**: `OnBrushSelect` (fire-and-forget) / `OnHover` (caller-only response)
- **`FigureRegistry`** (v1.2.0, extended in v1.2.2) — per-chart channel-based pub/sub. `Register(chartId, figure)` installs a background reader task draining interaction events through `FigureInteractionEvent.ApplyTo` and republishing via `IChartPublisher.PublishSvgAsync`.
  - **`Register(chartId, figure, configure)`** (v1.2.2) — overload for attaching brush-select and hover handlers per chart via `ChartSessionOptions`.
- **`ChartSessionOptions`** (v1.2.2) — fluent handler bag: `.OnBrushSelect(evt => ...)` (fire-and-forget), `.OnHover(evt => ValueTask.FromResult<string?>(...))` (tooltip HTML to the originating client only).
- REST endpoint: `GET /charts/{id}.svg`
- Endpoint mappings: `MapChartEndpoint` (JSON), `MapChartSvgEndpoint` (SVG), **`MapChartTableEndpoint`** (the
  figure's data as an HTML table fragment — see [[Accessibility]])
- DI registration — registers `FigureRegistry`, `ICallerPublisher`, and `IChartPublisher` as singletons:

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
        Console.WriteLine($"Selected [{evt.X1}..{evt.X2}] × [{evt.Y1}..{evt.Y2}]");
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

For scripts, notebooks, and local tools.

---

## MatPlotLibNet.GraphQL

```bash
dotnet add package MatPlotLibNet.GraphQL
```

Exposes charts via **HotChocolate** GraphQL.

- Query: `{ chartSvg(chartId: "sensor-1") }` — the chart as SVG markup
- Query: `{ chartDataTable(chartId: "sensor-1") }` — the same chart's data as an HTML table (see [[Accessibility]])
- Query: `{ chartJson(chartId: "sensor-1") }` — the figure spec
- Subscription: `subscription { onChartSvgUpdated(chartId: "sensor-1") }`
- DI registration mirrors AspNetCore — works alongside or standalone

---

## MatPlotLibNet.Maui

```bash
dotnet add package MatPlotLibNet.Maui
```

Native MAUI control rendered via `Microsoft.Maui.Graphics`.

- `MplChartView` — drop into any MAUI layout
- Updates by setting the `Figure` bindable property
- No WebView — rendered directly by the graphics canvas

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

Native WPF chart control via SkiaSharp. `MplChartControl : SKElement` with `Figure` and `IsInteractive` dependency properties. All 9 interaction modifiers: pan, zoom, 3D rotation, rectangle zoom, brush select, span select, legend toggle, crosshair, hover. Targets `net8.0-windows`.

---

## MatPlotLibNet.Geo

```bash
dotnet add package MatPlotLibNet.Geo
```

Geographic map projections and rendering. 13 projections (PlateCarree, Mercator, Robinson, Orthographic, LambertConformal, Mollweide, Sinusoidal, AlbersEqualArea, AzimuthalEquidistant, Stereographic, TransverseMercator, NaturalEarth, EqualEarth). Embeds Natural Earth 110m coastlines (134 features), countries (177 features), and lakes. GeoJSON parser, edge handling (dateline, NaN, clipping), `GeoPolygonSeries` for self-rendering projected polygons.

---

## JavaScript Clients

All three packages provide a **TypeScript SignalR client** connecting to `MatPlotLibNet.AspNetCore` and rendering received SVG.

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
