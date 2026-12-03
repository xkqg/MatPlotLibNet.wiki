# MatPlotLibNet Wiki

**Matplotlib-inspired charting for .NET.** MatPlotLibNet renders charts on the server as SVG, PNG, PDF or
animated GIF. It ships an **MCP server**, so an AI agent can render charts with it. It has 91 series types, thirty-eight charts built from them in one call, 13 map
projections with embedded Natural Earth data, 30 themes, LaTeX-style MathText, O(1) streaming (57 of its 59 technical
indicators have a streaming form), a **control room** (`Plt.OpsDashboard()`: KPI tiles, state timelines, a service-topology panel and one shared trend window), and
native controls for Blazor, WPF, MAUI, Avalonia, Uno and ASP.NET Core. The API is fluent and works with dependency
injection. There is no JavaScript framework, no WebView and no SaaS.

**1.32.0 is the current release.** It makes the library easier to start with. The table below names, for 19 things you may want to make,
the package to install, the first line to write and the page that explains it, and `dotnet new install MatPlotLibNet.Templates` gives four projects that draw a chart
as they are (a console picture, a WPF window, a Blazor page, a live Blazor page). A chart that draws nothing, or is not wired, says why:
every reason has an id from `MPL0001` to `MPL0028`, an indicator short of bars and a series of nothing but NaN are named, and an unmapped
hub says `app.MapChartHub()`. `Save` loads `MatPlotLibNet.Skia` by itself and refuses `.jpg` and every extension no format is written in,
and the compiler warns at two arrays of different lengths and at a save the program cannot write. `Plt.FinanceDashboard(bars)` is a
price chart, its volume and a panel for each indicator on one time axis. A live chart whose viewer stops reading no longer holds up the
others: with two viewers and a frame every 20 ms, the viewer that still read received 200 of 200 frames where it received 7, and every new call is shown in code on the [examples page](Examples#1320).
Every package now targets `net10.0` and no longer `net8.0`, so it runs in a .NET 10 or a .NET 11 project: .NET 8 and .NET 9 are out of support, and a project on .NET 8 stays on 1.31.1, the last release that builds for .NET 8.

**1.31.1** lets several charts share one page, and one chart its viewers, components and threads.
Every figure writes SVG ids of its own, hashed as matplotlib hashes them, so two charts never clip each other or share a title,
and `RcParamKeys.SvgHashSalt` fixes the salt for SVG that is the same on every run. A chart's script wires only its own chart and
its own plot, one module mounts every pushed chart so its scripts run, components share one chart client and one connection,
a server keeps a chart only while someone views it, a native control lets go of what feeds it while off screen, and a style or
a font set on another thread is taken whole. `RcParamKeys.SvgFontType` (matplotlib's `svg.fonttype`) keeps the text of an SVG
as text. Every new call is shown in code on the [examples page](Examples#1311).

**1.31.0** lets you choose what a native chart does with the pointer and the keyboard: a control's `ControllerFactory` takes the
built-in gestures as a list you edit, or a controller of your own ([[Custom Interaction]]). **1.30.0** cleaned up, sped up and made
the library object-oriented again; a live chart redraws only what changed.

Every earlier release is summed up in one row of the table at the top of the [examples page](Examples), each with the code it
added, and in full in the [changelog](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md). Code written against 1.29.0 builds again after a recompile, except for a call to one of the members 1.30.0 removed:
[[Migrating to 1.30.0]] names each of them and what takes its place.

[NuGet](https://www.nuget.org/packages/MatPlotLibNet) ·
[Changelog](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md) ·
[License: MIT](https://github.com/xkqg/MatPlotLibNet/blob/main/LICENSE)

```bash
dotnet add package MatPlotLibNet
```

```csharp
using MatPlotLibNet;

double[] x = [1, 2, 3, 4, 5];
double[] y = [2, 4, 3, 5, 1];

Plt.Create()
   .AddSubPlot(1, 1, 1, ax => ax.Plot(x, y, s => s.Label = "signal"))
   .Save("chart.svg");
```

## Start here

| Page | For |
|---|---|
| [[Getting Started]] | install, first chart, output formats, subplots |
| [[Fluent Cheatsheet]] | one page: `Plt` · `FigureBuilder` · `AxesBuilder` |
| [[Examples]] | what each release added, in code that compiles |
| [[Migrating to 1.32.0]] | which version a .NET 8, 10 or 11 project takes, and what to check |
| [[Migrating to 1.30.0]] | what 1.30.0 removed, and what takes its place |
| [[Chart Types]] | all 91 series with code — including the [control room](Chart-Types#control-room) and the [charts in one call](Chart-Types#charts-in-one-call) |
| [[Package Map]] | which of the 17 NuGet + 4 npm packages you need |
| [[Styling]] · [[MatplotlibThemes]] | themes, colours, fonts, layout |
| [[Advanced]] | animation, geo projections, MathText, DI |
| [[Streaming]] | live data, O(1) ring buffers, indicators |
| [[Bidirectional SignalR]] | push charts to Blazor / Angular / React / Vue |
| [[Interactive Controls]] · [[Keyboard Shortcuts]] | pan, zoom, brush-select, hotkeys |
| [[Notebooks]] | Polyglot / Jupyter |
| [[Accessibility]] | The data table beside the chart, ARIA, contrast, screen readers |
| [[Benchmarks]] | render and export timings |
| [[Roadmap]] · [[Contributing]] | what is done and what is still to come, how to help |

Also: [Playground](https://xkqg.github.io/MatPlotLibNet/playground/) ·
[From matplotlib to C#](https://xkqg.github.io/MatPlotLibNet/cookbook/matplotlib-to-csharp.html) ·
[Cookbook](https://xkqg.github.io/MatPlotLibNet/cookbook/) ·
[A replay timeline in WPF](https://xkqg.github.io/MatPlotLibNet/cookbook/wpf-timeline.html) ·
[API Reference](https://xkqg.github.io/MatPlotLibNet/api/).

## What do you want to do?

| I want to… | Install | First line |
|---|---|---|
| [A picture as SVG](https://xkqg.github.io/MatPlotLibNet/cookbook/line-charts.html) | `dotnet add package MatPlotLibNet` | `Plt.Create().Plot(x, y).Save("chart.svg")` |
| [A picture as PNG, PDF or GIF](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Skia/README.md) | `dotnet add package MatPlotLibNet.Skia` | `Plt.Create().Plot(x, y).Save("chart.png")` |
| [A chart in a WPF window](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Wpf/README.md) | `dotnet add package MatPlotLibNet.Wpf` | `new MplChartControl { Figure = Plt.Create().Plot(x, y).Build() }` |
| [A chart in a Windows Forms window](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.WinForms/README.md) | `dotnet add package MatPlotLibNet.WinForms` | `new MplChartControl { IsInteractive = true }` |
| [A chart in an Avalonia window](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Avalonia/README.md) | `dotnet add package MatPlotLibNet.Avalonia` | `<mpl:MplChartControl x:Name="Chart" IsInteractive="True" />` |
| [A chart in a .NET MAUI app](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Maui/README.md) | `dotnet add package MatPlotLibNet.Maui` | `<mpl:MplChartView x:Name="Chart" IsInteractive="True" />` |
| [A chart in an Uno Platform app](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Uno/README.md) | `dotnet add package MatPlotLibNet.Uno` | `<mpl:MplChartElement x:Name="Chart" IsInteractive="True" />` |
| [A chart on a Blazor page](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Blazor/README.md) | `dotnet add package MatPlotLibNet.Blazor` | `<MplChart Figure="@_figure" CssClass="my-chart" />` |
| [A live chart that every viewer sees](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.AspNetCore/README.md) | `dotnet add package MatPlotLibNet.AspNetCore` | `app.MapChartHub()` |
| [A web app in one package](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Web/README.md) | `dotnet add package MatPlotLibNet.Web` | `builder.Services.AddMatPlotLibNetSignalR();` |
| [A chart in a React app](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/matplotlibnet-react/README.md) | `npm install @matplotlibnet/react` | `<MplChart chartUrl="/api/chart.svg" cssClass="my-chart" />` |
| [A chart in a Vue app](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/matplotlibnet-vue/README.md) | `npm install @matplotlibnet/vue` | `<MplChart chartUrl="/api/chart.svg" cssClass="my-chart" />` |
| [A chart in an Angular app](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/matplotlibnet-angular/README.md) | `npm install @matplotlibnet/angular` | `<mpl-chart [chartUrl]="'/api/chart.svg'" [cssClass]="'my-chart'"></mpl-chart>` |
| [A chart in a Verso notebook cell](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Verso/README.md) | Verso's Extensions panel | `#r "nuget: MatPlotLibNet"` |
| [A chart in your browser, from a console program](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Interactive/README.md) | `dotnet add package MatPlotLibNet.Interactive` | `await figure.ShowAsync()` |
| [Indicators over the columns of a data frame](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.DataFrame/README.md) | `dotnet add package MatPlotLibNet.DataFrame` | `new Atr(df.Hlc("high", "low", "close")).Compute()` |
| [A map](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Geo/README.md) | `dotnet add package MatPlotLibNet.Geo` | `ax.Coastlines(GeoProjection.Robinson)` |
| [A control room of tiles and timelines](https://xkqg.github.io/MatPlotLibNet/cookbook/dashboard.html) | `dotnet add package MatPlotLibNet` | `Plt.OpsDashboard()` |
| [An AI assistant that draws charts](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Mcp/README.md) | nothing to install, a host runs the tool | `dnx MatPlotLibNet.Mcp` |

Two packages are new in 1.32.0: `MatPlotLibNet.WinForms` (a chart in a Windows Forms window) and `MatPlotLibNet.Web` (a web app in one package).

A new project starts from a template: `dotnet new install MatPlotLibNet.Templates`, then `dotnet new mpl-console` (a picture as PNG, PDF or GIF), `dotnet new mpl-wpf` (a chart in a WPF window), `dotnet new mpl-blazor` (a chart on a Blazor page), `dotnet new mpl-blazor-live` (a live chart that every viewer sees).

## What it is not

MatPlotLibNet is not a JavaScript wrapper, not a WebView host and not a hosted service. Charts are built and
rendered in .NET. Only a picture or a chart definition leaves the process.

## Quality bar

Every class passes a strict per-class coverage gate of at least 90 % line and branch coverage, and a separate fidelity suite
compares rendering with images drawn by matplotlib; both run in CI.

If you have a question or something is missing, open a
[Discussion](https://github.com/xkqg/MatPlotLibNet/discussions) or an
[Issue](https://github.com/xkqg/MatPlotLibNet/issues). Releases follow what people actually need.
