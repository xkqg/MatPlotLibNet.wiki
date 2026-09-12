# Accessibility

First-class accessibility support across five areas: the **data table** beside the picture, SVG semantic
structure, keyboard navigation, the color-blind safe palette, and the high-contrast theme.

The first of those is the one that matters most and the one most charting libraries do not have, so it comes
first: a chart is a complex image, and WCAG 1.1.1 asks a complex image for a text alternative that carries the
same information. A sentence of alt text is not that. The table is.

---

## The Data Table

`figure.ToDataTables()` returns the figure's data as one `ChartDataTable` per group of series, each of which
writes itself three ways:

```csharp
var figure = Plt.Create()
    .WithTitle("Monthly Sales")
    .AddSubPlot(1, 1, 1, ax =>
    {
        ax.SetXLabel("Month");
        ax.Plot(months, revenue, s => s.Label = "Revenue");
        ax.Plot(months, cost,    s => s.Label = "Cost");
    })
    .Build();

foreach (var table in figure.ToDataTables())
{
    string html     = table.ToHtml();      // <table> with <caption> and scoped <th>; capped at 1000 rows
    string markdown = table.ToMarkdown();  // for a README, a chat transcript, or a model
    string csv      = table.ToCsv();       // RFC 4180, CRLF, never capped
}
```

Both series share an x, so they are **one** table with three columns (`Month`, `Revenue`, `Cost`) rather than
two the reader has to align by eye. Series that do not share an x each get their own table. The first column
takes the axis label, and reads as dates when the axis is a date axis.

### What is in it

| | |
|---|---|
| **The data, not the drawing** | A line with `MaxDisplayPoints` draws a downsampled path and a streaming series draws its viewport; both tabulate every point they hold |
| **Per-series column names** | Each series type answers for itself — XY is x/y, OHLC is date+four prices, a heatmap is long-form row/column/value, a histogram is its bins, a treemap is its tree flattened with the depth kept as a column |
| **A caption that matches the picture** | `figure.AccessibleName()` (alt text → title → tile labels), joined with the subplot title and the series label — the same rule the SVG `<title>` reads |
| **Typed cells** | `DataCell` is Empty, Number or Text, so a jagged row (an OHLC row with no volume) says "empty" instead of a sentinel number |
| **Columns that know their axis** | `ChartDataColumn` carries a `DataAxis`: the series knows its `start` and `end` are x coordinates, only the axes knows x reads as dates, and the composition resolves the two |
| **Two exceptions** | `QuiverKeySeries` and `Text3DSeries` are annotations, not data: they produce no table, and a figure made only of those produces none |

### On a dashboard

A control room is the figure this has to be right for, and three rules carry it:

| | |
|---|---|
| **A tile says its whole anatomy** | `StatTileSeries` tables as `label · value · target · caption · trend`. The comparative is the reason the tile exists; a bare number is the pattern it was built to avoid. What a tile has not got is an empty cell, never a zero |
| **A row of tiles is ONE table** | Every tile sits in its own subplot — layout, not data. Neighbouring subplots that produce the same single row unite into one table with a row per tile, so the reader gets the row the operator sees instead of five one-row grids to join by hand. Two bullet graphs on one axes unite the same way |
| **A position on a date axis reads as a time** | A state timeline's `start` and `end` are x coordinates, and `Plt.OpsDashboard()` pins a date axis on the shared window — so the table prints `2026-09-12 07:58:20`, not `46277.332`. A cell keeps the precision it was given: a midnight is a date, a whole minute is a minute, a thirty-second sample is a second. Rounding to the minute made two consecutive samples identical |

```
**Synapse — federation**

| label   | value | target | caption             | trend                 |
| ---     | ---   | ---    | ---                 | ---                   |
| Buses   | 15    |        | all 15 normal       |                       |
| RFx p99 | 28.1  | 25     | target 25 ms · +3.1 | 24.1, 24.8, 25.3, 26… |

**Synapse — federation — Exchange feed**

| state    | start            | end                 |
| ---      | ---              | ---                 |
| normal   | 2026-09-12 07:55 | 2026-09-12 07:57    |
| degraded | 2026-09-12 07:57 | 2026-09-12 07:58:20 |
```

### Where to put it

| Host | How |
|---|---|
| Blazor | `<MplChart Figure="fig" ShowDataTable="true" />` — a `<details>` disclosure after the chart, in every display mode |
| ASP.NET Core | `app.MapChartTableEndpoint("/chart/sales.table", ctx => figure)` beside `MapChartSvgEndpoint` |
| GraphQL | `{ chartDataTable(chartId: "demo") }` beside `chartSvg` |
| MCP | the `chart_data_table` tool — markdown, so a model can read values off a chart it can only see |
| Anywhere else | `table.ToHtml()` into your page; `table.ToCsv()` behind a download |

The disclosure immediately after the chart is the placement the WCAG technique for complex images names: it is
in the reading order exactly where the reader needs it, and it costs a sighted reader one closed line.
`ShowDataTable` defaults to `false` because the layout is your page's decision — but there is no accessibility
argument for leaving it off.

