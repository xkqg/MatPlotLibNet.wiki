# Examples

What each release brought, shown in code: a section to each release, the newest first. Every block on this page is
written against the library as it is now and compiled by a test together with every other block of this wiki, so what
you copy from here builds. Each example says what you should see when you run it. The page starts at 1.19.0; the
[changelog](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md) says what every release changed and why,
including the fixes that ask nothing new of your code.

| Release | What it brought |
|---|---|
| [1.32.0](#1320) | Easier to start with: a project made from a template (`dotnet new install MatPlotLibNet.Templates`), a finance dashboard in one call (`Plt.FinanceDashboard`), a diagnostic that says which reason it is (`ChartDiagnostic.Id`, [every id with its words](https://xkqg.github.io/MatPlotLibNet/cookbook/diagnostics.html)), a `Save` that refuses an extension it cannot write (`MPL0026`), and a compiler that warns at two arrays of different lengths (`MPL0028`) and at a save the program cannot write (`MPL0021`, `MPL0022`). |
| [1.31.1](#1311) | Several charts on one page, and one chart for several viewers, components and threads: every figure hashes its SVG ids with a salt of its own, as matplotlib does (`RcParamKeys.SvgHashSalt` fixes it); a chart's script, legend, treemap and zoom act on their own chart and plot; one module mounts every pushed chart; live charts share one client and connection; a server keeps a chart while it is viewed; native controls let go of their feed off screen; a shipped colormap cannot be overwritten; `RcParamKeys.SvgFontType` keeps SVG text as text. |
| [1.31.0](#1310) | The gestures of a native chart chosen by you: a control's `ControllerFactory` takes the built-in gestures as a list you edit (`InteractionController.DefaultModifiers`), a gesture of your own that can take a built-in role, or a controller of your own that keeps the clicked point and the event handler working. |
| [1.30.0](#1300) | A figure drawn again draws only the axes that changed, every change to a figure reports itself (a value changed in place in an array too), and a live chart over SignalR is sent only the parts that changed (`SubscribeToParts`); the WPF, Avalonia and Uno controls replay every subplot that did not change, a GraphQL publish draws once, a draw writes nothing into the figure, and a voxel chart is drawn at its opacity; a style dresses the figure, a figure shown in the browser is let go of when its handle is disposed, a math label reads its arguments as TeX does, a date axis that runs past the year 9999 is drawn, every public interface can be mocked again, a Gantt chart names its rows, `InvertYAxis` turns an axis round, and an image keeps square cells with no seam in a PNG |
| [1.29.0](#1290) | Shapes on an axes in data coordinates (`AddPatch` with a rectangle, polygon, arrow, circle, ellipse, wedge or arc) and an axis that shows the primary's values in another unit (`Link` with `AxisTransform`); an `AddSubPlot` cell that comes back from JSON, an MCP spec of overlays alone, a top X axis that follows its own locator and scale, and translucent strokes and text kept in the SVG. |
| [1.28.0](#1280) | Stairs, line segments between two limits and the mesh of a triangulation (`Stairs`, `VLines`, `HLines`, `Triplot`); a new family of signal verbs that draws a sampled signal's power spectrum, cross spectrum and coherence, its magnitude, phase and angle spectrum and its correlation with itself or another (`Psd`, `Csd`, `Cohere`, `MagnitudeSpectrum`, `PhaseSpectrum`, `AngleSpectrum`, `Acorr`, `Xcorr`); contour labels that follow their line; text, a legend and an image on the figure itself; the zoom of an inset marked on its parent; and a spectrogram that puts a tone in the row of its own frequency. |
| [1.27.0](#1270) | A word cloud, a chord diagram, a ternary plot and a Piper diagram; linked selection, so a brush on one chart lights the same rows on the others; an animation as one SVG with a slider and a play button; one handler for everything a viewer does, cursors for several viewers of one chart, and a live chart that sends its own gestures; Home that returns to the first view and a MAUI chart that a finger works; streaming forms for 57 of the 59 indicators, and transfer entropy over a rolling window with the Kraskov estimate; the Windows heads built and tested by CI. |
| [1.26.0](#1260) | A waffle chart, a calendar of events, Point and Figure, Renko and Kagi charts, fills that fade, arrows along a connected scatter, range frames, `FillBetweenX` and `MatShow` with an aspect, an icicle chart, an arc diagram, a stem-and-leaf plot and a target on each waterfall bar; parallel coordinates with a scale on each column, a spine's ticks that stand on the spine, a Sankey diagram that blends in a PNG and a PDF, ids of their own for every subplot and `SvgIdPrefix` for several figures on one page. |
| [1.25.0](#1250) | A Q-Q plot against an exponential, uniform, log-normal or Student t distribution, or your own (`ProbabilityPlot`); the number at risk and the log-rank test under a survival curve (`RiskTable`); the other control charts and Nelson's eight tests (`ShewhartChart`); an anchored VWAP and a volume profile; a colour bar whose ticks stand where the normaliser puts the colours, a theme-owned neutral grey, a grid change that follows the theme, an inset built where it stands, a light with a strength of its own, and a relative rotation graph that shows its centre; `Save` to `.png` or `.pdf` without the Skia package refused instead of writing SVG. |
| [1.24.0](#1240) | Any number of Y axes on either side from two verbs, `WithAddRightYAxis` and `WithAddLeftYAxis`, each axis with its own range, ticks, colour, series and legend entry; a Y axis title the same 4 px from its tick labels on both sides, changed with `WithYAxisTitleGap`; the older second-axis and outward-axis verbs replaced by them; a legend that stands where it covers the fewest marks, annotations in the theme's text size that can be moved by pixels or out of the way of the data, bar value labels beyond the bar's end, and turned tick labels given room beside the plot; bars stacked on both sides of zero and polar bars that stack on one radial scale, colour bar ticks at round numbers, a filled contour that follows the limits, the layers of a stack plot named in the legend, series refused when they are built and not when they are drawn, and maps coloured by a value, with points, bubbles, hexagon bins, flows, a cartogram and a Dorling map, that come back from JSON. |
| [1.23.0](#1230) | A third and fourth Y axis, stacked outward two to a side, each keeping any series kind through JSON and its own share of zoom/pan/Home; technical indicators take one `OhlcvBars` value instead of separate high/low/close/open/volume arrays. |
| [1.22.0](#1220) | Series that share one colour instead of each taking the next one: a Kaplan-Meier curve's confidence band and censor marks, and two new verbs, `Raincloud` (a half violin, a box and a group's raw points in one colour) and `Horizon` (a signed series folded into bands of two hues). |
| [1.21.0](#1210) | Every chart type and every axes setting back from JSON as itself: a treemap's, sunburst's, dendrogram's and clustermap's trees, a Sankey's nodes and links, a polar chart's data, a tree grid's rows, a streaming chart's points, a planar 3-D bar, and an axes' Z axis, 3-D pane colours and tooltip switch. The MCP server lists and accepts all eight chart types it had refused by name. |
| [1.20.0](#1200) | Fifteen charts in one call each (lollipop, dumbbell, Pareto, slope graph, dot plot, parallel coordinates, Marimekko, ridgeline, Q-Q plot, Kaplan-Meier, bump chart, control chart, stream graph, calendar heatmap, spy plot), a figure that comes back from JSON as the picture it was, NaN as the one missing value, a PNG drawn at the figure's dpi, and horizontal bars, log-axis bars and waterfall totals that draw what they say. |
| [1.19.0](#1190) | A line named where it ends instead of in the legend, an axis coloured to match its line in one call, and secondary axes that take their tick settings, keep their colours through JSON, answer a legend click and report their own values. |

## 1.32.0

The library is easier to start with. A project starts from a template, a diagnostic says which reason it is (`ChartDiagnostic.Id` holds an id that stays the same
when the words of a message are improved, and the cookbook's diagnostics page lists every id with its words), a save of a format
nobody writes is refused, and the compiler warns at the two mistakes that used to fail only when the program ran.

### Added

**Tell one reason from another by its id.** A period axis (one over the frequency) cannot show a range that crosses 0, so it draws
no ticks, and the library says so:

<!-- example: diagnostic-id -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Diagnostics;
using MatPlotLibNet.Models;

var ids = new List<string?>();
void Collect(ChartDiagnostic diagnostic) => ids.Add(diagnostic.Id);

ChartDiagnostics.Emitted += Collect;
try
{
    Plt.Create()
        .AddSubPlot(1, 1, 1, ax => ax
            .Plot([-2.0, 0, 2], [1.0, 4, 9])
            .SetXLim(-2, 2)
            .WithAddBottomXAxis(period => period.SetXLabel("period").Link(AxisTransform.Reciprocal())))
        .ToSvg();
}
finally
{
    ChartDiagnostics.Emitted -= Collect;
}
Console.WriteLine(string.Join(", ", ids));
```

![A line through three points from -2 to 2, with a period axis below it that has its line and its label but no ticks](images/period_axis_across_zero.png)

You should see `MPL0001`: the linked axis draws no ticks, and the rest of the chart is written.

**Draw a finance dashboard in one call.** `Plt.FinanceDashboard` takes the bars and lays out the candles, the volume beneath them and
a panel for each indicator you add, all on one date axis:

<!-- example: finance-dashboard -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Indicators;
using MatPlotLibNet.Rendering.TickFormatters;
using MatPlotLibNet.Styling;

const int days = 60;
double[] open = new double[days], high = new double[days], low = new double[days], close = new double[days], volume = new double[days];
DateTime[] dates = new DateTime[days];
double price = 100;
for (int i = 0; i < days; i++)
{
    double change = (i % 7 - 3) * 0.9 + (i % 3 - 1) * 0.6 + (i % 24 < 14 ? 0.7 : -0.9);
    open[i] = price;
    price += change;
    close[i] = price;
    high[i] = Math.Max(open[i], close[i]) + 1.2 + i % 4 * 0.3;
    low[i] = Math.Min(open[i], close[i]) - 1.2 - i % 5 * 0.3;
    volume[i] = 60_000 + i % 9 * 9_000;
    dates[i] = new DateTime(2026, 1, 5).AddDays(i);
}

Plt.FinanceDashboard(OhlcvBars.Ohlc(open, high, low, close).WithVolume(volume))
    .WithTitle("ACME Corp — 60 Day")
    .WithDates(dates)
    .Overlay(new BollingerBands(close, 20))
    .AddPane(new Rsi(close, 14), ax => ax
        .SetYLabel("RSI")
        .SetYLim(0, 100)
        .AxHLine(70, l => l.LineStyle = LineStyle.Dashed)
        .AxHLine(30, l => l.LineStyle = LineStyle.Dashed))
    .AddPane(new Macd(close), ax => ax.SetYLabel("MACD"))
    .ConfigureVolume(ax => ax.SetYTickFormatter(new EngFormatter()))
    .Build()
    .WithSize(1200, 1000)
    .Save("finance_dashboard.svg");
```

![The candles of sixty days with Bollinger Bands over them, the volume beneath, then an RSI panel and a MACD panel, all on one date axis](images/finance_dashboard.png)

You should see the candles with the bands over them, a bar of volume under each candle, and below those an RSI panel and a MACD
panel; the four panels share one axis of dates, so a pan or a zoom of the price panel moves all of them, and the bars stand side by
side with no gap for a weekend.

**Start a project from a template.** Install the templates once, then make a project that restores, builds and draws a chart as it is:

```bash
dotnet new install MatPlotLibNet.Templates
dotnet new mpl-console -n MyChart
cd MyChart
dotnet run
```

You should see a project folder named `MyChart`, and after `dotnet run` the files `chart.svg` and `chart.png` beside the program. The other templates
are `mpl-wpf` (a window with an interactive chart), `mpl-blazor` (a page with a chart) and `mpl-blazor-live` (a page whose chart every open window
sees move); a project name with hyphens in it works.

**A save the library cannot write is refused, with its id.** `Save` writes SVG and JSON, and PNG and PDF when the program references
`MatPlotLibNet.Skia`, which it now loads by itself; it no longer writes SVG text under the name of a format it does not know:

<!-- example: save-refuses-jpg -->
```csharp
using MatPlotLibNet;

try
{
    Plt.Create().Plot([1.0, 2, 3], [2.0, 4, 3]).Save("chart.jpg");
}
catch (InvalidOperationException refusal)
{
    Console.WriteLine($"{refusal.HelpLink}: {refusal.Message}");
}
```

You should see `MPL0026` and a sentence that names `.jpg` and the formats that are written; no file `chart.jpg` is made, and a file of that name
that was there stays.

**The compiler warns at two arrays that do not pair.** The core package carries an analyzer, so a project that references it gets this with no
second package. It marks the second array of a call whose two arrays are written with their length, in the words the call is refused in when it
runs, and it marks a `Save` whose extension the program cannot write:

```text
Plt.Create().Plot([1.0, 2, 3], [1.0, 2]);          // warning MPL0028: x has 3 values and y has 2; there must be one value of y for each value of x.
Plt.Create().Plot([1.0, 2], [3.0, 4]).Save("a.png"); // warning MPL0021, while the project does not reference MatPlotLibNet.Skia
```

You should see each warning in the error list under the line it marks, with a link to the [diagnostics page](https://xkqg.github.io/MatPlotLibNet/cookbook/diagnostics.html);
an array held in a variable is never judged, so the warning stands only where the call would be refused.

## 1.31.1

Several charts share one page. Every part of a figure writes its SVG ids under a prefix of its own, followed by a hash of what the
id defines and of a salt, as matplotlib makes the ids of its SVG: the chart's id when the picture is of a chart (published under it,
or a figure with a `ChartId`), else one of the figure's own. Two figures never define the same id, so neither clips the other or names
the other's title, and a chart built anew for every publish writes the ids it wrote before, so a live viewer is sent only what changed.
To have the same figure write the same bytes on every run, fix the salt with `RcParamKeys.SvgHashSalt`, matplotlib's `svg.hashsalt`.

### Fixed

**Two charts on one page keep their own ids.** The first chart of a page:

<!-- example: two-charts-one-page -->
```csharp
using MatPlotLibNet;

string revenue = Plt.Create().WithTitle("Revenue").Plot([1.0, 2, 3], [2.0, 4, 3]).ToSvg();
```

![The revenue line through three points under its title, the first of the two charts of the example](images/two_charts_one_page.png)

The second chart of the same page, and the ids the two share:

<!-- continues: two-charts-one-page -->
```csharp
string costs = Plt.Create().WithTitle("Costs").Plot([1.0, 2, 3], [3.0, 1, 2]).ToSvg();

static string[] Ids(string svg) => [.. System.Text.RegularExpressions.Regex.Matches(svg, "id=\"([^\"]+)\"").Select(m => m.Groups[1].Value)];
Console.WriteLine(Ids(revenue).Intersect(Ids(costs)).Count());
```

![The costs line through three points under its title, the second chart of the example, on the same page as the first](images/two_charts_one_page_costs.png)

You should see `0`: no id of the revenue chart is an id of the costs chart. Under a fixed salt
(`RcParams.Default.Set(RcParamKeys.SvgHashSalt, "my-site")`) the count is still `0`, and drawing the same figure twice writes the
same bytes.

**Live charts on one page share one connection.** Hand every `MplLiveChart` the one client: it keeps one connection to the hub,
joins each chart once however many components show it, and leaves a chart on the server when the last component that shows it goes.
Each component keeps its own updates.

```razor
@inject IChartSubscriptionClient Shared

<MplLiveChart ChartId="sales" Client="Shared" />
<MplLiveChart ChartId="costs" Client="Shared" />
```

**A colormap the library ships keeps its name.** A map of your own is registered under its own name, and the name of a shipped map is
refused, as matplotlib refuses to overwrite a builtin:

<!-- example: shipped-colormap-name -->
```csharp
using MatPlotLibNet.Styling;
using MatPlotLibNet.Styling.ColorMaps;

ColorStop[] stops = [new(0, Colors.White), new(1, Colors.Navy)];
var brand = LinearColorMap.FromList("brand", stops);
try
{
    LinearColorMap.FromList("viridis", stops);
}
catch (ArgumentException refused)
{
    Console.WriteLine(refused.Message);
}
```

You should see that `'viridis'` is the name of a colormap the library ships, and every figure still draws the real viridis.

### Added

**The text of an SVG as text.** With `MatPlotLibNet.Skia` loaded, an SVG writes its text as the outlines of the glyphs, as
matplotlib's `svg.fonttype` `'path'` does. Set the font type to `"none"` and every text stays a `<text>` element, whatever packages
have loaded:

<!-- example: svg-text-as-text -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

using (Plt.Style.Context(new StyleSheet("text", new Dictionary<string, object> { [RcParamKeys.SvgFontType] = "none" })))
{
    string svg = Plt.Create().WithTitle("Revenue").Plot([1.0, 2, 3], [2.0, 4, 3]).ToSvg();
    Console.WriteLine(svg.Contains(">Revenue</text>"));
}
```

![The revenue line through three points under its title, the same chart as the first example of this release, its title kept as text](images/two_charts_one_page.png)

You should see `True`. Any value but `"path"` and `"none"` is refused when it is set.

## 1.31.0

A native chart's gestures are yours to choose. Each WPF, Avalonia, Uno and MAUI control has a `ControllerFactory`; by default it
makes the built-in controller with all fifteen gestures, so a control you leave alone behaves as before. What the factory is
given, an `InteractionContext`, is the figure, its layout, its toolbar and the sink every gesture goes into, so a controller of
your own works with the control's `DataPointClicked` and its event handler as the built-in one does. More on
[[Custom Interaction]].

### Added

**The built-in gestures as a list you edit.** `InteractionController.DefaultModifiers` returns the fifteen gestures in the order
they claim a pointer, a wheel or a key; take one out, put one of your own in its place or add one, and make the controller from
the list. Here the legend toggle is taken out and the wheel still zooms:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Interaction;
using MatPlotLibNet.Rendering;

var figure = Plt.Create().Plot([1.0, 2, 3], [2.0, 4, 3]).Build();
var layout = ChartLayout.Create(figure, [new Rect(0, 0, 400, 300)]);
var context = new InteractionContext(figure, layout, evt => evt.ApplyTo(figure));

var modifiers = InteractionController.DefaultModifiers(context);
modifiers.RemoveAll(m => m is LegendToggleModifier);
var controller = InteractionController.Create(context, modifiers);

controller.HandleScroll(new ScrollInputArgs(200, 150, 0, -1));
Console.WriteLine(modifiers.Count);
```

![The line through three points after one turn of the wheel in the middle of the plot: the axes show a narrower range around the middle point](images/gestures_without_legend_toggle.png)

You should see `14`, the gestures left, and the line zoomed in about the middle of the plot by the one turn of the wheel the
zoom claimed. On a control, the three lines that edit the list go into its `ControllerFactory`, which hands you the context.

## 1.30.0

1.30.0 cleans up the library, speeds it up and makes it object-oriented again; the speed shows most in a live chart. A figure
that is drawn again draws only the axes that changed since its last draw: every change reports itself (a property set, an
item added, an interaction, a point a stream appends, a value changed in place in an array you handed the figure), and over
SignalR a viewer that subscribes with `SubscribeToParts` is sent only the parts that changed. Each step of the clean-up was
measured before and after by the processor time of the process, and nothing measured takes more CPU than in 1.29.0 beyond the
spread of the measurement apart from the parse of a label that holds math, which now builds the boxes matplotlib's layout places.
What the release removed, and
what takes its place, is on [[Migrating to 1.30.0]].

### Added

**A style dresses the figure.** A figure built under `Plt.Style.Use` or `Plt.Style.Context`, with no theme of its own, wears the
style's background, grid, line width and text.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Styling;

Figure figure;
using (Plt.Style.Context(StyleSheet.Ggplot))
    figure = Plt.Create().Plot([1.0, 2, 3], [2.0, 4, 3]).Build();

Console.WriteLine(figure.Theme.AxesBackground.ToHex());
```

![A blue line through three points over the light grey axes background of the ggplot style, with a white grid and the figure around the axes left white](images/ggplot_axes_background.png)

You should see `#E5E5E5`, the grey of ggplot's axes; the figure around them stays white, as in matplotlib's `ggplot` style.

**A figure shown in the browser is let go of.** Dispose the handle `ShowAsync` returns when the chart is done with, and the server
lets the figure go.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Interactive;

using (var shown = await Plt.Create().Plot([1.0, 2, 3], [2.0, 4, 3]).Build().ShowAsync())
{
    shown.Figure.Title = "Updated";
    await shown.UpdateAsync();
}   // the server lets the figure go: its page is no longer served

Console.WriteLine("shown, updated and let go of");
```

![A blue line through three points under the title Updated](images/browser_figure_updated.png)

You should see the chart open in the browser with the title `Updated`, and `shown, updated and let go of`.

**A colour bar and the rings of a polar axes take a locator of their own.** A bar given a `ColorBar.Locator` names every tick that
locator places inside its range, and a polar axes whose radial axis was given one (`SetYTickLocator`) draws its rings at that
locator's ticks, as matplotlib's do.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Rendering.TickLocators;

var figure = Plt.Create()
    .AddSubPlot(1, 2, 1, ax => ax
        .Heatmap(new double[,] { { 0, 10 }, { 15, 20 } })
        .WithColorBar(cb => cb with { Locator = new MultipleLocator(5) }))
    .AddSubPlot(1, 2, 2, ax => ax
        .PolarPlot([10.0, 10, 10], [0.0, 1, 2])
        .SetYTickLocator(new MultipleLocator(3)))
    .Build();

Console.WriteLine(string.Join(", ", figure.SubPlots[0].ColorBar!.Locator!.Locate(0, 20)));
```

![A two by two heatmap whose colour bar is ticked at 0, 5, 10, 15 and 20, beside a polar axes whose rings stand at 3, 6 and 9](images/polar_rings_and_colorbar.png)

You should see `0, 5, 10, 15, 20`, the ticks the bar names; the polar axes beside it is ringed at 3, 6 and 9.

**A polar axes reaches below zero, and takes an origin of its own.** A radius below zero is drawn, and `SetROrigin` puts another
radius at the centre, as matplotlib's `set_rorigin` does; an origin below the low end leaves a hole there, bounded by an inner
spine.

```csharp
using MatPlotLibNet;

var figure = Plt.Create()
    .AddSubPlot(1, 2, 1, ax => ax.PolarPlot([-20.0, -10, -3], [0.0, 2, 4]))
    .AddSubPlot(1, 2, 2, ax => ax.PolarPlot([1.0, 5, 9], [0.0, 2, 4]).SetROrigin(-3))
    .Build();

Console.WriteLine(figure.SubPlots[1].ROrigin);
```

![Two polar axes side by side: the left one holds radii from -20 to -3 and runs from the centre outwards, the right one holds radii from 1 to 9 around an open hole in the middle bounded by an inner circle](images/polar_rorigin.png)

You should see `-3`. The left axes runs from -20.85 at the centre to -2.15 at the edge; the right one runs from 0 to 9.4 around a
hole that stands for the radii from -3 to 0.

**A Gantt chart names its rows, an axis turns round from the builder, and an image keeps square cells.** `Gantt` names its rows by
its tasks, the first on top:

```csharp
using MatPlotLibNet;

Plt.Create()
    .WithTitle("Release plan")
    .AddSubPlot(1, 1, 1, ax => ax
        .Gantt(["Design", "Build", "Test", "Ship"], [0.0, 3.0, 8.0, 11.0], [3.0, 8.0, 11.0, 13.0])
        .SetXLabel("day"))
    .Save("gantt_release_plan.svg");
```

![A Gantt chart titled Release plan: four bars step down and to the right, Design from day 0 to 3 at the top, then Build, Test and Ship, which ends on day 13](images/gantt_release_plan.png)

`InvertXAxis()` and `InvertYAxis()` turn an axis round and a second call turns it back, and `WithXTickLabelsOnTop()` stands the X
tick labels along the top:

```csharp
using MatPlotLibNet;

Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax.Plot([1.0, 2.0, 3.0], [10.0, 20.0, 15.0]).InvertYAxis().WithXTickLabelsOnTop())
    .Save("inverted_labels_on_top.svg");
```

![A line through three points whose Y axis is turned round, so 10 stands at the top and 20 at the bottom, with the X tick labels along the top edge](images/inverted_labels_on_top.png)

`SetAspectAuto()` stretches an image, which keeps square cells under the matplotlib themes, over the plot:

```csharp
using MatPlotLibNet;

double[,] cells = { { 1, 2, 3, 4 }, { 5, 6, 7, 8 } };
Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax.Image(cells).SetAspectAuto())
    .Save("image_filling_the_plot.svg");
```

![An image of two rows of four cells, from dark purple at the top left to yellow at the bottom right, stretched to fill the whole plot instead of keeping its cells square](images/image_filling_the_plot.png)

**The cells of the H3 index on a map.** `H3Bins(latitudes, longitudes, resolution)` counts places into the cells of Uber's H3 index
at one resolution, from 0 (122 cells over the globe) to 15 (under a metre), and colours each cell by how many places it holds;
`H3Cells(values)` colours the cells you name by their index (`8928308280fffff`). A cell that crosses the antimeridian is cut there,
and one that goes round a pole is closed along it.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Geo;
using MatPlotLibNet.Geo.Data;
using MatPlotLibNet.Geo.Projections;
using MatPlotLibNet.Styling;
using MatPlotLibNet.Styling.ColorMaps;

var coast = NaturalEarth110m.Coastlines().SelectMany(line => line.Geometry.PositionRings).SelectMany(ring => ring).ToArray();
double[] lat = [.. coast.Select(p => p.Lat)];
double[] lon = [.. coast.Select(p => p.Lon)];

Plt.Create()
    .WithTitle("Coastline points in each H3 cell at resolution 1")
    .WithSize(1000, 560)
    .AddSubPlot(1, 1, 1, ax => ax
        .WithProjection(GeoProjection.Robinson)
        .Ocean(Color.FromHex("#dfeaf5"))
        .Land(Color.FromHex("#cfcfcf"))
        .H3Bins(lat, lon, 1, cells => cells.ColorMap = ColorMaps.Viridis)
        .WithColorBar()
        .WithLegend(visible: false))
    .Save("h3_bins.svg");
```

![A grey world map on a pale blue ocean with the H3 cells along every coast coloured by how many coastline points each holds, the most in the Canadian Arctic, the cells at the antimeridian cut at the edge of the map and the Antarctic cells closed along the pole](images/h3_bins.png)

**Countries resized by a value that still meet at their borders.** `ContiguousCartogram(values)` resizes the countries as
`Cartogram` does, but bends them so that they still meet: a country of many people grows and pushes its neighbours aside, a country
of few shrinks, and a border two countries share stays one line.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Geo;
using MatPlotLibNet.Geo.Data;
using MatPlotLibNet.Geo.Projections;
using MatPlotLibNet.Styling;

var populationOf = NaturalEarth110m.Countries()
    .Where(country => country.NumberOf("POP_EST") > 0)
    .ToDictionary(country => country.Properties["ADM0_A3"], country => country.NumberOf("POP_EST"));

Plt.Create()
    .WithTitle("Population — the countries resized, still meeting at their borders")
    .WithSize(1000, 560)
    .AddSubPlot(1, 1, 1, ax => ax
        .WithProjection(GeoProjection.Robinson)
        .Ocean(Color.FromHex("#dfeaf5"))
        .ContiguousCartogram(populationOf, s => { s.Color = Color.FromHex("#d95f02"); s.StrokeColor = Colors.White; })
        .WithLegend(visible: false))
    .Save("cartogram_contiguous.svg");
```

![A world map on a pale blue ocean with the countries in orange resized by their population and still meeting at their borders: India and China swollen across Asia, Europe and Africa beside them, Russia, Canada and Australia thinned to ribbons](images/cartogram_contiguous.png)

Every country with a share large enough to draw ends within 1 % of the area its population asks for, but for a country a few cells
across the lattice the flow runs on (Mongolia ends within 10 %).

### Changed

**Only what changed is drawn again, and only that is sent.** Two panels, the data of the upper one changed in place between two
draws: the second draw draws the upper axes and hands out the lower one as the first draw made it, and the picture is what a draw
from scratch would give.

```csharp
using MatPlotLibNet;

double[] hours = [0, 1, 2, 3, 4, 5];
double[] load = [41, 44, 52, 49, 58, 61];
double[] queue = [3, 2, 4, 3, 5, 4];

var figure = Plt.Create()
    .WithSize(800, 600)
    .AddSubPlot(2, 1, 1, ax => ax.Plot(hours, load).WithTitle("Load (%)"))
    .AddSubPlot(2, 1, 2, ax => ax.Plot(hours, queue).WithTitle("Queue"))
    .Build();

string before = figure.ToSvg();
load[^1] = 66;                     // changed in place: no setter, and the next draw still sees it
string after = figure.ToSvg();     // the upper axes is drawn again, the lower one is handed out as it was

Console.WriteLine(before == after ? "unchanged" : "the load panel changed");
```

![Two charts one above the other: the load in percent over six hours, rising to 66 at the last hour, above the queue length over the same hours](images/load_panels.png)

You should see `the load panel changed`.

Over SignalR, a browser that subscribes with `SubscribeToParts` instead of `Subscribe` receives the whole document once, every
drawn part in a `<g data-mpl-part="…">` group, and then `UpdateChartParts` with only the parts that changed. The Blazor, React,
Vue and Angular clients do this already.

```js
import { mountSvg } from "/charts-hub/mount-svg.js";

connection.on("UpdateChartSvg", (chartId, svg) => mountSvg(host, svg, connection));   // the whole document, in parts
connection.on("UpdateChartParts", (chartId, parts) => { /* parts.rootTag, parts.background, parts.overlay, parts.axes[i].markup */ });
await connection.invoke("SubscribeToParts", chartId);
```

**A patch takes a z-order, and turns about its centre or a point you give.** Under the matplotlib themes the grid stands over the
bars, fills, markers, spans and patches and under the lines (`axes.axisbelow` is `'line'`; the classic style puts it over the lines too).
A `ZOrder` you give a series wins, and a patch takes one too. A `Rectangle` turns about its anchor corner unless its `RotationPoint`
says otherwise, as matplotlib's `rotation_point` does: `RotationPoint.Center`, or `RotationPoint.At(point)` in data units.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models.Patches;
using MatPlotLibNet.Styling;

var figure = Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot([0.0, 1, 2, 3], [1.0, 3, 2, 4])
        .Bar(["a", "b", "c", "d"], [2.0, 1, 3, 2])
        .AddPatch(new Rectangle(new(1.2, 2.2), 0.6, 0.6)
            { FaceColor = Colors.White, EdgeColor = Colors.Black, ZOrder = 3, Angle = 45, RotationPoint = RotationPoint.Center })
        .ShowGrid())
    .Build();

var box = (Rectangle)figure.SubPlots[0].Patches[0];
Console.WriteLine($"{box.ZOrder}, {(box.RotationPoint.IsCenter ? "about the centre" : "about the corner")}");
```

![A line over blue bars, a grid over the bars, and a white square turned 45 degrees about its centre that stands over the line](images/patch_zorder_rotation.png)

You should see `3, about the centre`: the box stands over the line, the line over the grid, and the grid over the bars, though the
line was added first.

**A patch on a polar, ternary or 3-D axes.** Every axes draws its patches now, each placing the patch's data its own way: a polar
axes takes x as the angle in radians and y as the radius, a ternary axes places it in the triangle's frame, and a 3-D axes stands it
on a plane, `Z` along `ZDir`.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Models.Patches;

var figure = Plt.Create()
    .AddSubPlot(1, 2, 1, ax => ax
        .PolarPlot([1.0, 3.0, 5.0], [0.0, 1.0, 2.0])
        .AddPatch(new Rectangle(new(0.5, 2), 0.8, 1.5) { Label = "sector" }))
    .AddSubPlot(1, 2, 2, ax => ax
        .Plot3D([0.0, 4.0], [0.0, 4.0], [0.0, 4.0])
        .AddPatch(new Circle(new(2, 2), 1) { Z = 1, ZDir = ZDirection.X }))
    .Build();

var circle = figure.SubPlots[1].Patches[0];
Console.WriteLine($"{figure.SubPlots[0].CoordinateSystem}, {circle.ZDir} = {circle.Z}");
```

![A polar axes with a labelled sector patch beside a 3-D axes with a circle standing upright on a plane of the cube and a line running through the cube](images/patch_polar_and_3d.png)

You should see `Polar, X = 1`: the circle stands upright on the plane x = 1 of the cube.

### Fixed

**Five indicators follow the definitions pandas-ta and TA-Lib print.** The MACD's signal is the exponential mean of the MACD line,
the stochastic is the slow one (`%K` is the raw one averaged over three bars, `%D` the mean of that), the ADX line is Wilder's
smoothing of the directional index, and an Ichimoku draws its five lines at the places they are worked out. The raw `%K` is the
stochastic with a smoothing of 1.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Indicators;
using MatPlotLibNet.Styling;

double[] x = new double[80];
double[] close = new double[80];
double[] high = new double[80];
double[] low = new double[80];
for (int i = 0; i < 80; i++)
{
    x[i] = i;
    close[i] = 100 + 5 * Math.Sin(i / 4.0);
    high[i] = close[i] + 1;
    low[i] = close[i] - 1;
}

var bars = OhlcvBars.Hlc(high, low, close);
var raw = new Stochastic(bars, 14, 3, smoothK: 1).Compute();   // the raw %K, as before
var slow = new Stochastic(bars, 14, 3).Compute();               // the default: %K averaged over three bars

Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(x, close, s => s.Label = "close")
        .Indicator(new Ichimoku(bars) { Color = Colors.Red, CloudColor = Colors.Green }))   // Tenkan red; the cloud and its spans green
    .Save("ichimoku.svg");

Console.WriteLine($"{raw.K.Length} raw values of %K, {slow.K.Length} smoothed ones");
```

![A wave of closing prices with the red Tenkan line following it, the orange Kijun line flat at 100, the lagging Chikou line and a green cloud between the two spans that opens to the right of the prices](images/ichimoku.png)

You should see `67 raw values of %K, 65 smoothed ones`, and `ichimoku.svg` holds the five lines and the cloud between the two spans.

**Drawing a figure writes nothing into it.** A figure with interaction switched on used to come back from `ToJson` with switches its
author never set once it had been drawn; what a draw writes for the browser is now decided for each draw.

```csharp
using MatPlotLibNet;

var figure = Plt.Create()
    .WithLegendToggle()
    .Plot([1.0, 2, 3], [2.0, 4, 3], s => s.Label = "load")
    .Build();

string json = figure.ToJson();
_ = figure.ToSvg();   // writes the legend toggle into the SVG, and nothing into the figure

Console.WriteLine(figure.ToJson() == json ? "the figure is as its author left it" : "the draw changed the figure");
```

![A blue line through three points with a legend in the top right corner that names it load](images/legend_toggle_load.png)

You should see `the figure is as its author left it`.

**A math label reads its arguments as TeX does.** An argument without braces is one token, so `$a_\alpha$` is a subscript α; spaces
before an argument are skipped (`\dot x`), and `\$`, `\{`, `\}`, `\_`, `\%`, `\#` and `\&` write the character.

```csharp
using MatPlotLibNet;

string svg = Plt.Create().WithTitle(@"$a_\alpha$").Plot([1.0, 2, 3], [2.0, 4, 3]).ToSvg();

Console.WriteLine(svg.Contains("α") ? "the subscript is alpha" : "the subscript is a backslash");
```

![A line chart whose title is the letter a with the Greek letter alpha as its subscript](images/mathtext_subscript_title.png)

You should see `the subscript is alpha`.

**A date axis that runs past the year 9999 is drawn.** A plot that ends on the last day of the calendar failed the whole draw; the
ticks now stand only where there are dates.

```csharp
using MatPlotLibNet;

DateTime[] days = [new(9999, 12, 1), new(9999, 12, 31)];
string svg = Plt.Create().AddSubPlot(1, 1, 1, ax => ax.Plot(days, [1.0, 2.0])).ToSvg();

Console.WriteLine(svg.Contains("Dec") ? "drawn, with ticks in December 9999" : "no date ticks");
```

![A rising line whose X axis is ticked Dec 03, Dec 08, Dec 13, Dec 18, Dec 23 and Dec 28](images/dates_in_year_9999.png)

You should see `drawn, with ticks in December 9999`.

## 1.29.0

Shapes go onto an axes in data coordinates, and an axis can show the values of another in a unit of its own. `AddPatch` puts a
rectangle, a polygon, an arrow, a circle, an ellipse, a wedge or an arc on an axes, sized in the units of the data, so the shape
bends with the axes it stands on and counts in the automatic range. `Link` lets the top X axis, or a Y axis added with
`WithAddRightYAxis` or `WithAddLeftYAxis`, show the range of the primary axis written through a function and its inverse: a plot
in degrees Celsius carries a Fahrenheit axis, and a plot over frequency a period axis. A figure built with
`AddSubPlot(rows, cols, index)` keeps its cell through JSON.

### Added

**Shapes on an axes.** `AddPatch(patch)` adds a shape you make yourself, as matplotlib's `add_patch` does. There are seven, in
the `MatPlotLibNet.Models.Patches` namespace: `Rectangle`, `Polygon`, `Arrow`, `Circle`, `Ellipse`, `Wedge` and `Arc`. A corner,
a centre or a vertex is a point in data units, and an angle is in degrees, counter-clockwise. A patch is styled through its own
properties, before or after it is added: `FaceColor` (an `Arc` has none, as matplotlib refuses to fill one), `EdgeColor`,
`EdgeWidth`, `EdgeLineStyle`, `Hatch`, `HatchColor`, `Alpha` and `Label`. One of each kind, with a legend:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models.Patches;
using MatPlotLibNet.Styling;

Plt.Create()
    .WithTitle("Every kind of patch")
    .WithSize(900, 560)
    .AddSubPlot(1, 1, 1, ax => ax
        .SetAspect(1)
        .SetXLim(0, 15).SetYLim(0, 8)
        .AddPatch(new Rectangle(new(0.8, 0.8), 3, 1.6) { Angle = 15, FaceColor = Colors.Tab10Blue, Label = "Rectangle" })
        .AddPatch(new Polygon([new(5, 0.8), new(8, 0.8), new(8.4, 2.6), new(6.6, 3.6), new(4.8, 2.6)]) { FaceColor = Colors.Tab10Orange, Label = "Polygon" })
        .AddPatch(new Arrow(new(9.2, 0.9), 1.6, 1.2) { Width = 0.3, HeadWidth = 0.9, FaceColor = Colors.Tab10Green, Label = "Arrow" })
        .AddPatch(new Circle(new(2, 6.2), 1.2) { FaceColor = Color.FromHex("#D62728"), Label = "Circle" })
        .AddPatch(new Ellipse(new(5.8, 6.2), 3.6, 1.8) { Angle = 30, FaceColor = Color.FromHex("#9467BD"), Label = "Ellipse" })
        .AddPatch(new Wedge(new(9.6, 6.2), 1.4, 30, 150) { FaceColor = Color.FromHex("#8C564B"), Label = "Wedge" })
        .AddPatch(new Arc(new(13.6, 2.2), 2.4, 2.4) { Theta1 = 20, Theta2 = 250, EdgeWidth = 3, Label = "Arc" })
        .WithLegend())
    .Save("patch_kinds.svg");
```

![A turned blue rectangle, an orange pentagon, a green arrow pointing up and to the right and a black open arc along the bottom; a red circle, a purple turned ellipse and a brown wedge along the top; a legend at the upper right listing all seven by name, each beside a small rectangle in the shape's colours](images/patch_kinds.png)

`SetAspect(1)` makes a unit of x as long as a unit of y on the page, which is what makes the circle round: a patch is sized in
data units, so on axes that are not square a circle is an ellipse on the page. The arrow is matplotlib's `FancyArrow`: its sizes are
in data units too, the default shaft is 0.001 wide, and so the `Width` (here also the `HeadWidth`) is set to the scale of the data;
its tip stands one head length past the end point unless `LengthIncludesHead` is set. An arrow that points at something from a
text is still an annotation. The automatic range holds the whole of every shape, the farthest point of a curve included, and an
axes that holds nothing else frames its patches under the library's own themes (the matplotlib themes leave it at 0 to 1, as
matplotlib's `add_patch` does; set the limits there).

A label puts a patch in the legend, as a rectangle in the patch's own colours, after the rows of the series. A click on the legend
does not hide a patch, a label that starts with an underscore (`"_hidden"`) leaves it out, and an identical patch is listed once in a
figure legend. Only a Cartesian axes and an inset draw and list patches; a polar, 3-D or ternary axes does not (in 1.30.0 every
axes does).

Where this differs from matplotlib: patches and spans are drawn above the grid, where matplotlib draws the grid above them; under the library's own themes a
rectangle of no size still counts in the range and an axes of patches alone frames them; there is no
`zorder` for one patch; and the
legend lists the series first and the patches after them, where matplotlib lists them in the order they were added. (In 1.30.0 a
patch's `Alpha` replaces the opacity of its colours as matplotlib's does, a patch takes a `ZOrder`, a circle, ellipse, wedge or arc of negative size is mirrored as matplotlib's is, under the matplotlib themes the grid stands over patches and spans as matplotlib draws it and a patch given no edge width is edged at `patch.linewidth`, 1 point, the legend lists the series and the patches in the order they were added, a click on a patch's row hides and shows it (`Visible`), and under the matplotlib themes a figure legend lists every row of every subplot, as `fig.legend()` does.)

**Shapes on a log axis.** A patch is drawn through the transform of the axes it stands on. A straight edge stays straight between
its corners, and a curve is bent: the control points of its Bézier outline go through the log, as matplotlib draws them. The same
circle, rectangle and triangle on a linear and on a log X axis:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Models.Patches;

Plt.Create()
    .WithSize(860, 400)
    .TightLayout()
    .AddSubPlot(1, 2, 1, ax => ax
        .WithTitle("Linear X axis")
        .SetXLim(0, 12).SetYLim(0, 9)
        .AddPatch(new Circle(new(4, 6), 2.5))
        .AddPatch(new Rectangle(new(7, 1), 4, 2))
        .AddPatch(new Polygon([new(1, 1), new(5, 1), new(1, 4)])))
    .AddSubPlot(1, 2, 2, ax => ax
        .WithTitle("Log X axis")
        .SetXScale(AxisScale.Log)
        .SetXLim(0.8, 12).SetYLim(0, 9)
        .AddPatch(new Circle(new(4, 6), 2.5))
        .AddPatch(new Rectangle(new(7, 1), 4, 2))
        .AddPatch(new Polygon([new(1, 1), new(5, 1), new(1, 4)])))
    .Save("patches_log_axis.svg");
```

![Two plots with the same three shapes side by side: on the linear X axis on the left a round circle, a rectangle and a right triangle; on the log X axis on the right the circle is stretched out on its left side and narrow on its right, while the rectangle and the triangle keep their straight edges](images/patches_log_axis.png)

On the linear axis the circle is round. On the log axis the same circle, 1.5 to 6.5 along X, is long on its left, where a step in x
is a large step on the page, and short on its right, but the rectangle and the triangle only have their corners moved and keep
their straight edges. A coordinate a log axis cannot place (0 or below) stands far outside the axis, where matplotlib's log
scale puts it, and the outline is cut where it leaves the plot.

**The same values in another unit.** `Link(transform)` on the builder of the top X axis (`WithSecondaryXAxis`) or of a Y axis you add
(`WithAddRightYAxis`, `WithAddLeftYAxis`) makes it what matplotlib calls `secondary_xaxis` or `secondary_yaxis`. A linked axis has no
range and no series of its own: it takes the range and the scale of the primary axis and writes each value through an
`AxisTransform`. There are five: `Linear(scale, offset)`, `Reciprocal(numerator)`, `Logarithm(base)`, `Power(exponent)` and
`Of(forward, inverse)` for a pair of functions of your own. Each tick of the linked axis stands where the primary axis has the
value the tick maps back to, so the ticks of a Fahrenheit axis fall on round Fahrenheit numbers, and not on the Celsius ones:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;

double[] hour = [0, 3, 6, 9, 12, 15, 18, 21, 24];
double[] celsius = [3, 2, 1, 7, 14, 19, 17, 10, 6];

Plt.Create()
    .WithSize(760, 420)
    .AddSubPlot(1, 1, 1, ax => ax
        .WithTitle("A day's temperature in two units")
        .Plot(hour, celsius)
        .SetXLabel("Hour")
        .SetYLabel("Temperature (°C)")
        .WithAddRightYAxis(right => right
            .SetYLabel("Temperature (°F)")
            .Link(AxisTransform.Linear(1.8, 32))))
    .Save("linked_fahrenheit.svg");
```

![A line of the temperature over the hours of a day, rising from 1 to 19 and falling again, with a left axis in degrees Celsius from 0 to 20 and a right axis in degrees Fahrenheit from 35 to 65, both titled with their unit](images/linked_fahrenheit.png)

The left axis reads 0 to 20 °C and the right axis, linked with `AxisTransform.Linear(1.8, 32)`, reads the same heights in °F with a
tick at every 5 °F: the tick at 65 °F stands at the height of 18.3 °C on the left. The Celsius line is the only series; the right
axis holds none. The top X axis is linked the same way, and over a log axis it follows the scale, as below, where the period along
the top is the reciprocal of the frequency along the bottom:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;

double[] frequency = [1, 2, 5, 10, 20, 50, 100, 200, 500, 1000];
double[] gain = [1.00, 1.00, 0.99, 0.98, 0.93, 0.71, 0.45, 0.24, 0.10, 0.05];

Plt.Create()
    .WithSize(760, 440)
    .AddSubPlot(1, 1, 1, ax => ax
        .WithTitle("A low-pass filter, by frequency and by period")
        .Plot(frequency, gain)
        .SetXScale(AxisScale.Log)
        .SetXLabel("Frequency (Hz)")
        .SetYLabel("Gain")
        .WithSecondaryXAxis(top => top
            .SetXLabel("Period (s)")
            .Link(AxisTransform.Reciprocal())))
    .Save("linked_period.svg");
```

![A gain curve that falls from 1 to 0.05 over frequencies from 1 to 1000 Hz on a log axis along the bottom, and along the top a log axis of periods in seconds whose labels run from 10 to the power 0 at the left to 10 to the power minus 3 at the right](images/linked_period.png)

On a log primary axis the linked axis is a log axis too, with a tick at each power of ten of its own unit. A reciprocal turns the
order around, so the period falls from 1 s at the left, where the frequency is 1 Hz, to 0.001 s at the right, where it is 1000 Hz.

A linked X axis also stands below the plot: `WithAddBottomXAxis` stacks one under the primary X axis' tick labels and title, or at
a fraction of the plot's height from the bottom spine with `SetLocation` (matplotlib's `secondary_xaxis(-0.2)`). A link set on a
primary axis, which has nothing to link to, is reported in the figure's diagnostics. The builders refuse a series on a linked
axis; a figure or a spec written by hand that gives a linked axis a series draws the link. A transform that cannot place the range the primary axis
shows (a reciprocal across 0, a logarithm of 0 or below) leaves the linked axis without ticks and says why in the figure's
diagnostics; nothing throws while drawing. `Power` is defined on 0 and above (above 0 for a negative exponent). A link made with
`Linear`, `Reciprocal`, `Logarithm` or `Power` comes back from JSON and from a spec of the MCP server; one made with `Of` is code, so
it is not written and the axis reads back unlinked.

**A cell of a grid through JSON.** A figure built with `AddSubPlot(rows, cols, index)` comes back from JSON in the cell it was built
in: a figure whose grid has more than one cell writes a `subplot` field (the rows, the columns and the index) for each subplot, and
the 1.28.0 reader, which does not know the field, skips it. The buy and sell markers of `BuyAt` and `SellAt`, which were drawn and
never written, come back too.

**A spec of overlays alone.** The [MCP server](MCP-Server) draws a spec that holds no series when a subplot holds something of its
own to draw: a patch, a span, a reference line, an annotation, a trendline, a level, a Fibonacci retracement or a signal. A legend,
a colour bar, an axis break or a linked axis alone still describe series that are not there, and such a spec is refused as having
nothing to draw.

### Changed

**The top X axis follows its own settings.** A tick locator, a tick spacing, a log, symlog or date scale and minor ticks set on the
top axis (`SecondaryXAxis`) are drawn now; it drew the ticks of a linear axis whatever was set. A series on the top axis stands where
the primary Y axis puts it, on a log, symlog or broken Y axis too, where it was mapped linearly. A top axis that sets none of them
places its ticks as the bottom axis does along the plot's width under the default (matplotlib v2) theme, as matplotlib's `twiny`
does, and draws eight intervals under the library's own themes.

**A translucent colour keeps its opacity in the SVG.** A line, a grid line, the minor grid, a shape's outline, a hatch and a text in
a translucent colour were written as a bare hex colour, so they were opaque in the SVG and translucent in the PNG. The SVG now writes
`stroke-opacity` or `fill-opacity` beside them, and an opaque colour writes what it wrote.

**Minor ticks a log axis cannot place are left out.** The minor ticks one step below the first major tick of a log axis, and the ones
inside an axis break, were written into the SVG with `NaN` coordinates; they are skipped.

## 1.28.0

Four verbs draw what matplotlib calls `stairs`, `vlines`, `hlines` and `triplot`, and a new family of eight verbs draws a sampled
signal as what it is made of: how its power is spread over the frequencies, what two signals share, its magnitude, phase and angle in
one transform, and its correlation with itself or with another. A contour label turns along its line, a figure carries text, a legend
and an image of its own, and an inset can mark on its parent the area it shows. Nine rows of the [roadmap](Roadmap) are done in the
release, and three stay still to come.

### Added

**A staircase.** `Stairs(values, edges)` draws a value for each bin, held level from the bin's left edge to its right edge and
stepping to the next value where the bins meet, the way a histogram that has already been counted is drawn. The edges need not be
equally spaced and number one more than the values:

```csharp
using MatPlotLibNet;

double[] edges = [0, 10, 20, 30, 40, 50];
double[] counts = [3, 8, 14, 9, 4];

Plt.Create()
    .WithSize(860, 380)
    .TightLayout()
    .AddSubPlot(1, 2, 1, ax => ax
        .WithTitle("Outline")
        .Stairs(counts, edges)
        .SetXLabel("Order size")
        .SetYLabel("Orders"))
    .AddSubPlot(1, 2, 2, ax => ax
        .WithTitle("Filled down to 0")
        .Stairs(counts, edges, 0)
        .SetXLabel("Order size")
        .SetYLabel("Orders"))
    .Save("stairs_orders.svg");
```

![Two staircases of the same five bins, the left one a blue line that runs along the first bin and ends at the last, the right one filled down to zero with the same line along its top](images/stairs_orders.png)

Without a baseline the staircase is one line, with no drop to a baseline before the first edge or after the last. With a baseline it
is one filled area whose top edge is its only stroke, so no edge is drawn twice. The callback gets a `StairsParts` in which exactly
one of `Outline` and `Fill` is set, and it is the series on the axes. A missing value (NaN) is a gap in the line and in the fill, never
a zero, and a missing edge leaves out both bins that meet at it. Edges that do not number one more than the values are refused by
name before anything is drawn.

**Line segments between two limits.** `VLines(x, yMin, yMax)` draws a vertical segment at each x from one y to another, and
`HLines(y, xMin, xMax)` a horizontal one at each y. A limit given once serves every position, so `VLines([1, 2, 3], [0], [5, 6, 7])`
draws three segments from 0:

```csharp
using MatPlotLibNet;

double[] week = [1, 2, 3, 4, 5, 6];
double[] low = [12, 14, 11, 15, 13, 16];
double[] high = [18, 21, 17, 22, 19, 25];
double[] task = [1, 2, 3, 4];
double[] start = [0, 2, 3, 6];
double[] finish = [3, 5, 7, 9];

Plt.Create()
    .WithSize(860, 380)
    .TightLayout()
    .AddSubPlot(1, 2, 1, ax => ax
        .WithTitle("Daily temperature range")
        .VLines(week, low, high, line => { line.Label = "range"; line.LineWidth = 3; })
        .SetXLabel("Week")
        .SetYLabel("Temperature (°C)")
        .WithLegend())
    .AddSubPlot(1, 2, 2, ax => ax
        .WithTitle("Task schedule")
        .HLines(task, start, finish, line => line.LineWidth = 8)
        .SetXLabel("Day")
        .SetYLabel("Task"))
    .Save("segments_ranges.svg");
```

![On the left six vertical blue segments of different heights, one for each week, under the legend entry "range"; on the right four horizontal bars at the heights 1 to 4, each starting where the one below ends or later](images/segments_ranges.png)

However many segments there are, they are one line in one colour with one legend entry, and what the callback sets (the width, the dash
pattern, the label) is set for all of them. A segment with a position or an end that is missing or infinite is left out whole and the
segments around it stay parted. Unlike `AxVLine` and `AxHLine`, a segment runs from one value to another and not across the plot.

**The mesh of a triangulation.** `Triplot(x, y)` draws the edges of the triangles of a set of points, the lines that `Tripcolor` and
`Tricontour` fill and contour. Without triangles the points are triangulated by the rule `Tripcolor` uses, so the two draw one mesh,
and `triangles` takes your own as a flat list of point indices, three for each:

```csharp
using MatPlotLibNet;

double[] x = [0, 4, 8, 2, 6, 10, 5];
double[] y = [0, 1, 0, 3, 3.5, 3, 6];

Plt.Create()
    .WithTitle("Sensor mesh")
    .WithSize(640, 420)
    .AddSubPlot(1, 1, 1, ax => ax
        .Triplot(x, y, configure: line => line.Label = "mesh")
        .Scatter(x, y)
        .SetXLabel("East (m)")
        .SetYLabel("North (m)")
        .WithLegend())
    .Save("mesh_sensors.svg");
```

![Seven orange points joined by blue lines into eight triangles that fill the area between them, under the legend entry "mesh"](images/mesh_sensors.png)

An edge two triangles share is drawn once, and the edges stand where you gave the points. A point that is missing leaves out every edge
that runs to it, and a list of triangles that names a point there is not is refused.

**The power of a signal over frequency.** Eight new verbs live in `SignalAxesExtensions`, a family of their own: a signal is neither
x and y arrays nor a sample, because its order is its meaning. It is a `double[]` of samples taken at a steady rate, in the order
they were taken. `SpectralOptions` says how a spectrum is estimated by Welch's method, with matplotlib's defaults for whatever it
leaves out. `Psd(signal, options)` cuts the signal into segments, weights and transforms each, and draws the
average power in decibels. Here a machine vibrates at 50 Hz and 170 Hz, and a sensor on its casing picks up the 50 Hz three samples
late and a tone of its own at 310 Hz; both have noise of their own:

<!-- example: spectral-signals -->
```csharp
using MatPlotLibNet;

const int rate = 1000;
ulong state = 7;
double Noise()
{
    state = unchecked(state * 6364136223846793005UL + 1442695040888963407UL);
    return (state >> 11) / (double)(1UL << 53) - 0.5;
}

double[] vibration = [.. Enumerable.Range(0, 4000).Select(i =>
    Math.Sin(2 * Math.PI * 50 * i / rate) + 0.5 * Math.Sin(2 * Math.PI * 170 * i / rate) + Noise())];
double[] casing = [.. Enumerable.Range(0, 4000).Select(i =>
    0.7 * Math.Sin(2 * Math.PI * 50 * (i - 3) / rate) + 0.4 * Math.Sin(2 * Math.PI * 310 * i / rate) + Noise())];
var options = new SpectralOptions { SampleRate = rate, SegmentLength = 256, Overlap = 128 };

Plt.Create()
    .WithTitle("Where the vibration holds its power")
    .WithSize(760, 400)
    .AddSubPlot(1, 1, 1, ax => ax
        .Psd(vibration, options, line => line.Label = "vibration")
        .SetXLabel("Frequency (Hz)")
        .WithLegend())
    .Save("psd_vibration.svg");
```

![A noise floor near minus 38 decibels with two narrow peaks, a tall one at 50 Hz and a lower one at 170 Hz](images/psd_vibration.png)

The options left out are matplotlib's: segments of 256 samples, no overlap, the Hann window, no detrend and a sample rate of 2, so
the frequencies run from 0 to 1. `Window` takes `SpectralWindow.Hann`, `Hamming`, `Blackman`, `Rectangular` or your own, `Detrend`
takes `SpectralDetrend.None`, `Mean`, `Linear` or your own, and `Scaling` chooses a density per hertz or a power per bin. A signal
shorter than a segment is refused by name. A sample that is missing makes every segment that holds it missing, and a missing segment
is left out of the average.

**Both sides of zero.** A real signal has the same power at a frequency and at its negative, so the line shows the frequencies from 0
up to half the sample rate and doubles each bin's power for the half it leaves out (matplotlib's `sides` left at its default).
`Sides = SpectralSides.TwoSided` draws every frequency of the transform instead, from minus half the sample rate up, each at half the
power; `SpectrumOptions` takes the same `Sides` for the magnitude, phase and angle spectrum:

<!-- continues: spectral-signals -->
```csharp
Plt.Create()
    .WithTitle("The vibration's power at negative frequencies too")
    .WithSize(760, 400)
    .AddSubPlot(1, 1, 1, ax => ax
        .Psd(vibration, options with { Sides = MatPlotLibNet.Numerics.SpectralSides.TwoSided }, line => line.Label = "vibration")
        .SetXLabel("Frequency (Hz)")
        .WithLegend())
    .Save("psd_two_sided.svg");
```

![The power spectral density of the vibration from minus 500 to just under plus 500 hertz, mirrored about zero, with peaks at 50 and 170 hertz on both sides](images/psd_two_sided.png)

**What two signals share.** `Csd(x, y, options)` draws the cross spectral density as the size of the cross spectrum in decibels, and
`Cohere(x, y, options)` the coherence, from 0 (nothing of one is explained by the other) to 1 (all of it). They use the signals and
the options of the block above. The two signals hold the 50 Hz in common; the 170 Hz and the 310 Hz belong to one of them each:

<!-- continues: spectral-signals -->
```csharp
Plt.Create()
    .WithTitle("What the casing shares with the vibration")
    .WithSize(760, 400)
    .AddSubPlot(1, 1, 1, ax => ax
        .Csd(vibration, casing, options, line => line.Label = "vibration with casing")
        .SetXLabel("Frequency (Hz)")
        .WithLegend())
    .Save("csd_casing.svg");
```

![A line with a tall peak at 50 Hz and two small bumps at 170 Hz and 310 Hz over a noise floor near minus 45 decibels](images/csd_casing.png)

<!-- continues: spectral-signals -->
```csharp
Plt.Create()
    .WithTitle("Where the casing follows the vibration")
    .WithSize(760, 400)
    .AddSubPlot(1, 1, 1, ax => ax
        .Cohere(vibration, casing, options, line => line.Label = "coherence")
        .SetXLabel("Frequency (Hz)")
        .WithLegend())
    .Save("cohere_casing.svg");
```

![A line near zero with one peak that reaches 1 at 50 Hz](images/cohere_casing.png)

In the cross spectrum the 50 Hz stands far above the bumps at 170 Hz and 310 Hz, where one signal's tone meets the other's noise.
The coherence is 1 only where the two move together, here at 50 Hz, and the noise of each keeps it low everywhere else. A frequency at
which neither signal has any power has no coherence, so it is a gap in the line. The coherence of a single segment is 1 whatever the
signals are, so `Cohere` needs at least two segments and refuses fewer. Each of the three is one line, in one colour, and the
callback styles it.

**The spectrum of the whole signal.** `MagnitudeSpectrum`, `PhaseSpectrum` and `AngleSpectrum` take one transform of the whole signal
and nothing is averaged, so the line shows every detail. `SpectrumOptions` holds the sample rate, the window, the padding and a
frequency offset. A click and its echo 30 samples later and half as loud show the three at once:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Numerics;

double[] echo = [.. Enumerable.Range(0, 256).Select(i => i == 10 ? 1.0 : i == 40 ? 0.5 : 0.0)];
var options = new SpectrumOptions { SampleRate = 1000, Window = SpectralWindow.Rectangular };

Plt.Create()
    .WithSize(1100, 380)
    .TightLayout()
    .AddSubPlot(1, 3, 1, ax => ax
        .WithTitle("Magnitude")
        .MagnitudeSpectrum(echo, options, MagnitudeScale.Decibel)
        .SetXLabel("Frequency (Hz)"))
    .AddSubPlot(1, 3, 2, ax => ax
        .WithTitle("Phase")
        .PhaseSpectrum(echo, options)
        .SetXLabel("Frequency (Hz)"))
    .AddSubPlot(1, 3, 3, ax => ax
        .WithTitle("Angle")
        .AngleSpectrum(echo, options)
        .SetXLabel("Frequency (Hz)"))
    .Save("echo_spectra.svg");
```

![Three panels of one signal: a magnitude in decibels that ripples in a regular comb, a phase that falls in a straight line with a small wave on it, and an angle that stays between minus and plus pi and jumps back each time it reaches either](images/echo_spectra.png)

The magnitude is divided by the sum of the window, so a constant signal reads 1 at frequency 0 and a cosine on a bin reads half its
amplitude, and `MagnitudeScale.Decibel` draws twenty times the logarithm of it. The phase is unwrapped along the frequencies, so a
delay is a falling line whose slope is the delay, and the angle is the wrapped one, always between minus and plus pi. Without a
window of your own the Hann window is used, as matplotlib does.

**A signal's correlation.** `Acorr(signal, options)` draws a signal's correlation with itself at every lag, and `Xcorr(x, y, options)`
its correlation with another signal. `CorrelationOptions` holds the number of lags (10 either side, as matplotlib's), whether the
correlation is normalised, a detrend, and whether it is drawn as markers:

```csharp
using MatPlotLibNet;

double[] signal = [.. Enumerable.Range(0, 200).Select(i => Math.Sin(2 * Math.PI * i / 25.0) + 0.3 * Math.Sin(2 * Math.PI * i / 7.0))];
double[] sent = [.. Enumerable.Range(0, 120).Select(i => i % 20 < 3 ? 1.0 : 0.0)];
double[] received = [.. Enumerable.Range(0, 120).Select(i => i >= 4 && (i - 4) % 20 < 3 ? 1.0 : 0.0)];

Plt.Create()
    .WithSize(960, 400)
    .TightLayout()
    .AddSubPlot(1, 2, 1, ax => ax
        .WithTitle("A signal that repeats every 25 samples")
        .Acorr(signal, new CorrelationOptions { MaxLags = 60 })
        .SetXLabel("Lag (samples)"))
    .AddSubPlot(1, 2, 2, ax => ax
        .WithTitle("The echo runs 4 samples behind")
        .Xcorr(sent, received, new CorrelationOptions { MaxLags = 12, Markers = true })
        .SetXLabel("Lag (samples)"))
    .Save("correlation_lags.svg");
```

![On the left stems that rise to 1 at lag 0 and again to about 0.75 near lags 25 and minus 25, mirrored about lag 0; on the right a row of blue markers along zero, five of them above it, that peak at 1 at lag minus 4](images/correlation_lags.png)

A normalised correlation of a signal with itself is exactly 1 at lag 0 and mirrored about it. When `y` is `x` some samples later, the
chart of `Xcorr(x, y)` peaks at the negative lag of that many samples, and swapping the signals mirrors the chart. The correlation is
drawn as stems (one line of a segment from 0 to each lag and a reference line at 0) or as markers alone, never both, as matplotlib's
`usevlines=False` does, in one colour with one legend entry; the callback gets `CorrelationParts` with the `Line` and the `Zero`
reference line, which is `null` when the correlation is drawn as markers. A signal with a missing sample has every lag missing, so
nothing is drawn but the reference line, and the verb refuses as many lags as the signal has samples.

**Text, a legend and an image on the figure itself.** `FigText(text, x, y)` places a text in fractions of the figure counted from its
bottom-left corner, so (0.5, 0.97) is centred just under the top edge whatever the subplots show. `FigLegend()` gives the figure a
legend of its own that lists the labelled series of every subplot, each entry that looks the same once (in 1.30.0, under the
matplotlib themes, every entry, as `fig.legend()` lists them, so the example names the lines of the first panel only). `FigImage(data, xOffset,
yOffset)` places an image whose every value is one pixel of the figure, offset in pixels from the bottom-left corner, under every
subplot:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Rendering;
using MatPlotLibNet.Styling;

double[] month = [1, 2, 3, 4, 5, 6];
double[] northOrders = [12, 15, 14, 18, 21, 24];
double[] southOrders = [9, 11, 15, 14, 17, 19];
double[] northRevenue = [30, 36, 33, 41, 47, 52];
double[] southRevenue = [22, 27, 35, 33, 38, 44];
var strip = new double[10, 140];
for (int row = 0; row < 10; row++)
    for (int column = 0; column < 140; column++)
        strip[row, column] = column;

Plt.Create()
    .WithTitle("Orders and revenue by region")
    .WithSize(860, 480)
    .AddSubPlot(1, 2, 1, ax => ax
        .WithTitle("Orders")
        .WithLegend(visible: false)
        .Plot(month, northOrders, s => s.Label = "North")
        .Plot(month, southOrders, s => s.Label = "South")
        .SetXLabel("Month"))
    .AddSubPlot(1, 2, 2, ax => ax
        .WithTitle("Revenue")
        .WithLegend(visible: false)
        .Plot(month, northRevenue)
        .Plot(month, southRevenue)
        .SetXLabel("Month"))
    .FigLegend(legend => legend with { Position = LegendPosition.UpperRight })
    .FigText("Source: field survey", 0.01, 0.01)
    .FigText("Preliminary", 0.01, 0.97, text =>
    {
        text.VerticalAlignment = TextVerticalAlignment.Top;
        text.Color = Colors.Red;
    })
    .FigImage(strip, 700, 8)
    .Save("figure_overlays.svg");
```

![Two charts side by side, Orders and Revenue, each with a blue North line and an orange South line; the word Preliminary in red at the top left, a legend of North and South at the top right, a source line at the bottom left and a strip that shades from purple to yellow at the bottom right](images/figure_overlays.png)

The text, the legend and the image are drawn in the SVG and in every raster and native output alike, and on a figure that has no
subplot at all. The texts stand above the subplots, the image under them, and the legends above both. The legend of a figure is static,
as in matplotlib: a click on an entry hides nothing. Here it stands where the charts leave a corner free, the legends of the subplots
switched off with `WithLegend(visible: false)`; `LegendPosition.Best` is the upper right of the figure (a theme that names another place for a legend that names none puts it there). A position outside 0 to 1, or
one that is not a number, draws nothing, and an image that reaches past the figure is cut at its edge.

In 1.30.0 each `FigLegend` adds a legend, as each `fig.legend()` does, and a legend at an outside place stands at the middle of that edge
of the figure, where `ConstrainedLayout` keeps room for it by narrowing the subplots, as matplotlib's constrained layout does for
`fig.legend(loc='outside right upper')`. At any other place, or under the tight or the default layout, a figure legend takes no room:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;

double[] month = [1, 2, 3, 4, 5, 6];
double[] observed = [12, 15, 14, 18, 21, 24];
double[] fitted = [12.5, 14.2, 15.6, 17.9, 20.8, 23.6];

Plt.Create()
    .WithSize(860, 400)
    .ConstrainedLayout()
    .AddSubPlot(1, 2, 1, ax => ax
        .WithLegend(visible: false)
        .Plot(month, observed, s => s.Label = "Observed")
        .Plot(month, fitted, s => s.Label = "Fitted"))
    .AddSubPlot(1, 2, 2, ax => ax
        .WithLegend(visible: false)
        .Plot(month, observed)
        .Plot(month, fitted))
    .FigLegend(legend => legend with { Position = LegendPosition.OutsideRight })
    .Save("figure_legend_outside.svg");
```

![Two plots side by side with a legend for Observed and Fitted standing to the right of both, outside the plots, which are narrower to make room for it](images/figure_legend_outside.png)

**The zoom of an inset.** `IndicateZoom()` on the builder of an inset has the parent draw a rectangle over the region the inset shows
and the two lines from it to the inset's frame that matplotlib's rule keeps, so a reader sees where the picture was taken from. The
rectangle spans the limits the inset draws:

```csharp
using MatPlotLibNet;

double[] x = [.. Enumerable.Range(0, 200).Select(i => i / 20.0)];
double[] y = [.. x.Select(v => Math.Sin(v) + 0.3 * Math.Sin(5 * v))];

Plt.Create()
    .WithTitle("A closer look at the wiggle")
    .WithSize(760, 440)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(x, y)
        .SetYLim(-1.5, 3.5)
        .AddInset(0.5, 0.03, 0.45, 0.35, inset => inset
            .Plot(x, y)
            .SetXLim(6, 7.5)
            .SetYLim(-0.7, 1)
            .IndicateZoom()))
    .Save("inset_zoom.svg");
```

![A wavy blue line across a plot, with an inset above its middle that shows the stretch from 6 to 7.5 larger, a grey rectangle around that stretch on the line and two grey lines from the rectangle's top corners to the inset's bottom corners](images/inset_zoom.png)

The indicator is the grey of the theme at half opacity and one pixel wide, as in matplotlib; its colour, opacity, width and dash
pattern are set in the callback of `IndicateZoom`, and `Connectors = false` draws the rectangle alone. Of the four lines from the
rectangle's corners to the inset's, two are drawn, chosen by where the inset stands against the region so that they do not cross the
inset; an inset that lies wholly within its region, or a region wholly within its inset, draws none. It follows a limit set on the
inset and the margins of one that scales itself to its data, and a parent axis that runs backwards or is logarithmic is read as drawn.
Only a Cartesian parent draws it (in 1.30.0 a ternary and a polar parent too). It is drawn just under the inset, as matplotlib draws it, so the inset covers the part of the region
it overlaps; a zoom or a pan in the browser moves the whole picture, the indicator with it, and a control or a server draws it again.

### Changed

**A contour label follows its line.** A label stands at the middle of its line, by arc length, turned along the line and kept upright,
in the colour of the line, on a patch the colour of the theme's background, where it stood upright on a white box. A line shorter
than 1.2 times the width of its label gets none, and every line is drawn before any label, so no line is drawn over a label. The
number is formatted the same in every culture:

```csharp
using MatPlotLibNet;

double[] x = [.. Enumerable.Range(0, 20).Select(i => i * 0.5 - 5.0)];
double[] y = [.. Enumerable.Range(0, 20).Select(i => i * 0.5 - 5.0)];
var z = new double[20, 20];
for (int r = 0; r < 20; r++)
    for (int c = 0; c < 20; c++)
        z[r, c] = Math.Sin(x[c]) * Math.Cos(y[r]);

Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .WithTitle("Contour with Labels")
        .Contour(x, y, z, s =>
        {
            s.ShowLabels = true;
            s.LabelFormat = "F2";
            s.LabelFontSize = 9;
        })
        .WithColorMap("coolwarm"))
    .Save("contour_labels.svg");
```

![Rings of contour lines in blue and red, each labelled with its level in the colour of the line, the labels turned along the lines](images/contour_labels.png)

**A spectrogram puts a tone where it is.** `Fft.Stft`, and the spectrogram built on it, weighted each window by the Hann window twice
and took its frequencies from the window size while the transform ran on the next power of two, so a tone was drawn in a row that
said another frequency. Each window is now weighted once and transformed at exactly its length, a window that is no power of two gives
`WindowSize / 2 + 1` true bins, and the renderer centres each row on the frequency of its bin. A 125 Hz tone seen through a window of
100 samples at 1000 samples a second falls between the bins of 120 Hz and 130 Hz and fills both, around the dashed line:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[] signal = [.. Enumerable.Range(0, 2000).Select(i => Math.Sin(2 * Math.PI * 125 * i / 1000.0))];

Plt.Create()
    .WithTitle("A 125 Hz tone")
    .WithSize(760, 400)
    .AddSubPlot(1, 1, 1, ax => ax
        .Spectrogram(signal, 1000, s => { s.WindowSize = 100; s.Overlap = 50; })
        .AxHLine(125, line => { line.Color = Colors.Red; line.LineStyle = LineStyle.Dashed; })
        .SetXLabel("Time (s)")
        .SetYLabel("Frequency (Hz)"))
    .Save("spectrogram_tone.svg");
```

![A dark plot with one bright horizontal band from 115 to 135 Hz that a red dashed line at 125 Hz runs through the middle of](images/spectrogram_tone.png)

An application that reads the magnitudes of `Stft` gets different numbers: they carry the window once, so a steady tone reads 4/3 of
what it did, and eight samples of 1 give 3.5 at frequency 0 where they gave 2.625. `Fft.Forward` of a single sample is finite now,
where it was NaN.

**Smaller changes that draw differently.**

- `LineStyle.None` is honoured by a series: a line, a step line, an empirical distribution, a polar or ternary line and the edge of an
  area that set it drew solid before, and now the line, or the edge, draws nothing.
- A line that is downsampled with `WithDownsampling` or smoothed keeps its gaps: a missing point is a break, never a segment between
  the two runs around it. A line with more runs than its point budget can therefore come back with more points than the budget names.
- A gauge writes its numbers the same in every culture, as a contour label does.
- An empty figure with a figure colour bar that is shown now draws the bar, and a figure with a text or an image draws them without a
  subplot.
- The `y` of `AddInset` and `InsetAxes` is the inset's top edge counted down from the top of its parent, as the renderer has always
  placed it; the comment called it the bottom edge. matplotlib's `inset_axes` counts up from the bottom.

**Older readers.** A 1.27.0 reader of a figure written with `texts`, `images`, a `legend` on the figure or a `zoomIndicator` on an inset
skips those fields without a word and draws the figure without them. A figure that sets none of them writes the file it wrote
before.

## 1.27.0

Three charts the library could not draw join it: a word cloud, a chord diagram and a ternary plot, and the Piper diagram of a
water chemist stands on the ternary one. A brush on one chart can light the same rows on the others, and an animation can be one
SVG that steps through its frames with no server. The controls on every platform share one interaction host, one handler hears
everything a viewer does, and 57 of the 59 indicators follow a live chart bar by bar. All fourteen rows that stood still to come on
the [roadmap](Roadmap) are done in the release.

### Added

**A word cloud.** `WordCloud(words, weights)` sets each word in a size that follows the square root of its weight, the heaviest in
the middle and the rest on a spiral at the first place where they fit. When the words do not all fit, every size shrinks together,
and a word that still has no room is announced on `ChartDiagnostics`:

```csharp
using MatPlotLibNet;

string[] words = ["price", "support", "speed", "design", "docs", "bugs", "export", "themes", "charts", "install", "license", "maps"];
double[] weights = [42, 35, 30, 24, 22, 18, 16, 14, 13, 9, 7, 5];

Plt.Create()
    .WithTitle("What the survey answers talk about")
    .WithSize(620, 420)
    .TightLayout()
    .AddSubPlot(1, 1, 1, ax => ax.WordCloud(words, weights))
    .Save("survey_words.svg");
```

![Twelve words in different colours and sizes with no overlap, "price" and "support" the largest in the middle and "maps" the smallest](images/survey_words.png)

Every word carries its weight as a title, so hovering "price" says "price: 42", and the table beside the chart has a row for each
word, heaviest first, with its weight and the size the weight gives it.

**A chord diagram.** `Chord(names, flows)` draws the flows between groups as a ring of arcs with a ribbon through the centre for
each flow. An arc is as long as the row of its group, and a ribbon takes the colour of the group that sends more of the two:

```csharp
using MatPlotLibNet;

string[] regions = ["North", "South", "East", "West"];
double[,] moves =
{
    { 0, 12, 8, 3 },
    { 9, 0, 5, 7 },
    { 4, 6, 0, 10 },
    { 2, 8, 11, 0 },
};

Plt.Create()
    .WithTitle("People moving between regions")
    .WithSize(560, 560)
    .TightLayout()
    .AddSubPlot(1, 1, 1, ax => ax.Chord(regions, moves))
    .Save("region_chord.svg");
```

![A ring of four arcs, North in blue, South in orange, East in green and West in red, joined through the centre by ribbons that take the colour of the group that sends more](images/region_chord.png)

The ribbons inside an arc run in the order that makes a complete graph cross least, and a matrix that cannot be drawn (not square,
a negative flow, all zero) is refused by name.

**A ternary plot.** `TernaryScatter(top, left, right)` places three parts that make a whole in a triangle. The amounts can be
counts, percentages or masses, because they are closed to fractions only to be placed. The labels the axes already has name the
corners: `SetYLabel` the apex, `SetZLabel` the bottom left and `SetXLabel` the bottom right:

```csharp
using MatPlotLibNet;

double[] clay = [0.55, 0.30, 0.12, 0.20, 0.40, 0.08, 0.28, 0.65];
double[] silt = [0.25, 0.40, 0.18, 0.60, 0.15, 0.12, 0.22, 0.15];
double[] sand = [0.20, 0.30, 0.70, 0.20, 0.45, 0.80, 0.50, 0.20];

Plt.Create()
    .WithTitle("Soil samples by texture")
    .WithSize(620, 560)
    .TightLayout()
    .AddSubPlot(1, 1, 1, ax => ax
        .SetYLabel("Clay")
        .SetZLabel("Silt")
        .SetXLabel("Sand")
        .TernaryScatter(clay, silt, sand))
    .Save("soil_ternary.svg");
```

![A triangle with Clay at the top, Silt at the bottom left and Sand at the bottom right, a grid at every fifth and eight blue points](images/soil_ternary.png)

The ticks run counter-clockwise: sand along the base, clay up the right edge, silt down the left edge. The triangle is a fixed
frame, so a wheel or a drag over it leaves the chart as it is. `TernaryPlot` draws the same compositions as a line.

**A Piper diagram.** `Piper(samples)` takes what a laboratory delivers, a `WaterSample` in mg/L for each water, and draws its
cations on one triangle, its anions on a second and both on a diamond between them. A water has one colour on all three panels:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models.Series;

WaterSample[] waters =
[
    new() { Label = "Mountain spring", Ca = 60, Mg = 10, Na = 8, K = 2, HCO3 = 200, SO4 = 20, Cl = 10 },
    new() { Label = "Brine well", Ca = 400, Mg = 100, Na = 5000, K = 50, HCO3 = 150, SO4 = 300, Cl = 8000 },
    new() { Label = "Sodium spring", Ca = 10, Mg = 3, Na = 300, K = 5, HCO3 = 600, SO4 = 30, Cl = 40 },
];

Plt.Create()
    .WithTitle("Three waters on a Piper diagram")
    .WithSize(820, 560)
    .TightLayout()
    .AddSubPlot(1, 1, 1, ax => ax.Piper(waters))
    .Save("piper_water.svg");
```

![Two triangles side by side and a diamond above them, each with a blue, an orange and a green marker for the mountain spring, the brine well and the sodium spring](images/piper_water.png)

The percentages are of milliequivalents. The table gives them for each water together with the charge balance error and the word
"balanced" or "unbalanced", and a water that is out of balance by more than 5 % is flagged, not dropped.

**Linked selection.** A series that gives its points `RowKeys` names its rows the way you do, and `LinkSelection(group)` makes the
charts of one page a group. A brush on one chart then lights the same rows on every chart of the group and dims the others, and
Escape clears it. The rows given as the second argument start selected:

```csharp
using MatPlotLibNet;

string[] orders = ["o1", "o2", "o3", "o4", "o5", "o6"];
double[] size = [12, 30, 18, 44, 26, 38];
double[] days = [2, 5, 3, 9, 4, 7];

Plt.Create()
    .WithTitle("The same six orders in two charts")
    .WithSize(860, 380)
    .LinkSelection("orders", ["o2", "o5"])
    .AddSubPlot(1, 2, 1, ax => ax
        .WithTitle("Size and delivery time")
        .SetXLabel("Order size")
        .SetYLabel("Days to deliver")
        .Scatter(size, days, s => s.RowKeys = orders))
    .AddSubPlot(1, 2, 2, ax => ax
        .WithTitle("Size by order")
        .SetXLabel("Order number")
        .SetYLabel("Order size")
        .Scatter([1.0, 2, 3, 4, 5, 6], size, s => s.RowKeys = orders))
    .Save("linked_orders.svg");
```

![Two scatter charts of the same six orders, one of order size against days to deliver and one of order size against order number](images/linked_orders.png)

Open the SVG in a browser and the points of o2 and o5 stand out in both charts while the other four are dimmed; a Shift+drag over
three points of the left chart lights the same three in the right one. The picture is a PNG, which has no script, so it shows all
six alike.

**An animation as one SVG.** `SaveStepThroughSvg` writes every frame into one file, with a slider, a play button and the arrow
keys, and needs no server. The file is as large as all its frames together:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Animation;

double[] times = [.. Enumerable.Range(0, 60).Select(i => i * 0.1)];

var waveSteps = new AnimationBuilder(frameCount: 8, frame =>
    Plt.Create()
        .WithTitle($"Wave, phase {frame}")
        .WithSize(560, 320)
        .Plot(times, [.. times.Select(v => Math.Sin(v + frame * 0.4))])
        .Build())
{
    Interval = TimeSpan.FromMilliseconds(400),
    Loop = true,
};

waveSteps.SaveStepThroughSvg("wave_steps.svg");
```

<img src="images/wave_steps.svg" alt="A sine wave on a plot titled Wave, phase 0; the file steps through eight phases with a slider and a play button when it is opened in a browser" width="560" height="320">

Without its script the file is its first frame, which is what an `<img>`, a README or a viewer that runs nothing shows, and a reader
who asked their system for reduced motion gets no autoplay. Open the file itself to step: Home and End go to the ends, the space bar
plays and pauses, and a click on the track goes to that frame. With the Skia package the same builder writes a GIF
(`SaveGif`) and one PNG per frame (`SaveFrames`).

**One handler for everything a viewer does.** A chart offered callbacks for a brush, a hover and a click, and nothing for a zoom, a
pan, a legend toggle or a reset. An `IChartEventHandler` receives every interaction event once, with a context that names the
viewer. It is given to `ChartSessionOptions.Handle` on a server and to the `ChartEventHandler` of a native control, so one class
reacts to a chart wherever it is shown:

```csharp
using MatPlotLibNet.AspNetCore;
using MatPlotLibNet.Interaction;

// Where a chart is registered: registry.Register("live-1", figure, configure);
Action<ChartSessionOptions> configure = opts => opts.Handle(new ViewerLog());

sealed class ViewerLog : IChartEventHandler
{
    public ValueTask OnEventAsync(FigureInteractionEvent evt, ChartEventContext context)
    {
        Console.WriteLine($"{context.ViewerName ?? "This window"}: {evt.GetType().Name} on {evt.ChartId}");
        return ValueTask.CompletedTask;
    }
}
```

It prints one line for each event a viewer sends, such as `Viewer 1: PanEvent on live-1`. A handler that throws costs its own event only. A brush also gives the handler a `RowSelectionEvent` with the keys of the rows it
covers, each once, in the order of the data.

**Several viewers of one chart, by design.** The hub stamps every event with the connection it came in on and the name the chart
gave that connection, "Viewer 1", "Viewer 2", over whatever the payload claimed. `EnableViewerCursors` makes a page send where its
pointer is and draw the others' pointers with their names:

```csharp
using MatPlotLibNet;

Plt.Create()
    .Plot([0.0, 1.0, 2.0, 3.0], [0.0, 1.0, 4.0, 9.0])
    .WithServerInteraction("shared", i => i.EnableBrushSelect().EnableViewerCursors())
    .Build();
```

![A line through four points that rise along a parabola from 0 to 9](images/shared_view_cursors.png)

You should see no output: the figure is built, and on each page that shows it the other viewers' pointers are drawn with their names. After a batch in which a viewer moved the shared view, every viewer is told who. A chart says when it is busy (`data-mpl-busy`) and
when it is idle again (`mpl:idle`).

**A live chart that sends its own gestures.** `MplLiveChart` gives the script inside its SVG the SignalR connection the .NET client
already holds, so a zoom, a pan, a legend toggle and Home reach the server with no JavaScript of your own. The React, Vue and
Angular components mount a chart so that its script runs, which a script that arrives through `innerHTML` never does; each package
exports `mountSvg(host, svg, hub)`.

**A finger works the MAUI chart.** One `InteractionHost` wires pan, zoom, point picking, brush, hover and Home for the WPF, Avalonia,
Uno and MAUI controls. On MAUI a drag does what `DragGestureAction` says (pan, rectangle zoom, brush, span or rotate), a pinch zooms
in whole notches of the wheel (0.85 in, 1/0.85 out, as matplotlib's), a tap clicks and a double tap is Home. `IsInteractive` is off by default, so a chart on a scrolling page does
not take the drag meant to scroll it. The streaming controls of WPF, Avalonia and Uno take `IsInteractive` too: a streaming chart
can be panned and zoomed, and its scale mode leaves an axes the reader moved alone until Home hands it back. The MAUI canvas draws
hatches, gradients and the arcs of a pie and a donut as the SVG and the PNG do.

**Streaming forms for 57 of the 59 indicators.** A bar can carry its volume, `OhlcvBar`, and `WithStreaming(axes, indicator)`
attaches any indicator to a candle series, which feeds it the prices and the volume of each bar. The named verbs stay, and
`WithStreamingObv` and `WithStreamingVwap` join them:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Data;
using MatPlotLibNet.Indicators.Streaming;
using MatPlotLibNet.Models;
using MatPlotLibNet.Models.Series.Streaming;

var figure = new Figure { Title = "Candles with a streaming average and on-balance volume", Width = 760, Height = 520 };
var price = figure.AddSubPlot(2, 1, 1);
var volume = figure.AddSubPlot(2, 1, 2);
var candles = price.AddSeries(new StreamingCandlestickSeries(200));
candles.WithStreamingSma(price, 5);
candles.WithStreamingObv(volume);

double close = 100;
ulong state = 7;
for (int i = 0; i < 60; i++)
{
    state = unchecked(state * 6364136223846793005UL + 1442695040888963407UL);
    double step = ((state >> 11) / (double)(1UL << 53) - 0.5) * 6;
    state = unchecked(state * 6364136223846793005UL + 1442695040888963407UL);
    double traded = 800 + (state >> 11) / (double)(1UL << 53) * 600;
    double open = close;
    close = Math.Max(1, close + step);
    candles.AppendBar(new OhlcvBar(open, Math.Max(open, close) + 1, Math.Min(open, close) - 1, close, traded));
}

figure.Save("streaming_obv.svg");
```

![Sixty candles in green and red with an orange five-bar average over them, and below them a blue line of on-balance volume that rises and falls with the volume of the bars](images/streaming_obv.png)

Every indicator but two has a form: `FibonacciRetracement` and `VolumeProfile` have none, and `StreamingMap` says why. The 46
forms added in 1.27.0 take one of two shapes, a window of the last bars that the batch indicator is run over (24), or the state of the recursion, written
once as a step that the batch indicator folds over too (22). Either way, after the bar at index *i* its value is the last value of the batch indicator
over the bars up to *i*, to 1e-9.

**Transfer entropy over time, and without bins.** `TransferEntropyOptions` chooses the estimator, the neighbours, the lag and a
series to condition on. With a `Window` the entropy is one value for each bar, worked out from the last bars, NaN until the first
window is full and drawn as a line. A `Stride` works out every n-th window. The target below follows the source from bar 200 on:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Indicators;

const int n = 400;
ulong state = 7;
double Normal()
{
    double sum = 0;
    for (int k = 0; k < 12; k++)
    {
        state = unchecked(state * 6364136223846793005UL + 1442695040888963407UL);
        sum += (state >> 11) / (double)(1UL << 53);
    }

    return sum - 6;
}

double[] source = new double[n];
double[] noise = new double[n];
for (int t = 0; t < n; t++) source[t] = Normal();
for (int t = 0; t < n; t++) noise[t] = Normal();
double[] target = new double[n];
target[0] = noise[0];
for (int t = 0; t + 1 < n; t++) target[t + 1] = (t >= 200 ? 1 : 0) * source[t] + noise[t + 1];

Plt.Create()
    .WithTitle("Does the source lead the target? It does from bar 200")
    .WithSize(760, 380)
    .AddSubPlot(1, 1, 1, ax => ax
        .SetXLabel("Bar")
        .SetYLabel("Transfer entropy (nats)")
        .TransferEntropy(source, target, new TransferEntropyOptions(Neighbours: 4, Window: 100, Stride: 5)))
    .Save("rolling_transfer_entropy.svg");
```

![A line that starts at bar 100 near zero, stays there until bar 200 and climbs to about 0.35 nats by bar 300](images/rolling_transfer_entropy.png)

The estimate is the Kraskov–Stögbauer–Grassberger nearest-neighbour one, which needs no bins; the overload with `bins` and `lag` is
the binned estimate it always was. `StreamingTransferEntropy` takes `TransferEntropySample`s one at a time and says what the batch
says.

**The Windows heads are built and tested by CI.** The MAUI, WPF and Uno packages were built for the first time by the publish job,
after the tag. A `windows-heads` job of the CI workflow now builds them with the same steps on every push and runs their suites.

### Changed

**Five streaming indicators give the values of their batch indicators.** On-balance volume starts with the volume of the first bar
and a bar without a volume gives NaN. The RSI seeds Wilder's averages from the same changes the batch RSI does, the ATR does not
count the first bar's range, and the signal of the MACD and the %D of the Stochastic are the simple mean the batch indicators take. An
application that pinned the old values pins the new ones.

**Home goes back to the first view.** The figure remembers the view each axes had before an interaction first moved it, and a reset,
Home or a double-click goes back to it, in the browser script and in every native control.

## 1.26.0

Marks that are a size in data units have a home now: a waffle chart, a calendar of events, Point and Figure and Renko draw
squares, stripes and boxes that tile the plot area, and Kagi draws a line that thickens and thins. A fill can run from one colour
to another, an arrow can follow a connected scatter, and the frame of a plot can be trimmed: a spine spans only the data's range,
a plot can keep an equal scale, and `fill_betweenx` and `matshow` have their equivalents. An icicle chart, an arc diagram and a
stem-and-leaf plot join the layouts, a waterfall marks a target level on each bar, and the comparison with matplotlib runs in CI.
Fifteen rows of the [roadmap](Roadmap) are done in the release.

### Added

**A waffle chart.** `Waffle(categories, values)` fills a grid of square cells, ten by ten unless `Rows` and `Columns` say otherwise,
by category in proportion to its share, so "37 of every 100" is thirty-seven squares you can count. Each category takes the whole
number of cells its share comes to and the cells left over go to the largest remainders, so the cells always add up to the grid:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;

Plt.Create()
    .WithTitle("Households by heating")
    .WithSize(620, 420)
    .TightLayout()
    .AddSubPlot(1, 1, 1, ax => ax
        .Waffle(["Gas", "Electric", "Heat pump", "Other"], [46, 31, 17, 6])
        .WithLegend(LegendPosition.OutsideRight))
    .Save("heating_waffle.svg");
```

![A grid of ten by ten square cells filled from the bottom left: 46 blue for gas, 31 orange for electric, 17 green for heat pumps and 6 red for other, with the legend beside it](images/heating_waffle.png)

The cells fill from the bottom-left corner, row by row, in the order of the categories, and they are square at any figure size.
A category with no cell keeps its legend entry and its row in the table.

**A calendar of events.** `CalendarEvents(dates, kinds)` lays the days from the earliest event to the latest out as a calendar,
every day a cell in the theme's neutral grey, and puts a mark for each event inside the cell of its day. Events on one day
stand side by side, and each kind has its own colour and its own legend entry:

```csharp
using MatPlotLibNet;

DateTime[] days =
[
    new(2025, 3, 3), new(2025, 3, 3), new(2025, 3, 12), new(2025, 3, 19), new(2025, 4, 1),
    new(2025, 4, 1), new(2025, 4, 9), new(2025, 4, 22), new(2025, 5, 6),
];
string[] kinds = ["deploy", "incident", "deploy", "deploy", "deploy", "incident", "incident", "deploy", "deploy"];

Plt.Create()
    .WithTitle("Releases and incidents")
    .WithSize(900, 300)
    .AddSubPlot(1, 1, 1, ax => ax
        .CalendarEvents(days, kinds)
        .WithLegend())
    .Save("calendar_events.svg");
```

![A calendar with the weekdays named on the left and the months along the bottom, a grey cell for every day, and blue and orange marks inside the cells of the days with a deploy or an incident; two marks stand side by side on the days that have two](images/calendar_events.png)

The two events of the first Monday stand side by side inside its cell, the deploy in blue and the incident in orange. The plot has
an aspect of one, so the cells are square.

**Point and Figure.** `PointAndFigure(prices, boxSize, reversal = 3)` draws the price as columns of boxes with no axis for time:
a column of Xs where it rose, a column of Os where it fell. A column grows while the price reaches the next box in its
direction, and gives way to the other kind once the price has come back `reversal` boxes from the last box drawn.
`SetAspect(1.0 / boxSize)` makes the boxes square:

```csharp
using MatPlotLibNet;

double[] closes =
[
    100, 102, 105, 103, 108, 112, 109, 107, 111, 115, 118, 114, 110, 106, 103,
    107, 111, 116, 121, 119, 115, 112, 117, 123, 128, 125, 121, 118, 122, 127,
];

Plt.Create()
    .WithTitle("Point and Figure, boxes of 2")
    .WithSize(700, 450)
    .AddSubPlot(1, 1, 1, ax => ax
        .PointAndFigure(closes, 2)
        .SetAspect(1.0 / 2))
    .Save("point_and_figure_closes.svg");
```

![Seven columns of green Xs that climb and red Os that fall back, one box of 2 high each, square on the page](images/point_and_figure_closes.png)

The first column rises from 100 to 120, the second falls back to 104, and so on to a last column of Xs that reaches 128. The
table beside the chart has a row for each column: its number, `X` or `O`, and the prices it begins and ends at.

**Renko.** `Renko(prices, brickSize)` is a verb of the new family `PriceAxesExtensions`: it takes the closes as one array and draws
them without a time axis, as a staircase of bricks of one size. A close on the next brick's trigger draws it, a close that covers
several bricks draws each, and a reversal needs two bricks from the far edge:

<!-- example: price-bricks -->
```csharp
using MatPlotLibNet;

double[] closes =
[
    100, 102, 105, 103, 108, 112, 109, 107, 111, 115, 118, 114, 110, 106, 103,
    107, 111, 116, 121, 119, 115, 112, 117, 123, 128, 125, 121, 118, 122, 127,
];

Plt.Create()
    .WithTitle("Renko, bricks of 3")
    .WithSize(700, 450)
    .AddSubPlot(1, 1, 1, ax => ax
        .Renko(closes, 3)
        .WithLegend())
    .Save("renko_closes.svg");
```

![Green bricks that climb and red ones that fall back in a staircase, each brick a column wide and 3 tall, the corner of each on the corner of the one before](images/renko_closes.png)

**Kagi.** `Kagi(prices, reversal)` takes the same closes and draws one path that turns thick where the price breaks above the last
shoulder and thin where it breaks below the last waist:

<!-- continues: price-bricks -->
```csharp
Plt.Create()
    .WithTitle("Kagi, a reversal of 4")
    .WithSize(700, 450)
    .AddSubPlot(1, 1, 1, ax => ax.Kagi(closes, 4))
    .Save("kagi_closes.svg");
```

![One line of vertical stretches and short connectors that thickens where the price breaks above the last shoulder and thins where it breaks below the last waist](images/kagi_closes.png)

The X axis of both carries no ticks, since it is only an order. The callback of each receives its parts (`RenkoParts` holds the
bricks that rose and the bricks that fell, `KagiParts` the thick and the thin line) to restyle them.

**A fill that fades.** `GradientColor` on a bar series or an area series makes the fill run from the series' colour to that colour:
along a bar from its foot to its end (the bottom of a bar that points down), and across an area from its baseline to the point of
its top edge furthest from it. A gradient colour with an alpha of its own fades to clear:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[] x = [0, 1, 2, 3, 4, 5, 6];
double[] y = [2, 5, 4, 8, 6, 9, 7];

Plt.Create()
    .WithTitle("Fills that fade")
    .WithSize(860, 380)
    .AddSubPlot(1, 2, 1, ax => ax
        .Bar(["Q1", "Q2", "Q3", "Q4"], [4, 7, -3, 9], s =>
        {
            s.Color = Colors.Tab10Blue;
            s.GradientColor = Color.FromHex("#C6DBEF");
        }))
    .AddSubPlot(1, 2, 2, ax => ax
        .FillBetween(x, y, null, s =>
        {
            s.Color = Colors.Tab10Orange;
            s.Alpha = 1;
            s.GradientColor = Colors.Tab10Orange.WithAlpha(0);
        }))
    .Save("gradient_fills.svg");
```

![Four bars in a deep blue at their foot and a pale blue at their end, one of them below zero, beside an orange area that fades to clear toward its peak](images/gradient_fills.png)

The blend is a property of the fill, so a PNG and a PDF draw it as the SVG does (the PDF as a vector shading), and a hatch is laid
over it. A Sankey diagram's links blend in a PNG and a PDF now too.

**A connected scatter.** `ConnectedScatter(x, y)` is a marker on every point and an arrow from each point to the next, so the
path two values take over time can be followed. Each head lands on the next point and points along the segment as the page draws it:

```csharp
using MatPlotLibNet;

double[] unemployment = [4.0, 4.4, 5.8, 7.7, 9.3, 9.6, 8.9];
double[] inflation = [2.4, 1.6, 2.7, 0.1, 2.7, 1.5, 3.0];

Plt.Create()
    .WithTitle("Unemployment and inflation")
    .WithSize(700, 450)
    .AddSubPlot(1, 1, 1, ax => ax
        .ConnectedScatter(unemployment, inflation)
        .SetXLabel("Unemployment (%)")
        .SetYLabel("Inflation (%)"))
    .Save("connected_scatter.svg");
```

![Seven points joined by a line with a small arrow head on each segment showing the way the path runs](images/connected_scatter.png)

**A range frame.** A spine takes `BoundsFrom` and `BoundsTo`, in the data units of its own axis, so an axis line can span only the
data. Set both to the data's range and hide the top and right spines for a range frame. The tick marks are not clipped to the
bounds, and a spine moved to a data value or a fraction of the axes takes its ticks with it:

```csharp
using MatPlotLibNet;

double[] x = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
double[] y = [3.1, 3.8, 4.2, 4.0, 5.1, 5.9, 5.6, 6.8, 7.2, 7.9];

Plt.Create()
    .WithTitle("A range frame")
    .WithSize(600, 400)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(x, y)
        .WithSpines(spines => spines with
        {
            Bottom = spines.Bottom with { BoundsFrom = 1, BoundsTo = 10 },
            Left = spines.Left with { BoundsFrom = 3.1, BoundsTo = 7.9 },
            Top = spines.Top with { Visible = false },
            Right = spines.Right with { Visible = false },
        }))
    .Save("range_frame.svg");
```

![A line chart whose left line runs only from 3.1 to 7.9 and whose bottom line only from 1 to 10, with no top or right line](images/range_frame.png)

**An area that lies down.** `FillBetweenX(y, x1, x2)` is an area turned on its side: at each height the fill runs between two curves
along X, or from zero to the curve:

```csharp
using MatPlotLibNet;

double[] depth = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
double[] speed = [2, 4, 3, 6, 5, 8, 6, 9, 7, 10, 8];

Plt.Create()
    .WithTitle("Speed by depth")
    .WithSize(500, 450)
    .AddSubPlot(1, 1, 1, ax => ax
        .FillBetweenX(depth, speed, null, s => s.Alpha = 0.8)
        .SetXLabel("Speed")
        .SetYLabel("Depth"))
    .Save("fill_betweenx_speed.svg");
```

![A blue area that runs from the left axis out to a jagged curve, with depth on the vertical axis](images/fill_betweenx_speed.png)

**A matrix as square cells.** `MatShow(matrix)` draws a matrix as square cells, the first row on top, the columns and rows numbered
from 0, with a colour bar. It leans on `SetAspect`, which says how much longer a unit of Y is than a unit of X on the page: `1` makes a
square of data a square, and the plot is the largest rectangle of that shape that fits:

```csharp
using MatPlotLibNet;

var correlation = new double[,]
{
    { 1.0, 0.8, 0.1, -0.4 },
    { 0.8, 1.0, -0.3, -0.2 },
    { 0.1, -0.3, 1.0, 0.6 },
    { -0.4, -0.2, 0.6, 1.0 },
};

Plt.Create()
    .WithTitle("Correlation")
    .WithSize(520, 520)
    .AddSubPlot(1, 1, 1, ax => ax.MatShow(correlation))
    .Save("matshow_correlation.svg");
```

![A four by four matrix as square cells coloured from purple to yellow, the first row on top, the columns numbered along the top, a colour bar on the right](images/matshow_correlation.png)

The spy plot and the calendar heatmap set an aspect of one as well now, so their cells are square at any figure size.

**Each column of parallel coordinates in its own units.** A column's line carries ticks over that column's own range, a short mark
with its number to the left at the height that value is drawn at, so a value can be read and not only compared. The chart of
[1.20.0](#1200) is drawn with them.

**An icicle chart.** `Icicle(root)` draws a hierarchy as one row of cells for each level, the cells of a node side by side under
it, each as wide as its share of the node's width, in the order stored. The root is not drawn:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;

var budget = new TreeNode
{
    Label = "Budget",
    Children =
    [
        new TreeNode
        {
            Label = "Engineering",
            Children =
            [
                new TreeNode { Label = "Platform", Value = 40 },
                new TreeNode { Label = "Apps", Value = 25 },
                new TreeNode { Label = "Data", Value = 15 },
            ],
        },
        new TreeNode
        {
            Label = "Sales",
            Children = [new TreeNode { Label = "Direct", Value = 30 }, new TreeNode { Label = "Partners", Value = 20 }],
        },
        new TreeNode
        {
            Label = "Operations",
            Children = [new TreeNode { Label = "Support", Value = 18 }, new TreeNode { Label = "Finance", Value = 12 }],
        },
    ],
};

Plt.Create()
    .WithTitle("Where the budget goes")
    .WithSize(760, 360)
    .AddSubPlot(1, 1, 1, ax => ax.Icicle(budget))
    .Save("budget_icicle.svg");
```

![Two rows of cells: Engineering, Sales and Operations on the top row, each as wide as its share of the budget, and under each the cells of its parts](images/budget_icicle.png)

**An arc diagram.** `GraphLayout.Arc` puts a network graph's nodes in a row, in the order stored, and draws every edge as a
semicircle above it. Under `SetAspect(1)` the arcs are half circles, and the axes make room for the highest:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models.Series;

GraphNode[] nodes = [new("Ada"), new("Ben"), new("Cleo"), new("Dev"), new("Eli"), new("Fay"), new("Gus")];
GraphEdge[] edges =
[
    new("Ada", "Dev"), new("Ada", "Gus"), new("Ben", "Cleo"), new("Ben", "Fay"),
    new("Cleo", "Dev"), new("Dev", "Eli"), new("Eli", "Gus"), new("Cleo", "Gus"),
];

Plt.Create()
    .WithTitle("Who works with whom")
    .WithSize(800, 420)
    .AddSubPlot(1, 1, 1, ax => ax
        .NetworkGraph(nodes, edges, s => s.Layout = GraphLayout.Arc)
        .SetAspect(1)
        .HideAllAxes())
    .Save("arc_diagram.svg");
```

![Seven names in a row with eight half-circle arcs above them joining the pairs that work together, the longest from Ada to Gus](images/arc_diagram.png)

**A stem-and-leaf plot.** `StemAndLeaf(sample, leafUnit)` writes every observation on a row: the digits above the last one as the
stem and the last digit as a leaf, cut toward zero. Each leaf has a column of its own, so the leaves line up in any font. The leaf
unit, a power of ten, is chosen from the sample when you give none:

```csharp
using MatPlotLibNet;

double[] ages = [12, 15, 21, 23, 23, 38, 41, 44, 47, 52, 53, 58, 61];

Plt.Create()
    .WithTitle("Ages")
    .WithSize(500, 350)
    .AddSubPlot(1, 1, 1, ax => ax.StemAndLeaf(ages))
    .Save("stem_and_leaf_ages.svg");
```

![Six rows of stems from 1 to 6, a bar, and the leaves of each in columns under each other, with the key 1 | 2 = 12 at the lower left](images/stem_and_leaf_ages.png)

The table underneath is a `TableSeries`, which gained `ColumnAlignments` (left, centre or right for each data column) and
`ColumnWidths` (relative widths): the stems are aligned to the right, against the bar.

**A target on a waterfall.** `Targets` holds one absolute level for each step, on the scale the bars stand on, and the chart marks
each level across its bar, over it:

```csharp
using MatPlotLibNet;

string[] steps = ["Opening", "Q1", "Q2", "Q3", "Q4", "Closing"];
double[] amounts = [100, 30, -20, 40, -10, 140];

Plt.Create()
    .WithTitle("Budget against target")
    .WithSize(640, 400)
    .AddSubPlot(1, 1, 1, ax => ax
        .Waterfall(steps, amounts, s =>
        {
            s.TotalIndices = [0, 5];
            s.Targets = [100, 125, 110, 150, 145, 150];
        })
        .SetYLabel("Budget (k€)"))
    .Save("budget_waterfall.svg");
```

![A waterfall of six bars with a short black mark across each bar at its target: the first quarter ends above its target, the third and the opening exactly on it](images/budget_waterfall.png)

A missing target (NaN) is a step with no mark, and the value axis makes room for the highest target.

### Changed

**Several figures on one HTML page can share it.** `SaveOptions.SvgIdPrefix` puts a prefix in front of every id an SVG defines and
every reference to one, so the figures' clip paths, hatches and gradients cannot collide:

```csharp
using MatPlotLibNet;

var growth = Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax.FillBetween([1.0, 2.0, 3.0], [1.0, 4.0, 9.0]))
    .Build();

growth.Save("growth.svg", new SaveOptions { SvgIdPrefix = "growth" });
```

![An area that rises from 1 on the left to 9 on the right, filled down to zero](images/growth.png)

The second figure takes a prefix of its own:

```csharp
using MatPlotLibNet;

var decline = Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax.FillBetween([1.0, 2.0, 3.0], [9.0, 4.0, 1.0]))
    .Build();

decline.Save("decline.svg", new SaveOptions { SvgIdPrefix = "decline" });
```

![An area that falls from 9 on the left to 1 on the right, filled down to zero](images/decline.png)

Within one SVG, every subplot after the first writes ids with its own number (`s1-clip-0`, `s2-hatch-0`), where two subplots
had both written `clip-0`.

## 1.25.0

A value a chart works out now has one owner that every reader asks. A colour bar puts its ticks where the chart's normaliser
puts the colours, a theme owns the grey that reference lines and outlines wear, a grid you changed stays a change over
whichever theme the figure is drawn under, an inset is built where it stands, the strength of a light reaches the surfaces
and bars it lights, and a relative rotation graph always shows its centre. Fifteen rows of the [roadmap](Roadmap) are done in
the release, and `Save("chart.png")` without the Skia package no longer writes SVG under a raster name.

The statistics grew with it: a Q-Q plot against other distributions, the number at risk and the log-rank test under a survival
curve, the other control charts with Nelson's tests, and an anchored VWAP and a volume profile beside the price.

### Added

**A Q-Q plot against another distribution.** `ProbabilityPlot(sample, reference)` is `QQPlot` for a distribution you choose.
`QQReference` names it: `Normal`, `Exponential`, `Uniform`, `LogNormal(sigma)`, `FittedLogNormal(sample)`,
`StudentT(degreesOfFreedom)`, or `Of(name, quantile)` with the quantile function of your own. Waiting times between arrivals
are the textbook case for an exponential reference:

```csharp
using MatPlotLibNet;

double[] waits = [2.1, 0.4, 5.6, 1.3, 0.9, 3.8, 0.2, 1.7, 2.6, 0.6, 8.4, 1.1,
                  0.7, 4.2, 1.9, 0.3, 3.1, 1.5, 0.8, 2.3];

Plt.Create()
    .WithTitle("Minutes between arrivals against the exponential distribution")
    .WithSize(700, 500)
    .AddSubPlot(1, 1, 1, ax => ax
        .ProbabilityPlot(waits, QQReference.Exponential, parts => parts.Points.Alpha = 0.8)
        .SetYLabel("Minutes between arrivals"))
    .Save("probability_plot.svg");
```

![Twenty waiting times against the exponential quantiles: blue points along a red line, the longest wait, 8.4 minutes, above it](images/probability_plot.png)

The points stand along the red least-squares line, and the longest wait, 8.4 minutes, stands above it. A sample that follows
the reference lies on the line up to location and scale: the line climbs about 2.3 minutes for each unit of the exponential's
quantile, which is the scale, and starts near 0, which is the location. The X axis is titled "Theoretical quantiles
(exponential)"; a reference whose quantile is not a finite number at a plotting position is refused by name. `QQPlot` is
`ProbabilityPlot` against `QQReference.Normal` and draws the picture it always did.

**The number at risk and the log-rank test.** `RiskTable(groups)` is an axes you stack under `KaplanMeier` and share the X axis
with. For each group and each time it writes how many subjects are still at risk, directly under that time on the curve, and
below the rows one line that tests whether the groups' survival differs.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Models.Series;

SurvivalGroup[] arms =
[
    new("Treatment", [6, 7, 10, 15, 19, 25, 32, 34], [true, true, false, true, false, true, false, false]),
    new("Placebo", [1, 2, 3, 4, 5, 8, 8, 11], [true, true, true, false, true, true, true, true]),
];

Plt.Create()
    .WithTitle("Time to relapse")
    .WithSize(800, 600)
    .WithGridSpec(2, 1, heightRatios: [4, 1])
    .AddSubPlot(GridPosition.Single(0, 0), ax => ax.KaplanMeier(arms).WithLegend(), key: "survival")
    .AddSubPlot(GridPosition.Single(1, 0), ax => ax.ShareX("survival").RiskTable(arms).SetXLabel("Weeks"))
    .Save("risk_table.svg");
```

![A survival curve for two arms with the number at risk under it, and the line "Log-rank χ²(1) = 7.85, p = 0.0051"](images/risk_table.png)

The treatment arm has 8 subjects at risk at week 0 and 2 at week 30, the placebo arm 8 at week 0 and 1 at week 10, none from
week 15. The line under the rows is the Mantel-Cox log-rank test, the one R's `survdiff` and lifelines compute:
`Log-rank χ²(1) = 7.85, p = 0.0051`. With no event in any group it says there is nothing to compare, and one group has no
test. `times` chooses the columns; without it they are the ticks the automatic locator gives from 0 to the longest follow-up.
The callback receives `RiskTableParts` (the count annotations, the test line and the `LogRankResult`). The counts stand
exactly under their times because axes that share a scale now share its margins as well as its range (see Changed).

**Other control charts, and Nelson's tests.** `ShewhartChart(data, rules, limits)` draws a marked line, the centre line, the
two limits and the flagged points for what a `ControlChartData` plots: `Individuals` (what `ControlChart` draws), `MovingRange`,
`XBar`, `Range`, `P` and `C`. `ControlRules` is a flags enum numbered as Nelson numbers his eight tests, combined with `|`.
Here the limits are those of an earlier period, and the process drifts up from the eleventh subgroup:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Rendering.TickLocators;

// Twenty subgroups of five fills; from the eleventh on the process drifts up by half a gram.
double[][] subgroups = [.. Enumerable.Range(0, 20).Select(i =>
    Enumerable.Range(0, 5).Select(j => 50 + ((i * 7 + j * 3) % 9 - 4) * 0.25 + (i >= 10 ? 0.5 : 0)).ToArray())];

Plt.Create()
    .WithTitle("Fill weight, mean of five")
    .WithSize(800, 450)
    .AddSubPlot(1, 1, 1, ax => ax
        .ShewhartChart(ControlChartData.XBar(subgroups), ControlRules.Nelson1 | ControlRules.Nelson2,
            new ControlLimits(Center: 50, Lower: 49.2, Upper: 50.8),
            parts => { parts.Values.Label = "subgroup mean"; parts.Violations.Label = "out of control"; })
        .SetXLabel("Subgroup")
        .SetXTickLocator(new MultipleLocator(5))
        .SetYLabel("Weight (g)")
        .WithLegend())
    .Save("xbar_chart.svg");
```

![An X-bar chart: a blue line of twenty subgroup means between the dashed limits UCL 50.8 and LCL 49.2, with the subgroups 12, 19 and 20 marked in orange](images/xbar_chart.png)

Subgroup 12 is beyond the upper limit (test 1). The run above the centre line, from subgroup 11 on, reaches nine points at
subgroup 19, and test 2 flags that point and each later one, so 19 and 20 are marked too. A value on a limit is not beyond it.
The subgroup charts take subgroups of 2 to 10 values, with the constants A2, D3 and D4 tabulated for those sizes; the p and c
charts take binomial and Poisson limits and stop a lower limit at 0. `ControlChart` draws what it always did.

**Anchored VWAP and the volume profile.** `Vwap(bars, anchor)` averages the typical price, (high + low + close) / 3, weighted
by volume, from the bar you pick: before it there is no value, and at anchor 0 it is the cumulative VWAP.
`VolumeProfile(bars, bins)` adds each bar's volume to the price bin its close falls in and draws the bins as horizontal bars on
the secondary X axis.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Indicators;

var random = new Random(7);
int bars = 60;
double[] close = new double[bars], high = new double[bars], low = new double[bars], volume = new double[bars];
double price = 100;
for (int i = 0; i < bars; i++)
{
    price += (random.NextDouble() - 0.5) * 2;
    close[i] = price;
    high[i] = price + random.NextDouble();
    low[i] = price - random.NextDouble();
    volume[i] = 1000 + random.Next(2000);
}

double[] index = [.. Enumerable.Range(0, bars).Select(i => (double)i)];
Plt.Create()
    .WithTitle("Volume by price, and the VWAP since bar 30")
    .WithSize(900, 500)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(index, close, line => line.Label = "Close")
        .Vwap(OhlcvBars.Hlcv(high, low, close, volume), anchor: 30, vwap => vwap.Label = "VWAP from bar 30")
        .VolumeProfile(OhlcvBars.Cv(close, volume))
        .SetXLabel("Bar")
        .SetYLabel("Price")
        .WithLegend())
    .Save("volume_profile.svg");
```

![A price line over sixty bars, an orange VWAP that starts at bar 30, and green volume bars growing from the right edge](images/volume_profile.png)

The orange line starts at bar 30, the anchor, and stands near 102.8 at the end. The green bars grow from the right edge of the
plot and are as thick as the twelve price bins; the top axis counts volume, 0 at the right edge, and the longest bar, which
stands against its 20 000 mark, covers a quarter of the plot's width. The streaming form is `StreamingVwap`, whose
`AnchorHere()` makes the average restart at the next bar, and `new Vwap(df.Hlcv(highCol, lowCol, closeCol, volumeCol), anchor)` reads it
from a data frame. The library has 59 indicators now.

**A neutral grey that the theme owns.** `Theme.NeutralColor` is the grey of reference lines, levels, Fibonacci lines,
trendlines, waterfall connectors, the stem baseline, a dumbbell's connector and the outlines of a map. A theme that sets none
derives it from its plot: the library's grey where it stands at 3 : 1 or more against the plot, else the nearest grey that does.
Nord, Dracula, Monokai, Gruvbox and OpsPanel, where the old grey stood at 2.3 to 2.9 : 1, get their own. `ThemeBuilder` has
`WithNeutralColor(color)` to set one by hand. A dumbbell's connector and a map's outline take no colour slot, so the next series
has the colour it would have had without them. See [[Styling]].

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[] weekNumber = [1, 2, 3, 4, 5, 6, 7, 8];
double[] throughput = [3.1, 3.9, 3.4, 4.8, 5.2, 4.9, 6.3, 6.8];

Plt.Create()
    .WithTheme(Theme.Nord)
    .WithTitle("Reference lines under Nord")
    .WithSize(700, 450)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(weekNumber, throughput, s => s.Label = "Throughput")
        .AxHLine(5.0, line => line.Label = "Target")
        .AxHLine(3.0, line => line.Label = "Floor")
        .SetXLabel("Week")
        .WithLegend())
    .Save("neutral_colour.svg");
```

![A line chart on Nord's dark background with two dashed grey reference lines, Target at 5 and Floor at 3](images/neutral_colour.png)

The two dashed lines are the neutral grey of the Nord theme, #8D8D8D, which stands at 3 : 1 against its plot; the grey fixed
before this release, #808080, stood at 2.55 : 1. Under `Theme.Default` they are #808080 as ever.

**The date of a calendar's first cell.** `HeatmapSeries.FirstCellDate` holds the date of the cell in row 0, column 0, which
`CalendarHeatmap` sets; the date of every other cell follows from its column and row. See Changed for the table.

### Changed

**A colour bar puts its ticks where the colours are.** The bar beside a heatmap under a log normaliser used to space its ticks
evenly in the value, so the tick 200 on a bar of 1 to 1000 stood at 0.199 of the bar while its cells are drawn in the colour at
0.767. The tick now stands where the colour is, the ticks crowd towards the top of the bar as the colours do, and a tick that
would stand within one label of the one before it is left out. A normaliser that bands its colours has its ticks on the band
boundaries. A spectrogram's bar names the range of its magnitudes, not 0 to 1. A linear bar draws as it did.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling.ColorMaps;

double[,] counts = new double[6, 8];
for (int r = 0; r < 6; r++)
    for (int c = 0; c < 8; c++)
        counts[r, c] = Math.Pow(10, 2 + (r * 8 + c) / 48.0);

Plt.Create()
    .WithTitle("Requests per cell, 100 to 1000 on a log scale")
    .WithSize(700, 450)
    .AddSubPlot(1, 1, 1, ax => ax
        .Heatmap(counts)
        .WithColorMap("plasma")
        .WithNormalizer(new LogNormalizer())
        .WithColorBar(cb => cb with { Label = "requests" }))
    .Save("heatmap_log_colorbar.svg");
```

![A heatmap in the plasma colour map, 100 to 1000, with a colour bar whose ticks 10², 2×10², 3×10², 4×10² and 6×10² crowd towards the top](images/heatmap_log_colorbar.png)

The figure wears matplotlib's default theme, under which a `LogNormalizer` is matplotlib's `LogNorm`: the colours run over the
logarithm of the value from the smallest value to the largest. The range holds one power of ten, so the bar's ticks are 10² and
the multiples 2×10², 3×10², 4×10² and 6×10² that matplotlib labels too, and the gaps between them shrink towards the top as the
colours do; 10² stands at the bottom of the bar, where the darkest cell's colour is.

**Saving to `.png`, `.pdf` or `.gif` without an exporter is refused.** `Save("chart.png")` in a program that does not use
`MatPlotLibNet.Skia` used to write an SVG document under the raster name and report success. It now throws an
`InvalidOperationException` that names the package, before the file is opened, so a file that was there stays. A `.gif` is an
animation's format, and its message sends you to `SaveGif`. Any other extension still writes SVG.

```csharp
using MatPlotLibNet;

double[] x = [1, 2, 3];
double[] y = [1, 4, 9];

try
{
    Plt.Create().AddSubPlot(1, 1, 1, ax => ax.Plot(x, y)).Save("chart.png");
}
catch (InvalidOperationException refusal)
{
    Console.WriteLine(refusal.Message);
}
```

Without the package this prints that a .png file needs the exporters of `MatPlotLibNet.Skia`, which is not loaded; with it
referenced and one of its members called (for example `figure.ToPng()`), the file is written.

**The strength of a light reaches what it lights.** `WithLighting(dx, dy, dz, ambient, diffuse)` used two constants and shaded
every face by the light's direction alone; the ambient and diffuse arguments changed nothing. The intensity is now
`ambient + diffuse · (dot + 1) / 2`, held to 0 to 1, which at the defaults, 0.3 and 0.7, is matplotlib's own shading. A light of
your own (`ILightSource`) shades a 3-D bar as it shades a surface. The scene group no longer carries `data-light-*`,
`data-face-normal` and `data-base-color` attributes: no script read them. See [[Advanced]].

<!-- example: light-bars -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[] barColumn = [0, 1, 2, 0, 1, 2];
double[] barRow = [0, 0, 0, 1, 1, 1];
double[] barHeight = [3, 5, 2, 4, 6, 1];

Plt.Create()
    .WithTitle("A light with no ambient part: ambient 0, diffuse 1")
    .WithSize(640, 500)
    .AddSubPlot(1, 1, 1, ax => ax
        .WithCamera(elevation: 25, azimuth: -60)
        .WithLighting(dx: -0.4, dy: -0.8, dz: 0.45, ambient: 0.0, diffuse: 1.0)
        .Bar3D(barColumn, barRow, barHeight, s => { s.Color = Colors.Tomato; s.BarWidth = 0.6; }))
    .Save("light_direct.svg");
```

![Six tomato-coloured bars; the faces turned away from the light are almost black](images/light_direct.png)

The same bars with no direct part:

<!-- continues: light-bars -->
```csharp
Plt.Create()
    .WithTitle("A light with no direct part: ambient 1, diffuse 0")
    .WithSize(640, 500)
    .AddSubPlot(1, 1, 1, ax => ax
        .WithCamera(elevation: 25, azimuth: -60)
        .WithLighting(dx: -0.4, dy: -0.8, dz: 0.45, ambient: 1.0, diffuse: 0.0)
        .Bar3D(barColumn, barRow, barHeight, s => { s.Color = Colors.Tomato; s.BarWidth = 0.6; }))
    .Save("light_ambient.svg");
```

![The same six bars, every face in the same tomato colour](images/light_ambient.png)

With no ambient part, the faces turned away from the light are almost black and the top faces are lit; with no direct part, every
face has the same colour and the bars look flat. The defaults, 0.3 and 0.7, are in between, and are matplotlib's own shading.

**A grid you changed stays a change.** `WithGrid` is kept as a change over the theme's grid, so a figure written under one theme
and read back under another keeps your change and takes the rest of the grid from the theme; a second `WithGrid` adds to the
first. `ShowGrid(false)` under a theme that draws a grid hides it, where it was drawn anyway. The rings and spokes of a polar
chart and the walls of a 3-D chart follow the same grid in colour, width and line style, where they were a fixed light grey
half a pixel wide, and under matplotlib's classic theme a shown grid is classic's own: black, dotted, 0.5. See [[Styling]].

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Styling;

double[] gridAngle = [.. Enumerable.Range(0, 100).Select(i => i * 2 * Math.PI / 100)];
double[] gridRadius = [.. gridAngle.Select(a => 1 + Math.Cos(3 * a))];

Plt.Create()
    .WithTitle("A polar chart on a dashed crimson grid")
    .WithSize(600, 600)
    .AddSubPlot(1, 1, 1, ax => ax
        .PolarPlot(gridRadius, gridAngle, s => { s.Color = Colors.Blue; s.LineWidth = 2; })
        .WithGrid(g => g with { Color = Colors.Crimson, LineStyle = LineStyle.Dashed }))
    .Save("polar_grid.svg");
```

![A three-petalled blue curve on a polar axes whose rings and spokes are dashed crimson lines](images/polar_grid.png)

The rings and the spokes are both dashed and crimson: a polar grid follows `WithGrid` in colour, width and line style, where it
had been a fixed light grey half a pixel wide, and a dashed ring is a closed polyline, since a circle has no dash.

**An inset is built where it stands.** `AddInset` gives its callback a builder over the inset itself, so the legend, tick locators
and formatters (an `ITickFormatter` of your own among them), scales, overlays and colour bar you set stay, the grid is the
theme's of the figure it is drawn under, and an inset can hold an inset. See [[Advanced]].

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Styling;

double[] signalX = [.. Enumerable.Range(0, 50).Select(i => i / 5.0)];
double[] signalY = [.. signalX.Select(v => Math.Sin(3 * v) * Math.Exp(-v / 4))];
double[] zoomX = [.. signalX.Where(v => v <= 1.5)];
double[] zoomY = [.. zoomX.Select(v => Math.Sin(3 * v) * Math.Exp(-v / 4))];

Plt.Create()
    .WithTitle("An inset that keeps its legend")
    .WithSize(750, 450)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(signalX, signalY, s => s.Label = "Full signal")
        .WithLegend(LegendPosition.LowerLeft)
        .AddInset(0.5, 0.45, 0.45, 0.45, inset => inset
            .Plot(zoomX, zoomY, s => { s.Label = "Detail"; s.Color = Colors.Crimson; })
            .WithLegend()))
    .Save("inset_legend.svg");
```

![A damped sine wave with the legend "Full signal" at the lower left and an inset of its first 1.5 units, whose own legend reads "Detail"](images/inset_legend.png)

The inset has a legend of its own, "Detail", beside the main chart's "Full signal". The legend, tick locators and formatters,
scales, overlays and colour bar of an inset are the ones its callback sets.

**The tables of two charts say more.** The table of a `Marimekko` chart has a row for each column, with its name, the edge it
begins at, the edge it ends at and the height of each segment's cell, where it listed the points the chart draws. The table of a
`CalendarHeatmap` has the date of every cell. See [[Accessibility]].

```csharp
using MatPlotLibNet;

DateTime[] days = [new(2025, 1, 6), new(2025, 1, 7), new(2025, 1, 8), new(2025, 1, 13)];
double[] commits = [3, 0, 5, 2];

var calendar = Plt.Create().AddSubPlot(1, 1, 1, ax => ax.CalendarHeatmap(days, commits)).Build();

Console.WriteLine(string.Join("\n", calendar.ToDataTables().Select(table => table.ToCsv().TrimEnd())));
```

![A calendar heatmap of two weeks: Monday of the first week in green, Tuesday in dark purple, Wednesday in yellow, and Monday of the second week in blue, the other cells empty, with a colour bar from 0 to 5](images/calendar_table.png)

The calendar's table starts with these rows, a date for every cell and the padding cells of the first and last week with no value:

```text
row,column,date,value
Mon,0,2025-01-06,3
Mon,1,2025-01-13,2
Tue,0,2025-01-07,0
Tue,1,2025-01-14,NaN
Wed,0,2025-01-08,5
```

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models.Series;

var marimekko = Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax.Marimekko(
        ["Retail", "Online"],
        [new BarGroup("Brand A", [30, 15]), new BarGroup("Brand B", [20, 25])]))
    .Build();

Console.WriteLine(string.Join("\n", marimekko.ToDataTables().Select(table => table.ToCsv().TrimEnd())));
```

![A Marimekko chart of two columns, Retail wider than Online, each split into Brand A in blue below and Brand B in orange above, with a legend naming both brands](images/marimekko_table.png)

The Marimekko chart's table has a row for each column, in percent of the whole (Retail is 50 of 90, Online 40 of 90), and
each segment's cell as a share of its column:

```text
category,left,right,Brand A,Brand B
Retail,0,55.55555555555556,60,40
Online,55.55555555555556,100,37.5,62.5
```

**The violin reads the Gaussian density.** A violin's width at a height is the sample's Gaussian kernel density there
(Silverman's bandwidth, the estimator of the density plot and the ridgeline) at 100 heights, scaled so that the widest point is
the violin's width. On twelve observations the outline it replaces had five bumps and pinched to nothing; the density is one
hump. A sample without spread is a spike. Every violin and raincloud picture changes.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[][] twelve = [[2.1, 2.4, 2.6, 2.9, 3.0, 3.1, 3.4, 3.6, 3.8, 4.2, 5.1, 6.3]];

Plt.Create()
    .WithTitle("A violin of twelve observations")
    .WithSize(500, 450)
    .AddSubPlot(1, 1, 1, ax => ax
        .Violin(twelve, s => { s.Color = Colors.RebeccaPurple; s.Alpha = 0.6; })
        .SetYLabel("Value"))
    .Save("violin_density.svg");
```

![A purple violin of twelve observations: one smooth hump, widest near 3, a thin tail up to 6.3](images/violin_density.png)

The outline is one smooth hump, widest near 3 where most of the observations stand, with a thin tail up to the largest, 6.3.
The outline it replaces counted the observations in a window and had several bumps on a sample this small.

**A regression band uses the exact Student t quantile.** A 90 % band was drawn as wide as a 95 % one, because the quantile came
from a table of five values; it is computed now, at every degree of freedom.

**Axes that share a scale share its margins.** An axes that shares X or Y with another read only its own series for its margins
and sticky edges, so one value could stand at two pixels: a count 3.3 px off its curve on a risk table. Both axes now range, pad
and clamp from the same series. A figure that shares a scale with an axes that has sticky edges (bars, an area, a histogram) and
has none itself loses its margin on that side.

**A relative rotation graph shows its centre.** With the quadrant grid on, the range holds 100/100 where every asset leads or every
asset lags, so the four quadrants and the crosshair stay in view. See [[RelativeRotationSeries]].

```csharp
using MatPlotLibNet;

int rotationWeeks = 80;
var rotationNoise = new Random(3);
double[] rotationBenchmark = new double[rotationWeeks];
double rotationLevel = 100;
for (int week = 0; week < rotationWeeks; week++)
{
    rotationLevel *= 1 + (rotationNoise.NextDouble() - 0.5) * 0.004;
    rotationBenchmark[week] = rotationLevel;
}

double[] Leader(double pull) =>
    [.. rotationBenchmark.Select((b, week) => b * (1 + pull * Math.Pow(week / (double)rotationWeeks, 2)))];

Plt.Create()
    .WithTitle("Three assets that all lead their benchmark")
    .WithSize(800, 650)
    .AddSubPlot(1, 1, 1, ax => ax
        .SetXLabel("RS-Ratio")
        .SetYLabel("RS-Momentum")
        .RelativeRotation([Leader(0.6), Leader(0.4), Leader(0.25)], rotationBenchmark, ["Alpha", "Beta", "Gamma"],
            s => s.TailLength = 12))
    .Save("rrg_centre.svg");
```

![A relative rotation graph of three assets in the upper right quadrant, with the 100/100 centre and the three other quadrants in the lower left corner](images/rrg_centre.png)

All three assets lead, so their tails stand above 100 on both axes, yet the plot reaches 100 on both: the centre where the four
quadrants meet is in the lower left corner, and the crosshair and the tinted quadrants are drawn. Before, the range ended at
the tails and the plot showed one quadrant and no crosshair.

**`Vwap(prices, volumes)` refuses arrays of different lengths** instead of cutting to the shorter, as every other indicator has
since 1.24.0.

## 1.24.0

Every Y axis of a chart now belongs to one container. The primary axis is the first axis of the left side, and each
further axis stacks outward past the one before it, on either side and as many times as the chart needs one:
`WithAddRightYAxis` and `WithAddLeftYAxis` add an axis with its own range, ticks, colour, series and legend entry, and
the four scales 1.23.0 stopped at are no limit any more. The older verbs for a second and for an outward-stacked Y axis
are replaced by these two.

The release also places the texts of a chart with more care: a legend that stands where it covers the fewest marks, annotations
in the theme's text size that can be moved by a number of pixels or out of the way of the data, a bar's value label beyond
the bar's end whichever way the bar points, and turned tick labels that have room beside the plot.

Thirteen more rows of the [roadmap](Roadmap) are done in the same release, each one rule where there had been two. A colour bar
puts its ticks at round numbers, a polar axes has one radial scale, a filled contour fills its grid, a series that cannot be
drawn from its data is refused when it is built, and a map keeps its holes, is coloured by a value, carries data and comes
back from JSON.

### Added

**Any number of Y axes.** Call `WithAddRightYAxis` or `WithAddLeftYAxis` once for each axis the chart has. Each call
stacks one more axis on its side, past the ones already there, with nothing to count and no "second" or "third" in a
name. On the left, the first axis you add stands next to the primary one, which stays the axis nearest the plot. The
callback gets one builder that has the same verbs for every axis: `SetYLabel`, `SetYLim`, `SetYAxisColor`, `Plot`,
`Scatter`, `StreamingPlot` and `WithDirectLabel`. This chart has five scales, the primary one and two more on each
side, and `WithYAxisTitleGap(8)` leaves more room than the default 4 px between every title and its tick labels.

<!-- example: five-axes -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[] hour = [0, 4, 8, 12, 16, 20, 24];
double[] requests = [120, 80, 340, 610, 560, 380, 150];
double[] cpu = [18, 12, 46, 82, 74, 51, 22];
double[] memory = [3.1, 3.0, 4.2, 6.8, 6.4, 4.9, 3.5];
double[] queue = [0, 0, 4, 31, 22, 6, 1];
double[] latency = [42, 40, 55, 130, 118, 71, 48];

var figure = Plt.Create()
    .WithSize(1000, 500)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(hour, requests, s => { s.Label = "Requests"; s.Color = Colors.Crimson; })
        .SetXLabel("Hour of the day")
        .SetYLabel("Requests (per second)")
        .SetYAxisColor(Colors.Crimson)
        .WithAddRightYAxis(right => right
            .Plot(hour, cpu, s => { s.Label = "CPU"; s.Color = Colors.SteelBlue; })
            .SetYLabel("CPU (%)")
            .SetYAxisColor(Colors.SteelBlue))
        .WithAddRightYAxis(right => right
            .Plot(hour, memory, s => { s.Label = "Memory"; s.Color = Colors.ForestGreen; })
            .SetYLabel("Memory (GB)")
            .SetYAxisColor(Colors.ForestGreen))
        .WithAddLeftYAxis(left => left
            .Plot(hour, queue, s => { s.Label = "Queue"; s.Color = Css4Colors.DarkOrange; })
            .SetYLabel("Waiting jobs")
            .SetYAxisColor(Css4Colors.DarkOrange))
        .WithAddLeftYAxis(left => left
            .Plot(hour, latency, s => { s.Label = "Latency"; s.Color = Colors.RebeccaPurple; })
            .SetYLabel("Latency (ms)")
            .SetYAxisColor(Colors.RebeccaPurple))
        .WithYAxisTitleGap(8)
        .WithLegend())
    .TightLayout()
    .Build();

figure.Save("five_y_axes.svg");
```

![Five Y axes around one plot: Requests on the primary axis with Waiting jobs and Latency stacked past it on the left, CPU and Memory stacked on the right, each axis in the colour of its own line](images/five_y_axes.png)

Requests, the primary axis, stands against the plot's left edge, and Waiting jobs and then Latency stack past it, further
left; CPU stands against the right edge and Memory stacks past it. Every line peaks at noon, yet each is read on its
own axis, with its own range, its own tick numbers and its own title in the colour of its line. The colour reaches a
spine only on the first axis of a side, so the left spine is crimson and the right one steel blue; an axis stacked past
it draws no spine of its own. Every title stands 8 px from its tick labels, on the left and on the right alike, and 8 px
separate one axis from the next. Leave `WithYAxisTitleGap` out and both gaps are 4 px (matplotlib's `axes.labelpad` under the matplotlib themes: 4 pt under v2); a
title's own `Pad` (the text style given to `SetYLabel`) adds on top of either. A browser draws the same SVG with the
ink metrics of its own font, so there the two sides can differ by up to about 2 px. The legend lists all five lines,
and a line on any of the five axes can be named at its end with `WithDirectLabel`.

**Every axis reaches the JSON.** A figure written with `ToJson`, and sent by REST, SignalR and the MCP server, keeps
every axis, whatever their number, each with its own label, limits, ticks, colour and series.

<!-- continues: five-axes -->
```csharp
var copy = ChartSerializerDefault.Current.FromJson(figure.ToJson());
var axes = copy.SubPlots[0].YAxes;

Console.WriteLine($"{axes.Left.Count} left, {axes.Right.Count} right");
Console.WriteLine(copy.ToSvg() == figure.ToSvg());
```

It prints `3 left, 2 right`, the primary axis counting as the first of the left, and `True`. A figure that stays within
the four axes 1.23.0 allowed writes the same file as before. A 1.23.0 reader of a file with more axes keeps the first
two on the right and the first one past the primary on the left and draws exactly what this version draws of that
smaller figure; the axes past those, and their series, are left out and never merged onto a wrong axis.

**Annotations that move out of the way, and by a number of pixels.** Set `AvoidOverlap` on an annotation and its text moves
clear of the marks the chart drew, the legend and the other annotations, to the nearest of a fixed list of places that
covers the fewest; when it moved, a thin line joins it to its point, and an annotation with an arrow needs none. An
annotation that does not set it stands where it is anchored, as before. In this chart the legend stands in the upper
right, the line climbs through the points, and two notes lie almost on one point:

<!-- example: annotations-avoid-overlap -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;

double[] ramp = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

Plt.Create()
    .WithSize(700, 420)
    .AddSubPlot(1, 1, 1, ax => ax
        .WithTitle("Annotations that move out of the way")
        .Plot(ramp, ramp, line => { line.Label = "Growth"; })
        .WithLegend(LegendPosition.UpperRight)
        .Annotate("Start", 1.0, 1.1, ann => ann.AvoidOverlap = true)
        .Annotate("Halfway", 5.0, 5.0, ann => ann.AvoidOverlap = true)
        .Annotate("Halfway, noted twice", 5.1, 5.15, ann => ann.AvoidOverlap = true)
        .Annotate("Peak", 9.0, 9.0, ann =>
        {
            ann.AvoidOverlap = true;
            ann.ArrowTargetX = 9.0;
            ann.ArrowTargetY = 9.0;
        }))
    .Save("annotations_avoid_overlap.svg");
```

![A rising line with four notes, each beside its point, clear of the line and the legend, and joined to its point by a thin line](images/annotations_avoid_overlap.png)

The notes stand beside their points and not on the line; the two near the middle stand apart, one below its point and one
above and to the right of it, and "Peak" keeps the arrow that points at its point. An annotation can also be put where you want it with `OffsetX` and `OffsetY`, a
number of screen pixels from its point (`OffsetY` counts downward, as the picture does), and `VerticalAlignment` says
which part of the text stands on the point: `Baseline` as before, `Center`, `Top` or `Bottom`.

<!-- example: annotation-offset -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Rendering;

double[] x = [1, 2, 3, 4, 5];
double[] y = [2, 3, 5, 4, 6];

Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(x, y)
        .Annotate("Launch", 3.0, 5.0, ann =>
        {
            ann.OffsetX = 12;
            ann.OffsetY = -10;
            ann.VerticalAlignment = TextVerticalAlignment.Bottom;
        }))
    .Save("annotation_offset.svg");
```

![A line through five points with the word Launch just to the right of and above the peak at the third point](images/annotation_offset.png)

The note "Launch" stands 12 px to the right of its point and 10 px above it, its text standing on that place.

**Bars stacked on both sides of zero.** A stacked bar chart keeps two running sums, one for the layers at or above zero
and one for the layers below it, so a value below zero grows down from zero whatever the layers above it add up to. A Likert
chart, the answers that disagree below the middle line and the answers that agree above it, is one `Bar` call for each
answer and `SetBarMode(BarMode.Stacked)`:

<!-- example: likert-diverging-bars -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Styling;

string[] questions = ["Easy to use", "Fast", "Reliable", "Good value", "Would recommend"];
double[] stronglyDisagree = [-6, -4, -3, -10, -5];
double[] disagree = [-12, -8, -6, -15, -9];
double[] neutral = [14, 12, 10, 18, 11];
double[] agree = [41, 44, 47, 38, 43];
double[] stronglyAgree = [27, 32, 34, 19, 32];

Plt.Create()
    .WithTitle("How users rate the product (share of answers, %)")
    .WithSize(900, 480)
    .TightLayout()
    .AddSubPlot(1, 1, 1, ax => ax
        .Bar(questions, stronglyDisagree, s => { s.Label = "Strongly disagree"; s.Color = Color.FromHex("#B2182B"); })
        .Bar(questions, disagree, s => { s.Label = "Disagree"; s.Color = Color.FromHex("#EF8A62"); })
        .Bar(questions, neutral, s => { s.Label = "Neutral"; s.Color = Color.FromHex("#D9D9D9"); })
        .Bar(questions, agree, s => { s.Label = "Agree"; s.Color = Color.FromHex("#67A9CF"); })
        .Bar(questions, stronglyAgree, s => { s.Label = "Strongly agree"; s.Color = Color.FromHex("#2166AC"); })
        .SetBarMode(BarMode.Stacked)
        .AxHLine(0, line => { line.Color = Colors.Black; line.LineWidth = 1; })
        .SetYLabel("Share of answers (%)")
        .WithLegend(LegendPosition.OutsideRight))
    .Save("likert_diverging_bars.svg");
```

![Five stacked columns, one for each question: the two disagreeing answers, in red and orange, stand below the zero line, the strongest next to it, and the neutral, agreeing and strongly agreeing answers, in grey and two blues, stand above it](images/likert_diverging_bars.png)

Each column has its two disagreeing answers below the zero line and its three other answers above it, each starting where the
one before it ends on its side. The axis reaches from the lowest foot to the highest end. A value of zero goes with the
answers above, and a value that is not a number adds to neither sum.

**Polar bars that stack.** Set the bar mode of a polar axes to stacked and its `PolarBar` series stand on one another, wedge
by wedge, each starting where the one below it ends, and the rings reach the top of the highest stack. A wind rose of the
share of the hours by direction, in three classes of wind speed, is three `PolarBar` calls:

<!-- example: wind-rose-stacked -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Styling;

double[] bearings = [0, 45, 90, 135, 180, 225, 270, 315];
double[] theta = [.. bearings.Select(b => (90 - b) * Math.PI / 180)];
double[] calm = [3.1, 2.4, 4.0, 2.1, 3.0, 4.4, 3.3, 2.2];       // % of the hours, under 5 m/s
double[] breeze = [4.2, 3.6, 5.5, 2.9, 4.1, 6.0, 4.5, 3.2];     // 5 to 10 m/s
double[] strong = [2.2, 1.8, 3.3, 1.3, 2.3, 3.7, 2.3, 1.7];     // over 10 m/s

Plt.Create()
    .WithTitle("Wind Rose — share of the hours by direction and speed")
    .WithSize(640, 640)
    .AddSubPlot(1, 1, 1, ax => ax
        .PolarBar(calm, theta, s => { s.Color = Color.FromHex("#9ECAE1"); s.BarWidth = 0.9 * Math.PI / 4; s.Label = "under 5 m/s"; })
        .PolarBar(breeze, theta, s => { s.Color = Color.FromHex("#3182BD"); s.BarWidth = 0.9 * Math.PI / 4; s.Label = "5 to 10 m/s"; })
        .PolarBar(strong, theta, s => { s.Color = Color.FromHex("#08306B"); s.BarWidth = 0.9 * Math.PI / 4; s.Label = "over 10 m/s"; })
        .SetBarMode(BarMode.Stacked)
        .WithLegend())
    .Save("wind_rose_stacked.svg");
```

![A wind rose of eight wedges, each made of three layers, the palest nearest the centre and the darkest outermost, with rings labelled 2.5, 5.0, 7.5, 10.0 and 12.5](images/wind_rose_stacked.png)

Each of the eight directions has one wedge of three layers, the palest nearest the centre. The stacking is worked out when the
chart is drawn and written into no series, so the JSON of the figure is the JSON of three overlaid bar series. One bar series
alone is not a stack, and a radius that is not drawn (missing, infinite or below zero) adds nothing.

**The layers of a stack plot are named in the legend.** `Labels` names the layers of a `StackPlot`, and each name is an entry
of the legend in the colour its layer is drawn in; in an interactive chart a click on any of them hides or shows the whole
stack. The stack holds one colour of the cycle for each layer, so the line drawn after it takes the fourth colour, as in
matplotlib, and not one a layer already wears. A stack with no layer names keeps one entry under the series' name.

<!-- example: stackplot-legend-line -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;

double[] months = Enumerable.Range(1, 12).Select(m => (double)m).ToArray();
double[][] layers =
[
    [.. months.Select(m => 20 + 2 * m)],
    [.. months.Select(m => 15 + 3 * Math.Sin(m / 2.0) + m)],
    [.. months.Select(m => 10 + 1.5 * m)],
];
double[] target = [.. months.Select(m => 55 + 3.5 * m)];

Plt.Create()
    .WithTitle("Revenue by product line against the target")
    .WithSize(900, 480)
    .AddSubPlot(1, 1, 1, ax => ax
        .StackPlot(months, layers, s => s.Labels = ["Hardware", "Software", "Services"])
        .Plot(months, target, s => { s.Label = "Target"; s.LineWidth = 2; })
        .SetXLabel("Month")
        .SetYLabel("Revenue (k€)")
        .WithLegend(LegendPosition.UpperLeft))
    .Save("stackplot_legend_line.svg");
```

![Three stacked areas, blue, orange and green, with a red line above them; the legend lists Hardware, Software, Services and Target](images/stackplot_legend_line.png)

The legend lists the three layers in their own colours and the target in the colour after them, red. A pie, a donut and a
funnel take one colour of the cycle for each part in the same way, so a pie drawn after a line no longer repeats the line's
colour, and their legend lists a row for each named slice or stage in the colour of its wedge or bar, as matplotlib's legend lists a
pie's wedges; a waffle's categories and a chord's groups are listed in the colours they were given.

**A map coloured by a value.** `Choropleth` colours each country by a value through a colour map. The values are joined to the
countries of the built-in Natural Earth set by their three-letter code (`ADM0_A3`: FRA, NOR, and so on), or
`Choropleth("POP_EST")` reads a numeric property of the features, and `WithColorBar()` shows what the colours mean. This map
colours each country by the base-10 logarithm of its population:

<!-- example: choropleth-world -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Geo;
using MatPlotLibNet.Geo.Data;
using MatPlotLibNet.Geo.Projections;
using MatPlotLibNet.Styling;
using MatPlotLibNet.Styling.ColorMaps;

var populationOf = NaturalEarth110m.Countries()
    .Where(country => country.NumberOf("POP_EST") > 0)
    .ToDictionary(country => country.Properties["ADM0_A3"], country => Math.Log10(country.NumberOf("POP_EST")));

var figure = Plt.Create()
    .WithTitle("Population by country (log10)")
    .WithSize(1000, 560)
    .AddSubPlot(1, 1, 1, ax => ax
        .WithProjection(GeoProjection.Robinson)
        .Ocean(Color.FromHex("#dfeaf5"))
        .Choropleth(populationOf, ColorMaps.Plasma)
        .WithColorBar()
        .WithLegend(visible: false))
    .Build();

figure.Save("choropleth_world.svg");
```

![A world map in the Robinson projection with each country in a colour from purple to yellow, India and China the lightest, and a colour bar on the right whose ticks read 3, 4, 5, 6, 7, 8 and 9](images/choropleth_world.png)

`GeoFeature.NumberOf(property)` reads a property as a number, invariantly (a point is the decimal separator whatever the
culture of the process), and gives NaN where the feature has none; a country with no value is drawn in the colour map's bad
colour, and the bar reads the range of the values that can be drawn. The map has one projection, the one `WithProjection`
gave: `Ocean`, `Land`, `Borders`, `Coastlines` and every layer below read it, and a layer asked for before the axes has one is
refused with "call WithProjection first".

**A map comes back from JSON.** The map writes its projection, with the numbers it was made with by their PROJ names
(`lon_0`, `lat_0`, `lat_1`, `lat_2`), its features (the id of the built-in set, or a GeoJSON FeatureCollection with the holes
kept for features of your own), its values, its colour map and its normaliser, into the package data of the series:

<!-- continues: choropleth-world -->
```csharp
var copy = ChartSerializerDefault.Current.FromJson(figure.ToJson());

Console.WriteLine(copy.ToSvg() == figure.ToSvg());
```

It prints `True`. A process that reads such JSON before it has used any type of `MatPlotLibNet.Geo` calls
`GeoPolygonSeries.RegisterReader()` once. A 1.23.0 reader leaves the map out with the diagnostic for a series kind it does
not know, and the rest of the figure is intact.

**Data on a map.** `Points` and `Bubbles` mark places by latitude and longitude; the area of a bubble is in proportion to its
value, the largest drawn as a scatter marker of size 400 (20 points across). A place the projection cannot place, such as the far side of an
orthographic globe, is left out:

<!-- example: bubble-map -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Geo;
using MatPlotLibNet.Geo.Projections;
using MatPlotLibNet.Styling;

double[] cityLat = [35.68, 28.61, 31.23, -23.55, 19.43, 30.04, 19.08, 39.90, 23.81, 40.71, 6.52, 41.01, 51.51, -33.87];
double[] cityLon = [139.69, 77.21, 121.47, -46.63, -99.13, 31.24, 72.88, 116.41, 90.41, -74.01, 3.38, 28.98, -0.13, 151.21];
double[] cityMillions = [37.4, 31.0, 27.1, 22.0, 21.8, 21.3, 20.7, 20.5, 21.0, 18.8, 15.4, 15.5, 9.5, 5.3];

Plt.Create()
    .WithTitle("Largest cities — population in millions")
    .WithSize(1000, 520)
    .AddSubPlot(1, 1, 1, ax => ax
        .WithProjection(GeoProjection.Robinson)
        .Ocean(Color.FromHex("#1a3a5c"))
        .Land(Color.FromHex("#2d5a27"))
        .Borders(Color.FromHex("#4c7a45"), 0.2)
        .Bubbles(cityLat, cityLon, cityMillions, s => { s.Color = Color.FromHex("#FFB000"); s.Alpha = 0.75; })
        .WithLegend(visible: false))
    .Save("bubble_map.svg");
```

![A dark green world map on a dark blue ocean with fourteen amber bubbles at the largest cities, Tokyo's the largest](images/bubble_map.png)

`HexBins(latitudes, longitudes)` bins places into hexagons in the plane of the map, and `Flows` draws a line along the great
circle between two places for each `GeoFlow`, as wide as its quantity. A flow that crosses the antimeridian is cut where it
leaves the map on one side and starts again on the other:

<!-- example: flow-map -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Geo;
using MatPlotLibNet.Geo.Projections;
using MatPlotLibNet.Styling;

GeoFlow[] routes =
[
    new(new GeoCoordinate(35.68, 139.69), new GeoCoordinate(37.77, -122.42), 9),   // Tokyo to San Francisco
    new(new GeoCoordinate(51.51, -0.13), new GeoCoordinate(40.71, -74.01), 7),     // London to New York
    new(new GeoCoordinate(-33.87, 151.21), new GeoCoordinate(51.51, -0.13), 4),    // Sydney to London
    new(new GeoCoordinate(-23.55, -46.63), new GeoCoordinate(6.52, 3.38), 3),      // São Paulo to Lagos
    new(new GeoCoordinate(31.23, 121.47), new GeoCoordinate(25.2, 55.27), 5),      // Shanghai to Dubai
];

Plt.Create()
    .WithTitle("Freight routes — width by tonnes")
    .WithSize(1000, 520)
    .AddSubPlot(1, 1, 1, ax => ax
        .WithProjection(GeoProjection.Robinson)
        .Ocean(Color.FromHex("#1a3a5c"))
        .Land(Color.FromHex("#2d5a27"))
        .Flows(routes, Color.FromHex("#FFB000"), maxWidth: 4)
        .WithLegend(visible: false))
    .Save("flow_map.svg");
```

![A dark green world map with five amber curves between ports, the widest from Tokyo to San Francisco, which leaves the map on the right and starts again on the left](images/flow_map.png)

The widest line is the largest flow, Tokyo to San Francisco: its two pieces stand at the two edges of the map, because the
shortest path between them crosses the Pacific.

**Countries resized by a value, and a bubble at each.** `Cartogram` resizes each country so that its area is in proportion to
its value without moving its centre, and the countries together keep the area they had; a country with no value above zero
is left out. `Dorling` puts a bubble at the centre of each country instead:

<!-- example: cartogram-dorling -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Geo;
using MatPlotLibNet.Geo.Data;
using MatPlotLibNet.Geo.Projections;
using MatPlotLibNet.Styling;

var populationOf = NaturalEarth110m.Countries()
    .Where(country => country.NumberOf("POP_EST") > 0)
    .ToDictionary(country => country.Properties["ADM0_A3"], country => country.NumberOf("POP_EST"));

Plt.Create()
    .WithTitle("Population — countries resized, and a bubble at each")
    .WithSize(1000, 960)
    .AddSubPlot(2, 1, 1, ax => ax
        .WithProjection(GeoProjection.Robinson)
        .Ocean(Color.FromHex("#dfeaf5"))
        .Cartogram(populationOf, s => { s.Color = Color.FromHex("#d95f02"); s.StrokeColor = Colors.White; })
        .WithLegend(visible: false))
    .AddSubPlot(2, 1, 2, ax => ax
        .WithProjection(GeoProjection.Robinson)
        .Ocean(Color.FromHex("#dfeaf5"))
        .Land(Color.FromHex("#cfcfcf"))
        .Dorling(populationOf, s => { s.Color = Color.FromHex("#d95f02"); s.Alpha = 0.7; })
        .WithLegend(visible: false))
    .Save("cartogram_dorling.svg");
```

![Two world maps: above, the countries drawn in orange at a size in proportion to their population; below, the grey countries with an orange bubble at the centre of each, the largest two in India and China](images/cartogram_dorling.png)

The cartogram is a non-contiguous one: each country keeps its place and its shape and only its size changes. A country with
no value above zero, or that is not in the dictionary, is not drawn. A layer asked for before the axes has a projection is
refused with "call WithProjection first" and leaves the axes as it was.

### Changed

**A legend left at `Best` stands where it covers the fewest marks.** `WithLegend()` with no position, like
`LegendPosition.Best` itself, used to put the legend in the upper right corner whatever the data. It now tries the ten
places matplotlib's `loc='best'` tries, in its order, and takes the first one with the lowest score: the vertices of lines,
the centres of points, the bars and boxes and the paths a segment of which crosses the legend's box, hidden series and
annotation texts included. On a chart whose line climbs from the lower left into the upper right the legend now stands in the upper left. Cartesian,
polar and 3-D axes look for room; the legend of a map keeps the upper right corner. A position you name is kept, and the
classic theme keeps matplotlib's classic default, the upper right corner, through `Theme.DefaultLegendPosition`.

**Annotations and other texts take the theme's text size.** An annotation was drawn at size 10 under every theme; its text
now follows the theme as tick labels do, and its `Font` still overrides it. The labels of a radar chart, the percentages
of a pie, the node names of a network graph, a funnel's labels and the value labels of bars follow it too, and the start
names of a slope graph are centred on their markers at the size of its end names.

**A bar's value label stands beyond the bar's end.** With `ShowLabels`, the value of a bar that rises stands above its end
and the value of a bar that falls stands below its end, to the right or to the left of it on a horizontal bar, 4 px from
the end, on an axis that runs forwards and on one that runs backwards. Before, the label stood 4 px above the end on the
screen whichever way the bar pointed, which put the label of a bar below zero over the zero line, and, on an axis that runs
backwards, inside the bars.

<!-- example: bar-labels-beyond-the-end -->
```csharp
using MatPlotLibNet;

string[] groups = ["North", "South", "East", "West"];
double[] change = [3.0, -2.0, 5.0, -4.0];

Plt.Create()
    .WithSize(800, 380)
    .AddSubPlot(1, 2, 1, ax => ax
        .WithTitle("Axis running up")
        .Bar(groups, change, s => s.ShowLabels = true)
        .SetYLim(-6, 8))
    .AddSubPlot(1, 2, 2, ax => ax
        .WithTitle("Axis running down")
        .Bar(groups, change, s => s.ShowLabels = true)
        .SetYLim(8, -6))
    .Save("bar_labels_beyond_the_end.svg");
```

![Two bar charts of four bars: in the left one the labels of North and East stand above their bars and of South and West below theirs; in the right one, whose axis runs down, each label stands beyond the end of its bar again](images/bar_labels_beyond_the_end.png)

In both charts each label stands beyond the end of its bar, in the direction the bar points in the data: North and East,
which rise from zero, have theirs past the end they rise to, and South and West, which fall, past the end they fall to.
On the right, where the axis runs down, the end North and East rise to is the lower one.

**Turned tick labels have room beside the plot.** The layout measures a turned X tick label at its own rotation beside the
plot as well as below it, and a Y tick label at its own rotation: the first label of a crowded bottom axis, hung from its end,
no longer passes the left edge of the figure, and the last no longer passes the right edge. The margin, or the gutter between
two plots, grows by what stands out, and a figure whose labels stay inside its plot is laid out as before.

**A Y axis title stands the same distance from its tick labels on both sides.** For every Y axis, the primary one
included, the gap between the ink of the title and the ink of the widest tick label is now 4 px by default, set for the
whole chart with `WithYAxisTitleGap(pixels)` as in the example above. Before, a left title stood 12 px from its labels
and a right one 4 px at the theme's default size, and at 18 pt the right title touched its labels. At the default size a
left-hand title now stands about 8 px closer to its tick labels and a right-hand one where it was. The
layout reserves exactly the room the axes draw, in the default layout as well as the tight one: a left-hand title is no
longer cut off at the edge of the figure, a figure whose labels did not fit its margin or the gutter between subplots
gets a wider one (a two-column grid's 40 px gutter becomes 44 px), and one that reserved too much gets a narrower one.

**Every Y axis draws the way the primary one does.** An axis added past the primary takes its own scale, tick locator or
tick spacing and minor ticks, and a title with math markup (`$\alpha$ rate`) is drawn as math on every axis. Before,
every axis past the primary was drawn on a linear scale whatever its setting. The builder of an added axis has no verb
for the scale, which is a setting of the axis itself, reached through the container: `YAxes.Left[0].Axis` is the primary
Y axis, `YAxes.Left[1].Axis` the first axis added on the left, `YAxes.Right[0].Axis` the first one on the right, and so
on. Here the right axis is put on a log scale:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Styling;

double[] day = [1, 2, 3, 4, 5, 6, 7];
double[] visitors = [120, 135, 128, 150, 162, 171, 158];
double[] signups = [3, 12, 40, 150, 610, 2300, 9100];

var figure = Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(day, visitors, s => s.Color = Colors.Crimson)
        .SetYLabel("Visitors")
        .SetXLabel("Day")
        .WithAddRightYAxis(right => right
            .Plot(day, signups, s => s.Color = Colors.SteelBlue)
            .SetYLabel("Sign-ups")))
    .Build();

figure.SubPlots[0].YAxes.Right[0].Axis.Scale = AxisScale.Log;
figure.Save("log_right_axis.svg");
```

![Visitors on a linear left axis from 120 to 180, and sign-ups on a log right axis whose ticks read 10 to the power 1 up to 10 to the power 4](images/log_right_axis.png)

The crimson visitors line is read on the linear left axis, 120 to 180. The steel blue sign-ups line grows about fourfold
a day, so on the log axis on the right, with its ticks at 10¹, 10², 10³ and 10⁴, it is nearly straight; on a linear
axis it would lie flat along the bottom until the last two days.

**A colour bar's ticks are round numbers.** The bar asks a tick locator for its ticks, as an axis does, and takes as many as
fit along its length (a vertical bar one for every two lines of the tick font, a horizontal one for every three, from 2 to 9).
A bar for 0 to 11 reads 0, 2, 4, 6, 8 and 10 where it read 0.0, 2.2, 4.4, 6.6, 8.8 and 11.0; the bar beside the map above reads 3,
4, 5, 6, 7, 8 and 9. The labels share one number format, a tick stands where its value is on the gradient, the bar of a figure
reads the same ticks as the bar of an axes, and the layout reserves room for the widest label the bar can carry. The bar reads
the series that has values: the ocean or land of a map, a plain fill, backs none.

**A filled contour fills its grid in bands.** `ContourSeries` with `Filled` set and `Contourf` fill the bands between the
levels by one rule, over the points of the grid, with the lines as their edges. The fill follows the axes' range and the limits
you set. Before, the colour backdrop of a filled line contour covered the whole plot while its lines moved with a limit, and the
lowest band of a `Contourf` covered the whole plot rectangle:

<!-- example: contour-filled-limits -->
```csharp
using MatPlotLibNet;

double[] gx = Enumerable.Range(0, 41).Select(i => -4.0 + i * 0.2).ToArray();
double[] gy = Enumerable.Range(0, 41).Select(i => -4.0 + i * 0.2).ToArray();
var gz = new double[41, 41];
for (int r = 0; r < 41; r++)
    for (int c = 0; c < 41; c++)
        gz[r, c] = Math.Exp(-((gx[c] - 0.8) * (gx[c] - 0.8) + (gy[r] + 0.4) * (gy[r] + 0.4)) / 3)
                   - 0.6 * Math.Exp(-((gx[c] + 1.4) * (gx[c] + 1.4) + (gy[r] - 1.2) * (gy[r] - 1.2)) / 2);

Plt.Create()
    .WithTitle("A filled contour cut to a window")
    .WithSize(1000, 460)
    .AddSubPlot(1, 2, 1, ax => ax
        .WithTitle("Contour, Filled")
        .Contour(gx, gy, gz, s => { s.Filled = true; s.Levels = 8; })
        .SetXLim(-2, 2).SetYLim(-2, 2)
        .WithColorMap("viridis"))
    .AddSubPlot(1, 2, 2, ax => ax
        .WithTitle("Contourf")
        .Contourf(gx, gy, gz, s => s.Levels = 8)
        .SetXLim(-2, 2).SetYLim(-2, 2)
        .WithColorMap("viridis"))
    .Save("contour_filled_limits.svg");
```

![Two panels of the same field cut to the window from -2 to 2: the left one a filled line contour with the level lines drawn as the edges of its bands, the right one a Contourf without them](images/contour_filled_limits.png)

Both panels fill the whole window, and the left one draws the level lines the bands end at. A cell with a value that cannot be
drawn is left empty.

**A polar axes has one radial scale.** The grid and every polar series, lines, points, bars and heatmaps, read one scale. The
rings stand at round numbers, labelled in one number format (or by the axis' own formatter) at 22.5° so the labels stay
clear of the bars of a wind rose, and a ring labelled 10 stands exactly where a radius of 10 is drawn, whichever kind of series
draws it. The scale reaches 5 % beyond the farthest radius, or exactly the limit you gave the axes; a radius below zero is left
out. The wind rose above, whose largest stack reaches 14.1, reads 2.5, 5.0, 7.5, 10.0 and 12.5. Every polar picture changes.

**The density curve reaches past the sample.** A `Kde` curve is drawn from three bandwidths below the smallest value to three
above the largest, and its axes take that extent, so the tails fall to zero inside the plot. The curve of 1, 2, 3, 4, 5, 6 and
30 used to run 82.66 px beyond the plot on each side in a 500 × 350 figure.

**Series that draw without axes say so.** A stat tile, a donut, a funnel, a gauge, a progress bar, a bullet graph, a
sparkline, a Sankey, a clustermap and a pair grid draw no grid, ticks or frame, as a radar, a pie, a treemap, a table and a tree
grid already did. A KPI tile in a mosaic built by hand needs no `HideAllAxes()` any more (the call still works), and a chart that
mixes such a series with one that needs its axes keeps them.

**A series that cannot be drawn is refused when it is built.** Arrays that do not pair, a grid that is not one row for each y and
one column for each x, a mesh without one edge more than its cells, a Sankey link to a node that is not there, a stack plot layer
of another length than its x values and a 2-D histogram of fewer than one bin throw an `ArgumentException` at the verb, in one
wording, where they used to be read and then fail while the chart was drawn. A figure read from JSON builds through the same
verbs, so it is refused when it is read, and the MCP server names the place of the series in the spec:

<!-- example: surface-refused -->
```csharp
using MatPlotLibNet;

double[] x = [0, 1, 2];
double[] y = [0, 1];
double[,] z = new double[3, 3];

try
{
    Plt.Create().AddSubPlot(1, 1, 1, ax => ax.Surface(x, y, z)).Build();
}
catch (ArgumentException ex)
{
    Console.WriteLine(ex.Message);
}
```

It prints `Array lengths must match. The values have 3 rows and 3 columns; the axes give 2 y and 3 x values.` A regression or a
residual plot keeps its tolerance: what does not pair is skipped and reported through the chart diagnostics. The MCP server
accepts a stacked-area spec (x values and layers, no y values), which it used to refuse.

**The legend of a state timeline wears its states.** One entry, under the series' name, with a stripe for each distinct state in
the order the states first appear, each in the fill the timeline draws that state with: its colour and the hatch an explicit
pattern or a stated condition gives it.

**A map keeps its holes and its frame.** A country with a hole (Lesotho inside South Africa) is one path with the hole left
unfilled, where its ring used to be filled as a country of its own on top. The map's range is the projection's bounds exactly,
so a mark placed in projected coordinates by another series stands on the pixel the polygon of the same coordinates is drawn at
(it stood about 19 px off). `Land` and `Ocean` are `<path>` elements in the SVG now.

**A 3-D scatter draws the marker it names.** `MarkerStyle` of a `Scatter3D` series was written and read back, and the points were
circles whatever it held. Each point is now the marker the property names (a circle, square, triangle, diamond, pentagon, hexagon,
star, cross or plus, or none), in the plot and in the legend entry, as a 2-D scatter draws it, at the size the series gives:

<!-- example: scatter3d-markers -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[] x = [1, 2, 3, 4, 5, 6];
double[] y = [2, 5, 3, 6, 4, 7];
double[] z = [1, 3, 2, 5, 4, 6];

Plt.Create()
    .WithTitle("Two groups of points, two markers")
    .WithSize(640, 480)
    .AddSubPlot(1, 1, 1, ax => ax
        .WithCamera(elevation: 25, azimuth: -60)
        .Scatter3D(x[..3], y[..3], z[..3], s => { s.Label = "round"; s.MarkerStyle = MarkerStyle.Circle; })
        .Scatter3D(x[3..], y[3..], z[3..], s => { s.Label = "square"; s.MarkerStyle = MarkerStyle.Square; })
        .WithLegend())
    .Save("scatter3d_markers.svg");
```

![Six points in 3-D space, the first three round and the last three square, with a legend naming both kinds](images/scatter3d_markers.png)

In a figure that can be turned in the browser a marker that is not a circle moves as a whole when the scene is turned.

### Where the older second-axis calls went

Every Y axis of a subplot stands in the container `Axes.YAxes`: `Axes.YAxes.Right` and `Axes.YAxes.Left` each hold the axes of one
side, `Add()` stacks another, `FirstOrAdd()` takes the first or makes it, and slot 0 of the left side is the primary Y axis. A verb puts
an axis there with `WithAddRightYAxis(right => ...)` or `WithAddLeftYAxis(left => ...)`, and what it hands to the lambda is a
`YAxisSlotBuilder`. The verbs, builders and accessors that put a second, third or fourth axis on a subplot before the container are
removed in 1.30.0; [[Migrating to 1.30.0]] names each of them and the call that takes its place.

The fixes that ask nothing new of your code are in the
[changelog](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md): a left-hand line that asked for an end label
lost its name altogether and now gets one, a labelled series on the top axis appears in the legend, and a chart session
that applies zoom and pan over SignalR no longer ends for good when one event cannot be applied.

## 1.23.0

A technical indicator that reads a candle's open, high, low, close and volume used to take those as separate
array parameters; it now takes one `OhlcvBars` value, built with the factory that names the columns the
indicator actually uses.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Indicators;

double[] close = [.. Enumerable.Range(0, 60).Select(i => 100 + 5 * Math.Sin(i / 6.0) + i * 0.2)];
double[] open  = [.. close.Select((c, i) => i == 0 ? c : close[i - 1])];
double[] high  = [.. close.Select((c, i) => Math.Max(c, open[i]) + 1)];
double[] low   = [.. close.Select((c, i) => Math.Min(c, open[i]) - 1)];

Plt.Create()
   .WithSize(800, 500)
   .AddSubPlot(2, 1, 1, ax => ax.Candlestick(open, high, low, close))
   .AddSubPlot(2, 1, 2, ax => ax.WilliamsR(OhlcvBars.Hlc(high, low, close)))
   .TightLayout()
   .Save("williams_r_ohlcv_bars.svg");
```

![A candlestick chart of a sine-drift close price, with a Williams %R panel beneath it](images/williams_r_ohlcv_bars.png)

`WilliamsR` pins its own axes to [-100, 0] — a candlestick and a bounded oscillator never share one Y-scale, so
they take their own subplot each, the panel below reading the same `OhlcvBars.Hlc` the top one plots directly.
The chart is identical to the one `WilliamsR(high, low, close)` drew before — `OhlcvBars.Hlc` wraps the same
three arrays, checking they are the same length before the indicator ever sees them. An indicator that only reads
two of the five columns (`ForceIndex`, `Vpin`) takes `OhlcvBars.Cv(close, volume)`; one that reads four
(`KlingerVolumeOscillator`, `TwiggsMoneyFlow`) takes `OhlcvBars.Hlcv(high, low, close, volume)`. Underneath, the
close to a hundred chart verbs the fluent API builds from now live one-per-file as extension members on `Axes`
instead of sharing one class — a file-layout refactor only; no call in this example, or any other, changed shape
because of it.

**Four Y axes, two to a side.** A chart with more than two scales stacks one more Y axis past the one before it, on
either side: `WithAddRightYAxis` adds an axis on the right and `WithAddLeftYAxis` one on the left, each with its own
range, ticks and series, the way matplotlib moves a twin's spine outward (`twinx()` and
`ax.spines['right'].set_position(('outward', N))`, in one verb). The primary axis is the first axis of the left side,
so the first axis `WithAddLeftYAxis` adds stands next to it. This chart has the primary axis and one more on the left
and two on the right, four scales in all; 1.23.0 stopped there, and [1.24.0](#1240) has no such limit. The older verbs
that stacked these axes are replaced by the two verbs above; [[Migrating to 1.30.0]] says which call took the place of each.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Styling;

double[] hour = [0, 4, 8, 12, 16, 20, 24];
double[] temperature = [12, 10, 14, 21, 23, 17, 13];
double[] humidity    = [88, 92, 75, 52, 47, 63, 81];
double[] windSpeed   = [8, 6, 9, 14, 18, 11, 7];
double[] pressure    = [1013, 1015, 1012, 1008, 1006, 1010, 1014];

Plt.Create()
    .WithSize(800, 450)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(hour, temperature, s => { s.Label = "Temperature"; s.Color = Colors.Crimson; })
        .SetYLabel("Temperature (°C)")
        .SetYAxisColor(Colors.Crimson)
        .SetXLabel("Hour of the day")
        .WithAddRightYAxis(right => right
            .Plot(hour, humidity, s => { s.Label = "Humidity"; s.Color = Colors.SteelBlue; })
            .SetYLabel("Relative humidity (%)")
            .SetYAxisColor(Colors.SteelBlue))
        .WithAddRightYAxis(outer => outer
            .Plot(hour, windSpeed, s => { s.Label = "Wind speed"; s.Color = Colors.ForestGreen; })
            .SetYLabel("Wind speed (km/h)"))
        .WithAddLeftYAxis(left => left
            .Plot(hour, pressure, s => { s.Label = "Pressure"; s.Color = Css4Colors.DarkOrange; })
            .SetYLabel("Pressure (hPa)"))
        .WithLegend())
    .TightLayout()
    .Save("four_axes.svg");
```

![Four Y axes around one plot: Pressure stacked past Temperature on the left, Wind speed stacked past Humidity on the right, each in its own colour](images/four_axes.png)

Temperature, the primary axis, stands against the plot's left edge and Pressure stacks past it, further left; Humidity
stands against the right edge and Wind speed stacks past it. Every title stands 4 px from its tick labels, the same on
the left as on the right, and 4 px separate one axis from the next. A series on any of the four axes keeps its own
legend entry, its own colour slot, and restores through JSON whatever kind it is — a bar or an area works here exactly
as a line does. Zoom, pan and Home move every Y axis' own range together, each by its own proportional amount.

## 1.22.0

Several series can now share one colour from the theme's cycle instead of each taking the next one. A verb that
draws several series as one group asks the axes for a fresh colour group and sets it on each series it adds; every
renderer and the legend's swatch read the group, and a series with no group still takes the theme's next colour
exactly as before.

### Added

**A Kaplan-Meier curve's confidence band and censor marks.** The same `KaplanMeier` call from 1.20.0 now also draws
a Greenwood confidence band around each curve and a mark at every time a subject left without an event, both in
the curve's own colour — no new argument to pass.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models.Series;

SurvivalGroup[] arms =
[
    new("Treatment", [6, 7, 10, 15, 19, 25, 32, 34], [true, true, false, true, false, true, false, false]),
    new("Placebo", [1, 2, 3, 4, 5, 8, 8, 11], [true, true, true, false, true, true, true, true]),
];

Plt.Create()
    .WithSize(600, 400)
    .WithTitle("Time to relapse")
    .AddSubPlot(1, 1, 1, ax => ax
        .KaplanMeier(arms)
        .SetXLabel("Weeks"))
    .Save("relapse_kaplan_meier_band.svg");
```

![The same two step curves as 1.20.0, now each inside a shaded band, with a + mark at every censoring time](images/relapse_kaplan_meier_band.png)

The shaded band around each curve is its Greenwood confidence interval, widest where the fewest subjects are still
at risk; the `+` marks (at week 19 and 32 on the treatment curve, week 4 on the placebo curve) stand at the curve's
own level at the moment a subject left without an event. Curve, band and marks share one colour group, so they read
as the one group's survival estimate.

**A raincloud.** `Raincloud` draws a half violin, a narrow box and every group's raw, jittered points side by side
at the group's own index, all three sharing one colour. A group is a `NamedSample`, exactly as `Ridgeline` takes
them.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models.Series;

NamedSample[] routes =
[
    new("Highway", [22, 24, 23, 26, 25, 28, 24, 23, 27, 25, 30, 26]),
    new("Backroads", [18, 29, 15, 35, 20, 32, 17, 24, 21, 30, 16, 27]),
];

Plt.Create()
    .WithSize(600, 400)
    .WithTitle("Commute time by route")
    .AddSubPlot(1, 1, 1, ax => ax
        .Raincloud(routes)
        .SetYLabel("Minutes"))
    .Save("routes_raincloud.svg");
```

![A half violin, a box and jittered points for each of two routes, all in one blue, one legend swatch labelled Samples](images/routes_raincloud.png)

Highway's box runs 22 to 30 minutes with a median of 25; Backroads spreads wider, 15 to 35 with a median of 22.5 —
the shorter route on average, but the less predictable one. Only the violin carries a label ("Samples"), so one
legend swatch names the trio rather than standing, falsely, for two differently coloured groups; the routes
themselves are named along the X axis. The callback receives `RaincloudParts` (`Violin`, `Box`, `Points`).

**A horizon chart.** `Horizon` folds a signed series into a stack of bands so a long series fits a short strip: each
band is a slice of the series' own peak, in a deeper shade of its band's colour.

```csharp
using MatPlotLibNet;

double[] day = [.. Enumerable.Range(0, 60).Select(i => (double)i)];
double[] anomaly = [.. day.Select(d => 40 * Math.Sin(d / 5.0))];

Plt.Create()
    .WithSize(700, 160)
    .WithTitle("Temperature anomaly")
    .AddSubPlot(1, 1, 1, ax => ax
        .Horizon(day, anomaly, bands: 4)
        .SetXLabel("Day"))
    .Save("anomaly_horizon.svg");
```

![A thin strip of four stacked blue bands for the positive swing and four stacked orange bands for the negative one](images/anomaly_horizon.png)

The series peaks within a hair of 40, so four bands fold it into steps of 10 each; the non-negative part folds in
blue and the negative part in orange, two separate colour groups, so the one signed series reads as two hues
instead of one. The callback receives `HorizonParts` (`Positive`, `Negative`), each the bands of its side, lowest
first.

## 1.21.0

Every chart type and every axes setting now comes back from JSON as itself. A treemap's, sunburst's, dendrogram's
and clustermap's trees, a Sankey's nodes and links, a polar chart's data, a tree grid's rows, a streaming chart's
current points and a planar 3-D bar's data all used to come back as a placeholder or a plain series; the
[MCP server](https://github.com/xkqg/MatPlotLibNet/wiki/MCP-Server) lists and accepts all eight chart types it had
refused by name. An axes' Z axis, its 3-D pane colours and its tooltip switch now travel through JSON too. The one
series this release does not reach is `MatPlotLibNet.Geo`'s `GeoPolygonSeries`, whose projection carries
construction parameters of its own that need a shape in the wire format first.

### Fixed

**A treemap's tree comes back whole.** The same holds for a sunburst's and a dendrogram's tree, a clustermap's row
and column trees, a Sankey's nodes and links, a polar chart's `r` and `theta`, and a tree grid's rows: each now
travels through JSON as itself.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;

var root = new TreeNode
{
    Label = "Root",
    Children =
    [
        new TreeNode
        {
            Label = "Fruit",
            Value = 60,
            Children =
            [
                new TreeNode { Label = "Apples", Value = 35 },
                new TreeNode { Label = "Pears", Value = 25 },
            ],
        },
        new TreeNode { Label = "Vegetables", Value = 40 },
    ],
};

var figure = Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax.Treemap(root))
    .Build();

var copy = ChartSerializerDefault.Current.FromJson(figure.ToJson());
Console.WriteLine(copy.ToSvg() == figure.ToSvg());
```

![A teal Root tile holding a purple Fruit tile split into Apples and Pears, beside a yellow Vegetables tile](images/catalog_treemap_roundtrip.png)

It prints `True`. Before this release the reader ignored the document's tree and built one node labelled "Root",
so the copy drew a single blank rectangle, and the MCP server refused the spec by name rather than draw it wrong.

**A streaming chart reads back as the same streaming chart.** A `StreamingLineSeries`, `StreamingScatterSeries`,
`StreamingCandlestickSeries` and `StreamingSignalSeries` each write a snapshot of their current points under their
own name now; the same holds for a planar 3-D bar's data and settings.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models.Series.Streaming;

StreamingLineSeries? series = null;

var figure = Plt.Create()
    .AddSubPlot(1, 1, 1, ax => { series = ax.StreamingPlot(capacity: 500); })
    .Build();

for (var i = 0; i < 20; i++)
{
    series!.AppendPoint(i, Math.Sin(i * 0.3));
}

var copy = ChartSerializerDefault.Current.FromJson(figure.ToJson());
Console.WriteLine(copy.ToSvg() == figure.ToSvg());
```

![A sine wave from 0 to 20 on the X axis, one full up-and-down swing between -1 and 1](images/signal_streaming_roundtrip.png)

It prints `True`. Before this release the four streaming kinds shared one wire name, or had none at all, so the
copy came back with no streaming behaviour and none of its points.

**An axes' Z axis, 3-D pane colours and tooltip switch travel too.**

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

var figure = Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Scatter3D([1.0, 2.0, 3.0], [4.0, 5.0, 6.0], [7.0, 8.0, 9.0])
        .SetZLabel("Depth")
        .WithPane3D(p => p with { FloorColor = Colors.Black })
        .WithTooltips())
    .Build();

var copy = ChartSerializerDefault.Current.FromJson(figure.ToJson());
Console.WriteLine(copy.SubPlots[0].ZAxis.Label);
Console.WriteLine(copy.SubPlots[0].EnableTooltips);
Console.WriteLine(copy.ToSvg() == figure.ToSvg());
```

![Three points on 3-D axes with a black floor pane and a Depth label on the Z axis](images/depth_scatter3d_roundtrip.png)

It prints `Depth`, `True` and `True`. Before this release these were drawn from but never written, so the copy came
back with the library's default Z axis label, tooltips switched off and the theme's default pane colours
regardless of what the figure set.

## 1.20.0

Fifteen charts that took a page of hand-written code are one call each on the axes builder now. They are extension
methods in the namespace `MatPlotLibNet`, so the `using MatPlotLibNet;` every program has brings them in, and they sit
in four classes named for the data they take: values keyed by names (`CategoricalAxesExtensions`), a sample to
estimate from (`DistributionAxesExtensions`), values over x positions (`XYAxesExtensions`) and the cells of a grid
(`GridAxesExtensions`). Each verb builds its chart from series the library already has, one series for each thing it
draws, so a legend click hides one thing. Its last argument, `configure`, styles those series after the verb has set
them up, so what you set there wins. A refused call throws before it adds anything. Written to JSON, a composed chart
is its parts, and the MCP server and every transport carry it as such.

### Charts from names

**A lollipop chart.** `Lollipop` draws one stem for each category, on the centre of the category's slot, with the
categories named on the X axis.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

string[] products = ["Alpha", "Beta", "Gamma", "Delta", "Epsilon"];
double[] scores = [82.5, 67.3, 91.1, 54.8, 73.0];

Plt.Create()
    .WithSize(600, 380)
    .AddSubPlot(1, 1, 1, ax => ax
        .Lollipop(products, scores, s => s.StemColor = Colors.SteelBlue)
        .SetYLabel("Score"))
    .Save("scores_lollipop.svg");
```

![Five steel-blue stems with round heads, named Alpha to Epsilon](images/scores_lollipop.png)

Five stems stand on the baseline at 0, Gamma the tallest at 91.1, each with a round head and its name under it. The
chart is one stem series: one colour, one legend entry. The verb sets no axis limits, and the first and last heads keep
the axis margin, so both are whole circles.

**A dumbbell chart.** `Dumbbell` puts two dots on each category, one for each `BarGroup`, and joins them.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Models.Series;

string[] products = ["A", "B", "C", "D"];

Plt.Create()
    .WithSize(600, 380)
    .AddSubPlot(1, 1, 1, ax => ax
        .Dumbbell(products,
            new BarGroup("2024", [62.0, 78.5, 83.0, 55.0]),
            new BarGroup("2025", [74.0, 82.0, 79.5, 48.0]))
        .SetYLabel("Satisfaction (%)")
        .WithLegend(LegendPosition.LowerLeft))
    .Save("satisfaction_dumbbell.svg");
```

![Pairs of blue and orange dots joined by grey bars, two going up and two going down](images/satisfaction_dumbbell.png)

The 2024 dots are blue and the 2025 dots orange, named in the legend by their groups. A grey connector joins the two
dots of every product, also where the value fell (C from 83.0 to 79.5, D from 55 to 48): it runs from the lower value to
the higher. The connector has no legend entry, so a click on "2024" hides the blue dots and leaves the connectors. The
callback receives `DumbbellParts` (`Connector`, `From`, `To`).

**A Pareto chart.** `Pareto` sorts the categories by count, draws them as bars and adds the running share of the total
as a line on a right-hand axis.

```csharp
using MatPlotLibNet;

string[] defects = ["Dents", "Scratches", "Stains", "Cracks", "Warp"];
double[] counts = [98, 142, 45, 67, 9];

Plt.Create()
    .WithSize(700, 420)
    .WithTitle("Defects by kind")
    .AddSubPlot(1, 1, 1, ax => ax
        .Pareto(defects, counts, parts => parts.Bars.Label = "Defects")
        .SetXLabel("Kind of defect"))
    .Save("defects_pareto.svg");
```

![Blue bars from Scratches down to Warp and an orange line rising to 100 percent](images/defects_pareto.png)

The bars run from Scratches (142) down to Warp (9). The orange line starts on top of the first bar at 39.3 % and ends at
exactly 100 %. Both Y axes are one scale, 0 to 1.05 times the total of 361 on the left and 0 to 105 % on the right, so a
count on the left reads its share on the right. The left axis is blue and titled "Defects", the name the callback gave
the bars; the right axis is orange and titled "Cumulative %". The legend stands right of centre, between the short bars
and the line.

**A slope graph.** `SlopeGraph` draws a line for each category between two moments, named by the two groups.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models.Series;

string[] regions = ["North", "South", "East", "West"];

Plt.Create()
    .WithSize(600, 420)
    .WithTitle("Sales by region")
    .AddSubPlot(1, 1, 1, ax => ax
        .SlopeGraph(regions,
            new BarGroup("2015", [42.0, 55.0, 38.0, 61.0]),
            new BarGroup("2025", [51.0, 49.0, 44.0, 66.0]))
        .SetYLabel("Sales"))
    .Save("regions_slope.svg");
```

![Four lines from 2015 to 2025, South falling, each named at both ends](images/regions_slope.png)

Each region is named at both ends: right of its end point in the line's colour, and left of its start point in the
theme's text colour, so there is no legend. South is the one line that falls. The start names are centred on their
markers, at the same size as the end names.

**A dot plot.** `DotPlot` draws a Cleveland dot plot: the categories down the Y axis, a dot for each group.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models.Series;

string[] languages = ["Ruby", "Go", "Rust", "Java", "Python"];

Plt.Create()
    .WithSize(600, 380)
    .WithTitle("Programming languages")
    .AddSubPlot(1, 1, 1, ax => ax
        .DotPlot(languages,
        [
            new BarGroup("2015", [31.0, 48.0, 62.0, 55.0, 80.0]),
            new BarGroup("2025", [35.0, 52.0, 60.0, 58.0, 84.0]),
        ])
        .SetXLabel("Share of developers (%)"))
    .Save("languages_dot_plot.svg");
```

![Python, Rust, Java, Go and Ruby from top to bottom, a blue and an orange dot on each row](images/languages_dot_plot.png)

The rows are in the order of the first group, largest on top: Python, Rust, Java, Go, Ruby. The guide line through
each row is the theme's grid, and the legend stands in the lower right corner, which the order leaves empty.

**Parallel coordinates.** `ParallelCoordinates` draws an axis for each dimension and a line for each row; rows that
share a name are one class.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Models.Series;

string[] measures = ["Sepal length", "Sepal width", "Petal length", "Petal width"];

Plt.Create()
    .WithSize(760, 400)
    .WithTitle("Three species of iris")
    .TightLayout()
    .AddSubPlot(1, 1, 1, ax => ax
        .ParallelCoordinates(measures,
        [
            new BarGroup("setosa", [5.1, 3.5, 1.4, 0.2]),
            new BarGroup("setosa", [4.9, 3.0, 1.4, 0.2]),
            new BarGroup("setosa", [4.7, 3.2, 1.3, 0.2]),
            new BarGroup("versicolor", [7.0, 3.2, 4.7, 1.4]),
            new BarGroup("versicolor", [6.4, 3.2, 4.5, 1.5]),
            new BarGroup("versicolor", [5.5, 2.3, 4.0, 1.3]),
            new BarGroup("virginica", [6.3, 3.3, 6.0, 2.5]),
            new BarGroup("virginica", [5.8, 2.7, 5.1, 1.9]),
            new BarGroup("virginica", [7.1, 3.0, 5.9, 2.1]),
        ])
        .WithLegend(LegendPosition.OutsideRight))
    .Save("iris_parallel.svg");
```

![Nine lines across four axes, each with a scale of its own in its own units, in three colours, the legend beside the plot](images/iris_parallel.png)

Nine rows make three lines of three colours, one legend entry for each species. Each column is scaled to 0..1 by its
own smallest and largest value, and carries ticks in its own units; the four axis lines are the dimensions. The setosa
rows run low on the two petal axes, where the other two species stand apart.

**A Marimekko chart.** `Marimekko` makes each column as wide as its share of the total and divides it into the
segments' shares.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Models.Series;

string[] channels = ["Retail", "Online", "Wholesale"];

Plt.Create()
    .WithSize(700, 420)
    .WithTitle("Market by channel and brand")
    .TightLayout()
    .AddSubPlot(1, 1, 1, ax => ax
        .Marimekko(channels,
        [
            new BarGroup("Brand A", [30, 15, 5]),
            new BarGroup("Brand B", [20, 25, 10]),
            new BarGroup("Brand C", [10, 20, 15]),
        ])
        .SetXLabel("Channel (width: its share of the market)")
        .WithLegend(LegendPosition.OutsideRight))
    .Save("market_marimekko.svg");
```

![Three columns of 40, 40 and 20 percent width, each split into three coloured cells](images/market_marimekko.png)

Retail and Online hold 60 of the 150 each, so they are 40 % wide, and Wholesale 20 %. Brand A is the lowest cell of
every column: 50 % of Retail, 25 % of Online, 16.7 % of Wholesale. The area of a cell is its share of the whole market,
and the Y axis reads in percent of the column.

### Charts from a sample

**A ridgeline.** `Ridgeline` estimates the density of each group and draws it as a ridge on a baseline of its own. A
group is a `NamedSample`: a name and a sample of any length.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models.Series;

NamedSample[] months =
[
    new("January", [2.1, 3.4, 1.8, 0.9, 2.6, 3.0, 1.2]),
    new("April", [9.8, 12.1, 11.4, 8.7, 10.9, 13.2]),
    new("July", [21.5, 24.0, 19.8, 23.1, 22.7, 25.3, 20.4, 22.0]),
];

Plt.Create()
    .WithSize(600, 400)
    .WithTitle("Daily highs")
    .AddSubPlot(1, 1, 1, ax => ax
        .Ridgeline(months, configure: ridge => ridge.Alpha = 0.6)
        .SetXLabel("Temperature (°C)"))
    .Save("highs_ridgeline.svg");
```

![Three ridges, January on top near 2 degrees, July at the bottom near 22](images/highs_ridgeline.png)

January is on top and July at the bottom, the group names on the Y axis. Every ridge is estimated on one grid with one
bandwidth, the mean of the groups' own Silverman bandwidths (ggridges' rule), so the ridges compare; pass `bandwidth`
to set the smoothing yourself. The tallest ridge reaches the next baseline.

**A Q-Q plot.** `QQPlot` plots a sample against the quantiles of the normal distribution, with scipy's conventions
(`scipy.stats.probplot`).

```csharp
using MatPlotLibNet;

double[] returns = [0.8, -1.2, 0.3, 2.1, -0.4, 0.9, -2.6, 0.1, 1.4, -0.7, 0.5, -0.2];

Plt.Create()
    .WithSize(600, 420)
    .WithTitle("Daily returns against the normal distribution")
    .AddSubPlot(1, 1, 1, ax => ax
        .QQPlot(returns)
        .SetYLabel("Daily return (%)"))
    .Save("returns_qq.svg");
```

![Twelve blue points along a red reference line](images/returns_qq.png)

The twelve returns stand along the red least-squares line, the lowest one, -2.6, below it. The X axis is titled
"Theoretical quantiles"; the Y title set after the call replaces the verb's "Sample quantiles". The callback receives
`QQPlotParts` (`Points`, `Reference`).

**A Kaplan-Meier curve.** `KaplanMeier` draws the survival curve of each group. A `SurvivalGroup` holds each
subject's follow-up time and whether its event was seen there (`true`) or the subject was censored (`false`).

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models.Series;

SurvivalGroup[] arms =
[
    new("Treatment", [6, 7, 10, 15, 19, 25, 32, 34], [true, true, false, true, false, true, false, false]),
    new("Placebo", [1, 2, 3, 4, 5, 8, 8, 11], [true, true, true, false, true, true, true, true]),
];

Plt.Create()
    .WithSize(600, 400)
    .WithTitle("Time to relapse")
    .AddSubPlot(1, 1, 1, ax => ax
        .KaplanMeier(arms)
        .SetXLabel("Weeks"))
    .Save("relapse_kaplan_meier.svg");
```

![Two step curves from 1, the treatment held at 0.4, the placebo down to 0 at week 11](images/relapse_kaplan_meier.png)

Both curves start at 1 and step down at each event. The placebo curve drops by two thirds at week 8, where two events
fall among three subjects at risk, and reaches 0 at week 11; the treatment curve holds at 0.4 from week 25 to its last
follow-up at week 34. The Y axis is titled "Survival probability". The verb draws the curve only: no confidence band,
censor marks or risk table.

### Charts over x

**A bump chart.** `BumpChart` draws each group's rank over time, rank 1 on top, each group named at the end of its
line.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models.Series;
using MatPlotLibNet.Rendering.TickLocators;

double[] seasons = [2021, 2022, 2023, 2024];

Plt.Create()
    .WithSize(600, 380)
    .WithTitle("League table")
    .AddSubPlot(1, 1, 1, ax => ax
        .BumpChart(seasons,
        [
            new BarGroup("Hawks", [1, 2, 3, 3]),
            new BarGroup("Owls", [2, 1, 1, 2]),
            new BarGroup("Wrens", [3, 3, 2, 1]),
        ])
        .SetXTickLocator(new MultipleLocator(1))
        .SetXLabel("Season")
        .SetYLabel("Rank"))
    .Save("league_bump.svg");
```

![Three crossing lines, the Wrens climbing from 3 to 1, named at their right ends](images/league_bump.png)

The Wrens climb from third to first, the Hawks fall from first to third. The Y axis is ticked at the whole ranks 1, 2
and 3, with half a rank of room at each end so the markers on the first and last rank are whole. The names stand at
the line ends in the lines' colours, so there is no legend. `MultipleLocator(1)` gives the seasons whole-number ticks.

**A control chart.** `ControlChart` draws an individuals chart: the values, the centre line and the two control
limits, with every value beyond a limit marked.

```csharp
using MatPlotLibNet;

double[] day = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
double[] fill = [50.2, 49.8, 50.1, 50.4, 49.9, 50.0, 53.9, 50.3, 49.7, 50.1];

Plt.Create()
    .WithSize(650, 400)
    .WithTitle("Fill weight")
    .AddSubPlot(1, 1, 1, ax => ax
        .ControlChart(day, fill)
        .SetXLabel("Day")
        .SetYLabel("Weight (g)"))
    .Save("fill_control_chart.svg");
```

![A blue line with a centre line and two dashed limits; day 7 is an orange dot above the upper limit](images/fill_control_chart.png)

The limits are estimated from the values: the centre is the mean, 50.44, and sigma is the average moving range over
1.128, which puts the limits at 47.46 and 53.42. Day 7, at 53.9, is beyond the upper limit and drawn as an orange dot.
`new ControlLimits(center, lower, upper)` as the third argument draws limits you already have; the callback receives
`ControlChartParts`.

**A stream graph.** `StreamGraph` stacks its layers around the middle of the plot instead of on zero.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Models.Series;
using MatPlotLibNet.Rendering.TickLocators;

double[] year = [2019, 2020, 2021, 2022, 2023];

Plt.Create()
    .WithSize(700, 400)
    .WithTitle("Listening by genre")
    .TightLayout()
    .AddSubPlot(1, 1, 1, ax => ax
        .StreamGraph(year,
        [
            new BarGroup("Rock", [8, 7, 6, 5, 4]),
            new BarGroup("Pop", [3, 5, 7, 8, 9]),
            new BarGroup("Jazz", [2, 2, 3, 3, 4]),
        ])
        .SetXTickLocator(new MultipleLocator(1))
        .SetXLabel("Year")
        .WithLegend(LegendPosition.OutsideRight))
    .Save("genres_stream_graph.svg");
```

![Three opaque streams, Rock thinning and Pop swelling, the legend beside the plot](images/genres_stream_graph.png)

Rock, the first layer, is the lowest stream and thins from 8 to 4 while Pop swells from 3 to 9. A layer's value is the
thickness of its stream, so the Y axis has no ticks. The baseline is matplotlib's `wiggle`; `StackedBaseline` as the
third argument picks `WeightedWiggle`, `Symmetric` or `Zero`.

### Charts from a grid

**A calendar heatmap.** `CalendarHeatmap` draws one cell for each day, in seven weekday rows by one column for each
week.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling.ColorMaps;

var first = new DateTime(2025, 1, 1);
DateTime[] days = [.. Enumerable.Range(0, 365).Select(d => first.AddDays(d))];
double[] commits = [.. days.Select(d => (double)(d.DayOfYear * 37 % 11))];

Plt.Create()
    .WithSize(1100, 300)
    .WithTitle("Commits in 2025")
    .AddSubPlot(1, 1, 1, ax => ax
        .CalendarHeatmap(days, commits, configure: s => s.ColorMap = ColorMaps.Viridis))
    .Save("commits_calendar.svg");
```

![A year of coloured day cells, weekdays named on the left, months along the bottom, a colour bar on the right](images/commits_calendar.png)

The year is 53 week columns, Monday on top. 2025 starts and ends on a Wednesday, so the first column is blank on Monday
and Tuesday and the last from Thursday to Sunday: 6 of its 371 cells. A blank day has no colour, while a day with 0
commits wears the bottom of the colour map. Each month is named under the column that holds its 1st. The week starts on
the day the call names (Monday unless you pass another), never on the machine's culture, so the picture is the same
everywhere.

**A spy plot.** `Spy` marks every cell of a matrix whose magnitude is above a threshold, 0 unless you give one.

```csharp
using MatPlotLibNet;

// A banded matrix: the diagonal and the two diagonals beside it.
var band = new double[20, 20];
for (int r = 0; r < 20; r++)
{
    for (int c = Math.Max(0, r - 1); c <= Math.Min(19, r + 1); c++)
    {
        band[r, c] = 1;
    }
}

Plt.Create()
    .WithSize(500, 500)
    .WithTitle("A tridiagonal matrix")
    .AddSubPlot(1, 1, 1, ax => ax.Spy(band, configure: s => s.MarkerSize = 12))
    .Save("band_spy.svg");
```

![58 square markers along the diagonal of a 20 by 20 grid, row 0 at the top](images/band_spy.png)

The 58 cells of the band are square markers, row 0 at the top as a matrix is written. The axes run half a cell past the
matrix and are ticked in whole cells, every 5 for 20 columns. A marker is a size in points, not in cells, so a larger
matrix needs a smaller `MarkerSize`.

### Fixed

**A figure comes back from JSON as the picture it was.** `ToJson` and `FromJson`, the MCP server and every transport
now carry every setting a figure draws: the theme, a colour map built in code, tick locators and formatters, the
legend, the colour bar, and NaN.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;
using MatPlotLibNet.Styling.ColorMaps;

double[,] load = { { 0.2, 0.5, double.NaN }, { 0.7, 0.9, 0.4 } };
var map = new LinearColorMap("white-to-teal", [Colors.White, Colors.Teal]) { BadColor = Colors.LightGray };

var figure = Plt.Create()
    .WithTheme(Theme.Ggplot)
    .AddSubPlot(1, 1, 1, ax => ax
        .Heatmap(load, s => s.ColorMap = map)
        .WithColorBar())
    .Build();

var copy = ChartSerializerDefault.Current.FromJson(figure.ToJson());
Console.WriteLine(copy.ToSvg() == figure.ToSvg());
```

![A heatmap of two rows and three columns in shades from white to teal, with light grey in the cell that has no value, and a colour bar from 0.2 to 0.9](images/ggplot_heatmap_missing.png)

It prints `True`: the copy is drawn under ggplot, with the colour map's grey in the missing cell. Before this release
`ToJson` threw on the NaN. Without it, the copy came back on the default theme, and the colour map, written by a name
nobody had registered, came back as none.

**A NaN breaks a line.** A missing value leaves a gap, as in matplotlib, where the line used to be drawn straight
across it.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[] hour = [0, 1, 2, 3, 4, 5, 6, 7];
double[] reading = [12.1, 12.4, double.NaN, double.NaN, 13.0, 13.4, 13.1, 12.8];

Plt.Create()
    .WithSize(600, 350)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(hour, reading, s => s.Marker = MarkerStyle.Circle)
        .SetXLabel("Hour")
        .SetYLabel("Reading"))
    .Save("sensor_gap.svg");
```

![A line in two pieces, with nothing drawn at hours 2 and 3](images/sensor_gap.png)

The line is drawn in two pieces, hours 0 to 1 and 4 to 7, and nothing stands at hours 2 and 3. The Y axis spans the
readings that are there. An infinity breaks the line the same way. A value a log axis cannot place (0 or below) is no gap:
the line dives to the edge of the plot there and climbs back, as matplotlib's log scale draws it.

**The resolution reaches the file.** `WithDpi` and `SaveOptions` were kept and read by no export. A figure is laid out
in pixels at 96 dpi, and a PNG is now drawn with dpi / 96 pixels for each of them.

```csharp
using MatPlotLibNet;

double[] quarter = [1, 2, 3, 4];
double[] revenue = [12, 15, 14, 18];

var figure = Plt.Create()
    .WithSize(500, 350)
    .WithDpi(192)
    .Plot(quarter, revenue)
    .Build();

figure.Save("revenue.png");
figure.Save("revenue_print.png", new SaveOptions { Dpi = 300, Title = "Revenue", Author = "Finance" });
figure.Save("revenue.svg", new SaveOptions { PrettifySvg = true, SvgDecimalPrecision = 1 });
```

![A line through four quarterly revenues, 12, 15, 14 and 18, drawn at twice the usual resolution](images/revenue.png)

With `MatPlotLibNet.Skia` installed, `revenue.png` is 1000 × 700 pixels with the layout of the 500 × 350 figure, drawn
finer; `revenue_print.png` is 1563 × 1094 at 300 dpi and carries the title and the author as text in the file. The SVG
is indented one element to a line, with its positions rounded to one decimal. An SVG, a PDF page and JSON have no
pixels, so the resolution changes nothing there.

**Horizontal bars lie along the values.** A horizontal bar chart drew its bars thousands of pixels long and a few pixels
thick, with the names under the X axis.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models.Series;

string[] teams = ["Alpha", "Bravo", "Charlie", "Delta"];
double[] closed = [12500, 8200, 15100, 6400];

Plt.Create()
    .WithSize(600, 320)
    .AddSubPlot(1, 1, 1, ax => ax
        .Bar(teams, closed, s => s.Orientation = BarOrientation.Horizontal)
        .WithBarLabels()
        .SetXLim(0, 18000)
        .SetXLabel("Tickets closed"))
    .Save("tickets_horizontal.svg");
```

![Four horizontal bars named Alpha to Delta on the Y axis, each with its value at its end](images/tickets_horizontal.png)

The values run along X and the names stand on the Y axis, Alpha at the bottom as matplotlib's `barh` puts the first;
`SetYLim(4, 0)` puts it on top. The left margin holds the longest name. A value label shows up to six significant
digits, so 12500 reads `12500` where it read `1.25E+04`.

**Bars on a log axis reach the bottom edge.** A log axis has no place for 0, so a bar standing on it was not drawn at
all.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;

string[] payload = ["1 MB", "10 MB", "100 MB", "1 GB"];
double[] milliseconds = [15, 120, 1300, 9800];

Plt.Create()
    .WithSize(500, 350)
    .AddSubPlot(1, 1, 1, ax => ax
        .Bar(payload, milliseconds)
        .SetYScale(AxisScale.Log)
        .SetYLabel("Upload time (ms)"))
    .Save("upload_log_bars.svg");
```

![Four bars rising from the bottom of a log axis](images/upload_log_bars.png)

Each bar runs from the bottom edge, where the axis begins, up to its value, as matplotlib's log scale clips it. The
axis starts a margin below the shortest bar, as matplotlib's does, so the 15 ms of the first one shows. A histogram,
a filled area, a box and a violin on a log axis follow the same rule.

**A waterfall marks its totals and names its steps.** `TotalIndices` names the steps that are totals; `TotalColor` was
a setting nothing read.

```csharp
using MatPlotLibNet;

string[] steps = ["Opening", "Sales", "Refunds", "Costs", "Closing"];
double[] amounts = [500, 320, -40, -180, 600];

Plt.Create()
    .WithSize(600, 380)
    .AddSubPlot(1, 1, 1, ax => ax
        .Waterfall(steps, amounts, s => s.TotalIndices = [0, 4])
        .SetYLabel("Cash (k€)"))
    .Save("cash_waterfall.svg");
```

![Two blue total bars standing on zero, with green and red steps between them](images/cash_waterfall.png)

Opening and Closing stand on zero in the total colour, at the levels they hold, 500 and 600; Sales rises in green,
Refunds and Costs fall in red. A total is stated, not summed: the step after it starts from its level. The steps are
named under their bars, where the axis used to number them.

**A threshold above the data shows its line and its zone.** A line drawn across the plot now widens the automatic
range, as matplotlib's `axhline` does; a threshold's zone is cut at the plot edge.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;
using MatPlotLibNet.Styling;

double[] hour = [0, 1, 2, 3, 4, 5, 6, 7];
double[] load = [42, 55, 61, 68, 64, 59, 52, 47];

Plt.Create()
    .WithSize(600, 380)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(hour, load, s => s.Label = "CPU load %")
        .Threshold(80.0, Orientation.Horizontal, ThresholdBreach.Above, color: Colors.Red, label: "Alarm")
        .WithLegend(LegendPosition.LowerRight)
        .SetXLabel("Hour")
        .SetYLabel("Load %"))
    .Save("load_threshold.svg");
```

![A load line below a dashed red line at 80, with a red band above it](images/load_threshold.png)

The load peaks at 68, yet the Y axis reaches past 80, so the dashed alarm line is drawn and the band above it is shaded
up to the top of the plot. Before, the line stood off the plot and the band was never drawn.

**Violins and boxes stand where `Positions` puts them.** Their automatic range ignored `Positions` and `Widths`, so
violins at 10, 20 and 30 were drawn hundreds of pixels past the right edge.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[][] waits =
[
    [4, 5, 5, 6, 7, 7, 8, 9, 12],
    [2, 3, 3, 4, 4, 5, 5, 6, 8],
    [6, 7, 9, 9, 10, 11, 12, 14, 15],
];

Plt.Create()
    .WithSize(600, 380)
    .AddSubPlot(1, 1, 1, ax => ax
        .Violin(waits, s => { s.Positions = [10, 20, 30]; s.Widths = 6; s.Side = ViolinSide.High; })
        .SetXLabel("Floor")
        .SetYLabel("Wait (min)"))
    .Save("waits_violins.svg");
```

![Three half violins, each on the right of a vertical bar at 10, 20 and 30 on the X axis, which runs from 5 to 35, titled Floor, with the waits in minutes up the side](images/waits_violins.png)

The X axis runs from 5 to 35 and holds all three half violins, each drawn on the right of its position. A box plot
with `Positions` follows the same rule, lying down too.

**Also fixed, with nothing new to call:**

- Category names on the X axis are tick labels: hidden ticks hide them, a label size, colour or rotation applies to
  them, and a theme's grid draws one line through each category.
- The X axis title has room in both layouts, and tick labels turned by a rotation, or by the 30 degrees crowded labels
  turn, are measured turned, so the title no longer crosses them; since 1.24.0 they have room beside the plot as well.
- A theme's property cycler draws its line styles, markers and widths, not only its colours; see [[Styling#propcycler]].
- A heatmap's cells follow `SetXLim`, `SetYLim` and a zoom, under names that stay over the right cells.
- A scatter draws its `Alpha`, the contour levels named in `LevelValues` are the levels drawn, and a pie, a donut, a
  funnel and a stacked area take the figure's theme.

## 1.19.0

### New

**Name a line where it ends.** `WithDirectLabel()` writes the name of the line added just before it at the right end
of that line, in the line's colour, and leaves it out of the legend. A reader no longer has to match a swatch to a
line.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models;

double[] month = [1, 2, 3, 4, 5, 6, 7, 8];
double[] oslo = [-4.3, -4.0, -0.2, 4.5, 10.8, 15.2, 16.4, 15.2];
double[] madrid = [6.3, 7.9, 11.2, 12.9, 16.7, 22.2, 25.6, 25.1];
double[] rome = [7.5, 8.5, 10.9, 13.6, 17.6, 21.6, 24.4, 24.5];
double[] average = [3.2, 4.1, 7.3, 10.3, 15.0, 19.7, 22.1, 21.6];

Plt.Create()
    .WithSize(700, 400)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(month, oslo, s => s.Label = "Oslo").WithDirectLabel()
        .Plot(month, madrid, s => s.Label = "Madrid").WithDirectLabel()
        .Plot(month, rome, s => s.Label = "Rome").WithDirectLabel()
        .Plot(month, average, s => s.Label = "Average of the three")   // no WithDirectLabel: stays in the legend
        .WithLegend(LegendPosition.UpperLeft)
        .SetXLabel("Month")
        .SetYLabel("Mean temperature (°C)"))
    .Save("direct_labels.svg");
```

![Three lines named at their ends, one in the legend](images/direct_labels.png)

Oslo, Madrid and Rome stand in a column right of the plot, each in its line's colour, at the height where its line
ends. Madrid and Rome end 0.6 °C apart, yet their names stand one above the other without touching, in the order the
lines end. The legend holds a single entry: Average of the three. The figure keeps its size; the plot narrows to make
room for the names.

**Show the last value beside the name, or set the placement on the series.** `WithDirectLabel()` is a shorthand for
`LabelPlacement = SeriesLabelPlacement.LineEnd`. With `WithLegendValues()` the label carries the value it stands next
to, as the legend entry would.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Models.Series;

double[] day = [1, 2, 3, 4, 5];
double[] visitors = [120, 135, 128, 150, 162];
double[] orders = [31, 38, 35, 44, 47];

Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(day, visitors, s => { s.Label = "Visitors"; s.LabelPlacement = SeriesLabelPlacement.LineEnd; })
        .Plot(day, orders, s => { s.Label = "Orders"; s.LabelPlacement = SeriesLabelPlacement.LineEnd; })
        .WithLegendValues())
    .Save("last_values.svg");
```

![Two lines over five days, Visitors above Orders, each named at its right end with its last value: Visitors = 162.00 and Orders = 47.00](images/last_values.png)

The two labels read `Visitors = 162.00` and `Orders = 47.00`, with a decimal point whatever the culture of the
machine. A live line from `StreamingPlot` takes the same setting. Polar and 3-D axes draw no end labels, so there a
line keeps its legend entry.

**Colour an axis to match its line.** `SetYAxisColor` and `SetXAxisColor` colour an axis' spine, tick marks, tick
labels and title in one call. They exist on the axes builder (left and bottom axis), on the builder of every Y axis
added with `WithAddRightYAxis` or `WithAddLeftYAxis`, and on the top axis' builder. A line on the right-hand axis is
named at its end as well.

<!-- example: weather -->
```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[] hour = [0, 4, 8, 12, 16, 20, 24];
double[] temperature = [12, 10, 14, 21, 23, 17, 13];
double[] humidity = [88, 92, 75, 52, 47, 63, 81];

var figure = Plt.Create()
    .WithSize(700, 400)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(hour, temperature, s => { s.Label = "Temperature"; s.Color = Colors.Crimson; }).WithDirectLabel()
        .SetYLabel("Temperature (°C)")
        .SetYAxisColor(Colors.Crimson)
        .SetXLabel("Hour of the day")
        .WithAddRightYAxis(right => right
            .Plot(hour, humidity, s => { s.Label = "Humidity"; s.Color = Colors.SteelBlue; })
            .WithDirectLabel()
            .SetYLabel("Relative humidity (%)")
            .SetYAxisColor(Colors.SteelBlue)))
    .TightLayout()
    .Build();

figure.Save("axis_colors.svg");
```

![Left axis in crimson, right axis in steel blue, both lines named at their ends](images/axis_colors.png)

The left spine, its ticks, its numbers and its title are crimson; the right ones are steel blue. Both names stand
right of the plot, past the right-hand numbers and title, each at the height where its own line ends. Everything else
on the axes (tick length, font size, spine width) stays as it was. Keep an axis title that names the series and its
unit, so the colour is never the only thing that tells a reader which axis a line belongs to.

**Keep it through JSON.** REST, SignalR, Blazor and the MCP server hand a figure on as JSON. The axis colours and the
label placement now travel with it; JSON written by an earlier version reads as no colour and a legend entry.

<!-- continues: weather -->
```csharp
using MatPlotLibNet.Models.Series;

var copy = ChartSerializerDefault.Current.FromJson(figure.ToJson());
var axes = copy.SubPlots[0];

Console.WriteLine(axes.Spines.Right.Color?.ToHex());                            // #4682B4
Console.WriteLine(axes.YAxes.Right[0].Axis.MajorTicks.LabelColor?.ToHex());     // #4682B4
Console.WriteLine(((LineSeries)axes.YAxes.Right[0].Series[0]).LabelPlacement);  // LineEnd
```

It prints `#4682B4` twice and `LineEnd`. A top axis made with `WithSecondaryXAxis`, with its label, limits and series,
survives the trip as well; before this release it was lost on the way.

**Colour the top axis, and the title makes room for it.** A second X axis along the top reads the same measurements in
another unit. Its numbers and title now get room of their own, and the axes title stands above them.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[] celsius = [-10, 0, 10, 20, 30, 40];
double[] fahrenheit = [14, 32, 50, 68, 86, 104];
double[] efficiency = [71, 80, 88, 93, 90, 82];

Plt.Create()
    .WithSize(700, 450)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(celsius, efficiency, s => s.Color = Colors.Teal)
        .SetXLabel("Outdoor temperature (°C)")
        .SetXAxisColor(Colors.Teal)
        .SetYLabel("Efficiency (%)")
        .WithTitle("Heat pump efficiency")
        .WithSecondaryXAxis(top => top
            .ScatterXSecondary(fahrenheit, efficiency, s => s.Color = Colors.Chocolate)
            .SetXLabel("Outdoor temperature (°F)")
            .SetXAxisColor(Colors.Chocolate)))
    .Save("top_axis.svg");
```

![A teal bottom axis in °C, a chocolate top axis in °F, the title above both](images/top_axis.png)

The teal line is read in °C on the bottom axis; the chocolate dots, the same measurements read in °F on the top axis,
sit on the line. The title stands above the top numbers and the top axis title, and nothing overlaps.

### Improved

**A secondary axis takes its tick settings.** The ticks of the right-hand and the top axis follow that axis' own
`MajorTicks`: direction, length, width, colour, label size, label colour, padding, rotation and `Visible = false`. Before
this release every one of those settings was ignored there.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[] hour = [0, 4, 8, 12, 16, 20, 24];
double[] load = [310, 280, 420, 560, 610, 480, 330];
double[] price = [0.21, 0.18, 0.27, 0.34, 0.38, 0.30, 0.22];

var figure = Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(hour, load)
        .SetYLabel("Load (MW)")
        .WithAddRightYAxis(right => right
            .Plot(hour, price, s => s.Color = Colors.Tab10Orange)
            .SetYLabel("Price (EUR/kWh)")))
    .Build();

var right = figure.SubPlots[0].YAxes.Right[0].Axis;
right.MajorTicks = right.MajorTicks with { Direction = TickDirection.In, Length = 8, LabelSize = 12, LabelColor = Colors.Navy };

figure.Save("right_ticks.svg");
```

![Right-hand ticks pointing into the plot, with larger navy numbers](images/right_ticks.png)

The right-hand marks point into the plot and are 8 px long, and their numbers are larger and navy. Left untouched, a
secondary axis now looks like the primary one: marks 4.86 px long and 1.11 px wide, numbers 9.72 px from the spine.

**Mirrored ticks are drawn, and the layout makes room for them.** `WithXTicksMirrored()` repeats the X ticks along the
top edge, where before it set a flag nothing read. Mirrored Y ticks point away from the plot on the right edge, as they
do on the left.

```csharp
using MatPlotLibNet;

double[] depth = [0, 50, 100, 150, 200, 250];
double[] pressure = [101325, 605000, 1110000, 1615000, 2120000, 2625000];

Plt.Create()
    .WithSize(600, 400)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(depth, pressure)
        .WithTitle("Pressure under water")
        .SetXLabel("Depth (m)")
        .SetYLabel("Pressure (Pa)")
        .WithXTicksMirrored()
        .WithYTicksMirrored())
    .TightLayout()
    .Save("mirrored_ticks.svg");
```

![Ticks and numbers on all four sides, the title above the top ones](images/mirrored_ticks.png)

The depth numbers appear along the top as well as the bottom, and the title stands above them instead of on them. The
pressure numbers appear on both sides, and the right margin is as wide as the widest of them. A secondary axis with
series takes its edge for its own ticks, so the mirrored ticks are not drawn on that edge.

**A legend click hides a line on a secondary axis.** A line on the right-hand or the top axis is drawn in a series
group of its own, like a line on the main axes. The legend toggle, the hover highlight and a streaming update all find
it there.

```csharp
using MatPlotLibNet;

double[] hour = [0, 4, 8, 12, 16, 20, 24];
double[] temperature = [12, 10, 14, 21, 23, 17, 13];
double[] humidity = [88, 92, 75, 52, 47, 63, 81];

Plt.Create()
    .WithBrowserInteraction()
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(hour, temperature, s => s.Label = "Temperature")
        .SetYLabel("Temperature (°C)")
        .WithAddRightYAxis(right => right
            .Plot(hour, humidity, s => s.Label = "Humidity")
            .SetYLabel("Relative humidity (%)"))
        .WithLegend())
    .Save("legend_toggle.svg");
```

![Temperature on the left axis and humidity on the right one over a day, the two blue lines crossing twice, with a legend that names both in the top right corner](images/legend_toggle.png)

Both lines are blue. Under the default style an axis on the right starts the colour cycle again, as matplotlib's
`twinx()` axis does, so its first line takes the first colour; give it a colour of its own (`s.Color = Colors.Orange`)
to tell the two apart. Under a theme of the library's own, such as `Theme.Default`, one cycle runs across both axes, as
the next example shows.

Open `legend_toggle.svg` in a browser and click Humidity in the legend: the right-hand line disappears, and a second
click brings it back. Before this release the click hid nothing. A click on a plotted line no longer toggles it either;
only a click on a legend entry does.

**A theme's colour cycle reaches a secondary line.** The colour a line is drawn in and the colour of its legend swatch
are decided in one place, for the main axes and the secondary ones alike.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[] x = [1, 2, 3, 4, 5];
double[] sales = [12, 15, 14, 18, 21];
double[] margin = [0.31, 0.29, 0.33, 0.35, 0.34];

var theme = Theme.CreateFrom(Theme.Default)
    .WithPropCycler(new PropCyclerBuilder().WithColors(Colors.Red, Colors.Green, Colors.Blue).Build())
    .Build();

Plt.Create()
    .WithTheme(theme)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(x, sales, s => s.Label = "Sales")
        .WithAddRightYAxis(right => right.Plot(x, margin, s => s.Label = "Margin"))
        .WithLegend())
    .Save("cycled_secondary.svg");
```

![Sales as a red line on the left axis and Margin as a green line on the right axis, with a legend whose swatches are red and green](images/cycled_secondary.png)

Sales is drawn red and Margin green (`#008000`), and the legend swatches show the same two colours. Before, the
right-hand line took the plain colour cycle (`#FF7F0E`) while its swatch showed green. Tooltips (`WithTooltips()`) and
theme settings reach series on a secondary axis too.

**A click on a secondary line reports its own values.** With the server data cursor, a click on a line on the
right-hand axis reports Y in right-hand units, a line on the top axis reports X in top-axis units, and every click is
measured against the plot area and the range the axes actually show. Hover, Shift-drag selection, wheel zoom and drag
pan work in the units of the axes under the pointer too.

```csharp
using MatPlotLibNet;
using MatPlotLibNet.AspNetCore;
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddMatPlotLibNetSignalR();
var app = builder.Build();
app.MapChartHub();

double[] hour = [0, 4, 8, 12, 16, 20, 24];
double[] temperature = [12, 10, 14, 21, 23, 17, 13];
double[] humidity = [88, 92, 75, 52, 47, 63, 81];

var figure = Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(hour, temperature, s => s.Label = "Temperature")
        .WithAddRightYAxis(right => right.Plot(hour, humidity, s => s.Label = "Humidity")))
    .WithServerInteraction("weather", i => i.EnableDataCursor())
    .Build();

app.Services.GetRequiredService<FigureRegistry>().Register("weather", figure, options => options
    .OnDataCursor(evt =>
    {
        Console.WriteLine($"{evt.Annotation.SeriesLabel}: {evt.Annotation.DataX:0.#} h, {evt.Annotation.DataY:0.#}");
        return ValueTask.CompletedTask;
    }));

app.Run();
```

![Temperature on the left axis and humidity on the right one over a day, the two lines crossing twice](images/weather_data_cursor.png)

A click on the humidity line at noon prints a value near `Humidity: 12 h, 52`, read on the right-hand axis in percent;
a click on the temperature line reads the left axis in °C. Before this release every click was converted with the left
axis' limits over the whole picture, so an autoscaled chart reported numbers that matched neither axis. See
[[Bidirectional SignalR]] for the page this figure is shown on.
