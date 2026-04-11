# Notebooks

> **⚠ Deprecation notice:** Microsoft has [announced](https://github.com/dotnet/interactive/issues/4163) that **Polyglot Notebooks** (VS Code extension) reached end-of-life on **March 27, 2026**, and the **.NET Interactive** repository will be archived in **April 2026**. No further bug fixes or security patches will be issued.
>
> `MatPlotLibNet.Notebooks` depends on `Microsoft.DotNet.Interactive` and targets this infrastructure. The package continues to work for existing setups but will not receive feature updates. See [Alternatives](#alternatives) below.

---

## What it does

`MatPlotLibNet.Notebooks` registers `Figure` as an inline SVG display type inside Polyglot Notebooks (VS Code) and Jupyter notebooks with a .NET kernel. Returning a `Figure` from a cell, or calling `.Display()`, renders it in-place.

---

## Installation (existing setups)

```csharp
#r "nuget: MatPlotLibNet.Notebooks"
```

Auto-discovered by the Polyglot Notebooks runtime — no manual setup required.

---

## Usage

```csharp
using MatPlotLibNet;

double[] x = [1, 2, 3, 4, 5];
double[] y = [2, 4, 3, 5, 1];

// Return a Figure — displayed inline automatically
Plt.Create()
    .WithTitle("My Chart")
    .Plot(x, y)
    .Build()
```

```csharp
// Explicit display — useful for multiple charts in one cell
Plt.Create().Plot(x, y1).WithTitle("A").Build().Display();
Plt.Create().Plot(x, y2).WithTitle("B").Build().Display();
```

```csharp
// Display inline and save to disk
var fig = Plt.Create().Plot(x, y).Build();
fig.Display();
fig.Save("chart.svg");
```

---

## How it works

The package places its DLL in `interactive-extensions/dotnet` so Polyglot Notebooks auto-discovers it as a kernel extension. On load it registers a `Formatter<Figure>` with MIME type `text/html`:

```
Figure → figure.ToSvg() → <div style="overflow:auto;max-width:100%;">{svg}</div>
```

The SVG is inline in the DOM — CSS-styleable, accessible, and print-quality.

---

## Alternatives

Since Polyglot Notebooks is EOL, the recommended paths forward are:

### 1. VS Code Jupyter extension + standard .NET kernel
Microsoft's guidance is to migrate to the [VS Code Jupyter extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) with an alternative Jupyter kernel for .NET. In a Jupyter cell you can render SVG directly via `IPython.display` equivalents or write SVG to a file and display it.

```csharp
// Save SVG and reference it from a Markdown cell
Plt.Create().Plot(x, y).Save("chart.svg");
// In a Markdown cell: ![chart](chart.svg)
```

### 2. MatPlotLibNet.Interactive (no notebook needed)
For exploratory work without a notebook, `MatPlotLibNet.Interactive` opens a live browser popup with a single method call — no server infrastructure required:

```csharp
dotnet add package MatPlotLibNet.Interactive
```

```csharp
using MatPlotLibNet.Interactive;

var handle = await Plt.Create().Plot(x, y).Build().ShowAsync();
// Edit and push updates live
await handle.UpdateAsync();
```

### 3. Export to SVG / PNG and open in browser
For scripts and console apps, save to a file and open it:

```csharp
Plt.Create().Plot(x, y).Save("chart.svg");
// open chart.svg in any browser — scales to any size, no rasterization
```

---

## Package details

| | |
|---|---|
| **Target framework** | net8.0 |
| **Key dependency** | `Microsoft.DotNet.Interactive` (private, not transitive) |
| **Status** | Maintenance only — no new features planned given upstream EOL |
