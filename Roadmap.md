# Roadmap

> **License** — MatPlotLibNet is currently released under **LGPL-3.0**. As the library matures toward
> v1.0 and the feature set stabilizes, the plan is to relicense to **MIT**. This removes all copyleft
> conditions: you will be free to use MatPlotLibNet in any project — open-source or closed-source,
> commercial or personal — with no restrictions beyond keeping the copyright notice. The switch will be
> announced in the changelog when it happens.

---

## Planned

### v1.0.0

Four workstreams, all TDD-first (red → green → refactor), OO/SOLID/stacked-classes/DRY.
The test suite must stay green after every commit.

#### Phase 0 — Foundation ✅ done

Shared grouping infrastructure used by every phase below.

- `HueGroup` sealed record — `(Label, Color, double[] X, double[] Y)`
- `HueGrouper.GroupBy<T,TKey>()` — single-pass, first-seen order, Tab10 default palette
- `IEnumerable<T>` extension methods: `.Line(x, y, hue?, palette?)`, `.Scatter(...)`, `.Hist(...)` → `FigureBuilder`
- **+23 tests**, all green

---

#### Phase 1 — SignalSeries + SignalXYSeries (P0)

High-performance rendering for large datasets — 1 M to 10 M points rendered interactively,
with no unnecessary memory allocation on the hot path.

**Design — stacked classes:**
```
ChartSeries (abstract, existing)
 └── XYSeries (abstract — XData gains virtual)
      ├── LineSeries / ScatterSeries / …  (existing, unchanged)
      ├── SignalXYSeries  (sealed, NEW — non-uniform monotonic X, O(log n) viewport slice)
      └── SignalSeries    (sealed, NEW — uniform sample rate, O(1) index arithmetic,
                           lazy XData materialization only if legacy code requests it)
```

Shared interface (`IMonotonicXY`) keeps the two renderers DRY — one `ApplyMonotonicDownsampling<T>`
helper on the base renderer, existing `LttbDownsampler` reused as-is.

**Sub-phases:**
1. `1a` — `XYSeries.XData` → `virtual` (1-line, source-compatible)
2. `1b` — `IMonotonicXY` interface + `MonotonicViewportSlicer` + shared renderer helper
3. `1c` — `SignalXYSeries` first (simpler — validates the full pipeline before the lazy-X dance)
4. `1d` — `SignalSeries` (uniform sample rate, lazy `XData` override)
5. `1e` — Benchmarks: 100 k / 1 M / 10 M points, narrow/wide viewport; target < 16 ms/frame, zero gen-2 GC

**New:** `IMonotonicXY.cs`, `SignalSeries.cs`, `SignalXYSeries.cs`, `MonotonicViewportSlicer.cs`,
`SignalSeriesRenderer.cs`, `SignalXYSeriesRenderer.cs`, serialization factory + registry entries  
**Modified:** `XYSeries.cs` (+1 keyword), `ISeriesVisitor.cs` (+2), `SvgSeriesRenderer.cs` (+2),
`SeriesRenderer.cs` (+1 protected method), `SeriesRegistry.cs` (+2)

---

#### Phase 2 — MatPlotLibNet.DataFrame package (P0, parallelisable with Phase 1)

Column-name-first API for `Microsoft.Data.Analysis.DataFrame`:

```csharp
df.Line(x: "date",         y: "price",       hue: "ticker")
df.Scatter(x: "longitude", y: "latitude",    hue: "category")
df.Hist(column: "age",     bins: 30,          hue: "gender")
df.Bar(category: "region", value: "revenue")
df.BoxPlot(value: "score", groupBy: "group")
df.JointPlot(x: "height",  y: "weight")
df.PairPlot("col_a", "col_b", "col_c")
df.FacetGrid(x: "gdp",     y: "life_exp",    groupBy: "continent")
```

