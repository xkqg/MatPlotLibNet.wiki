# Notebooks

`MatPlotLibNet.Notebooks` renders `Figure` objects as **inline SVG** directly inside [Polyglot Notebooks](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.dotnet-interactive-vscode) (VS Code) and **Jupyter** notebooks with a .NET kernel.

---

## Installation

In the first cell of your notebook:

```csharp
#r "nuget: MatPlotLibNet.Notebooks"
```

That's it. The package auto-registers a kernel extension via the Polyglot Notebooks extension discovery mechanism (`interactive-extensions/dotnet`) — no manual setup required.

---

## Rendering a Chart

### Return a Figure from a cell

The simplest approach — the last expression in a cell is displayed automatically:

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[] x = [1, 2, 3, 4, 5];
double[] y = [2, 4, 3, 5, 1];

Plt.Create()
    .WithTitle("My First Notebook Chart")
    .Plot(x, y, s => { s.Color = Color.Blue; s.Label = "Data"; })
    .WithLegend()
    .Build()   // returns a Figure — displayed inline
```

### Display() explicitly

Use `.Display()` anywhere in a cell — useful when you want to show multiple charts from one cell:

```csharp
Plt.Create().Plot(x, y1).WithTitle("Series A").Build().Display();
Plt.Create().Plot(x, y2).WithTitle("Series B").Build().Display();
```

### Save alongside displaying

You can both display inline and save to a file in the same cell:

```csharp
var fig = Plt.Create()
    .WithTitle("Chart")
    .Plot(x, y)
    .Build();

fig.Display();          // inline in notebook
fig.Save("chart.svg");  // also write to disk
```

---

## Combining Chart Types

All 60 series types work identically in notebooks:

```csharp
// Statistical
Plt.Create().Hist(data, bins: 20).WithTitle("Distribution").Build()
```

```csharp
// Financial
double[] open = [...], high = [...], low = [...], close = [...];

Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .Candlestick(open, high, low, close)
        .Sma(20)
        .WithLegend())
    .Build()
```

```csharp
// Subplots side by side
Plt.Create()
    .WithSize(1200, 500)
    .AddSubPlot(1, 2, 1, ax => ax.WithTitle("Line").Plot(x, y))
    .AddSubPlot(1, 2, 2, ax => ax.WithTitle("Scatter").Scatter(x, y))
    .Build()
```

---

## Styling in Notebooks

```csharp
// Dark theme — works well on dark notebook backgrounds
Plt.Create()
    .WithTheme(Theme.Dark)
    .Plot(x, y)
    .Build()
```

```csharp
// Math text labels
Plt.Create()
    .WithTitle("$\sigma^{2}$ vs $\mu$")
    .Plot(x, y)
    .Build()
```

---

## Tight Layout

Long Y-axis labels can get clipped without constrained layout. Use `.TightLayout()` for subplots with verbose axis labels:

```csharp
Plt.Create()
    .TightLayout()
    .AddSubPlot(1, 2, 1, ax => { ax.SetYLabel("Amplitude (mV)"); ax.Plot(x, y1); })
    .AddSubPlot(1, 2, 2, ax => { ax.SetYLabel("Phase ($\degree$)"); ax.Plot(x, y2); })
    .Build()
```

---

## How It Works

The package registers a custom `Formatter` for `MatPlotLibNet.Models.Figure` with MIME type `text/html`:

```
Figure → figure.ToSvg() → <div style="overflow:auto;max-width:100%;">{svg}</div>
```

The SVG is inline in the DOM — it scales to the cell width, is CSS-styleable, and prints as a vector graphic. The `Microsoft.DotNet.Interactive` dependency is marked `PrivateAssets="all"` so it does not flow into your project as a transitive dependency.

---

## Package Details

| | |
|---|---|
| **Target framework** | net8.0 |
| **Key dependency** | `Microsoft.DotNet.Interactive` (private, not transitive) |
| **Auto-discovery** | DLL placed in `interactive-extensions/dotnet` — picked up automatically |
| **Output** | Inline SVG wrapped in a scrollable `<div>` |

---

## Tips

- **Cell size** — charts default to 800×500. Use `.WithSize(width, height)` to match your notebook's column width.
- **Multiple outputs** — use `.Display()` per chart; only the last expression auto-displays.
- **PNG export** — add `MatPlotLibNet.Skia` if you also want to save PNG files from the same notebook.
- **Kernel restart** — after restarting the kernel, re-run the `#r "nuget: ..."` cell to re-register the formatter.
