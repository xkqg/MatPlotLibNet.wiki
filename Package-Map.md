# Package Map

All packages target **.NET 10** (`net10.0`) and run in a .NET 10 or a .NET 11 project; a project on .NET 8 stays on 1.31.1, the last release that builds for .NET 8.

---

## MatPlotLibNet _(core)_

```bash
dotnet add package MatPlotLibNet
```

Everything else depends on this package.

- Models: `Figure`, `Axes`, all 91 series types
- Fluent builder API: `Plt.Create()`, `FigureBuilder`, `AxesBuilder`
- Built-in SVG renderer (zero native dependencies)
- JSON serialization / deserialization (round-trip)
- Coordinate transforms, tick locators, tick formatters
- Themes, colormaps, rcParams, PropCycler
- Math text parser (`$\alpha$`, superscripts, subscripts)
- Constrained layout engine / tight layout
- Animation frame model (`AnimationBuilder`)
- Date axis: `AutoDateLocator`, `AutoDateFormatter`
- A Roslyn analyzer, inside the package: `MPL0028` warns at two arrays that pair and differ in length, `MPL0021` and `MPL0022` at a `Save` to a format the program cannot write (the ids and their words are on the cookbook's Diagnostics page)

---

## MatPlotLibNet.Mcp

```bash
dnx MatPlotLibNet.Mcp
```

A [Model Context Protocol](https://modelcontextprotocol.io) server. It is a .NET tool that an MCP host starts over
stdio, so an AI agent can render charts from a JSON spec. It has five tools: `render_chart`, `save_chart`,
`chart_data_table` (returns the chart's data as markdown), `list_chart_types`, and `describe_chart_schema`. It
targets **.NET 10** only, because a .NET tool is resolved through the .NET 10 SDK. See [[MCP Server]].

---

## MatPlotLibNet.DataFrame

```bash
dotnet add package MatPlotLibNet.DataFrame
```

Extension methods that resolve `Microsoft.Data.Analysis.DataFrame` column names and pass the columns to the charting, indicator, and regression APIs.

**Charting** (`DataFrameFigureExtensions`):

```csharp
using MatPlotLibNet;
using Microsoft.Data.Analysis;

var day = DateTime.Today;
var df = new DataFrame(
    new PrimitiveDataFrameColumn<DateTime>("date", [day, day.AddDays(1), day, day.AddDays(1)]),
    new DoubleDataFrameColumn("close",    [101.2, 102.8, 54.1, 53.6]),
    new StringDataFrameColumn("ticker",   ["AAA", "AAA", "BBB", "BBB"]),
    new DoubleDataFrameColumn("age",      [34, 51, 27, 45]),
    new DoubleDataFrameColumn("income",   [52_000, 78_000, 39_000, 66_000]),
    new StringDataFrameColumn("segment",  ["retail", "private", "retail", "private"]),
    new DoubleDataFrameColumn("returns",  [0.012, -0.004, 0.021, -0.013]),
    new StringDataFrameColumn("sector",   ["tech", "tech", "energy", "energy"]));

df.Line("date", "close", hue: "ticker").Save("line.svg");
df.Scatter("age", "income", hue: "segment").Save("scatter.svg");
df.Hist("returns", bins: 40, hue: "sector").Save("hist.svg");
```

**Financial indicators** (`DataFrameIndicatorExtensions`) — an indicator is made from its own class over the data frame's columns: `DataFrameColumnExtensions.Values` reads one column, and one call of `DataFrameIndicatorExtensions` reads each shape of bars an indicator takes. `new Sma(df.Values("close"), 20).Compute()` is a moving average, `new Atr(df.Hlc("high", "low", "close")).Compute()` an average true range.

| Call | Reads | For indicators such as |
|---|---|---|
| `Hlc` | highs, lows, closes | ADX, ATR, CCI, Williams %R, stochastic, Keltner channels |
| `Hlcv` | highs, lows, closes, volumes | VWAP, Klinger volume oscillator |
| `Ohlc` | opens, highs, lows, closes | Garman-Klass, Yang-Zhang |
| `Cv` | closes, volumes | force index, Amihud |
| `Hl` | highs, lows | Aroon oscillator, Corwin-Schultz |
| `Hlv` | highs, lows, volumes | ease of movement |

**Polynomial regression** (`DataFrameNumericsExtensions`):

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Numerics;
using Microsoft.Data.Analysis;

var df = new DataFrame(
    new DoubleDataFrameColumn("x", [1, 2, 3, 4, 5]),
    new DoubleDataFrameColumn("y", [2.1, 3.9, 6.2, 7.8, 10.1]));
double[] xVals = [0, 2.5, 5, 7.5];

double[]       coeffs = df.PolyFit("x", "y", degree: 1);
double[]       fitY   = df.PolyEval("x", coeffs);
ConfidenceBand band   = df.ConfidenceBand("x", "y", coeffs, evalX: xVals);
```

If a column name cannot be resolved, the method throws `ArgumentException` naming the column.

Full API reference: [DataFrame package README](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.DataFrame/README.md).

---

## MatPlotLibNet.Skia

```bash
dotnet add package MatPlotLibNet.Skia
```

Raster and vector export via **SkiaSharp**.

- `PngTransform` — renders `Figure` to PNG bytes
- `PdfTransform` — renders `Figure` to PDF bytes
- `GifTransform` — encodes `AnimationBuilder` frames to animated GIF (LZW, NETSCAPE2.0 loop)
- `AnimationBuilder.SaveGif` / `ToGif` and `SaveFrames` — an animation as a GIF, or as one PNG per frame
- A PNG is drawn at the figure's dpi (`WithDpi`, or `SaveOptions.Dpi` for one save): a figure is laid out in pixels at 96 dpi and the PNG has dpi / 96 pixels for each, so 500 × 350 at 192 dpi is 1000 × 700. Each GIF frame follows its own figure's dpi. A PDF page is vector and takes no dpi.
- `SaveOptions.Title` and `Author` go into the PNG's text chunks and the PDF's document information.
- `.png` and `.pdf` are registered for `figure.Save(...)` when the package's assembly loads, and `Save` loads it by its name when the program references it, so no setup call comes first. Registering by hand is never needed; it replaces what the package registered for that extension:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Transforms;

FigureExtensions.RegisterTransform(".png", new PngTransform());
FigureExtensions.RegisterTransform(".pdf", new PdfTransform());
```

---

## MatPlotLibNet.Avalonia

```bash
dotnet add package MatPlotLibNet.Avalonia
```

Native Avalonia 12 chart control backed by **SkiaSharp**.

- `MplChartControl` and `MplStreamingChartControl`, both `MplChartSurface : Control` — `Figure` (or `StreamingFigure`) and `IsInteractive` styled properties
- Renders via `SkiaRenderContext` through Avalonia's `ISkiaSharpApiLeaseFeature`
- `IsInteractive = true` turns on the managed interaction layer (pan / zoom / reset / brush-select)
- `ControllerFactory` changes which gestures the control has, or puts a controller of your own in
- The control calls `InvalidateVisual()` automatically after each mutation event
- Targets .NET 10; uses Avalonia 12 with the Skia backend (the default on all platforms)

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

Uno Platform (WinUI 3) chart element backed by **SkiaSharp**. It runs on Windows, Android, iOS, and macCatalyst from one codebase.

- `MplChartElement` and `MplStreamingChartElement`, both `MplChartSurface : SKCanvasElement` — `Figure` (or `StreamingFigure`) and `IsInteractive` dependency properties
- `RenderOverride(SKCanvas, Size)` hands the canvas directly to `SkiaRenderContext`
- `IsInteractive = true` turns on the same managed interaction layer as the Avalonia control
- `ControllerFactory` changes which gestures the element has, or puts a controller of your own in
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
- `<MplChart Figure="fig" ShowDataTable="true" />` — the same chart, followed by its data table in a `<details>`
  disclosure. This works in every display mode and is off by default. See [[Accessibility]]
- `<MplLiveChart ChartId="id" HubUrl="/charts-hub" />` — live SignalR-driven component
- Auto-updates when the publisher pushes a new figure

---

## MatPlotLibNet.AspNetCore

```bash
dotnet add package MatPlotLibNet.AspNetCore
```

Server-side infrastructure for serving charts, pushing them to clients, **and receiving** chart interactions.

- `IChartPublisher` — push SVG/JSON to connected clients (group broadcast)
- **`ICallerPublisher`** (v1.2.2) — sends to one connection only; used for hover tooltip responses
- `IChartRenderer` — render figures on-demand
- SignalR hub (`/charts-hub`):
  - v1.2.0 mutation events: `OnZoom` / `OnPan` / `OnReset` / `OnLegendToggle`
  - **v1.2.2 notification events**: `OnBrushSelect` (fire-and-forget) / `OnHover` (caller-only response)
- **`FigureRegistry`** (v1.2.0, extended in v1.2.2) — per-chart pub/sub built on channels. `Register(chartId, figure)` starts a background reader task. The task drains interaction events, applies each one to the figure through `FigureInteractionEvent.ApplyTo`, and republishes the figure via `IChartPublisher.PublishSvgAsync`.
  - **`Register(chartId, figure, configure)`** (v1.2.2) — an overload that attaches brush-select and hover handlers per chart via `ChartSessionOptions`.
- **`ChartSessionOptions`** (v1.2.2) — a fluent set of handlers. `.OnBrushSelect(evt => ...)` is fire-and-forget. `.OnHover(evt => ValueTask.FromResult<string?>(...))` returns tooltip HTML to the originating client only.
- REST endpoint: `GET /charts/{id}.svg`
- Endpoint mappings: `MapChartEndpoint` (JSON), `MapChartSvgEndpoint` (SVG), **`MapChartTableEndpoint`** (the
  figure's data as an HTML table fragment — see [[Accessibility]])
- DI registration — registers `FigureRegistry`, `ICallerPublisher`, and `IChartPublisher` as singletons:

<!-- example: aspnet -->
```csharp
using MatPlotLibNet.AspNetCore;
using Microsoft.AspNetCore.Builder;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddMatPlotLibNetSignalR();
```

**Bidirectional interaction quick start (v1.2.2):**

<!-- continues: aspnet -->
```csharp
using MatPlotLibNet;
using Microsoft.Extensions.DependencyInjection;

double[] xs = [1, 2, 3, 4, 5];
double[] ys = [2.0, 3.5, 3.1, 4.8, 4.2];

var app = builder.Build();
app.MapChartHub();

var figure = Plt.Create()
    .Plot(xs, ys)
    .WithServerInteraction("live-1", i => i.All())  // all seven events: Zoom, Pan, Reset, LegendToggle, BrushSelect, Hover, DataCursor
    .Build();

var registry = app.Services.GetRequiredService<FigureRegistry>();
registry.Register("live-1", figure, opts => opts
    .OnBrushSelect(evt => {
        Console.WriteLine($"Selected [{evt.X1}..{evt.X2}] × [{evt.Y1}..{evt.Y2}]");
        return default;
    })
    .OnHover(async evt => $"<b>{await LookupValueAtAsync(evt.X, evt.Y):F2}</b>"));

app.Run();

// Your own lookup: the value the tooltip shows at a data position
static Task<double> LookupValueAtAsync(double x, double y) => Task.FromResult(x * y);
```

Full docs in [[Bidirectional SignalR]].

---

## MatPlotLibNet.Interactive

```bash
dotnet add package MatPlotLibNet.Interactive
```

Opens the default browser with a self-hosted mini server. No external infrastructure needed.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Interactive;

var figure = Plt.Create().WithTitle("Live").Plot([1.0, 2.0, 3.0], [2.0, 4.0, 3.0]).Build();
var handle = await figure.ShowAsync();

figure.Title = "Live, updated";
await handle.UpdateAsync();   // push the figure's new state
```

Use it for scripts, notebooks, and local tools.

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
- DI registration mirrors the AspNetCore package; it works alongside that package or standalone, in either order: the `IChartPublisher` the container holds sends every publish to the GraphQL subscribers of its chart, and to the SignalR viewers too when `AddMatPlotLibNetSignalR` is added

---

## MatPlotLibNet.Maui

```bash
dotnet add package MatPlotLibNet.Maui
```

Native MAUI control rendered via `Microsoft.Maui.Graphics`.

- `MplChartView` — drop into any MAUI layout
- Set the `Figure` bindable property to update the chart
- No WebView; the graphics canvas renders the chart directly
- `IsInteractive` turns a finger on: a drag pans, zooms into a rectangle, selects or rotates as `DragAction` says, a pinch zooms, a tap clicks and a double tap is Home. It is off by default, so a chart on a scrolling page does not take the drag meant to scroll it
- The canvas draws hatches, gradients and the arcs of a pie and a donut, as the SVG and the PNG do
- `ChartEventHandler` takes an `IChartEventHandler` that is told of every gesture
- `ControllerFactory` changes which gestures the view has, or puts a controller of your own in

---

## MatPlotLibNet.Verso

Install from Verso's **Extensions** panel — search for `MatPlotLibNet.Verso`.

Charts inside a [Verso](https://www.versonotebooks.com/) notebook cell, the open-source notebook built to replace
Polyglot. A cell that ends on a figure — or on the builder that makes one — draws the chart inline as SVG:

<!-- a C# cell of a notebook -->
```csharp
#r "nuget: MatPlotLibNet"

using MatPlotLibNet;

Plt.Create().WithTitle("Revenue").Plot([1, 2, 3, 4], [12, 18, 15, 22])
```

The package references `Verso.Abstractions` and nothing else: a notebook loads an extension in its own load
context, so a charting assembly shipped alongside would be loaded twice and the extension's `Figure` would be a
different type from the cell's. It matches a chart by name and renders it through the assembly the value itself
came from. See [[Verso]].

---

## MatPlotLibNet.Notebooks

<!-- a C# cell of a notebook -->
```csharp
#r "nuget: MatPlotLibNet.Notebooks"
```

Inline SVG rendering for **Polyglot Notebooks** (VS Code) and **Jupyter**.

> **⚠** Microsoft has ended Polyglot Notebooks and .NET Interactive, which this package builds on. Existing
> notebooks keep working, but the package is frozen at the version it reached and nothing builds or publishes it
> any more. For new notebook work see [[Verso]], and the [[Notebooks]] page for the comparison.

<!-- a C# cell of a notebook -->
```csharp
using MatPlotLibNet;

double[] x = [1, 2, 3, 4, 5];
double[] y = [2, 4, 3, 5, 1];

Plt.Create().Plot(x, y).Build().Display();   // renders inline in the notebook cell
```

---

## MatPlotLibNet.Wpf

```bash
dotnet add package MatPlotLibNet.Wpf
```

Native WPF chart control via SkiaSharp. `MplChartControl` and `MplStreamingChartControl` derive from `MplChartSurface : SKElement` and expose `Figure` (or `StreamingFigure`) and `IsInteractive` dependency properties, and a `ControllerFactory` that changes which gestures the control has or puts a controller of your own in. It supports all fifteen gestures of the interaction layer (the table on [[Interactive Controls]]): pan, zoom, 3D rotation, rectangle zoom, brush select, span select, legend toggle, reset, data cursor, the trendline, level and Fibonacci drawing tools, removing a selected drawing, crosshair, and hover. Targets `net10.0-windows10.0.19041.0`, because `SkiaSharp.Views.WPF` ships no WPF view for a lower Windows platform version. A project on a bare `net10.0-windows` fails to restore it (NU1202); write `<TargetFramework>net10.0-windows10.0.19041.0</TargetFramework>` in your own project file.

---

## MatPlotLibNet.WinForms

```bash
dotnet add package MatPlotLibNet.WinForms
```

Native Windows Forms chart control via SkiaSharp. `MplChartControl` shows a `Figure` (or the frames of an animation source) and
`MplStreamingChartControl` a `StreamingFigure`; both derive from `SKControl`, so there is no WebView. Set `IsInteractive` to pan, zoom,
turn a 3-D chart and brush-select in the units of the data, `WithServerInteraction(send)` to send the gestures to a server, and use
`WinFormsAnimationTimer` for a tick on the UI thread. Targets `net10.0-windows10.0.19041.0`, so Windows only, like the WPF package.

---

## MatPlotLibNet.Geo

```bash
dotnet add package MatPlotLibNet.Geo
```

Geographic map projections and rendering. It ships 13 projections (PlateCarree, Mercator, Robinson, Orthographic, LambertConformal, Mollweide, Sinusoidal, AlbersEqualArea, AzimuthalEquidistant, Stereographic, TransverseMercator, NaturalEarth, EqualEarth). It embeds Natural Earth 110m coastlines (134 features) and countries (177 features). It also includes a GeoJSON parser and writer, edge handling (dateline, NaN, clipping), and `GeoPolygonSeries`, a series that renders projected polygons itself, holes included, coloured by a value and written to and read from JSON. A map axes has one projection, and the layers `Land`, `Ocean`, `Borders`, `Coastlines`, `Choropleth`, `Points`, `Bubbles`, `HexBins`, `H3Cells`, `H3Bins`, `Flows`, `Cartogram`, `ContiguousCartogram` and `Dorling` read it.

---

## MatPlotLibNet.Templates

```bash
dotnet new install MatPlotLibNet.Templates
```

Project templates for `dotnet new`. Each one writes a small project that restores, builds and draws a chart as it is, with the
MatPlotLibNet packages of the same release. The package holds files and no assembly, so there is nothing to reference.

| Template | What it writes |
|---|---|
| `dotnet new mpl-console` | A console program that saves `chart.svg` and `chart.png`. The project references `MatPlotLibNet.Skia`, which writes the PNG, and the code never names it |
| `dotnet new mpl-wpf` | A WPF window with an interactive `MplChartControl` (Windows only) |
| `dotnet new mpl-blazor` | A Blazor page with an `MplChart` on it, drawn as SVG on the server |
| `dotnet new mpl-blazor-live` | A Blazor page with a live chart: one chart registered when the application starts, the hub mapped with `app.MapChartHub()` and a point appended every tenth of a second |

The cookbook page [Starting a project](https://xkqg.github.io/MatPlotLibNet/cookbook/starting-a-project.html) walks through them.

---

## MatPlotLibNet.Web

```bash
dotnet add package MatPlotLibNet.Web
```

A web app in one package. It holds no code of its own: it depends on `MatPlotLibNet`, `MatPlotLibNet.AspNetCore` and
`MatPlotLibNet.Blazor`, all three at the same version, so a Blazor or ASP.NET Core project names one package instead of three. The
exporter is not among them: `MatPlotLibNet.Skia` draws the library's text as outlines once it is loaded, so a project that wants a PNG
or a PDF adds it itself. The npm packages of the front-end frameworks are separate too.

---

## JavaScript Clients

The React, Vue and Angular packages each give a component that connects to `MatPlotLibNet.AspNetCore` and renders the SVG it receives. They share `@matplotlibnet/client`, the framework-free part (the SignalR hub client, the SVG mount and the parts document), which npm installs with them and which a page without a framework can use on its own.

| Package | Install | Framework |
|---|---|---|
| `@matplotlibnet/angular` | `npm install @matplotlibnet/angular` | Angular 17+ |
| `@matplotlibnet/react` | `npm install @matplotlibnet/react` | React 18+ |
| `@matplotlibnet/vue` | `npm install @matplotlibnet/vue` | Vue 3 |
| `@matplotlibnet/client` | `npm install @matplotlibnet/client` | none (shared by the three above) |

```tsx
// React example
<MplLiveChart chartId="sensor-1" hubUrl="/charts-hub" />

// Angular example
<mpl-live-chart chartId="sensor-1" hubUrl="/charts-hub"></mpl-live-chart>

// Vue example
<MplLiveChart chart-id="sensor-1" hub-url="/charts-hub" />
```