New 9th project (`MatPlotLibNet.DataFrame.csproj`). All column access funnelled through one
`DataFrameColumnReader`; all grouping funnelled through `HueGrouper` (Phase 0). Zero new logic —
the two low-level building blocks handle everything.

**New:** `MatPlotLibNet.DataFrame.csproj`, `DataFrameFigureExtensions.cs`,
`DataFrameColumnReader.cs`, `DataFrameToHueGroups.cs`, `README.md`, `HowTo.md`

---

#### Phase 3 — Faceting OO layer (P1)

Upgrades the existing shallow static `FigureTemplates.JointPlot/PairPlot/FacetGrid` into a
composable OO hierarchy that supports `hue:` grouping. The static façade signatures stay
unchanged — existing callers are unaffected.

```
FacetedFigure (abstract — shared palette, title, spine policy, shared-axis wiring)
 ├── JointPlotFigure  (sealed — scatter + X marginal + Y marginal, hue-aware)
 ├── PairPlotFigure   (sealed — N×N grid: diagonal = Hist/KDE, off-diagonal = Scatter)
 └── FacetGridFigure  (sealed — one panel per category, O(n) grouping via HueGrouper)
```

_Can ship v1.0 without this and add it in v1.1 — the static façades already work._

**New:** `FacetedFigure.cs`, `JointPlotFigure.cs`, `PairPlotFigure.cs`, `FacetGridFigure.cs`  
**Modified:** `FigureTemplates.cs` (3 method bodies become 3-line delegations)

---

#### Phase 4 — QuickPlot one-liner façade (P2, last — payoff)

One line from data to chart:

```csharp
QuickPlot.Line(x, y).Save("out.svg");
QuickPlot.Signal(samples, sampleRate: 44100).Save("audio.svg");
QuickPlot.Scatter(x, y, title: "My Chart").ToSvg();
QuickPlot.Hist(data, bins: 30).Build();
QuickPlot.Svg(fb => fb.Plot(x, y).WithTitle("..."));
```

Pure static façade (~50 lines). `AxesBuilder.Signal` + `FigureBuilder.Signal` partial classes
wire up Phase 1's `SignalSeries`.

**New:** `QuickPlot.cs`, `AxesBuilder.Signal.cs`, `FigureBuilder.Signal.cs`

---

#### Shipping order

| Option | Phases | Days (single dev) |
|---|---|---|
| Sequential | 0 → 1 → 2 → 3 → 4 | ~10 |
| Two devs | 0, then 1 ∥ 2, then 3 → 4 | ~7 |
| **Fast ship (recommended)** | **0 + 1 + 2 + 4, defer Phase 3 to v1.1** | **~6** |

---

### Tier 2 — v1.1 (planned, not yet scheduled)

- `SubplotMosaic` string-pattern layout (e.g. `"AAB\nCCB"`)
- Inset axes
- Broken / discontinuous axis
- True constrained-layout solver
- Additional colormaps: `cividis`, `rocket`, `mako`, `crest`, `flare`, `icefire`
- `LinearSegmentedColormap.FromList` for user-defined gradients
- Spline / monotone-cubic smoothing for line series
- Label collision-avoidance
- Polar heatmap series
- Phase 3 faceting OO layer (if deferred from v1.0)

---

### Tier 3 — v1.2+ (ideas, not committed)

- **Real LaTeX via KaTeX/MathJax** embedded in SVG
- **Brush-linked views** across subplots (crossfilter style)
- **Clipboard + Office export** for WinForms/WPF/MAUI
- **Zero-dependency streaming ring-buffer** series for desktop hosts
- **Live cookbook website** — one runnable example per chart type

---

## Changelog

### v1.0.0 — in progress

#### Added
- **Phase 0** — `HueGroup` record, `HueGrouper`, `IEnumerable<T>` extension methods (`.Line`, `.Scatter`, `.Hist`); +23 tests

---

## Released

### v0.9.0 — 2026-04-11

#### Added

