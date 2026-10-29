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
| **Done** | A third and fourth Y axis, outward-stacked two to a side | `WithOutwardYAxis` stacked a second axis past the first on either side — four scales total, two left and two right, each with its own range, ticks and series — and `WithAddRightYAxis` and `WithAddLeftYAxis` now stack as many as a chart needs. See [[Styling]]. |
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
| **Done** | A container for the Y axes | `WithAddRightYAxis` and `WithAddLeftYAxis`, called as often as a chart has axes, stack each axis past the one before it on its side, with no cap and no "second" or "third" in a name. The primary Y axis is the first axis of the left side, so every Y axis keeps its own range, ticks, colour, series and legend entry the same way, and a Y title stands 4 px from its tick labels on both sides, a distance a chart can set with `WithYAxisTitleGap`. See [[Examples]]. |
| **Done** | A legend placed where it covers the least data | `LegendPosition.Best`, the place a legend has when nobody names one, looks at the marks as drawn and stands where it covers the fewest, as matplotlib's `loc='best'` does; the classic theme keeps its upper right corner. See [[Styling]]. |
| **Done** | Annotations in the theme's text size | An annotation takes the theme's text size, can be moved a number of pixels from its point with `OffsetX` and `OffsetY`, and can be centred on it vertically with `VerticalAlignment`. See [[Examples]]. |
| **Done** | Turned tick labels given room sideways | A turned X tick label gets room beside the plot as well as below it, and a Y tick label is measured at its own rotation, so a crowded axis no longer runs past the edge of the figure. See [[Styling]]. |
| **Done** | A bar's value label stands beyond the bar's end | With `ShowLabels` a bar's value stands beyond its end in the direction the bar points in the data, vertical or horizontal, on an axis that runs forwards or backwards. See [[Examples]]. |
| **Done** | Annotations that move out of the way | An annotation with `AvoidOverlap` moves its text clear of the data, the legend and the other annotations, and draws a thin line back to its point. See [[Examples]]. |
| **Done** | Colour bar ticks at round numbers | A colour bar asks a tick locator for as many ticks as fit along its length, so a range of 0 to 11 reads 0, 2, 4, 6, 8 and 10. See [[Examples]]. |
| **Done** | A filled line contour that follows the axes' range | A filled contour fills the bands between its levels over the grid, and follows a limit or a zoom. See [[Chart Types]]. |
| **Done** | A density curve inside its own range | A `Kde` curve and its axes share one extent, three bandwidths past the sample, so the curve ends inside the plot. See [[Chart Types]]. |
| **Done** | A map's polygons back from JSON | A map keeps its projection and its features in the JSON and comes back whole, its holes included. See [[Chart Types]]. |
| **Done** | Series that refuse input that does not fit when they are built | A series whose arrays do not pair is refused when it is built or read, in one wording, and never when the chart is drawn. See [[MCP Server]]. |
| **Done** | Series that draw without the axes around them | A series says for itself that it needs no axes, so a KPI tile in a mosaic built by hand draws no ticks and no frame. See [[Examples]]. |
| **Done** | A legend entry that fits a state timeline | A state timeline's legend entry wears a stripe for each state the timeline draws. See [[Examples]]. |
| **Done** | Stacked-area layers in the legend and through MCP | A `StackPlot` lists its named layers in the legend, holds a colour for each, and the MCP server accepts it. See [[Examples]]. |
| **Done** | One radial scale for polar charts | The rings, lines, points, bars and heatmap of a polar axes read one scale, with rings at round numbers labelled at 22.5°. See [[Examples]]. |
| **Done** | Stacked polar bars | The polar bar series of an axes stand on one another when the bar mode is stacked, so a wind rose is one `PolarBar` call for each speed class. See [[Examples]]. |
| **Done** | Bars stacked on both sides of zero | Layers at or above zero grow up from zero and layers below it grow down, so a Likert scale is a stacked bar chart. See [[Examples]]. |
| **Done** | Map regions coloured by value | `Choropleth` colours each country by a value through a colour map, with a colour bar. See [[Chart Types]]. |
| **Done** | Bubble, flow and cartogram maps | `Points`, `Bubbles`, `HexBins`, `Flows`, `Cartogram` and `Dorling` put data on a projection. See [[Chart Types]]. |
| **Later** | A colour bar that follows the normaliser | A colour bar spaces its gradient and its ticks evenly in the value, whatever normaliser the series has. |
| **Later** | A neutral colour the theme owns | Reference lines, levels, trendlines and the connectors of the composed charts share one fixed grey, below 3 : 1 on five themes. |
| **Later** | A grid changed with WithGrid that follows the theme after JSON | A changed grid is written as it draws under the theme of that moment, so a theme set later does not restyle it. |
| **Later** | A relative rotation graph that always shows its centre | The plot ranges over the tail points only, so with data away from 100 it shows one quadrant and no crosshair. |
| **Later** | An inset built with the builder that keeps its axes settings | `AddInset` copies the series, title, labels, limits, spines and grid; the legend, tick locators, scales, overlays and colour bar stay behind. |
| **Later** | A PNG saved without the Skia package | Without `MatPlotLibNet.Skia`, `Save("chart.png")` writes SVG text into the file. |
| **Later** | A Marimekko chart's table that names its columns | The table keeps each column's edges and names its segments; the column names stand under the centres of the columns, where no point of the chart stands, so no row is named by them. |
| **Later** | A calendar heatmap's table that gives each day's date | The table names each cell's weekday and numbers its week column; the chart travels as a heatmap of its cells, which does not keep the dates it was laid out from. |
| **Later** | Violin density from a kernel estimate | A violin's outline counts the observations in a window around each of 21 heights; it is not a density estimate. |
| **Later** | A survival chart's risk table and log-rank test | `KaplanMeier` draws the curve, its confidence band and its censor marks; the number at risk under the plot and a test between the groups are not drawn. |
| **Later** | More control charts | The run rules beyond the first, the moving-range chart, and charts of subgroups (X-bar and R, p, c). |
| **Later** | A Q-Q plot against other distributions | `QQPlot` compares a sample with the normal distribution only. |
| **Later** | Parallel coordinates in each axis's own units | Each column is scaled to 0..1; an axis per column with its own ticks needs a scale per column. |
| **Later** | A waterfall's target | A budget marker beside each step; totals are marked with `TotalIndices`. |
| **Later** | Two plots matplotlib has | `fill_betweenx`, and `matshow`, whose square cells need an aspect setting. |
| **Later** | Gradient fills | An area or a bar that fades from one colour to another or to clear; only Sankey links draw a gradient. |
| **Later** | Range frames | An axis line that spans only the data's range; a spine always runs the full length of the plot. |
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
the camera. Polar axes carry lines, points, bars (stacked too) and heatmaps on one radial scale. See [[Advanced]] and [[Chart Types]].

