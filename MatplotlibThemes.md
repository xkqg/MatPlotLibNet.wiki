# Matplotlib Themes

> **Drop-in matplotlib look in pure .NET — no Python runtime required.**

Two themes that mimic matplotlib's visual style: the pre-2.0 *classic* look and the modern *v2.0+* default, rendered entirely by [MatPlotLibNet](https://github.com/xkqg/MatPlotLibNet).

---

## `Theme.MatplotlibClassic` — the pre-2.0 look

White background, the iconic `bgrcmyk` 7-color cycle, DejaVu Sans 12pt, grid hidden by default (matplotlib ships with `plt.grid(False)`; users opt in).

```csharp
using MatPlotLibNet;
using MatPlotLibNet.Styling;

double[] x = [0, 1, 2, 3, 4, 5];
double[] y1 = [0, 1, 4, 9, 16, 25];
double[] y2 = [0, 2, 4, 6,  8, 10];

Plt.Create()
    .WithTheme(Theme.MatplotlibClassic)
    .WithTitle("Classic matplotlib look")
    .Plot(x, y1, s => s.Label = "Quadratic")
    .Plot(x, y2, s => s.Label = "Linear")
    .WithLegend()
    .Save("classic.svg");
```

### Color cycle — the legendary `bgrcmyk`

| # | Hex       | Name    |
|---|-----------|---------|
| 0 | `#0000FF` | blue    |
| 1 | `#008000` | green   |
| 2 | `#FF0000` | red     |
| 3 | `#00BFBF` | cyan    |
| 4 | `#BF00BF` | magenta |
| 5 | `#BFBF00` | yellow  |
| 6 | `#000000` | black   |

### At a glance

| Property            | Value                                            |
|---------------------|--------------------------------------------------|
| Background          | `#FFFFFF` (white)                                |
| Axes background     | `#FFFFFF` (white)                                |
| Foreground text     | `#000000` (pure black)                           |
| Font family         | `DejaVu Sans, Bitstream Vera Sans, sans-serif`   |
| Font size           | `12.0pt`                                         |
| Grid                | hidden by default (`Visible = false`)            |
| Cycle length        | 7 colors                                         |

---

## `Theme.MatplotlibV2` — the modern default

White background, soft-black `#262626` text (matplotlib v2 deliberately softened pure black), the modern `tab10` 10-color cycle, DejaVu Sans 10pt, grid hidden by default.

```csharp
Plt.Create()
    .WithTheme(Theme.MatplotlibV2)
    .WithTitle("Modern matplotlib look")
    .Plot(x, y1, s => s.Label = "Quadratic")
    .Plot(x, y2, s => s.Label = "Linear")
    .WithLegend()
    .Save("v2.svg");
```

### Color cycle — `tab10`

| #  | Hex       | Name    |
|----|-----------|---------|
| 0  | `#1f77b4` | blue    |
| 1  | `#ff7f0e` | orange  |
| 2  | `#2ca02c` | green   |
| 3  | `#d62728` | red     |
| 4  | `#9467bd` | purple  |
| 5  | `#8c564b` | brown   |
| 6  | `#e377c2` | pink    |
| 7  | `#7f7f7f` | gray    |
| 8  | `#bcbd22` | olive   |
| 9  | `#17becf` | cyan    |

### At a glance

| Property            | Value                                  |
|---------------------|-----------------------------------------|
| Background          | `#FFFFFF` (white)                      |
| Axes background     | `#FFFFFF` (white)                      |
| Foreground text     | `#262626` (soft black)                 |
| Font family         | `DejaVu Sans, sans-serif`              |
| Font size           | `10.0pt`                               |
| Grid                | hidden by default (`Visible = false`)  |
| Cycle length        | 10 colors                              |

---

## Opting into a grid

Both themes ship with the grid **off**, matching matplotlib's `plt.grid(False)` default.

```csharp
Plt.Create()
    .WithTheme(Theme.MatplotlibV2)
    .AddSubPlot(1, 1, 1, ax => ax
        .Plot(x, y)
        .ShowGrid(true))                           // simple toggle
    .Save("v2_with_grid.svg");
```

Or override the theme grid via `ThemeBuilder`:

```csharp
var v2WithGrid = Theme.CreateFrom(Theme.MatplotlibV2)
    .WithGrid(g => g with { Visible = true, Color = Color.FromHex("#B0B0B0") })
    .Build();
```

---

## Comparison

| Aspect           | `MatplotlibClassic` | `MatplotlibV2`        | `Theme.Default` |
|------------------|---------------------|-----------------------|-----------------|
| Era mimicked     | matplotlib < 2.0    | matplotlib 2.0+       | none specifically |
| Cycle            | `bgrcmyk` (7)       | `tab10` (10)          | `tab10` (10)    |
| Foreground text  | pure black          | soft black `#262626`  | pure black      |
| Font size        | 12pt                | 10pt                  | 13pt (default)  |
| Grid default     | off                 | off                   | **on**          |
| Use case         | retro / classic     | modern Jupyter look   | MatPlotLibNet's own default |

`Theme.Default` already uses `tab10`, but `MatplotlibV2` is the deliberate choice for the full matplotlib look — different font stack, soft-black text, hidden-by-default grid.

---

## Community Themes

Six community themes, each with its own palette, font, size, and grid defaults — dropping one in visibly changes the chart, no other API calls needed.

| Theme | Palette | Font | Size | Grid |
|---|---|---|---|---|
| `Theme.Grayscale` | grayscale cycle (no hues) | default | default | default |
| `Theme.Paper` | default | serif | 11pt | **off** |
| `Theme.Presentation` | default | bold | 16pt | default |
| `Theme.Poster` | default | bold | 20pt | on, **1.5 linewidth** |
| `Theme.GitHub` | GitHub brand palette | default | default | `#E1E4E8` |
| `Theme.Minimal` | default | default | 11pt | **off** |

Use them the same way — `Plt.Create().WithTheme(Theme.Paper)…`. Covered by byte-distinct-output contract tests, so a theme collapsing back to `Default` turns CI red.

---

## Pixel-verified against matplotlib

Every chart with a matplotlib equivalent is verified against a pinned matplotlib (3.10.8) reference PNG **under both themes**. The fidelity suite runs **146 tests** = 73 fixtures × 2 themes:

```bash
# regenerate reference PNGs (developers only — not run in CI)
pip install -r tools/mpl_reference/requirements.txt
python tools/mpl_reference/generate.py --all --style both

# run the dual-theme fidelity tests
dotnet run --project Tst/MatPlotLibNet.Fidelity/MatPlotLibNet.Fidelity.Tests.csproj
```

Each test renders one MatPlotLibNet figure, exports to PNG via the SkiaSharp backend, and compares against the matplotlib reference using three metrics: **RMS** pixel error, **block SSIM**, and **MaxColorDeltaE** (CIE ΔE\*76 across the 5 dominant colours). Failures emit a 3-panel side-by-side diff PNG (reference | actual | abs-difference heatmap) under `bin/Debug/net10.0/fidelity-failures/{theme}_{name}.diff.png`.

Coverage: **73 fixtures** = 12 core (line, scatter, bar, hist, pie, box, violin, heatmap, contour, polar, candlestick, errorbar) + 45 Phase 5 (XY, grid, field, polar, categorical, distribution, 3D, financial, special) + 15 Phase 6 (`pandas_ta` technical indicators) + 1 composition (multi-subplot suptitle + mathtext labels + mathtext legend).

The v2 fixtures use `plt.style.context('default')` — matplotlib's modern default (tab10 cycle, DejaVu Sans 10pt, soft-black `#262626` foreground), the look `Theme.MatplotlibV2` reproduces.

---

## Implementation notes

Both themes are built by an internal `MatplotlibThemeFactory` via a shared `Build(...)` helper, so they only differ in the values they disagree on (color cycle, font size, foreground text). The font stack is a `record struct` (`MatplotlibFontStack`) — named fields with value-equality, not a positional tuple.

---

## See also

- [[Styling]] — themes, colormaps, PropCycler, custom themes
- [[Accessibility]] — `Theme.ColorBlindSafe`, `Theme.HighContrast`
- [Source](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet/Styling/Themes/MatplotlibThemeFactory.cs)
</content>
</invoke>