**Phase G — True 3-D**
- **Camera system**: `Axes.Elevation` (default 30°), `Axes.Azimuth` (default −60°), `Axes.CameraDistance` (null = orthographic, ≥ 2.0 = perspective); `AxesBuilder.WithCamera()` / `FigureBuilder.WithCamera()`
- **Perspective projection**: `Projection3D` gains optional `distance` parameter; scale = `d / (d − viewDepth)` applied post-rotation; `Normalize()` method returns [−1,1] data coords for JS
- **Unified projection bug fix**: all 5 3D renderers now use `Context.Projection3D` (threaded from `ThreeDAxesRenderer`) instead of independent hardcoded `Projection3D(30, -60, ...)`; fixes user-set elevation/azimuth being ignored
- **Lighting model**: `ILightSource` interface; `DirectionalLight` sealed record (Lambertian: ambient + diffuse·max(0, N̂·L̂)); `LightingHelper` static utility (`ComputeFaceNormal`, `ModulateColor`); `Axes.LightSource` property; `AxesBuilder.WithLighting()` / `FigureBuilder.WithLighting()`
- **Per-face shading**: `SurfaceSeriesRenderer` modulates quad color via face normal + `ILightSource`; `Bar3DSeriesRenderer` uses `LightingHelper` for top/front/side face lighting (falls back to legacy alpha shading when no light source)
- **Interactive 3D rotation**: `Figure.Enable3DRotation`; `IRenderContext.SetNextElementData` default no-op; `SvgRenderContext.Begin3DSceneGroup` emits `<g class="mpl-3d-scene" data-elevation/azimuth/distance>`; `data-v3d` attributes on all 3D polygons/circles; `Svg3DRotationScript` embedded JS — mouse drag (azimuth + elevation), keyboard arrows, Home reset, re-sorts by depth; `FigureBuilder.With3DRotation()`
- **Serialization fixes**: `SurfaceSeries`, `WireframeSeries`, `Scatter3DSeries` `ToSeriesDto()` now round-trips all properties; `AxesDto` gains `Elevation`, `Azimuth`, `CameraDistance`, `LightSourceType`; `FigureDto` gains `Enable3DRotation`; `SeriesRegistry` factories updated
- **`SeriesRenderContext`** gains `Projection3D?`, `ILightSource?`, `bool Emit3DData` init-only properties

#### Tests: 3,001 → 3,042 (+41)

---

### v0.8.9 — 2026-04-11

#### Added

**Phase F — Geo / Map Projections**
- `IMapProjection` interface — `Project(lon, lat) → (Nx, Ny)` in [0,1]²; `Bounds` property
- `EquirectangularProjection` (plate carrée) + `MercatorProjection` (Web Mercator, clamped to ±85.05°); `MapProjections` static factory
- `GeoJsonDocument` / `GeoJsonFeatureCollection` / `GeoJsonFeature` / `GeoJsonGeometry` records; `GeoJsonGeometryType` enum; `GeoJsonReader.FromJson()` / `FromFile()`; `GeoJsonWriter.ToJson()`
- `MapSeries` — renders GeoJSON Polygon, MultiPolygon, LineString, MultiLineString, GeometryCollection using projection + `IRenderContext.DrawPolygon`
- `ChoroplethSeries : MapSeries` — per-feature fill color from `Values[i]` → colormap (default Viridis); `VMin`/`VMax`/`Normalizer` support
- `ISeriesVisitor` — two new default (no-op) interface methods `Visit(MapSeries)` / `Visit(ChoroplethSeries)` for ISP safety
- `FigureBuilder.Map()` / `FigureBuilder.Choropleth()` + `Axes.Map()` / `Axes.Choropleth()` builder entry points
- `SeriesDto.GeoJson?` + `SeriesDto.Projection?`; `SeriesRegistry` entries `"map"` + `"choropleth"`; full JSON round-trip

#### Tests: 2,940 → 3,001 (+61)