### Axes, scales and ticks

Linear, log, symlog and date scales, a broken axis that leaves out a stretch of its range, a second axis on the right
or on top, and the tick locators and formatters that decide where the marks go and what they say. A limit you set is
the range drawn, as in matplotlib, and the plot area clips what lies outside it; a reversed limit draws the axis upside
down with all of its ticks. See [[Styling]] and [[Advanced]].

### A third and fourth Y axis, outward-stacked two to a side

`WithOutwardYAxis` stacked one more Y axis past the one before it on either side — four scales total, two on the left
(the primary axis and one past it) and two on the right, each with its own range, ticks, series and legend entries, the
way matplotlib moves a twin's spine outward (`ax.spines['right'].set_position(('outward', N))`). Four was also the
limit. `WithAddRightYAxis` and `WithAddLeftYAxis` now stack as many axes as a chart needs, and `WithOutwardYAxis` is
obsolete in their favour; the section
[A container for the Y axes](#a-container-for-the-y-axes), further down, says how. See [[Styling]].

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
coastlines and countries embedded in the package, so a map needs no download. A map axes has one projection that every
layer reads, a map comes back whole from JSON, and points, bubbles, hexagon bins, flows, a cartogram and a Dorling map put
data on it. See [[Chart Types]].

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

### A container for the Y axes

Every Y axis of a chart belongs to one container. The primary axis is the first axis of the left side, and each
further axis stacks outward past the one before it, on either side. `WithAddRightYAxis` and `WithAddLeftYAxis` add one
axis per call, as often as the chart has axes: there is no cap, no "second" or "third" in a name, and nothing for the
caller to count. On the left, the first axis added stands next to the primary one, which stays the axis nearest the
plot. It is matplotlib's repeated `twinx()` with the spine moved outward, in one verb. One builder has the same verbs
for every axis added: a label, limits, `Plot`, `Scatter`, `StreamingPlot`, `WithDirectLabel` and a colour.
`SetYAxisColor` colours an axis' ticks, tick labels and title on any axis, the primary one included, and the spine too
on the first axis of a side; an axis stacked past it draws no spine of its own.

Every Y axis draws the way the primary one does, with its own log or symlog scale, tick locator, minor ticks and a title
in math markup, and a line on a left-hand axis can carry its name at its end. The layout reserves exactly the room the
axes draw, so a left-hand title is no longer cut off at the edge of the figure. A Y title stands 4 px from its tick
labels on the left and on the right alike, matplotlib's `axes.labelpad`, and `WithYAxisTitleGap` sets another distance
for the whole chart; a title's own `Pad` adds on top. A browser draws the same SVG with the metrics of its own font, so
what it shows can differ from side to side by up to about 2 px. The JSON keeps every axis, whatever their number, and a
figure within the four axes 1.23.0 allowed writes the file that release wrote.

`WithSecondaryYAxis`, `WithOutwardYAxis` and the accessors and types that went with them, `Axes.SecondaryYAxis`,
`Axes.RightYAxes` and `Axes.LeftYAxes` among them, are obsolete: they still compile and draw what they drew, and each
compiler warning names what replaces it. Around the container, the MCP server checks every axis of a chart spec and
names the place it refuses, and a live chart session no longer ends for good on one event it cannot apply. See
[[Examples]] and [[Fluent Cheatsheet]].

### A legend placed where it covers the least data

`LegendPosition.Best`, the position a legend has when nobody names one, looks at the marks as the chart draws them
and stands in the one of ten places that covers the fewest, as matplotlib's `loc='best'` does. The places are tried in
matplotlib's order: upper right, upper left, lower left, lower right, right, centre left, centre right, lower centre,
upper centre and centre. A place is scored by what would stand under the legend's box: the vertices of a line that lie
inside it, the centres of points inside it, each bar or other box that overlaps it, and each path with a segment that
crosses it. The first place with the lowest score wins, and the search stops at one that covers nothing.

Everything the chart draws counts, a hidden series too, as in matplotlib, and so do the texts of annotations at their
points. It works on Cartesian, polar and 3-D axes; the legend of a map stands in the upper right corner. A position you
name is always kept, and the classic theme keeps matplotlib's classic default, the upper right corner. See [[Styling]].

### Annotations in the theme's text size

An annotation's text takes the theme's text size, as tick labels and the names at the ends of lines do; its `Font`
still overrides it. `OffsetX` and `OffsetY` move it a number of screen pixels from its point (`OffsetY` counts downward),
and `VerticalAlignment` (`Baseline`, `Center`, `Top` or `Bottom`) says which part of the text stands on the point; the
default is the baseline, as before. The labels of a radar chart, the percentages of a pie, the node names of a network
graph, a funnel's labels and a bar's value labels take the theme's text size in the same way. A slope graph's start
names are centred on their markers, at the size of its end names. See [[Examples]].

### Turned tick labels given room sideways

The layout measures an X tick label at the rotation it is drawn at, below the axis and beside the plot. The first
label of a bottom axis, turned and hung from its end, can stand out to the left of its plot and the last to the right of
it, and the margin, or the gutter between two plots, grows by that and the pad. A Y tick label is measured at its own
rotation. Whether a label turns depends on the width of the plot, and the width of the plot on the margins, so the layout
settles the sides in up to four passes, and stops when a pass moves them by less than 0.01 px. A figure whose labels do
not stand out sideways is laid out as before. See [[Styling]].

### A bar's value label stands beyond the bar's end

With `ShowLabels` set, a bar's value stands beyond the bar's end in the direction the bar points in the data: above the
end of a bar that rises and below the end of a bar that falls on a vertical bar, to the right of it or to the left of it on a
horizontal one. It does so on an axis that runs forwards and on one that runs backwards, so a bar below zero has its label
under its end, as matplotlib's `bar_label` puts it. The gap to the end is 4 px. See [[Examples]].

### Annotations that move out of the way

An annotation with `AvoidOverlap` set moves its text clear of what it would cover: the marks the chart drew, the
legend's box, the annotations that stay put and the ones already moved. It tries the text where it was anchored, then in
eight directions at one, two, three and four text heights from there, stays inside the plot, and takes the first place that
covers the least. When it moved more than 6 px it draws a thin line back to its point, unless it has an arrow of its own.
An annotation that does not set `AvoidOverlap` stays where it is anchored, as before. See [[Examples]].

### Colour bar ticks at round numbers

A colour bar asks a tick locator for its ticks, as an axis does, and takes as many as fit along its length: a vertical bar
one for every two lines of the tick font, a horizontal bar one for every three, never fewer than 2 or more than 9. The
calendar heatmap sample colours days from 0 to 11, and its bar reads 0, 2, 4, 6, 8 and 10, where it read 0.0, 2.2, 4.4,
6.6, 8.8 and 11.0. All the labels share one number format, a tick stands where its value is on the gradient, the bar of
a figure reads the same ticks as the bar of an axes, and the layout reserves room for the widest label the bar can
carry. A short bar is not crowded. The bar has no tick setting of its own. Every picture with a colour bar changes. See
[[Examples]].

### A filled line contour that follows the axes' range

`ContourSeries` with `Filled` set and `Contourf` fill the bands between the levels by one rule: from the lowest value to
the highest, over the points of the grid, with the lines as their edges. The fill stands where the grid stands and
follows the axes' range and the limits you set: under `SetXLim(1, 3)` the fill of a 5 × 4 grid used to span the plot
while its lines moved, and it now stops where the grid does. A cell with a value that cannot be drawn is left empty.
The lowest band of a `Contourf` used to cover the whole plot rectangle as well, so the picture of every filled contour
changes. See [[Chart Types]].

### A density curve inside its own range

A `Kde` curve is drawn over the sample from three bandwidths below the smallest value to three above the largest, and
its axes take that same extent, so one rule decides it and the tails fall to zero inside the plot. The density of 1, 2,
3, 4, 5, 6 and 30 in a figure of 500 by 350 pixels used to run 82.66 px beyond the plot on each side, into the margins
and past the edge of the figure. A bandwidth that is not a positive finite number is not used; Silverman's is. The axes of
every `Kde` picture change. See [[Chart Types]].

### A map's polygons back from JSON

A map (`GeoPolygonSeries`) writes its projection, with the numbers it was made with by their PROJ names (`lon_0`,
`lat_0`, `lat_1`, `lat_2`), and its features, as the id of a built-in Natural Earth set or as a GeoJSON FeatureCollection
with the holes kept, into the series' package data, and the package registers the reader that rebuilds it. A figure with
a map comes back from JSON as the picture it was. A process that reads JSON before it has used any type of the package
calls `GeoPolygonSeries.RegisterReader()` once. A 1.23.0 reader drops the map with the diagnostic for a series kind it
does not know, and the rest of the figure is intact. The MCP server does not list maps. See [[Chart Types]].

### Series that refuse input that does not fit when they are built

A series that cannot be drawn from the data it was given is refused when it is built, with an `ArgumentException` in the
library's wording ("Array lengths must match. Got 3 and 2."; for a grid, which needs one row for each y value and one
column for each x value, the sizes it has and the sizes the axes give). That covers the 3-D series, wind barbs, the polar
series, a pseudocolour mesh (one edge more than it has cells), triangle contours and colours, a Sankey link that names a
node that does not exist, a stream plot, a surface, a wireframe, a stack plot whose layer is shorter or longer than its x
values, and a 2-D histogram of fewer than one bin along an axis. A figure read from JSON builds each series through the
same verb, so a document whose arrays do not pair is refused when it is read. A probe that damages every array of every
shipped series (one place short, empty, absent, ragged or turned) and reads the JSON back found 88 figures that were
read and then threw while they were drawn; the same probe finds none now. The MCP server asks the library whether a series
fits and names the place where it stands, for example `$.subPlots[0].series[1]`, and carries no rule of its own. A
regression or a residual plot keeps its tolerance: what does not pair is skipped and reported through the chart
diagnostics. See [[MCP Server]].

