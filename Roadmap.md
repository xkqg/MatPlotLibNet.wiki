# Roadmap

## In short

This page lists what MatPlotLibNet has built and what it will build, in the order the work is done. What is done
comes first, and below it what is still to come.

The one rule behind the order: nothing stands above a row it needs. Among the rows that are free to move, the one a
reader reaches for most often, and pays least for, comes first.

There are no dates — a row moves when it is true, and the
[changelog](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md) is where it says so. What is still to come
is what the library itself says it does not do yet: a setting that changes nothing, a chart type that does not come
back from JSON, a suite no workflow runs. Releases follow what people need, so a
[Discussion](https://github.com/xkqg/MatPlotLibNet/discussions) or an
[Issue](https://github.com/xkqg/MatPlotLibNet/issues) that needs a row is what moves it up.

The table gives one line per row. Every row has a section of its own below, under its own name.

| | What it is | In one line |
|---|---|---|
| **Done** | The fluent core | `Plt.Create()`, `FigureBuilder` and `AxesBuilder`: a chart in one chain, drawn as SVG, written to JSON and read back. See [[Fluent Cheatsheet]]. |
| **Done** | Themes and colour maps | 30 themes, matplotlib's own looks among them, and 148 colormaps counting their reversed forms. See [[Styling]]. |
| **Done** | Blazor and ASP.NET Core | `<MplChart>` and `<MplLiveChart>`, a SignalR hub, REST endpoints, and clients for Angular, React and Vue. See [[Package Map]]. |
| **Done** | The chart types | 83 series types: lines and bars, statistical, financial, grid, 3-D, polar, hierarchical, flow and the control room's. See [[Chart Types]]. |
| **Done** | PNG, PDF and GIF | `MatPlotLibNet.Skia`: the same figure as a PNG, a PDF of one page or several, and an animated GIF. See [[Getting Started]]. |
| **Done** | Technical indicators | 58 indicators computed from a price series and drawn on it, from a moving average to transfer entropy. See [[Chart Types]]. |
| **Done** | GraphQL | `MatPlotLibNet.GraphQL`: charts as HotChocolate queries and subscriptions. See [[Package Map]]. |
| **Done** | 3-D and polar axes | Surfaces, bars and points in 3-D under a camera that turns, and charts on polar axes. See [[Advanced]]. |
| **Done** | Axes, scales and ticks | Linear, log, symlog, date and broken axes, limits drawn exactly as set, reversed ones too, a second axis on the right or on top, and tick locators and formatters of your own. See [[Styling]]. |
| **Done** | Layout | GridSpec, mosaic layouts, insets, and a constrained layout that makes room for titles, ticks and legends. See [[Advanced]]. |
| **Done** | [[Notebooks]] | Charts inline in Polyglot Notebooks and Jupyter; the package stands still at the version it reached. |
| **Done** | MathText | LaTeX-style math in any label: Greek letters, sub- and superscripts, fractions, roots, operator limits and matrices. See [[Advanced]]. |
| **Done** | [[Accessibility]] | Alt text and a description in every SVG, keyboard navigation, safe palettes, and the chart's data as a table beside it. |
| **Done** | DataFrame | `MatPlotLibNet.DataFrame`: plots and indicators straight from a `Microsoft.Data.Analysis` `DataFrame`. See [[Package Map]]. |
| **Done** | Drawn as matplotlib draws | matplotlib's own look by default, its font bundled, and a suite that compares the output with images matplotlib drew. See [[MatplotlibThemes]]. |
| **Done** | Interaction through the server | Zoom, pan, legend clicks, selection, hover and the data cursor in the browser, answered by the server over SignalR in the units of the data, on log and symlog axes too. See [[Bidirectional SignalR]]. |
| **Done** | Native controls | Avalonia, Uno, WPF and MAUI controls that draw natively, without a WebView; the first three pan, zoom and select in the units of the data. See [[Interactive Controls]]. |
| **Done** | [[Streaming]] | Live series in ring buffers, indicators that follow each new bar, and a streaming control in Blazor and on every native head. |
| **Done** | Maps | `MatPlotLibNet.Geo`: 13 map projections and Natural Earth coastlines and countries, embedded. See [[Chart Types]]. |
| **Done** | The control room | `Plt.OpsDashboard()`: KPI tiles, state timelines, a service-topology panel and one shared time window. See [[Chart Types]]. |
| **Done** | The MCP server | `MatPlotLibNet.Mcp`: an AI agent renders this library's charts from a JSON spec and reads their data back. See [[MCP Server]]. |
| **Done** | Text in any script | Arabic, Hebrew and every other script drawn in its own order and its own letter shapes. See [[International Text]]. |
| **Done** | Charts in Verso | `MatPlotLibNet.Verso`: a Verso notebook cell that ends on a figure shows the chart. See [[Verso]]. |
| **Done** | Examples that compile | The wiki's C# examples compiled against the packages on every CI run, and a page of each release's calls. See [[Examples]]. |
| **Done** | Direct labels and axis colours | A line's name at its end instead of in the legend, and an axis in its line's colour, on all four axes. See [[Examples]]. |
| **Later** | Save settings that reach the file | `WithDpi` and `SaveOptions` are accepted and kept, and no export reads them yet. |
| **Later** | Every chart type back from JSON | Seven chart types come back from JSON as a placeholder, and two are written and never read back. |
| **Later** | Live series back from JSON | A streaming series is written to JSON and dropped when the JSON is read. |
| **Later** | A spine's line style kept in JSON | A spine's colour and width are written to JSON; its line style is not, so it is lost in a round trip. |
| **Later** | A live chart that sends its own gestures | `MplLiveChart` shows the server's redraws; the page still has to hand its script a SignalR connection. |
| **Later** | Light with a strength of its own | The ambient and diffuse arguments of `WithLighting` change nothing in the picture yet. |
| **Later** | More kinds of series on a second axis | The right-hand and top axes carry lines and points; a bar or an area there is not kept. |
| **Later** | Zoom and pan on a second axis | Zoom and pan change the main X and Y axes; the right-hand and top axes keep their range. |
| **Later** | Home that returns to the first view in the native controls | After a zoom and a repaint, Home returns to the view on screen, not the one first drawn. |
| **Later** | The MAUI view on a par with the others | It draws and streams a chart, and does not pan, zoom or select, nor draw a hatch. |
| **Later** | Streaming forms of more indicators | 11 of the 58 indicators have a streaming form that follows each new bar. |
| **Later** | Transfer entropy over time | A rolling window, a continuous estimator and a conditional form beside the scalar that ships. |
| **Later** | Three plots matplotlib has | `fill_betweenx`, `matshow` and `spy`. |
| **Later** | A handler of your own for a chart's gestures | One interface a chart's events go to, beyond the callbacks a chart session takes today. |
| **Later** | Several viewers as a designed feature | Viewers of one chart that see each other's gestures by design, not as a side effect where the last one wins. |
| **Later** | The Windows heads tested by CI | The WPF, Uno and MAUI suites run on Windows by hand or before a push, never on the CI runners. |
| **Later** | The matplotlib comparison run by CI | The suite that compares the output with images matplotlib drew is run by hand. |

## What is done

### The fluent core

`Plt.Create()` returns a `FigureBuilder`; `AddSubPlot` hands you an `AxesBuilder` for each plot. Figure-level settings
— title, theme, size, layout, saving — live on the first; axis labels, legends, ticks and most series live on the
second. A figure is drawn as SVG, which is the library's native output, and written to JSON and read back, which is
how every host below ships a chart. Everything else is written in terms of these. See [[Fluent Cheatsheet]] and
[[Getting Started]].

### Themes and colour maps

Thirty themes, among them matplotlib's classic and current looks, a high-contrast theme and four operator themes for
control rooms, and a builder for a theme of your own. 148 colormaps — the matplotlib and Seaborn sets, the
diverging, cyclic and qualitative families, the colour-blind-safe Petroff sequences — each with its reversed form, and
gradients of your own. See [[Styling]] and [[MatplotlibThemes]].

### Blazor and ASP.NET Core

`MatPlotLibNet.Blazor` draws a figure with `<MplChart>` and follows a live one with `<MplLiveChart>`;
`MatPlotLibNet.AspNetCore` serves charts over REST and pushes them over a SignalR hub, registered through dependency
injection. The npm packages for Angular, React and Vue are clients of the same hub and the same chart definitions.
See [[Package Map]].

### The chart types

83 series types, each drawing and serialising itself: lines, scatters, bars and areas; histograms, boxes, violins and
the other statistical charts; candlesticks, OHLC bars and the trading panels; heatmaps, contours and the other grids;
surfaces and bars in 3-D; polar charts; treemaps, sunbursts and Sankey diagrams; network graphs, relative rotation
graphs, and the control room's tiles and timelines. A contract test reads the assembly and holds the count. See
[[Chart Types]].

### PNG, PDF and GIF

SVG is the core's output and needs nothing else. `MatPlotLibNet.Skia` draws the same figure through SkiaSharp as a PNG,
a PDF of one page or of several figures as pages, and an animated GIF from a sequence of frames. See
[[Getting Started]] and [[Advanced]].

### Technical indicators

58 indicators computed from a price series and drawn on its axes, from moving averages, Bollinger bands and the RSI to
volatility estimators, Ehlers' filters and Schreiber's transfer entropy. A contract test counts them by reflection, so
the number cannot drift from the assembly. See [[Chart Types]] and [[Streaming]].

### GraphQL

`MatPlotLibNet.GraphQL` serves charts through HotChocolate: a query returns a chart, a subscription follows one as it
changes. See [[Package Map]].

### 3-D and polar axes

Surfaces, wireframes, bars, points, lines and text in 3-D, under a camera with an elevation, an azimuth and an
optional perspective, turned by dragging in the browser and in the native controls; the panes, edges and ticks follow
the camera. Polar axes carry lines, points, bars and heatmaps. See [[Advanced]] and [[Chart Types]].

### Axes, scales and ticks

Linear, log, symlog and date scales, a broken axis that leaves out a stretch of its range, a second axis on the right
or on top, and the tick locators and formatters that decide where the marks go and what they say. A limit you set is
the range drawn, as in matplotlib, and the plot area clips what lies outside it; a reversed limit draws the axis upside
down with all of its ticks. See [[Styling]] and [[Advanced]].

### Layout

GridSpec for plots of unequal size, `Plt.Mosaic` for a layout drawn as letters, insets inside a plot, and a constrained
layout that measures titles, tick labels and legends and makes room for them. See [[Advanced]].

### Notebooks

`MatPlotLibNet.Notebooks` draws a figure inline in Polyglot Notebooks and Jupyter. It stands still at the version it
reached, because the runtime under Polyglot Notebooks has ended; notebook work belongs to Verso, below. See
[[Notebooks]].

### MathText

LaTeX-style math between dollar signs in any title, label or annotation: Greek letters, sub- and superscripts,
fractions, roots, operator limits and matrices, parsed by the library itself. See [[Advanced]].

### Accessibility

Every SVG carries its alt text and description and the roles a screen reader reads; the browser charts answer the
keyboard; there are colour-blind-safe palettes and a high-contrast theme. The chart's data comes as a table beside it —
`figure.ToDataTables()`, written as HTML, Markdown or CSV — because a sentence of alt text cannot carry a chart's data.
See [[Accessibility]].

### DataFrame

`MatPlotLibNet.DataFrame` plots straight from a `Microsoft.Data.Analysis` `DataFrame` and runs the indicators over its
columns. See [[Package Map]] and [[Getting Started]].

### Drawn as matplotlib draws

matplotlib's current look is the default, with the DejaVu Sans font matplotlib ships bundled in `MatPlotLibNet.Skia`,
so a chart does not fall back to a system font. A separate suite compares the output with reference images that
matplotlib drew; it is run by hand, and below, under what is still to come, is the row that would have CI run it. See
[[MatplotlibThemes]].

### Interaction through the server

A chart in the browser sends its gestures — zoom, pan, reset, a legend click, a brush selection, hover and the data
cursor — to the server over SignalR. The server applies what changes the figure and answers what only asks, such as a
tooltip or the value under the pointer, in the units the reader sees. Each axes writes the area it plots in and the
range it drew, so the page converts the pointer with the axes under it, on log and symlog axes too, and two charts on
one page each send their own gestures. See [[Bidirectional SignalR]].

### Native controls

`MatPlotLibNet.Avalonia`, `MatPlotLibNet.Uno` and `MatPlotLibNet.Wpf` draw through SkiaSharp, `MatPlotLibNet.Maui`
through Microsoft.Maui.Graphics, all without a browser or a WebView. In the three SkiaSharp controls pan, zoom,
rotation, selection, the legend, the data cursor and the drawing tools are interaction modifiers they share, and a
click on a point tells your application which point it was. They convert the pointer with the range and scale the
renderer drew, so every gesture works in the units of the data, on log and symlog axes too. See
[[Interactive Controls]] and [[Keyboard Shortcuts]].

### Streaming

Live series kept in ring buffers, so appending a point costs the same at the millionth point as at the first; redraws
held to an interval you choose; an SVG diff that sends only what changed; and indicators that follow each new
bar. Blazor and every native head have a control that follows a streaming figure. See [[Streaming]].

### Maps

`MatPlotLibNet.Geo` brings 13 map projections, polygons for choropleths and filled land or sea, and Natural Earth's
coastlines and countries embedded in the package, so a map needs no download. See [[Chart Types]].

### The control room

`Plt.OpsDashboard()` composes one screen for an operations room: KPI tiles, state timelines, a service-topology panel
and a trend panel, all pinned to one time window. A timeline segment answers hover and click, so a replay can seek to
the event the reader chose. See [[Chart Types]].

### The MCP server

`MatPlotLibNet.Mcp` is a .NET tool an MCP host starts over stdio. An agent renders a chart from the library's own
figure JSON and looks at the result, saves it as PNG, SVG or PDF, asks which chart types there are and what the spec
looks like, and reads a chart's data back as a table. A spec with a mistake is refused by field and path. See
[[MCP Server]].

### Text in any script

The Unicode Bidirectional Algorithm runs in the core, so right-to-left text and the numbers and Latin words inside it
come out in the right order. With `MatPlotLibNet.Skia` the letters are shaped by HarfBuzz, so Arabic joins; a font of
your own registers in one call. See [[International Text]].

### Charts in Verso

`MatPlotLibNet.Verso` is an extension for Verso, the open-source notebook that replaces Polyglot Notebooks: a cell that
ends on a figure, or on the builder that makes one, shows the chart. See [[Verso]].

### Examples that compile

A test suite of its own reads every C# block of the wiki and compiles it against the packages as built, on every CI
run; a block that needs a Windows head is marked and counted instead. The [[Examples]] page shows each release's new
calls in code, with the pictures they draw.

### Direct labels and axis colours

`WithDirectLabel()` writes a line's name at its end, in its own colour, instead of in the legend, without labels
overlapping. `SetYAxisColor` and `SetXAxisColor` colour an axis — spine, ticks, labels and title — to match its line,
on all four axes, and both survive JSON. See [[Examples]].

## What is still to come

### Save settings that reach the file

`FigureBuilder.WithDpi` sets the figure's resolution and `SaveOptions` carries a resolution, a precision for SVG
numbers, a title and an author. Both are accepted and kept — the resolution is even written to JSON — but no export
reads them: a PNG is drawn at the figure's size in pixels, and `Save` does not look at the options it is handed. It
comes first among the rows still to come because every reader who saves a raster image meets it. It waits for the
exports to take the settings, each with a test that the file changes.

### Every chart type back from JSON

Polar lines, polar points, polar bars, Sankey diagrams, sunbursts, treemaps and tree grids write only their type to
JSON and come back as a fixed placeholder — one bar, one point, a single node — instead of the data in the document;
the MCP server refuses these seven for that reason. Planar 3-D bars and the map polygons are written and never read
back. Each needs its data in the wire format — a tree or a list of links has a shape of its own — and a round-trip
test, which is why it was not done in passing.

### Live series back from JSON

A streaming series is written to JSON with its label and its label placement, and reading the JSON drops it: its ring
buffer and capacity are not part of the wire format, and one type name covers four kinds of streaming series. It waits
for a wire format of its own, which is a decision about what a live series sends rather than a fix.

### A spine's line style kept in JSON

The JSON a figure is saved as carries a spine's colour and width but not its line style, so a dashed spine comes back
solid. The line style has no field in the spine's JSON shape yet; adding one is a small change that has to read old
JSON as "solid".

### A live chart that sends its own gestures

`MplLiveChart` shows the server's redraws but does not send the reader's gestures by itself. The interaction script
runs inside it, and the component's connection lives in .NET where the script cannot reach it, so the page has to
offer a JavaScript SignalR connection as the bidirectional sample does. It waits for the component to hand its
connection to the script.

### Light with a strength of its own

`WithLighting(dx, dy, dz, ambient, diffuse)` takes five numbers and uses three. Surfaces and bars are shaded by the
light's direction alone, with matplotlib's formula; the ambient and diffuse strengths are written to JSON and into the SVG,
and read by nothing. Giving them a meaning changes the colour of every lit chart, so it waits for a decision about the
look rather than a fix made in passing.

### More kinds of series on a second axis

The right-hand and top axes take lines and points, and the right-hand axis a live line. Their builders offer nothing
else, reading JSON keeps nothing else on them, and the MCP server refuses anything else there. It waits for someone who
needs a bar or an area against a second scale.

### Zoom and pan on a second axis

A wheel zoom, a drag pan, a rectangle zoom and Home change the main X and Y axes, whether the server answers them or a
native control does. The right-hand and top axes keep the range they had, so a line on the right-hand axis does not
follow a vertical zoom. It waits for a rule for what a gesture does to two scales at once, such as matplotlib's, where
a gesture moves every axes under the pointer, the main one and its twin alike.

### Home that returns to the first view in the native controls

In the WPF, Avalonia and Uno controls, Home, Escape and a double-click go back to the view the chart had when it was last
repainted, so after a wheel zoom and the repaint that follows, they change nothing. The browser script and matplotlib go
back to the first view. It waits for a rule for a streaming chart, whose limits are set on every tick: there the first
view is not a window worth going back to.

### The MAUI view on a par with the others

`MplChartView` draws a figure through Microsoft.Maui.Graphics and `MplStreamingChartView` follows a streaming one, and
that is all they do: the interaction modifiers the Avalonia, Uno and WPF controls share are not wired to MAUI's
gestures, so a MAUI chart does not pan, zoom or select. Its canvas has no hatch pattern either, so a hatched shape is
painted with its flat fill, and the library says so on its diagnostics channel. It is late because the MAUI projects
need a workload that neither the CI runners nor the pre-push script install, so nothing written for it can be tested
where the rest is. It waits for that, and for someone who needs gestures on MAUI.

### Streaming forms of more indicators

11 of the 58 indicators — the moving averages, RSI, MACD, Bollinger, ATR, Stochastic, Williams %R, CCI, OBV and VWAP —
have a streaming form that updates once per new bar. The rest are computed over the whole series again. It waits for a
request for a particular indicator on a live chart.

### Transfer entropy over time

Transfer entropy ships as one number for two whole series, estimated by binning. A rolling window that follows it over
time, the Kraskov–Stögbauer–Grassberger estimator for continuous values, and a conditional form that controls for a
third series are each a separate piece of work. They wait for someone whose analysis needs them.

### Three plots matplotlib has

`fill_betweenx` (the area between two curves, along Y), `matshow` (a matrix drawn as an image) and `spy` (the non-zero
cells of a matrix) have no counterpart here. They were set aside while the interaction layer was built, and wait for
someone who needs them.

### A handler of your own for a chart's gestures

A chart session takes a callback for each kind of event today. One interface that a chart's events go to, for an
application that wants to handle them in one place, waits for an event those callbacks cannot answer.

### Several viewers as a designed feature

Two people watching one chart see each other's zoom and pan because SignalR sends every change to the whole group, and
the last change wins. A designed form needs a cursor per viewer and a rule for conflicting changes, and waits for a
setting where several people drive one chart.

### The Windows heads tested by CI

The CI runners are ubuntu. The WPF suite runs on Windows in the pre-push script and nowhere else, the Uno suite is run
by hand, and the MAUI suite needs a workload the runners do not install. It waits for a Windows job in the workflow.

### The matplotlib comparison run by CI

The fidelity suite compares the output with images matplotlib drew. It builds without a warning, and no workflow runs
it: it is run by hand when a change touches how something is drawn. Its reference images are already in the
repository. It waits for a workflow step that runs it.

## What is not on this list

### A graphics card

Measured on the library's own hot path, drawing pixels is 87 ms of a 286 ms render; the other 199 ms is layout,
culling and building paths, which a graphics card does not touch. Limiting the points drawn took a series of a million
points from 22.3 s to 23 ms on the processor. A GPU backend would be a second renderer and a native dependency on every
platform, and it could never be tested on a headless Linux runner.

### Full TeX

MathText covers the common cases. A bundled TeX engine is out of scope.

### More for Polyglot Notebooks

`MatPlotLibNet.Notebooks` stands still: the runtime under Polyglot Notebooks has ended, and notebook work goes into
[[Verso]].

### An extension for Visual Studio Code

Verso runs in Visual Studio Code and in the browser, so `MatPlotLibNet.Verso` is the answer for a notebook there, and
the MCP server gives an agent the same rendering. An extension of the library's own is not on this list until
something is asked that those two do not cover.
