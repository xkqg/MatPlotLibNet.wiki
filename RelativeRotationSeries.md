# RelativeRotationSeries

> **v1.11.0** â€” Relative Rotation Graph (RRG) â€” 2D scatter of RS-Ratio vs RS-Momentum per asset relative to a benchmark, with fading tail and quadrant grid.

## Quick start

```csharp
double[][] assetCloses    = [ethWeekly, bnbWeekly, solWeekly];
double[]   benchmarkClose = btcWeekly;
string[]   labels         = ["ETH", "BNB", "SOL"];

Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .RelativeRotation(assetCloses, benchmarkClose, labels))
    .ToSvg();
```

## What is an RRG?

A Relative Rotation Graph (Julius de Kempenaer, 2004â€“2005) plots each asset in a 2D space:

- **X-axis (RS-Ratio)**: how strong the asset's relative trend is compared to the benchmark.  Values > 100 â†’ asset outperforms; < 100 â†’ underperforms.
- **Y-axis (RS-Momentum)**: whether that relative trend is accelerating or decelerating. Values > 100 â†’ momentum improving; < 100 â†’ weakening.

The 100/100 centrepoint divides the chart into four quadrants:

| Quadrant | RS-Ratio | RS-Momentum | Meaning |
|---|---|---|---|
| **Leading** (top-right) | > 100 | > 100 | Outperforming and accelerating â€” buy candidates |
| **Weakening** (bottom-right) | > 100 | < 100 | Still outperforming but momentum fading |
| **Lagging** (bottom-left) | < 100 | < 100 | Underperforming and decelerating |
| **Improving** (top-left) | < 100 | > 100 | Underperforming but momentum recovering |

The canonical clockwise rotation pattern (Leading â†’ Weakening â†’ Lagging â†’ Improving â†’ Leading) describes asset rotation in a typical market cycle.

## Fluent entry point

```csharp
// On AxesBuilder (inside AddSubPlot):
ax.RelativeRotation(
    assetCloses:     double[][],        // jagged: one row per asset
    benchmarkCloses: double[],          // same length as each asset row
    assetLabels:     string[],          // one label per asset
    configure:       Action<RelativeRotationSeries>?  // optional
);
```

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `Formula` | `RrgFormula` | `DualEma` | Computation model (see below) |
| `ShortPeriod` | `int` | `10` | Short EMA window / z-score window |
| `LongPeriod` | `int` | `26` | Long EMA window (DualEma only) |
| `MomentumLookback` | `int` | `10` | ROC lookback period (ZScore / LogReturn) |
| `TailLength` | `int` | `8` | How many historical points to draw as a fading trail |
| `ShowQuadrantGrid` | `bool` | `true` | Draw the 100/100 crosshair and four quadrant fills |
| `ColorMap` | `IColorMap?` | `null` (Tab10) | Per-asset colour ramp |
| `AbsorptionRatioPerBar` | `double[]?` | `null` | Per-bar absorption ratio [0..1]. When set, trail dots are coloured through a greenâ†’red diverging map (RdYlGn reversed); the asset colour becomes the edge ring instead of the fill. |
| `EnbPerBar` | `double[]?` | `null` | Per-bar Effective Number of Bets (ENB, Meucci 2009). When set, each dot's radius scales with ENB (`max(1.5, enb Ã— 1.5)` px); the head is 1.5Ã— larger than trail dots. |

## Absorption + ENB overlay (Layer 2+3 feedback)

When `AbsorptionRatioPerBar` or `EnbPerBar` (or both) are set the renderer switches to **overlay mode**:

- A **gray ghost trail** polyline is drawn behind the per-point circles (fading alpha 0.2â†’1.0 oldestâ†’newest).
- Each bar gets its own **circle** whose fill is driven by the absorption colormap (green = low absorption / safe, red = high absorption / panic) and whose radius scales with ENB.
- When neither overlay is set, the original behaviour applies: fading coloured trail lines + a single head dot.

```csharp
// Pre-computed from AbsorptionTimeSeries / EnbCalculator (Ait.RL.Core Layer 3)
double[] absorption = ...; // length = same as close series
double[] enb        = ...; // same length

Plt.Create()
    .AddSubPlot(1, 1, 1, ax => ax
        .RelativeRotation(assetCloses, bench, labels, s =>
        {
            s.AbsorptionRatioPerBar = absorption;
            s.EnbPerBar             = enb;
            s.TailLength            = 12;
        }))
    .ToSvg();
```

**Visual encoding summary:**

| Overlay | Not set | Set |
|---|---|---|
| `AbsorptionRatioPerBar` | Dot filled with asset colour | Dot filled greenâ†’red (RdYlGn); asset colour â†’ edge ring |
| `EnbPerBar` | Head = 5 px fixed | Radius = `max(1.5, enb Ã— 1.5)` px; head 1.5Ã— |
| Trail style | Fading coloured polyline | Gray ghost trail + per-point circles |