### v0.8.8 — 2026-04-11

#### Added

**Phase E — Accessibility**
- All SVG exports carry `role="img"` on root `<svg>`, `<title id="chart-title">` (alt text → figure title fallback), optional `<desc id="chart-desc">`, `aria-labelledby`, `aria-describedby`
- `Figure.AltText?` + `Figure.Description?`; `FigureBuilder.WithAltText()` + `WithDescription()`; serialization round-trip (`FigureDto`)
- `SvgXmlHelper` — DRY XML escaping shared by `SvgRenderContext` and `SvgTransform`
- ARIA groups: `BeginAccessibleGroup(cssClass, ariaLabel)` on `SvgRenderContext`; legend group (`aria-label="Chart legend"`), colorbar group (`aria-label="Color bar"`), labeled series always wrapped
- **Keyboard navigation** in all 5 JS scripts: legend toggle (Enter/Space, `role="button"`, `aria-pressed`); highlight (focus/blur, `tabindex`); zoom/pan (`+`/`-`/arrows/Home, `tabindex`, `aria-roledescription`); selection (Escape cancel); tooltip (`role="tooltip"`, `aria-live="polite"`, focus/blur)
- `QualitativeColorMaps.OkabeIto` — 8-color palette safe for all 3 forms of color vision deficiency; registered as `"okabe_ito"` / `"okabe_ito_r"`
- `Theme.ColorBlindSafe` — Okabe-Ito cycle, white background, `"colorblind-safe"` name
- `Theme.HighContrast` — bold 13pt font, 1.5px dark grid, WCAG AAA target, `"high-contrast"` name

#### Tests: 2,880 → 2,940 (+60)

### v0.8.7 — 2026-04-11

#### Added

**Phase D — Annotation System**
- `ConnectionStyle` enum (`Straight`, `Arc3`, `Angle`, `Angle3`) + `Annotation.ConnectionStyle` / `ConnectionRad` / `ArrowHeadSize` properties; `ConnectionPathBuilder` utility
- Extended `ArrowStyle` enum: `Wedge`, `CurveA/B/AB`, `BracketA/B/AB`; `ArrowHeadBuilder` utility (polygon + path heads)
- `BoxStyle` enum (`None`, `Square`, `Round`, `RoundTooth`, `Sawtooth`) + `Annotation.BoxStyle`, `BoxPadding`, `BoxCornerRadius`, `BoxFaceColor`, `BoxEdgeColor`, `BoxLineWidth`; `CalloutBoxRenderer` utility
- `ReferenceLine.Label` rendered: horizontal → right-aligned at right edge; vertical → left-aligned near top
- `SpanRegion` border lines: `LineStyle`, `LineWidth`, `EdgeColor?` properties; 4 border lines drawn when `LineStyle != None`
- `SpanRegion.Label?` property — horizontal spans draw top-left, vertical spans draw top-center
- Builder: `FigureBuilder` + `AxesBuilder` `Annotate(text, x, y, arrowX, arrowY, configure?)` overload; `FigureBuilder` now exposes `Annotate`, `AxHLine`, `AxVLine`, `AxHSpan`, `AxVSpan`
- Serialization: `AnnotationDto` + `SpanRegionDto` extended; full round-trip for all new properties

#### Tests: 2,814 → 2,880 (+66)

### v0.8.6 — 2026-04-11

#### Added