The markup carries `class="mpl-data-table"` (and `class="mpl-data-table-details"` on the disclosure) and no
styling of its own, so the same fragment can sit in a dark dashboard, a printed report and a plain page.

### Where it stops

HTML and markdown cap at 1000 rows and end with a `… N more rows` line: a table nobody can page through is
not an alternative either, and a 50,000-row `<table>` is a page that never finishes laying out. `ToCsv()`
never caps — a download has no reading order to protect, and a truncated file is data quietly going missing.
When the cap bites, offer the CSV.

---

## SVG Semantics

Every SVG produced by MatPlotLibNet carries:

| Attribute / Element | Value | Purpose |
|---|---|---|
| `role="img"` | on `<svg>`, or `role="group"` when the figure contains a hyperlink | Marks the SVG as one image for assistive tech |
| `<title id="chart-title">` | alt text → figure title → tile labels → empty | Screen-reader label |
| `<desc id="chart-desc">` | `Figure.Description` (optional) | Longer description |
| `aria-labelledby="chart-title"` | on `<svg>` | Links to `<title>` |
| `aria-describedby="chart-desc"` | on `<svg>` when description set | Links to `<desc>` |
| `aria-label="Chart legend"` | on legend group | Identifies legend section |
| `aria-label="Color bar"` | on color bar group | Identifies color bar |
| `aria-label="{series label}"` | on labeled series group | Names each data series |

> **`role="img"` and the group labels interact.** WAI-ARIA's children-presentational rule means that under
> `role="img"` the whole SVG is ONE node: the `aria-label` on a legend, colour bar or series group is never
> announced. Those labels serve tooling, a hyperlinked figure (where the role is `group` and they *are*
> reachable), and a future in which the figure is navigable. What a screen-reader user actually hears today is
> the `<title>` and the `<desc>` — one sentence about a picture that may hold four hundred numbers, which is
> exactly why the data table above exists.

### Setting Alt Text

```csharp
Plt.Create()
    .WithAltText("Monthly revenue Q1 2025")
    .WithDescription("Line chart showing revenue growth from Jan to Mar 2025, peaking at $3.2M in March.")
    .Plot(months, revenue)
    .Save("revenue.svg");
```

`WithAltText` maps to the SVG `<title>` element. If omitted, `WithTitle` is used as the fallback. `WithDescription` maps to `<desc>` and is optional.

---

## Keyboard Navigation

All five interactive SVG features are keyboard-accessible:

### Legend Toggle

- Each legend entry receives `role="button"`, `tabindex="0"`, and `aria-pressed="false"`
- Press **Enter** or **Space** to toggle series visibility
- `aria-pressed` updates to reflect current state

### Series Highlight

- Each series group receives `tabindex="0"`
- **Focus** highlights the series (dims siblings); **Blur** restores all

### Zoom / Pan

- The SVG receives `tabindex="0"` and `aria-roledescription="interactive chart"`
- **`+`** or **`=`**: zoom in
- **`-`**: zoom out
- **Arrow keys** (←→↑↓): pan
- **`Home`**: reset to original view

### Selection

- **Escape**: cancel an active shift-drag selection rectangle

### Tooltips

- Tooltip div carries `role="tooltip"` and `aria-live="polite"`
- **Focus** on a `<title>`-parent element triggers the tooltip; **Blur** hides it

---

## Color-Blind Safe Palette

`Theme.ColorBlindSafe` uses the [Okabe-Ito](https://jfly.uni-koeln.de/color/) 8-color palette, which is distinguishable under all three common forms of color vision deficiency.

```csharp
Plt.Create()
    .WithTheme(Theme.ColorBlindSafe)
    .Plot(x, y, s => s.Label = "Revenue")
    .Plot(x, y2, s => s.Label = "Cost")
    .Save("colorblind.svg");
```

The palette is also available as a colormap:

```csharp
// Named "okabe_ito" / "okabe_ito_r" in the registry
var map = ColorMaps.Get("okabe_ito");
```

Colors (in cycle order):

| # | Hex | Name |
|---|---|---|
| 1 | `#E69F00` | Orange |
| 2 | `#56B4E9` | Sky blue |
| 3 | `#009E73` | Bluish green |
| 4 | `#F0E442` | Yellow |
| 5 | `#0072B2` | Blue |
| 6 | `#D55E00` | Vermillion |
| 7 | `#CC79A7` | Reddish purple |
| 8 | `#000000` | Black |

---

## High-Contrast Theme

`Theme.HighContrast` targets WCAG AAA (7:1 contrast ratio). Pure white background and pure black text yield a 21:1 contrast ratio. The default font is bold at 13pt; the grid is 1.5px dark.

```csharp
Plt.Create()
    .WithTheme(Theme.HighContrast)
    .Plot(x, y)
    .Save("high-contrast.svg");
```

---

## Serialization

`Figure.AltText` and `Figure.Description` are included in the JSON round-trip:

```csharp
var figure = Plt.Create()
    .WithAltText("Sales chart")
    .WithDescription("Monthly sales data for 2025")
    .Plot(x, y)
    .Build();

string json = ChartServices.Serializer.ToJson(figure);   // includes altText / description
Figure restored = ChartServices.Serializer.FromJson(json); // restores both properties
```
