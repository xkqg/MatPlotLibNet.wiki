# Roadmap

## In short

This page lists what MatPlotLibNet has built and what it will build, in the order the work is done. What is done
comes first, and below it what is still to come.

The one rule behind the order: nothing stands above a row it needs. Among the rows that are free to move, the one a
reader reaches for most often, and pays least for, comes first.

There are no dates — a row moves when it is true, and the
[changelog](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md) is where it says so. What is still to come
is what the library itself says it does not do yet: a setting that changes nothing, a chart type that does not come
back from JSON, a chart people ask for that it cannot draw yet, a suite no workflow runs. Releases follow what people
need, so a [Discussion](https://github.com/xkqg/MatPlotLibNet/discussions) or an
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
| **Done** | A third and fourth Y axis, outward-stacked two to a side | `WithOutwardYAxis` stacks a second axis past the first on either side — four scales total, two left and two right, each with its own range, ticks and series. See [[Styling]]. |
| **Done** | More kinds of series on a second axis | A secondary axis restores through the same registry the primary one does, so any registered kind — a bar, an area — survives there too, not only lines and points. See [[MCP Server]]. |
| **Done** | Zoom and pan on a second axis | A wheel zoom, a drag pan, a rectangle zoom and Home move every outward-stacked axis' own range, each by its own proportional amount, whether the server answers them or a native control does. See [[Bidirectional SignalR]] and [[Interactive Controls]]. |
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
| **Done** | A figure that reads back from JSON whole | Every setting a figure draws, its theme, colour maps, tick locators and legend among them, comes back from JSON, the MCP server and every transport. See [[MCP Server]]. |
| **Done** | A spine's line style kept in JSON | A spine's line style travels with its colour and width; a spine written without one reads back solid. See [[Styling]]. |
| **Done** | Missing values | NaN is the one missing value: a line breaks at a gap, nothing is drawn at NaN, and ranges, colour maps and JSON leave it out or carry it. See [[Examples]]. |
| **Done** | Save settings that reach the file | `WithDpi` and `SaveOptions` reach the file: a PNG is drawn at the figure's dpi, and a title and an author go into the SVG, the PDF and the PNG. See [[Styling]]. |
| **Done** | Charts in one call | Seventeen verbs, from `Pareto` and `Ridgeline` to `Raincloud` and `Horizon`, draw a chart from the data as you hold it. See [[Examples]]. |
| **Done** | Every series kind and every axes setting back from JSON | A Sankey's nodes and links, a treemap's, sunburst's, dendrogram's and clustermap's trees, a tree grid's rows, a polar chart's data, a streaming chart's current points and a planar 3-D bar's data all come back from JSON as themselves, not a placeholder. An axes' Z axis, its 3-D pane colours and its tooltip switch come back too. See [[MCP Server]]. |
| **Done** | Series that share one colour | A series' `ColorGroup` puts it in the same rendered colour as every other series holding the group, as long as the run is contiguous; a Kaplan-Meier curve's band and censor marks, a `Raincloud`'s violin/box/points and a `Horizon`'s folds all use it. See [[Examples]]. |
| **Done** | Raincloud | `Raincloud` draws a half violin, a narrow box and a group's raw, jittered points side by side, all sharing one colour, with one legend entry for the group. See [[Examples]]. |
| **Done** | Horizon chart | `Horizon` folds a signed series into bands of two hues, one for its non-negative part and one for its negative part. See [[Examples]]. |
| **Later** | A legend placed where it covers the least data | `LegendPosition.Best` is the upper right corner; it does not look at the data, as matplotlib's `loc='best'` does. |
| **Later** | Annotations in the theme's text size | An annotation is drawn at size 10 whatever the theme, and cannot be moved by a number of pixels from its point. |
| **Later** | Colour bar ticks at round numbers | A colour bar puts its ticks at fifths of its range, so a range of 0 to 11 reads 0.0, 2.2, 4.4, 6.6, 8.8 and 11.0 where matplotlib's locator gives 0, 2, 4, 6, 8 and 10. |
| **Later** | Turned tick labels given room sideways | A turned tick label gets room below the axis but not beside it, and a Y tick label is measured upright. |
| **Later** | A neutral colour the theme owns | Reference lines, levels, trendlines and the connectors of the composed charts share one fixed grey, below 3 : 1 on five themes. |
| **Later** | A grid changed with WithGrid that follows the theme after JSON | A changed grid is written as it draws under the theme of that moment, so a theme set later does not restyle it. |
| **Later** | A filled line contour that follows the axes' range | The colour backdrop of a line contour drawn with `Filled` covers the whole plot while its lines follow a limit or a zoom. |
| **Later** | A bar's value label stands beyond the bar's end on an axis that runs backwards | A bar's value label is put 4 px above its end, or 4 px right of it on a horizontal bar, as the screen draws it; on an axis that runs backwards that is inside the bar, where matplotlib's `bar_label` puts it beyond the end. |
| **Later** | A density curve inside its own range | A `Kde` curve is drawn on a wider grid than the range its axes are given: for the sample 1 to 6 and 30 in a 500 × 350 figure it runs 82.66 px beyond the plot on each side. |
| **Later** | A relative rotation graph that always shows its centre | The plot ranges over the tail points only, so with data away from 100 it shows one quadrant and no crosshair. |
| **Later** | An inset built with the builder that keeps its axes settings | `AddInset` copies the series, title, labels, limits, spines and grid; the legend, tick locators, scales, overlays and colour bar stay behind. |
| **Later** | A PNG saved without the Skia package | Without `MatPlotLibNet.Skia`, `Save("chart.png")` writes SVG text into the file. |
| **Later** | A map's polygons back from JSON | `MatPlotLibNet.Geo`'s `GeoPolygonSeries` writes its own discriminator, but nothing is registered to answer it, so a map is dropped whole on the way back — the one series this release's JSON-round-trip work left out, because its projection carries its own construction parameters (a Lambert's two standard parallels, an orthographic's centre point) that need a shape of their own in the wire format first. |
| **Later** | Series that refuse input that does not fit when they are built | Some series take data they cannot draw and throw only when the figure is drawn. |
| **Later** | Series that draw without the axes around them | A KPI tile in a mosaic built by hand draws ticks and a frame; only `Plt.OpsDashboard()` hides them. |
| **Later** | A legend entry that fits a state timeline | A state timeline's legend swatch wears one colour, which none of its segments wears. |
| **Later** | A Marimekko chart's table that names its columns | The table keeps each column's edges and names its segments; the column names stand under the centres of the columns, where no point of the chart stands, so no row is named by them. |
| **Later** | A calendar heatmap's table that gives each day's date | The table names each cell's weekday and numbers its week column; the chart travels as a heatmap of its cells, which does not keep the dates it was laid out from. |
| **Later** | Violin density from a kernel estimate | A violin's outline counts the observations in a window around each of 21 heights; it is not a density estimate. |
| **Later** | A survival chart's risk table and log-rank test | `KaplanMeier` draws the curve, its confidence band and its censor marks; the number at risk under the plot and a test between the groups are not drawn. |
| **Later** | More control charts | The run rules beyond the first, the moving-range chart, and charts of subgroups (X-bar and R, p, c). |
| **Later** | A Q-Q plot against other distributions | `QQPlot` compares a sample with the normal distribution only. |
| **Later** | Parallel coordinates in each axis's own units | Each column is scaled to 0..1; an axis per column with its own ticks needs a scale per column. |
| **Later** | Stacked-area layers in the legend and through MCP | A `StackPlot` layer's name does not reach the legend, and the MCP server refuses a stacked-area spec. |
| **Later** | One radial scale for polar charts | The rings of a polar grid and each polar series are scaled by different rules, so the ring labels do not read the data's radii; the rings stand at fifths of 1.1 times the largest radius, and their labels are printed at three decimals on the 0° spoke, where matplotlib's are round numbers at 22.5°. |
| **Later** | Stacked polar bars | Wind-rose bins stacked outward from the centre; polar bars overlay, each series on its own radial scale. |
| **Later** | Bars stacked on both sides of zero | Positive layers grow up from zero and negative layers down; a stacked bar adds every layer to one running sum. |
| **Later** | A waterfall's target | A budget marker beside each step; totals are marked with `TotalIndices`. |
| **Later** | Two plots matplotlib has | `fill_betweenx`, and `matshow`, whose square cells need an aspect setting. |
| **Later** | Gradient fills | An area or a bar that fades from one colour to another or to clear; only Sankey links draw a gradient. |
| **Later** | Range frames | An axis line that spans only the data's range; a spine always runs the full length of the plot. |
| **Later** | Annotations that move out of the way | Text notes placed so they do not cover each other, the data or the legend; an annotation is drawn where it is anchored. |
| **Later** | Arrows along a connected scatter | An arrow head on each segment to show direction; no series draws arrow heads along a line. |
| **Later** | A waffle chart | Equal squares coloured by share, or an icon repeated once per unit; markers are sized in points, so they do not tile. |
| **Later** | Stem-and-leaf plot | The digits of a sample laid out in rows by their leading digits; no series draws aligned columns of text. |
| **Later** | Calendar of events | Marks inside a day's cell need sizes in cell units, which markers lack. |
| **Later** | Word cloud | Words sized by weight and packed without overlap need a text-packing layout. |
| **Later** | Chord diagram | Ribbons between arcs around a circle need a series of their own. |
| **Later** | Arc diagram | Nodes on a line joined by arcs above it need a series of their own. |
| **Later** | Icicle chart | A hierarchy in rows by depth; a layout beside the treemap and sunburst. |
| **Later** | Ternary plot | Three parts that sum to one, on triangular axes. |
| **Later** | Piper diagram | Two ternary triangles and a diamond; it needs ternary axes first. |
| **Later** | Anchored VWAP | The volume-weighted price counted from a bar you pick; `Vwap` and its streaming form start at the first bar. |
| **Later** | Volume profile | Volume per price as bars beside the price; a bar on a second axis is not kept. |
| **Later** | Renko | Bricks of a fixed price step, in columns that rise and fall. |
| **Later** | Kagi | One line that thickens and thins at each reversal; a line has one width. |
| **Later** | Point and Figure | Columns of X and O boxes; markers are sized in points, so boxes do not tile. |
| **Later** | Map regions coloured by value | A polygon layer with a colour per region and a colour bar; the map layer paints every region in one colour. |
| **Later** | Bubble, flow and cartogram maps | Points, bubbles, hexagon bins, flow lines and resized regions on a projection; the map layer draws polygons. |
| **Later** | Linked selection | Choose points in one chart and see the same rows lit in the others. |
| **Later** | Step-through SVG | One SVG file with a slider or a play button that steps through frames without a server. |
| **Later** | A live chart that sends its own gestures | `MplLiveChart` shows the server's redraws; the page still has to hand its script a SignalR connection. |
| **Later** | Light with a strength of its own | The ambient and diffuse arguments of `WithLighting` change nothing in the picture yet. |
| **Later** | Home that returns to the first view in the native controls | After a zoom and a repaint, Home returns to the view on screen, not the one first drawn. |
| **Later** | The MAUI view on a par with the others | It draws and streams a chart, and does not pan, zoom or select, nor draw a hatch. |
| **Later** | Streaming forms of more indicators | 11 of the 58 indicators have a streaming form that follows each new bar. |
| **Later** | Transfer entropy over time | A rolling window, a continuous estimator and a conditional form beside the scalar that ships. |
| **Later** | A handler of your own for a chart's gestures | One interface a chart's events go to, beyond the callbacks a chart session takes today. |
| **Later** | Several viewers as a designed feature | Viewers of one chart that see each other's gestures by design, not as a side effect where the last one wins. |
| **Later** | One verb per side that stacks a Y axis, not three | `WithSecondaryYAxis` (right slot 0), `WithOutwardYAxis(AxisSide.Right, ...)` (right slot 1+) and the primary `Axes.YAxis` (not in any list) are three different things a caller reaches for depending on how many axes already stand on that side. A single `WithAddRightYAxis`/`WithAddLeftYAxis`, called as many times as there are axes wanted, would let the container (primary axis included, as its own slot 0) stack each call past the one before it on its own — no "second" or "third" in a verb name, nothing for the caller to count, and the layout's own margin falls out as the sum of every axis' band in the container, counted once. |
| **Later** | The Windows heads tested by CI | The WPF, Uno and MAUI suites run on Windows by hand or before a push, never on the CI runners. |
| **Later** | The matplotlib comparison run by CI | The suite that compares the output with images matplotlib drew is run by hand. Its waterfall test draws other values than its reference script and passes only on a wide tolerance. |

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
graphs, and the control room's tiles and timelines. A contract test reads the assembly and holds the count. The charts
built in one call, further down, are made of these series and do not add to the count. See [[Chart Types]].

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

### A third and fourth Y axis, outward-stacked two to a side

`WithOutwardYAxis` stacks one more Y axis past the one before it on either side — four scales total, two to the left
of the primary axis and two to the right, each with its own range, ticks, series and legend entries, the way
matplotlib moves a twin's spine outward (`ax.spines['right'].set_position(('outward', N))`). See [[Styling]].

### More kinds of series on a second axis

A secondary axis — the right-hand one or an outward-stacked one beyond it — restores through the same registry the
primary axis does, so any registered kind survives there, a bar or an area included, not only lines and points.
See [[MCP Server]].

### Zoom and pan on a second axis

A wheel zoom, a drag pan, a rectangle zoom and Home move every outward-stacked axis' own range, each by its own
proportional amount rather than a copy of the main axes' — whether the server answers the gesture or a native
control does. See [[Bidirectional SignalR]] and [[Interactive Controls]].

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

### A figure that reads back from JSON whole

`ToJson` and `FromJson`, the MCP server and every transport carry every setting a figure draws, so a figure read back
draws the picture it drew: the settings of every series (a test sets every settable property of 78 series types and
reads it back; the four live series and the planar 3-D bar are named with their reason), the axes, legend, colour bar,
grid, spines and overlays, the tick locators and formatters the library ships, the theme (one made with `ThemeBuilder`
too), a colour map built in code, a colour's transparency, and NaN. A setting at its default is not written, so a
figure that sets none of them writes the bytes it wrote before, and JSON from an earlier release reads back at the
defaults. A locator, formatter, normaliser or colour map of a type you write yourself is code, and is left out. See
[[MCP Server]].

### A spine's line style kept in JSON

A spine's JSON carries its line style beside its colour and width, so a dashed spine comes back dashed, and a spine
written without one, as older JSON is, reads back solid. It came with the rest of the JSON work in the row above. See
[[Styling]].

### Missing values

NaN is the one missing value. A line, a step line and a filled area break at it, as in matplotlib, where the line used
to run straight across the gap; an infinity and a value a log axis cannot place break them too. A mark that cannot be
placed is left out, never drawn at NaN. Axis ranges, colour ranges, density estimates and fits use the values that are
there; a colour map draws a missing value in its bad colour; JSON writes it as `"NaN"` and reads it back. See
[[Examples]].

### Save settings that reach the file

A figure is laid out in pixels at 96 dpi. A PNG, and each frame of a GIF, is drawn with dpi / 96 pixels for each,
at the figure's `WithDpi` or at `SaveOptions.Dpi` for one save, so 500 × 350 at 192 dpi is a 1000 × 700 PNG with the
same layout. `SaveOptions` also indents an SVG, rounds its positions to the decimals you give, and writes a title and
an author into the SVG, the PDF and the PNG. An SVG, a PDF page and JSON have no pixels, so the resolution changes
nothing there. See [[Styling]].

### Charts in one call

Seventeen verbs on the axes builder draw a chart from the data as you hold it: `Lollipop`, `Dumbbell`, `Pareto`,
`SlopeGraph`, `DotPlot`, `ParallelCoordinates` and `Marimekko` from values keyed by names; `Ridgeline`, `QQPlot`,
`KaplanMeier` and `Raincloud` from samples; `BumpChart`, `ControlChart`, `StreamGraph` and `Horizon` from values over
x; `CalendarHeatmap` and `Spy`, matplotlib's spy plot, from the cells of a grid. Each builds its chart from series
the library already has, one series for each thing it draws, so the count of series types stays 83, and written to
JSON a composed chart is its parts. See [[Examples]] and [[Chart Types]].

### Every series kind and every axes setting back from JSON

Polar lines, polar points, polar bars, Sankey diagrams, sunbursts, treemaps, dendrograms and tree grids used to write
their settings to JSON but not their data, and come back as a fixed placeholder — one bar, one point, a single node —
instead of the data in the document; the MCP server refused all of them for that reason. A clustermap's row and
column trees were not written either, and a planar 3-D bar was written and never read back. Each now carries its
data in its own shape — a Sankey's nodes and links, a tree's recursive structure shared by the treemap, sunburst,
dendrogram and clustermap, a tree grid's flat rows, a streaming series' current ring-buffer snapshot — and round-trips
under test.

A streaming line and a streaming scatter used to share one type name in the wire format, so the registry could
restore only one of the two; a streaming candlestick and a streaming signal had no registered factory at all. Each
streaming kind now writes and reads its own name, carrying its capacity and its current points, bars or samples so a
restored stream starts from the picture it was, not empty.

The JSON of an axes used to carry its camera and a directional light, but not its Z axis, its 3-D panes or its
tooltip switch. A 3-D surface with `SetZLabel("Altitude")` and `SetZLim(0, 10)` now comes back with both. See
[[MCP Server]].

### Series that share one colour

A verb that draws several series as one group — a Kaplan-Meier curve alongside its confidence band and censor
marks, or a raincloud's violin, box and points — asks the axes for a fresh colour group
(`AxesBuilder.NextColorGroup()`, derived fresh each time from the highest group already held, never stored) and
sets it on each series it adds back to back. `SeriesSlotExtensions.ColorSlots` folds a contiguous run of one group
into one rendered colour slot, which every renderer and the legend's swatch read; a series with no group still
takes the theme's next colour exactly as before, and a series' own position in the legend's hit-test order is
unaffected by the group it shares.

### Raincloud

`Raincloud` draws a half violin, a narrow box and every group's raw, jittered points side by side at the group's
own index, all three sharing one colour group. Only the violin carries a label, so one legend entry names the trio
rather than a swatch per group falsely standing for several differently coloured groups; the groups themselves are
named along the X axis. See [[Examples]].

### Horizon chart

`Horizon` folds a signed series into a stack of bands, each at a fraction of the series' own peak and a deeper
shade of its band's colour group. The non-negative and the negative parts of the series fold into two separate
colour groups, so a signed series reads as two hues instead of one. See [[Examples]].

## What is still to come

### A legend placed where it covers the least data

`LegendPosition.Best` puts the legend in the upper right corner whatever the data, where matplotlib's `loc='best'`
picks the place that covers the fewest points. On a Pareto chart that corner covers the line's last two points, which
is why the `Pareto` verb places its legend on the right and `DotPlot` in the lower right. It waits for the legend to
measure what each place would cover, from the marks as drawn.

### Annotations in the theme's text size

An annotation's text is drawn at a fixed size of 10, where tick labels and the names at the ends of lines follow the
theme, and it stands with its baseline on its point: it can be aligned left or right, but not centred on the point or
moved by a number of pixels. A slope graph's start names are annotations, so they are smaller than its end names and
stand about 3 px above their markers. Taking the theme's size changes every picture with an annotation, so it waits to
be made as one change for all of them.

### Colour bar ticks at round numbers

A colour bar puts six ticks at equal steps from the smallest value to the largest, fifths of its range, whatever the
range is. The calendar heatmap sample colours days from 0 to 11, and its bar reads 0.0, 2.2, 4.4, 6.6, 8.8 and 11.0,
where matplotlib's tick locator gives 0, 2, 4, 6, 8 and 10. A range that is round to begin with does read round: a
heatmap from 0 to 10 has the ticks 0, 2, 4, 6, 8 and 10. The bar has no tick setting of its own and does not use the
tick locators an axis takes. Round ticks change every picture with a colour bar, so it waits to be made as one change
for all of them, with the bar asking a tick locator for its ticks as an axis does.

### Turned tick labels given room sideways

Tick labels turned by a rotation, or by the 30 degrees crowded labels turn, are measured turned below the axis, so the
X title stands clear of them. Beside the plot they are not: on 913 test figures the first label of a crowded axis
passed the left edge of the figure in 13 (by up to 3.2 px) and a mirrored one the right edge in 5 (by up to 13.9 px).
Y tick labels are measured upright. It waits for the layout to settle the sides again once it knows which labels turn.

### A neutral colour the theme owns

Reference lines, levels, Fibonacci lines, trendlines, waterfall connectors, the stem baseline, the dumbbell connector
and the parallel-coordinates axis lines share one grey, `#808080`. Against the plot it stands at 3 : 1 or more (the
contrast WCAG asks of a graphic) on 25 of the 30 shipped themes, and below that on Nord (2.55), Dracula (2.32), Monokai
(2.77), Gruvbox (2.94) and OpsPanel (2.70). No single grey reaches more than 26 of the 30, so a fixed grey cannot serve
light and dark themes alike. It waits for a neutral colour that each theme holds, read when the chart is drawn.

### A grid changed with WithGrid that follows the theme after JSON

A grid changed with `WithGrid` is written to JSON as the grid it draws under the figure's theme when the JSON is
written, and read back as that grid, so a theme set on the figure read back does not restyle it. A dot plot's guide
lines are such a grid: 20 of the 30 shipped themes draw a dot plot differently when the theme is set after the JSON is
read than when it is given to the builder. It waits for the JSON to carry only the fields the change touched, laid over
the theme's own grid when read; that changes the JSON of every figure that uses `WithGrid`.

### A filled line contour that follows the axes' range

A line contour with `Filled` set paints its colour backdrop over the whole plot and its lines through the axes' range.
Under `SetXLim(1, 3)` the 20 backdrop cells of a 5 × 4 grid still span the plot, from 50 to 360 px, while the line of
the first column runs from -105 px. The backdrop also reads the grid's values as cells, not as the points the lines
pass through. `Contourf` is not affected. It waits for a fill over the grid's points, which changes the picture of
every filled line contour.

### A bar's value label stands beyond the bar's end on an axis that runs backwards

With `ShowLabels` set, a bar's value is put 4 px above the end of a vertical bar and 4 px to the right of the end of a
horizontal one, as the screen draws it. On an upright axis that is beyond the end of a bar that rises. On an axis that
runs backwards the end of a bar that rises is its lower edge, so the label stands inside the bar, on its colour: on bars
of 3, 5 and -2 with the Y limits set from 8 down to -4, all three labels stand inside their bars. The same rule puts the
label of a bar below zero 4 px above its foot, over the zero line, where matplotlib's `bar_label` puts it under the
bar's end; `bar_label` puts a label beyond the end whichever way the axis runs and whichever way the bar points. It
waits for the label to be placed from the direction the bar points in the data and not from the top of the screen. That
moves the label of every bar chart that has a bar below zero, so it waits to be made as one change for all of them.

### A density curve inside its own range

A `Kde` series gives its axes the sample plus and minus 0.3 of its spread, and then draws its curve on a grid that
reaches three bandwidths beyond the smallest and the largest value. The two agree while the bandwidth is under a tenth
of the spread, and a far value pushes it over. The density of 1, 2, 3, 4, 5, 6 and 30 in a figure of 500 by 350 pixels
runs from 82.66 px left of the plot to 82.66 px right of it, into the margins and past the edge of the figure, because
nothing clips the curve to the plot. Two rules decide one extent. One rule, the range read from the grid the curve is
drawn on, changes the axes of every `Kde` picture, so it waits to be made as one change for all of them.

### A relative rotation graph that always shows its centre

A relative rotation graph is read against its centre, where RS-Ratio and RS-Momentum are both 100 and the four
quadrants meet; in the graphs StockCharts describes, the axes cross at 100. `RelativeRotationSeries` ranges its axes
over the points of the tails alone, the last `TailLength` valid points of each asset, so when every asset stands on one
side of 100 the centre is outside the plot: the plot shows one quadrant, the quadrants on the other sides have no
area, and the crosshair, which is drawn only where the plot shows 100, is missing. Whether the range should always
include the centre is a design choice and not a defect: it keeps the four quadrants in view, and it spends the room of
the plot on empty space when the assets are clustered far from 100. Either way it changes every relative rotation
picture whose data stand on one side of 100, so it waits for that choice, and then to be made as one change for all
of them.

### An inset built with the builder that keeps its axes settings

The axes builder's `AddInset` builds the inset on an axes of its own and then copies the series, the title, the axis
labels and limits, the spines and the grid across. The legend, the tick locators and formatters, the scales, the
overlays and the colour bar stay behind, so a chart drawn in an inset by one of the one-call verbs loses the names it
writes on its axes. An inset read from JSON keeps all of them. It waits for the builder to set up the inset's own axes
instead of copying from another.

### A PNG saved without the Skia package

The core draws SVG and nothing else. `Save` picks the export by the file's extension, and an extension no export claims
is written as an SVG, so without `MatPlotLibNet.Skia` a file named `chart.png` holds SVG text. With the package, the
PNG and PDF exports register themselves when its assembly loads (see [[Getting Started]]). Whether an extension
nothing claims should be refused instead is a decision about what `Save` promises, and it waits for that decision.

### A map's polygons back from JSON

`MatPlotLibNet.Geo`'s `GeoPolygonSeries` writes its own discriminator (`geo_polygon`) and its settings, but nothing
is registered to answer that discriminator, so a map is dropped whole when the JSON is read — the one series the
rest of this work left out. Its projection is the reason: `IGeoProjection` has 13 implementations, several with
their own construction parameters (`LambertConformal`'s two standard parallels, `Orthographic`'s centre point), and
those need a shape of their own in the wire format before the series itself can be rebuilt. It waits for that shape.

### Series that refuse input that does not fit when they are built

A series takes its arrays when it is built and finds out that they do not fit only when it is drawn. Of 688 specs
made wrong on purpose and handed to the MCP server's reader, 24 passed it and threw while drawing: 3-D series with
arrays of different lengths, a 2-D histogram's bins, a stream plot's field. It waits for each series to check its input
when it is built, with a test for every refusal.

### Series that draw without the axes around them

A KPI tile draws its own picture, but the axes around it still draw ticks from 0.0 to 1.0 and a frame unless
`HideAllAxes()` is called on them. `Plt.OpsDashboard()` calls it on its tile axes; a mosaic built by hand has to call
it too. It waits for a series that can say it needs no axes, read by the axes when they draw.

### A legend entry that fits a state timeline

A state timeline draws each segment in the colour of its state, but its legend entry shows the series' one colour: on
the ops dashboard sample a blue swatch beside green, orange and red segments. The entry is the only place the series'
name appears, so it stays. It waits for a swatch drawn from the states, or an entry for each state.

### A Marimekko chart's table that names its columns

The table beside a `Marimekko` chart lists the points the chart draws. Its x values are the edges of the columns, with a
column of numbers for each segment: for three channels and two brands it reads x, Brand A, y2, Brand B, y2 over eight
rows, the edges at 0, 47.6, 85.7 and 100. The names of the columns, Retail, Online and Wholesale, stand under the
centres of the columns in the picture, and no point of the chart stands on a centre, so no row of the table is named
by them: a reader of the table alone cannot tell which edges bound which channel. Naming them needs a row for each
column, which the chart's own points do not give. It waits for a form of the table that has one.

### A calendar heatmap's table that gives each day's date

The table beside a `CalendarHeatmap` has a row for each cell and three columns: row, the weekday (Mon, Tue and so on);
column, the number of the week, counted from 0; and value. The date of the cell is not in it. `CalendarHeatmap` lays
the days out in a grid and hands the grid to a heatmap, so the chart travels as a heatmap of its cells, which does not
keep the dates it was laid out from. A reader works a date out from the week number, the weekday and the first day
shown, which the table does not say. It waits for the dates to travel with the cells, either as names that a
heatmap's cells can carry or as a series of the calendar's own.

### Violin density from a kernel estimate

A violin's half-width at each of 21 heights is the share of the sample within a twentieth of the range above and
below it. On 12 observations that outline has 3 to 6 bumps and pinches to no width inside the body, where a kernel
density estimate draws one smooth hump. The density curve and the ridgeline already use a Gaussian kernel estimate;
moving the violin to it changes the picture of every violin, so it waits to be made as its own change.

### A survival chart's risk table and log-rank test

A Kaplan-Meier chart is read with the number of subjects still at risk under the plot, at regular times, and with a
log-rank test that says whether the curves differ by more than chance. `KaplanMeier` draws the curve, its Greenwood
confidence band and its censor marks, but not the risk table or the test. The table needs text lined up with the X
axis under the plot, and the test a statistic the library does not compute yet.

### More control charts

`ControlChart` draws the individuals chart of an I-MR pair and marks a value beyond a control limit, the first of the
Western Electric rules. The run rules 2 to 8 (Western Electric, Nelson), the moving-range chart that pairs with it,
and the charts of subgroups (X-bar and R, p, c) are each a verb or a setting of their own. They wait for someone who
needs them.

### A Q-Q plot against other distributions

`QQPlot` compares a sample with the standard normal distribution. Another distribution (an exponential, Student's t,
one fitted to the data) needs its quantile function, which the library does not have; it waits for the one someone
needs.

### Parallel coordinates in each axis's own units

`ParallelCoordinates` scales every column to 0..1 by its own smallest and largest value, so dimensions in different
units share one vertical axis and the Y axis carries no ticks. Showing each column's own units needs ticks on every
dimension's line, which an axes with one Y axis cannot draw.

### Stacked-area layers in the legend and through MCP

`StackPlot` draws its layers as one series, so their names never reach the legend and a line added after it takes a
colour a layer already wears, and the MCP server refuses a stacked-area spec. `StreamGraph` draws each layer as a
series of its own and has neither problem. It waits for the stacked area to give each layer an entry and a colour of
its own.

### One radial scale for polar charts

A polar grid scales its rings to 1.1 times the largest radius of the polar series on the axes, while a polar line or
scatter draws itself against its own largest radius and a polar bar against 1.1 times its own, so the ring labels do
not read the data's radii and two series do not share a scale. The five rings stand at fifths of that scale, and
their labels are printed at three decimals, all on the 0° spoke: on the wind rose sample, whose largest bar is 14.1,
they read 3.102, 6.204, 9.306, 12.408 and 15.510 side by side, which runs together as one string over the east bar.
matplotlib puts its rings at round numbers and its labels at 22.5°. One rule for the grid and the series changes every
polar picture, and round-number rings and a place for the labels change them again, so they wait to be made as one
change.

### Stacked polar bars

A wind rose stacks the shares of each direction outward from the centre. Polar bars overlay instead, and each series
scales its radius to its own largest value, so stacking needs one radial scale first (the row above) and then a
stacking rule for polar bars, as bars have.

### Bars stacked on both sides of zero

A diverging stacked bar (a Likert chart) grows its positive layers up from zero and its negative layers down from zero.
A stacked bar chart adds every layer to one running sum from the first layer up, so a negative layer starts from the
sum of the positive ones. It waits for a second running sum for the negative layers.

### A waterfall's target

A variance waterfall shows a budget or a target beside each step. A waterfall marks its totals with `TotalIndices` and
draws them on zero in the total colour, but it has no target; it waits for a target for each step and a mark that
draws it.

### Two plots matplotlib has

`fill_betweenx` fills the area between two curves along Y; an area fills along X only, so it needs the orientation in
the area's geometry. `matshow` shows a matrix as a picture with square cells. A heatmap's cells fill the plot area, so
they are square only on a figure sized to the matrix: a 10 × 10 matrix's cells are 0.994 as tall as wide on a 600 × 600
figure, 0.696 on 500 × 350 and 0.552 on 900 × 500, and below about 250 px of figure height the margins stop scaling
with the figure. matplotlib's `matshow` keeps one scale for both axes, which needs an aspect setting the axes do not
have yet. The third plot this row named, `spy`, is done: `Spy`, among the charts in one call.

### Gradient fills

An area or a bar that fades from one colour to another, or to clear, is drawn with a gradient. Only a Sankey link
draws one today; the drawing interface every export shares has no gradient for an area or a bar. It waits for a
gradient there, drawn alike in SVG, PNG and PDF.

### Range frames

A range frame draws each axis line only as far as the data reaches. The spines can be hidden or moved
(`HideTopSpine`, `Theme.Minimal`), but a spine always runs the full length of the plot, and its settings have no
bounds. It waits for bounds on a spine.

### Annotations that move out of the way

Bar labels, pie labels and Sankey labels are spread apart from each other by a label layout, and the names at the ends
of lines by one of their own. An annotation is drawn exactly where it is anchored, over whatever is there. It waits
for annotations to take part in a layout that also knows the data and the legend.

### Arrows along a connected scatter

A connected scatter is `Plot` with a marker on each point. Showing which way time runs needs an arrow head on each
segment, and no series draws arrow heads along a line yet.

### A waffle chart

A waffle chart fills a grid of equal squares in proportion to each share; a pictogram repeats an icon once per unit. A
square marker is sized in points, not in data units, so markers do not tile a grid (measured: 7.35 px squares on a
46.5 px pitch), a heatmap draws no legend, and the markers are a fixed set of 12 shapes with no icon of your own. It
waits for marks sized in data units.

### Stem-and-leaf plot

A stem-and-leaf plot writes each observation's last digit beside its leading digits, one row per stem. The table
series could hold the rows, but it has no fixed-width font or cell alignment, so the leaves would not line up. It
waits for aligned columns of text.

### Calendar of events

A calendar of events puts a mark for each event inside the cell of its day. `CalendarHeatmap` colours a cell by a
value; marks inside a cell need sizes in cell units, which markers, sized in points, do not have.

### Word cloud

Words sized by their weight and packed without overlapping need a text-packing layout of their own.

### Chord diagram

Ribbons between arcs around a circle, the flows between groups, need a series of their own.

### Arc diagram

Nodes on a line joined by arcs above it need a series of their own.

### Icicle chart

A hierarchy drawn in rows by depth, each node as wide as its share of its parent: a layout beside the treemap and the
sunburst, which the hierarchical series do not have yet.

### Ternary plot

Three parts that sum to one, drawn on triangular axes. The library's axes are cartesian, polar or 3-D; triangular
axes are new.

### Piper diagram

A water chemist's chart of two ternary triangles and a diamond between them. It needs the ternary axes of the row
above first.

### Anchored VWAP

The volume-weighted average price counted from a bar you pick, such as an earnings day, drawn on the chart. `Vwap` and
its streaming form always count from the first bar.

### Volume profile

The volume traded at each price, drawn as bars beside the price chart. A histogram has no orientation, and the
right-hand axis carries lines and points only, so the bars cannot stand on the price axis yet (see More kinds of
series on a second axis).

### Renko

A brick for every fixed step the price moves, in columns that rise and fall, with time left out. It waits for a series
that turns prices into bricks.

### Kagi

One line that changes direction when the price reverses by a set amount and thickens or thins when it passes the last
high or low. A line has one width along its whole length.

### Point and Figure

Columns of X and O boxes, one box per price step. Markers are sized in points, not in price steps, so the boxes do
not tile.

### Map regions coloured by value

A choropleth colours each country or region by a value, with a colour bar; hexagon or H3 cells are the same thing on a
finer grid. `GeoPolygonSeries` paints every region in one colour, so it waits for a colour per region, read through a
colour map.

### Bubble, flow and cartogram maps

`MatPlotLibNet.Geo` projects and draws polygons. Data drawn on a map — points, bubbles or hexagon bins at a longitude
and latitude, lines from one place to another, regions resized by a value — needs the data projected with the map and
drawn in its coordinates, and no sample or helper does that yet. It stands next to the row above: both are a map layer
that carries data.

### Linked selection

A selection today is a rectangle handed to your callback, one chart at a time. Lighting the same rows in other charts
needs a row identity shared by series and charts and a way to send the selection to them; it waits for someone who
needs it.

### Step-through SVG

Animation is a GIF, PNG frames, PDF pages, or live frames sent over SignalR. One SVG file with a slider or a play
button that steps through frames without a server needs the frames inside the SVG and a script that shows them.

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

### A handler of your own for a chart's gestures

A chart session takes a callback for each kind of event today. One interface that a chart's events go to, for an
application that wants to handle them in one place, waits for an event those callbacks cannot answer.

### Several viewers as a designed feature

Two people watching one chart see each other's zoom and pan because SignalR sends every change to the whole group, and
the last change wins. A designed form needs a cursor per viewer and a rule for conflicting changes, and waits for a
setting where several people drive one chart.

### One verb per side that stacks a Y axis, not three

Adding a Y axis past the primary one means reaching for a different verb depending on how many already stand on
that side: `WithSecondaryYAxis` for the first one on the right, `WithOutwardYAxis(AxisSide.Right, ...)` for every
one after it, and the primary `Axes.YAxis` itself is a field of its own, in neither list. A caller has to know
which of the three applies; the library has to know it too, in two places that can drift apart (fixed 2026-10-26:
the render part's own offset computation for the first left-stacked slot forgot the primary axis' band entirely,
drawing its ticks on top of the primary's — `Axes.LeftYAxes`/`RightYAxes` hold every OUTWARD-stacked slot, nearest-
to-plot first, and `AxisStackingExtensions.StackedOffsets` turns that list into each slot's pixel offset, but the
primary axis' own band was added in beside the container rather than being the container's own first entry).

A single `WithAddRightYAxis`/`WithAddLeftYAxis` per side, with the primary axis modelled as that container's own
slot 0, would retire all three distinctions at once: call it once for the first axis past the primary, again for
the next, and the container stacks each past the one before it on its own — no "second" or "third" anywhere, and
the offset bug above has no special case left to omit. The margin the layout reserves for that side is then just
the sum of every axis' own band in the container, counted once however many axes it holds, instead of one rule for
the primary axis and a second, separately-summed rule for the rest. It also moves the primary axes' own drawing (today a
different code path than `CartesianSecondaryLeftYAxisPart`/`CartesianSecondaryYAxisPart`) onto the same part
classes the secondary axes already use — a wider change across serialization, the MCP server and existing tests,
and a design question of its own, not a drive-by.