**Gap Phase 3 — Series Enhancements**
- `HatchPattern` enum (9 values) + `HatchRenderer` static utility — no `IRenderContext` changes; uses existing clip + draw primitives
- Hatch properties on 6 series: `BarSeries`, `HistogramSeries`, `AreaSeries`, `StackedAreaSeries` (`Hatch` + `HatchColor`); `PieSeries` + `ContourfSeries` (`Hatches[]` per-slice/level)
- `AreaSeries.EdgeColor` + `AreaSeries.StepMode` (`StepsPre` / `StepsMid` / `StepsPost`)
- `StackedBaseline` enum (`Zero`, `Symmetric`, `Wiggle`, `WeightedWiggle`) + `BaselineHelper` — strategy via pure functions, Liskov preserved
- `ContourSeries.LevelValues` + `ContourfSeries.LevelValues` — explicit threshold overrides
- `SurfaceSeries.EdgeColor`, `RowStride`, `ColStride`
- `SaveOptions` record — `Dpi`, `PrettifySvg`, `SvgDecimalPrecision`, `Title`, `Author`

**Phase C — Layout Engine v2**
- `TwinY` — `Axes.TwinY()`, `SecondaryXAxis`, `PlotXSecondary()`, `ScatterXSecondary()`; top-edge ticks in `CartesianAxesRenderer`
- ConstrainedLayout spanning fix — edge-aware margin computation via `GetEffectivePosition()`; center subplots no longer inflate outer margins
- Figure-level ColorBar — `Figure.FigureColorBar`, `FigureBuilder.WithColorBar()`, `ChartRenderer.RenderFigureColorBar()`; horizontal + vertical orientations; SVG parallel-rendering path included

#### Tests: 2,730 → 2,814 (+84)

### v0.8.5 — 2026-04-11

#### Added

**Gap Phase 2 — Chrome Configuration**
- `TextStyle` record — nullable partial font override with `ApplyTo(Font)` merge; used throughout the chrome system
- **Legend enrichment** — `NCols`, `FontSize`, `Title`, `TitleFontSize`, `FrameOn`, `FrameAlpha`, `FancyBox`, `Shadow`, `EdgeColor`, `FaceColor`, `MarkerScale`, `LabelSpacing`, `ColumnSpacing`; 6 new `LegendPosition` values; `WithLegend(Func<>)` overload; multi-column layout + shadow/fancy rendering
- **Title/Label styling** — `TitleLocation` enum (Left/Center/Right), `Axes.TitleLoc`, `Axes.TitleStyle`, `Axis.LabelStyle`; builder overloads with `Func<TextStyle,TextStyle>?`
- **Tick configuration** — `TickDirection` enum (In/Out/InOut), 7 new `TickConfig` properties: `Direction`, `Length`, `Width`, `Color?`, `LabelSize?`, `LabelColor?`, `Pad`; `DrawTickMark` helper
- **Grid enrichment** — `GridWhich` enum (Major/Minor/Both), `GridAxis` enum (X/Y/Both); `WithGrid(Func<>)` overload; minor grid lines at 5× density
- **ColorBar enrichment** — `ColorBarOrientation` enum (Vertical/Horizontal), `Shrink`, `DrawEdges`, `Aspect`; full horizontal layout support
- **Spine enrichment** — `SpineConfig.Color?` + `SpineConfig.LineStyle`; per-spine color and dash pattern

#### Tests: 2,662 → 2,730 (+68)

### v0.8.4 — 2026-04-11

#### Added

**Roadmap Phase B — Colormap Engine**
- `LinearColorMap` (public) — replaces internal `LerpColorMap`; `FromPositions` factory for arbitrary gradient stop positions
- `ListedColorMap` — discrete floor-index lookup; fixes all 10 qualitative maps (Tab10, Tab20, Set1–3, Pastel1–2, Dark2, Accent, Paired)
- Extreme values on `IColorMap` — default interface methods `GetUnderColor()` / `GetOverColor()` / `GetBadColor()`; `ReversedColorMap` swaps under/over
- 4 new normalizers: `SymLogNormalizer`, `PowerNormNormalizer`, `CenteredNormNormalizer`, `NoNormNormalizer`
- 13 new colormaps (65 total, 130 with reversed): `gray`, `spring`, `summer`, `autumn`, `winter`, `cool`, `afmhot`, `prgn`, `rdgy`, `rainbow`, `ocean`, `terrain`, `cmrmap`
- `ColorBarExtend` enum + `ColorBar.Extend` — under/over extension rectangles in color bar renderer
- `SurfaceSeries` implements `INormalizable`
- `ScatterSeries.C` — per-point scalar array for colormap lookup