### Series that draw without the axes around them

A series says for itself whether it needs the axes around it. A stat tile, a donut, a funnel, a gauge, a progress bar, a
bullet graph, a sparkline, a Sankey, a clustermap and a pair grid draw no grid, ticks or frame, as a radar, a pie, a
treemap, a table and a tree grid already did, so a KPI tile in a mosaic built by hand needs no `HideAllAxes()` (it still
works). The axes asks each series; it keeps no list of types. A test holds each answer to a measurement: a series that
says so draws the same marks under any limits. See [[Examples]].

### A legend entry that fits a state timeline

The legend entry of a state timeline is one entry, under the series' name, with a stripe for every distinct state in the
order the states first appear, each in the fill the timeline draws that state with: its colour, and the hatch an explicit
pattern or a stated condition gives it. On the ops dashboard sample the swatch was a blue square beside green, orange and
red segments; it now shows the fills of the states. See [[Examples]].

### Stacked-area layers in the legend and through MCP

A `StackPlot` with `Labels` lists each named layer in the legend, in the colour that layer is drawn in, and a click on
any of them hides or shows the whole stack. The series holds one slot of the colour cycle for each layer, so a line added
after a stack of three layers wears the fourth colour, as in matplotlib, and no longer a colour a layer already wears; a
pie, a donut and a funnel take one slot for each part in the same way. A stack with no layer names keeps one entry under
the series' name. The MCP server accepts a stacked-area spec (x values and layers, no y values). See [[Examples]].