## Formulas (`RrgFormula` enum)

### `DualEma` (default)

Canonical JdK formula. No mean-reversion assumption; well-suited for trending markets such as crypto.

```
RS(t)         = AssetClose(t) / BenchmarkClose(t) Ã— 100
RsRatio(t)    = EMA(RS, shortPeriod) / EMA(RS, longPeriod) Ã— 100
RsMomentum(t) = EMA(RsRatio, shortPeriod) / EMA(RsRatio, longPeriod) Ã— 100
```

**Minimum bars required**: `longPeriod Ã— 2 + shortPeriod` to produce at least one valid momentum point. With defaults (short=10, long=26) that is **62 bars**. Use `ShortPeriod=3; LongPeriod=5` for shorter datasets.

### `ZScore`

Mean-reversion formulation. Appropriate for assets that oscillate around a stable benchmark (equities vs index, sector ETFs vs SPY).

```
RsRatio(t)    = 100 + (RS(t) âˆ’ SMA(RS, w)) / StdDev(RS, w)
Roc(t)        = RS(t) / RS(t âˆ’ MomentumLookback) âˆ’ 1
RsMomentum(t) = 100 + (Roc(t) âˆ’ SMA(Roc, w)) / StdDev(Roc, w)
```

### `LogReturn`

Log-return formulation. Combines long- and short-period log returns; suitable for high-volatility assets where percentage changes are large.

```
RsRatio(t)    = ZScore formulation (same as above)
RsMomentum(t) = ln(1 + R_long(t)) âˆ’ ln(1 + R_short(t))   [then z-score wrapped]
```

## Worked example â€” crypto rotation radar

```csharp
// 104 weekly bars per asset, vs BTC benchmark
var rng = new Random(42);
double[] btc = GenerateWalk(104, start: 40_000, drift: 0.005, vol: 0.06, rng);

double[][] alts = [
    GenerateWalk(104, start: 3_000, drift:  0.007, vol: 0.08, rng),  // ETH
    GenerateWalk(104, start:   400, drift:  0.003, vol: 0.07, rng),  // BNB
    GenerateWalk(104, start:   120, drift:  0.009, vol: 0.10, rng),  // SOL
];

Plt.Create()
    .WithTitle("Crypto Coin Rotation â€” Weekly â€” DualEma(10,26)")
    .WithSize(900, 700)
    .AddSubPlot(1, 1, 1, ax => ax
        .SetXLabel("RS-Ratio")
        .SetYLabel("RS-Momentum")
        .RelativeRotation(alts, btc, ["ETH", "BNB", "SOL"], s =>
        {
            s.TailLength       = 12;   // show 12-week trail
            s.ShowQuadrantGrid = true;
            s.ColorMap         = ColorMaps.Plasma;
        }))
    .ToSvg();
```

## Changing formula

```csharp
ax.RelativeRotation(assetCloses, bench, labels, s =>
{
    s.Formula          = RrgFormula.ZScore;
    s.ShortPeriod      = 14;
    s.MomentumLookback = 14;
});
```

## Minimum data requirements

| Formula | Minimum bars for valid points |
|---|---|
| `DualEma` | `longPeriod + (longPeriod - 1) + shortPeriod` â‰ˆ `2 Ã— longPeriod + shortPeriod` |
| `ZScore` | `shortPeriod + momentumLookback` |
| `LogReturn` | `longPeriod + shortPeriod` |

With defaults: DualEma needs â‰¥ 62 bars; ZScore needs â‰¥ 20 bars; LogReturn needs â‰¥ 36 bars.

## Serialization

`RelativeRotationSeries` fully round-trips through `ChartSerializer`:

```csharp
var figure  = Plt.Create().AddSubPlot(...).Build();
string json = new ChartSerializer().ToJson(figure);
var restored = new ChartSerializer().FromJson(json);
```

Default values (`DualEma`, `ShortPeriod=10`, `LongPeriod=26`, `MomentumLookback=10`,
`TailLength=8`, `ShowQuadrantGrid=true`) are not emitted to JSON.
`AbsorptionRatioPerBar` and `EnbPerBar` are emitted only when non-null (as `rrgAbsorptionPerBar` / `rrgEnbPerBar` JSON fields).

## Related

- [NetworkGraphSeries](NetworkGraphSeries) â€” graph topology rendering
- [ROC indicator](Roc) â€” Rate-of-Change, used internally by ZScore/LogReturn formulas
- [ColorMaps](ColorMaps) â€” available colour ramps for `ColorMap` property