**Gap Phase 1 — Core Series Properties**
- 30 new properties across 8 series: `LineSeries`, `ScatterSeries`, `BarSeries`, `HistogramSeries`, `PieSeries`, `BoxSeries`, `ViolinSeries`, `ErrorBarSeries`
- 4 new enums: `DrawStyle`, `BarAlignment`, `HistType`, `ViolinSide`

**SOLID/DRY Refactoring — Stacked Base Classes**
- `Indicator` + `CandleIndicator<T>` + `PriceIndicator<T>` — all 14 plotable indicators flow through the pipe
- `OhlcSeries`, `DatasetSeries`, `SeriesRenderer` with `ApplyAlpha()` + `ApplyDownsampling()`
- `UseBarSlotX()` — panel bar-slot context

#### Fixed
- Panel indicator alignment — RSI/Stochastic/MACD offset handled through the base class pipe

### v0.8.2 — 2026-04-11

#### Fixed
- **Y-axis label rotation** — labels now render rotated 90° instead of horizontally
- **Dollar sign in labels** — `MathTextParser` no longer strips lone `$` (currency symbol); requires paired `$…$` for math mode
- **Heatmap / area series blank** — `SvgSeriesRenderer` now passes the correct `PlotArea` to area-based renderers
- **Indicator chaining crash** — `BollingerBands` followed by `Sma` now resolves original price data correctly

#### Added
- **`BarCenterFormatter`** — tick formatter for category labels centred under each bar
- **`DrawRichText` rotation** — rotated math-text Y-axis labels via `transform="rotate(…)"` in SVG

### v0.8.1 — 2026-04-11

#### Added
- **PropCycler** — cycles Color, LineStyle, MarkerStyle, and LineWidth simultaneously; LCM-based wrap-around
- **Date Axis** — `AutoDateLocator` + `AutoDateFormatter`; `DateTime[]` overloads; interval range: years → seconds
- **Math Text Parser** — LaTeX-like inline math: `$\alpha$`, `x^{2}`, `H_{2}O`; SVG `<tspan>` super/subscript
- **Constrained Layout Engine** — measures text extents, auto-computes exact margins
- **GIF Animation Export** — `AnimationBuilder.SaveGif()` / `ToGif()`; GIF89a, LZW, NETSCAPE2.0 loop; no FFmpeg

### v0.8.0 — 2026-03-xx

#### Added
- 17 new series (43 → **60 total**)
- `FftHelper`, `DelaunayHelper`, `HierarchicalClusteringHelper`
- `PairPlotBuilder`, `FacetGridBuilder`, `ClustermapBuilder` templates
- 2,268 tests

### v0.7.0

#### Added
- `rcParams` / style sheets (`plt.style.use(…)`)
- `ContourfSeries`, image interpolation, blend modes
- `KdeSeries`, `RegressionSeries` + LeastSquares
- `HexbinSeries` + HexGrid
- `JointPlotBuilder`
- Interactive SVG — legend toggle, highlight, rich tooltips, selection

### v0.6.x – v0.4.x

#### Added
- OO refactor: `IHasDataRange`, `ISeriesSerializable`, `SeriesRegistry`
- Layout engine v1: GridSpec, shared axes, inset axes, spines
- SignalR live charts (Blazor, Angular, React, Vue)
- MAUI native control
- GraphQL subscriptions

---

## Planned

_(No phases currently planned — all roadmap items through Phase G are complete.)_

---

## Not Planned

- **TeX / full LaTeX rendering** — the math text parser covers common cases; full TeX would require a bundled engine and is out of scope
- **GPU acceleration** — the SVG renderer is CPU-bound by design; SkiaSharp handles raster workloads