### One radial scale for polar charts

A polar axes has one radial scale that its grid and every polar series read: lines, points, bars and heatmaps. The
rings stand at round numbers (a tick locator over the radius, sized to the radius in pixels), are labelled in one number
format, or by the axis' own formatter, at 22.5° so the labels stay clear of the bars of a wind rose, and a ring labelled
10 stands exactly where a radius of 10 is drawn, whichever kind of series draws it. The scale reaches 5 % beyond the
farthest radius, or exactly the limit you gave the axes; a radius below zero, or one that is not a number, is left out.
On the wind rose sample, whose largest bar is 14.1, the rings read 3.102, 6.204, 9.306, 12.408 and 15.510 side by side on
the 0° spoke; they now read round numbers. Every polar picture changes. See [[Examples]].

### Stacked polar bars

When the bar mode of a polar axes is stacked (`SetBarMode(BarMode.Stacked)`), its `PolarBar` series stand on one another,
wedge by wedge: each starts where the sum of the series before it ends, aligned by index, and the rings reach the top of
the stack. A wind rose with its speed classes stacked outward from the centre is one `PolarBar` call for each class. A
radius that is not drawn adds nothing, and one bar series alone is not a stack. The stacking is worked out when the chart
is drawn and written into no series, so the JSON is unchanged. See [[Examples]].