### The Windows heads tested by CI

The CI runners are ubuntu. The WPF suite runs on Windows in the pre-push script and nowhere else, the Uno suite is run
by hand, and the MAUI suite needs a workload the runners do not install. It waits for a Windows job in the workflow.

### The matplotlib comparison run by CI

The fidelity suite compares the output with images matplotlib drew. It builds without a warning, and no workflow runs
it: it is run by hand when a change touches how something is drawn. Its reference images are already in the
repository. Not every test in it pins much: the waterfall test draws the steps 100, 30, -20, 40, -10 and 0, which peak
at 150, where the reference script draws a start of 100, the steps 100, 30, -20, 40 and -10 and an End bar of 240,
which peak at 250. The test passes on a root-mean-square pixel difference of 100, a structural similarity of 0.45 and a
colour distance of 140, where the defaults are 8, 0.92 and 10 (the run in matplotlib's current look gets more room
still), so it passes on two pictures that are not the same chart. It waits for a workflow step that runs it, and for the waterfall test to
draw the reference's values.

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

### Charts as sound

A chart turned into sound is a different medium from the pictures this library draws. The data table beside a chart is
its way to a reader who does not see it; see [[Accessibility]].

### A one-call connected scatter or fan chart

A connected scatter is already one call, `Plot` with a marker on each point, so it gets no verb of its own; its arrows
are a row above. A fan chart is a set of bands in one colour; the mechanism for that (`ColorGroup`) now exists, but
no verb asks for a fan chart yet.