### Bars stacked on both sides of zero

A stacked bar chart keeps two running sums. A value at or above zero grows up from the sum of the layers at or above
zero before it, and a value below zero grows down from the sum of the layers below zero, so a diverging stacked bar (a
Likert chart, the answers that disagree below the middle line and the answers that agree above it) is a stacked bar
chart. A zero goes with the positives, and a value that is not a number adds to neither sum. The range of the axes takes
in every foot and end. See [[Examples]].

### Map regions coloured by value

`Choropleth` colours each country by a value through a colour map, and `WithColorBar()` reads the range of the values that
can be drawn. The values are joined to the built-in countries by their three-letter code (`ADM0_A3`: FRA, NOR, ...), or a
numeric property of the features (`POP_EST`, `GDP_MD`) is read, parsed invariantly; a country with no value is drawn in
the colour map's bad colour. `GeoPolygonSeries` takes `Values` (one for each feature), a `ColorMap` and a `Normalizer`,
and all three travel in the JSON. A map's ocean or land, which is a plain fill, backs no colour bar. Hexagon cells of the
H3 index are not drawn: H3 needs an index library that the package does not ship, and `HexBins` bins places into
hexagons on the map. See [[Chart Types]].

### Bubble, flow and cartogram maps

`Points` and `Bubbles` mark places by latitude and longitude (a bubble's area is in proportion to its value, the largest
400 square points, as a scatter's size is), `HexBins` bins places into hexagons in the plane of the map, `Flows` draws a
line along the great circle for each `GeoFlow` as wide as its quantity and cut where it crosses the antimeridian,
`Cartogram` resizes each country so that its area is in proportion to its value without moving its centre, and `Dorling`
puts a bubble at the centre of each country. A place the projection cannot place, such as the far side of an orthographic
globe, is left out, and a call that is refused leaves the axes as it was. The cartogram is a non-contiguous one; the
contiguous methods are iterative field algorithms. See [[Chart Types]].

## What is still to come

### A colour bar that follows the normaliser

A colour bar's gradient and its ticks are linear in the value, whatever normaliser the series has. A series with a log, a
power-law or a symmetric normaliser is drawn in its own colours, and the bar beside it spaces the same colours evenly. It
waits for a bar that places its gradient and its ticks through the series' normaliser.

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
