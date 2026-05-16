# Roadmap

---

## ðŸ§­ Current focus â€” v1.10 Pair-Selection Visualisation Pack

**v1.10.0 (2026-05-04)** ships the full **5-phase Pair-Selection Visualisation Pack** â€”
the chart-type machinery any practitioner doing correlation-based asset clustering,
dimensional EDA, or hierarchical risk parity will reach for. Five slices in one release:

**Phase 1 âœ…** annotated & triangular-mask heatmaps via four new properties on `HeatmapSeries`
(`ShowLabels`, `LabelFormat`, `MaskMode`, `CellValueColor`) plus the `HeatmapMaskMode` enum.
No new series type â€” `HeatmapSeries` gains property-level extensions that unblock every
realistic correlation-matrix figure.

**Phase 2 âœ…** `DendrogramSeries`: hierarchical-clustering tree rendered as canonical
"U"-shape segments. Four orientations (`Top`, `Bottom`, `Left`, `Right`), optional `CutHeight`
with cluster-coloured leaves below the cut, full visitor + serialization round-trip. The
convergence sweep introduces `IColormappable.GetColorMapOrDefault(fallback)` and
`int.ColormapFraction(count)` extensions, collapsing 17 + 3 inline duplications across
renderers into one place.

**Phase 3 âœ…** `ClustermapSeries`: composite heatmap with optional row and column dendrograms
â€” the seaborn `clustermap` idiom. Automatic data-matrix reordering to align cells visually
with the dendrogram leaf order. Sub-pixel panel suppression via shared
`HierarchicalLayout.MinPanelPx`. Full visitor + serialization round-trip.

**Phase 4 âœ…** `PairGridSeries`: multi-panel scatter matrix â€” the seaborn `pairplot` idiom.
NÃ—N grid from N variables: histogram or KDE on the diagonal, scatter on the off-diagonal,
optional hue groups with category labels. `PairGridDiagonalKind`, `PairGridOffDiagonalKind`,
`PairGridTriangle` enums. DataFrame extension `df.PairGrid(columns, hue:)` auto-builds hue
group IDs and labels from a string column.

**Phase 5 âœ…** PairGrid Hexbin off-diagonal: activates the `PairGridOffDiagonalKind.Hexbin = 2`
ordinal so pair-grid cells can render flat-top hexagonal density grids when scatter
overplotting becomes useless (~1000+ samples per cell). `HexbinGridSize` +
`OffDiagonalColorMap` properties added; `IPairGridOffDiagonalPainter` strategy refactor
extracted for OCP-friendly future kinds. Hue is ignored when Hexbin is active (seaborn
convention). New `PairGridBenchmarks` documents the Scatter-vs-Hexbin cliff-point.

---

**Phase 6 âœ… (PR 1 of 2)** `NetworkGraphSeries` â€” deterministic layouts: nodes-and-edges-in-2D
for correlation networks (Pearson edge weights), lead-lag flow (TransferEntropy directed
edges), Louvain community visualisation. Three deterministic layouts ship:
`GraphLayout.Manual` (pass-through), `GraphLayout.Circular` (unit-circle), `GraphLayout.Hierarchical`
(BFS top-down with cycle handling). DataFrame extension `df.NetworkGraph(edgeFromCol,
edgeToCol, weightCol:, directedCol:)` derives nodes from the union of source/target columns.
Directed edges emit arrowheads via `ArrowHeadBuilder`.

**Phase 6 âœ… (PR 2 of 2)** `GraphLayout.ForceDirected = 1` activated. Fruchtermanâ€“Reingold
spring-embedder with seeded RNG (`NpRandom(LayoutSeed)`) for bit-identical reproducibility,
optional `ConvergenceThreshold` for early-stop on energy convergence, configurable
`LayoutIterations` (default 50). Per-iteration displacement arrays are reused so steady-state
GC pressure is zero. New `NetworkGraphBenchmarks.cs` documents the O(NÂ²) cliff and supplies
the "DO NOT EXCEED Nâ‰ˆ500" cookbook rule. Defensive guards: self-loops filtered, coincident
positions get an epsilon perturbation, N=0/N=1 short-circuit.

---

## ðŸš§ Next focus â€” community-driven

v1.10 ships the complete Pair-Selection Visualisation Pack + NetworkGraphSeries. Future
direction is community-driven; open a [Discussion](https://github.com/xkqg/MatPlotLibNet/discussions)
or [Issue](https://github.com/xkqg/MatPlotLibNet/issues) with what's missing for your use
case.

---

## ðŸ“œ Previous focus â€” v1.9.0 indicator expansion (2026-04-23)

**v1.9.0** â€” pure indicator-expansion release: **12 new indicators** across three
tiers, bringing the quant-finance library to **52 production-grade indicators**. Zero
framework churn â€” no API refactors, no new packages, no rendering changes.

- **Tier 3a Volume / Money Flow** (4): `KlingerVolumeOscillator` + `KlingerResult`,
  `TwiggsMoneyFlow`, `EaseOfMovement`, `VwapZScore`
- **Tier 3b Trend / Transform** (4): `Supertrend` + `SupertrendResult` (reuses `Atr`),
  `CgOscillator`, `InverseFisherTransform`, `YangZhangVolRatio` (reuses `YangZhang`)
- **Tier 3c Advanced / Cross-asset** (4): `EhlersITrend` (reuses `HilbertDiscriminator`),
  `Decycler` (reuses `HighPassFilter`), `EhlersSuperSmoother` (public exposure of Tier 2c
  helper), `TransferEntropy` (Schreiber 2000; histogram-based directional info flow)

All 8 592 core tests pass and the strict 90/90-per-class coverage gate remains active â€”
**622 classes, all at â‰¥90/90 line/branch**; total 98.7 % line / 95.7 % branch. Byte-identical
SVG output vs shipped v1.8.0 NuGet.

**What's next:** community-driven cadence. Future releases guided by real user needs via
[Discussions](https://github.com/xkqg/MatPlotLibNet/discussions) and
[Issues](https://github.com/xkqg/MatPlotLibNet/issues). Bug fixes, documentation polish, and
listening remain the ongoing cadence; no fixed feature roadmap beyond that.

---

## ðŸ“‹ Deferred / Roadmap (post-v1.9.0)

**Future releases are community-driven.** Open a
[Discussion](https://github.com/xkqg/MatPlotLibNet/discussions) or
[Issue](https://github.com/xkqg/MatPlotLibNet/issues) to influence direction.

- **Streaming variants of v1.8.0 + v1.9.0 indicators** â€” all 36 non-classical indicators
  are streaming-capable; deferred to a future streaming tier.
- **Rolling-window Transfer Entropy** â€” time-series version of the v1.9.0 scalar TE.
- **Kraskov-StÃ¶gbauer-Grassberger Transfer Entropy** â€” continuous-variable TE estimator,
  more accurate than binning. Heavy implementation.
- **Conditional Transfer Entropy** â€” controlling for a third variable. Academic extension.
- **Live cookbook website** â€” one runnable example per chart type.
- **Skia glyph-path provider for SvgRenderContext** â€” already wired through
  `ChartServices.GlyphPathProvider`; needs a Skia.Tests fixture to drive the
  EmitGlyphPath arms (currently exempted).
- **WPF API reference** â€” restored in v1.7.2 Phase X close-out; future polish: re-enable
  WPF in CI matrix once Linux runner has the Windows targeting pack pre-installed
  (currently relies on `EnableWindowsTargeting=true`).

### Not Planned

- **TeX / full LaTeX rendering** â€” the math text parser covers common cases; full TeX would require a bundled engine and is out of scope.
- **GPU acceleration** â€” the SVG renderer is CPU-bound by design; SkiaSharp handles raster workloads.

---

## âœ… Released â€” newest first

> Versions in descending order. Phase-level detail for the active stabilisation
> track (v1.7.x) lives in [`CHANGELOG.md`](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md);
> this page captures the per-release "what shipped + why" narrative.

### âœ… v1.7.2 â€” "Interaction subsystem hardened (13-phase TDD plan + matplotlib-parity follow-on) + Coverage Uplift (Phases X+Y) + Phase-9 Dedup + CI Hardening" â€” shipped 2026-04-18 (still being polished as the stable release)

Continuation of the v1.7.1 stabilisation track. Phases Aâ€“T shipped in the original v1.7.2 NuGet; Phases W (depth-3 treemap), X (sub-90/90 wave 1, ~770 tests), and Y (sub-90/90 close-out, ~131 tests) shipped on `main` after the NuGet packages â€” pull `main` for these.

See the full per-phase table in [`CHANGELOG.md`](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md). Headline outcomes:

- **3D drag now ROTATES the camera, not pans the chart** â€” root-cause fix for the 2D/3D event collision (`setPointerCapture` overrode the scene's). Full matplotlib `Projection3D` ported to JS for first-drag visual continuity. Drag math and 2D wheel-zoom rate match matplotlib's formulas exactly.
- **`FigureBuilder.WithBrowserInteraction()` enables ALL browser interactions** â€” was documented as such but only enabled the 2D set. Now correctly wires 3D rotation, treemap drilldown, and sankey hover.
- **Theme Comparison cookbook image actually shows six different themes** (was six identical Default-theme renders).
- **Coverage uplift (Phases X+Y combined)** â€” sub-90/90 substantive classes pushed from 169 â†’ near zero (advisory only; gate stays in baseline-comparison mode). Total project coverage: 85.2/68.4 (v1.7.0 baseline) â†’ ~95/86. Test count: 3 967 â†’ **7 203** across 9 test projects.
- **Strict-90 refactor (2026-04-20, post-NuGet main-only polish)** â€” three god-classes (AxesRenderer.RenderColorBar, CartesianAxesRenderer.Render, SankeySeriesRenderer) decomposed into 32 SOLID subclasses, each at 100L/100B via direct TDD. `SvgRenderContext` tightened: gradient-defs emission moved to a dedicated `SvgGradientRegistry` collaborator; invariant-culture formatting + fill/stroke/dash-array writers exposed as extension methods. Dead internal helpers removed (`HatchRenderer`, `SvgTooltipScript`). Total project coverage 94.94L/85.30B â†’ **97.26L/90.50B**. Test count 7 203 â†’ **7 325**. No behavioural change â€” SVG output bytes identical to the shipped v1.7.2 NuGet (proved by 10 033-case equivalence fuzz).

### âœ… v1.7.1 â€” "Bug fixes + Coverage Gate + Playground Polish + 8-phase Coverage Uplift" â€” shipped 2026-04-18

### âœ… v1.7.0 â€” "MathText + Geo Parity + Themes + WPF + Browser" â€” shipped 2026-04-17

### âœ… v1.6.0 â€” "Polish + Geographic Projections" â€” shipped 2026-04-17

- **`MatPlotLibNet.Geo`** â€” 12th NuGet package: 5 map projections (PlateCarree, Mercator, Robinson, Orthographic, LambertConformal), GeoJSON parser, Natural Earth 110m data, `GeoPolygonSeries`, cartopy-like extension API.
- **Multi-page PDF** â€” `PdfTransform.TransformMultiPage()` renders multiple figures as pages.
- **FuncAnimation** â€” declarative animation wrapper around existing GIF encoder.
- **Symlog axis** â€” `SymlogTransform` + `SymlogLocator` + `.WithSymlogYScale()` builder.
- **Data-aware crosshair** â€” `CrosshairState.SnappedPoint` snaps to nearest data point.
- **4 246 tests green** across 13 NuGet packages.

### âœ… v1.5.0 â€” "3-D Enhancements" â€” shipped 2026-04-17

- **`Pane3DConfig`** â€” configurable floor/left-wall/right-wall colors + alpha + visibility. Builder: `.WithPane3D()`. Theme: `Pane3DColor`.
- **3D colorbar** â€” `ThreeDAxesRenderer` now calls `RenderColorBar()`. Colormapped 3D series display gradient legend strip.
- **JS depth re-sort** â€” `resortDepth()` + `avgViewZ()` in `Svg3DRotationScript`. Correct painter's algorithm occlusion at all rotation angles.
- **4 246 tests green** across 11 test projects.

### âœ… v1.4.1 â€” "Interactive Polish" â€” shipped 2026-04-17

Closes the interactivity gap with matplotlib. 9 interaction modifiers (was 6).

- **`Rotate3DModifier`** â€” right-drag on 3D axes rotates camera. Arrow keys Â±5Â°. Home resets. `Rotate3DEvent` mutates azimuth/elevation.
- **`RectangleZoomModifier`** â€” Ctrl+drag zoom box. `RectangleZoomEvent : AxisRangeEvent`.
- **`CrosshairModifier`** â€” passive vertical + horizontal lines at mouse position.
- **`SpanSelectModifier`** â€” Alt+drag selects X-range. `SpanSelectEvent : FigureNotificationEvent`.
- **`ViewHistoryManager`** â€” back/forward through zoom/pan snapshots (50-entry stack per axes).
- **`DataCursorEvent`** + **`PinnedAnnotation`** â€” click-to-pin data point callout.
- **`InteractionToolbar`** â€” platform-agnostic toolbar state: Pan/Zoom/Rotate3D/Home/DataCursor buttons.
- **`TickConfig.Mirror`** â€” ticks on both sides (Y left+right or X top+bottom). `.WithYTicksMirrored()`.
- **`WithTightMargins()`** â€” data touches axis spines (margin = 0).
- **4 234 tests green** across 11 test projects.

### âœ… v1.4.0 â€” "Streaming & Realtime" â€” shipped 2026-04-17

First-class live data support. Dashboards and telemetry feeds can append data points without rebuilding the figure.

- **4 streaming series types** â€” `StreamingLineSeries`, `StreamingScatterSeries`, `StreamingSignalSeries`, `StreamingCandlestickSeries`, backed by `DoubleRingBuffer` with thread-safe snapshot pattern. Series count: 70 â†’ 74.
- **`StreamingFigure`** â€” wraps `Figure` with render throttling (configurable 16msâ€“1000ms), data version tracking, and auto-scaling axes via `AxisScaleMode` (`Fixed`, `AutoScale`, `SlidingWindow`, `StickyRight`).
- **11 streaming indicators** â€” SMA, EMA, RSI, Bollinger, MACD, OBV, ATR, Stochastic, WilliamsR, CCI, VWAP. All O(1) per append, auto-attach to `StreamingCandlestickSeries` via `BarAppended` event.
- **5 platform streaming controls** â€” `MplStreamingChartControl` (Avalonia), `MplStreamingChartElement` (Uno), `MplStreamingChartView` (MAUI), `MplStreamingChart` (Blazor), `StreamingChartSession` (ASP.NET Core).
- **SVG diff engine** â€” compares previous/current SVG, produces minimal patch (~10x smaller).
- **Rx `IObservable<T>` adapter** â€” `SubscribeTo()` extension methods for reactive pipelines.
- **Builder API** â€” `StreamingPlot()`, `StreamingScatter()`, `StreamingSignal()`, `StreamingCandlestick()`, `BuildStreaming()`.
- **4 183 tests green** across 11 test projects.

### âœ… v1.3.0 â€” "Cross-Platform UI Coverage" â€” shipped 2026-04-16

Two new packages plus a managed interaction layer in core. Desktop .NET developers can render and interact with charts natively without any browser, JavaScript, or SignalR dependency.

- **`MatPlotLibNet.Avalonia`** â€” `MplChartControl : Control`. Renders via SkiaSharp through Avalonia's `ISkiaSharpApiLeaseFeature`. `IsInteractive = true` wires local pan / zoom / reset / brush-select.
- **`MatPlotLibNet.Uno`** â€” `MplChartElement : SKCanvasElement`. `RenderOverride(SKCanvas, Size)` hands the canvas directly to `SkiaRenderContext`. Targets Windows, Android, iOS, macCatalyst via Uno.WinUI 5.x.
- **Managed interaction layer in core** â€” `IInteractionController` + `InteractionController` composing six `IInteractionModifier` implementations. `ChartLayout` pixelâ†”data coordinate transform. Five platform-neutral input arg types. All six v1.2.0 events reused unchanged.
- **`IChartRenderer.ComputeLayout(Figure, IRenderContext)`** â€” computes pixel-space plot areas without rendering, used by controls to build `ChartLayout` after each render pass.
- **Full interaction polish** â€” legend-toggle hit-testing via `LayoutResult` + `LegendItemBounds`, rubber-band selection overlay (`BrushSelectState`), hover tooltips via `NearestPointFinder`, server-mode adapter (`.WithServerInteraction(hubConnection)` for Avalonia and Uno).
- **MathText completion** â€” `\frac`, `\sqrt`, `\sqrt[n]{}`, accents (`\hat`, `\bar`, `\vec`, `\tilde`, `\dot`), font variants (`\mathrm`, `\mathbf`, `\mathit`, `\mathcal`, `\mathbb`), `\text{}`, spacing, scaling delimiters, 96 symbol mappings total.
- **3-D round 2** â€” six new series: `Line3D`, `Trisurf3D` (Delaunay), `Contour3D` (marching squares), `Quiver3D` (vector field), `Voxels` (face-culled cubes), `Text3D` (3D annotations). Series count: 61 â†’ 67.
- **4 028 tests green** across 11 test projects.


### v1.2.2 âœ… complete â€” 2026-04-15

**v1.2.2 â€” Brush-select + hover round-trip (deferred v1.2.0 items).** v1.2.0 shipped four mutation events (Zoom, Pan, Reset, LegendToggle). v1.2.2 introduces the first two **notification events** â€” `BrushSelectEvent` and `HoverEvent` â€” that observe without mutating. New tier-2 abstract record `FigureNotificationEvent` sits alongside `AxisRangeEvent`; `sealed override ApplyTo` makes notification events structurally unable to mutate the figure. Brush-select routes to a fire-and-forget handler; hover routes to a request-response handler whose HTML output is delivered to the **originating client only** via the first `Clients.Caller` mechanism in the library. Test counts: core `3 460 â†’ 3 483`, AspNetCore `26 â†’ 36`, total **3 519 green**. Every non-MAUI library at 0 warnings / 0 errors. Full details in [[Bidirectional SignalR]].

---

### v1.2.1 âœ… complete â€” 2026-04-15

**v1.2.1 â€” Font-factory subsystem fix + CI warning sweep.** A small follow-up to v1.2.0 that closes the real root cause of the outside-legend clipping bug (eight duplicate themed-font factories across four files that had silently drifted) and wipes every warning off every non-MAUI project. Consolidates into one `ThemedFontProvider` â€” single source of truth for every themed font in the render pipeline. Covered by a seven-test drift regression battery. All 34 sample images regenerate byte-identically except `legend_outside` (the fix itself). Every non-MAUI library at **0 warnings / 0 errors**. 3 641 tests passing across 7 test projects.

- **Outside legend clipping** (was present in v1.1.4 and shipped unnoticed into v1.2.0 despite the v1.1.4 changelog claim that the new `LegendMeasurer` made margin reservation pixel-accurate). Two different `TickFont` factories had silently drifted: `AxesRenderer.TickFont()` built a 12 pt font while `ConstrainedLayoutEngine.TickFont(theme)` built a 10 pt font and passed it to `LegendMeasurer.MeasureBox`. The measurer underreported by 20.88 px on the 4-entry `legend_outside` sample, which was enough to chop the `exp(-x/5)Â·cos(x)` label off the right edge of the figure. Fix: `LegendMeasurer.MeasureBox` no longer accepts an externally-supplied tick font â€” it derives the legend font internally from the `Theme` using the exact same formula `AxesRenderer.TickFont()` uses, so callers cannot pass the wrong size. Covered by two new regression tests â€” `LegendMeasurerDriftTests` (asserts measurer byte-matches drawn rect) and `OutsideLegendClippingTests` (asserts the legend rect fits inside the figure for both `OutsideRight` and `OutsideLeft`).
- **Ten pre-existing CI warnings cleaned up** â€” three cross-project `cref`s in `Models` / `Styling` that couldn't resolve to `Rendering/SeriesRenderers/*`, two possible-null `Context.Area.PlotBounds` dereferences in `BarSeriesRenderer` / `SankeySeriesRenderer`, one unused `minorWidth` local in `ThreeDAxesRenderer`, four badly-formed XML comments at `ThreeDAxesRenderer.cs:405` (raw `<`/`>` in `-90Â° < azim < 0Â°`), plus `NestedPie` / `X` / `Y` / `Z` crefs, two missing `<param name="depthQueue">` tags, three Skia xmldoc issues (`SKFont.MeasureText(string)`, misplaced `<paramref name="text"/>`, CA2255 on `[ModuleInitializer]`), and `NU5128` on `MatPlotLibNet.Notebooks`'s package-with-no-lib/ layout. All eight non-MAUI libraries now build **0 warnings / 0 errors**.
- **Tests** â€” 3 454 core (+9 net: 3 new regression tests + 6 from the CI-warning fix sweep), 26 `MatPlotLibNet.AspNetCore`, all green.

---

### v1.2.0 âœ… complete â€” 2026-04-15

**v1.2.0 â€” Bidirectional SignalR interactive charts.** The one-way serverâ†’browser push pipeline from v1.1.x gains a return channel. Browser wheel-zoom, drag-pan, <kbd>Home</kbd>-reset, and legend-toggle events now flow through `ChartHub` to a new `FigureRegistry`, which mutates the authoritative `Figure` on a per-chart background reader task (one `System.Threading.Channels.Channel<T>` per chart, single reader â€” structurally serial mutation, no locks) and re-publishes the updated SVG through the existing `IChartPublisher.PublishSvgAsync` fan-out. A burst of 50 wheel events in one frame coalesces to one re-render. Deliberately a single-pillar release â€” brush-select, hover round-trip, multi-viewer sync, and cross-platform UI coverage are all deferred so the interaction vocabulary can be defined once and reused by everything that follows.

**Highlights**

- **`MatPlotLibNet.Interaction` namespace** â€” three-tier stacked-record event hierarchy (`FigureInteractionEvent` â†’ `AxisRangeEvent` â†’ `ZoomEvent` / `ResetEvent`, plus `PanEvent` and `LegendToggleEvent`). Self-applying: `evt.ApplyTo(figure)` mutates in place. Adding a new event type is a new subclass, no switch, no visitor, SOLID-OCP clean.
- **`FigureRegistry` + `ChartSession` channel-based pub/sub** â€” `Register(chartId, figure)` installs a per-chart background reader task that drains events in order and coalesces bursts into a single re-render. `Publish(chartId, evt)` is the only external mutation path; the raw figure is not reachable through the public API.
- **`ChartHub` gains four clientâ†’server methods** â€” `OnZoom(ZoomEvent)`, `OnPan(PanEvent)`, `OnReset(ResetEvent)`, `OnLegendToggle(LegendToggleEvent)`. Each is a one-line `_registry.Publish(evt.ChartId, evt)`; the hub method is `void` (not `async Task`) because the channel write is synchronous and rendering happens off the hub call stack.
- **`FigureBuilder.WithServerInteraction`** â€” fluent opt-in: `.WithServerInteraction("live-1", i => i.All())`. Sets `Figure.ChartId` and `Figure.ServerInteraction = true`, makes `SvgTransform` emit the new `SvgSignalRInteractionScript` instead of the client-side `SvgInteractivityScript` + `SvgLegendToggleScript` (the two scripts are mutually exclusive â€” no double-handling).
- **Two new samples** â€” `Samples/MatPlotLibNet.Samples.AspNetCore` (bare HTML + `@microsoft/signalr` from CDN, ~150 LOC user code) and `Samples/MatPlotLibNet.Samples.Blazor/Components/Pages/Interactive.razor` (route `/interactive`).
- **Tests** â€” 3 445 core unit tests (+22 vs v1.1.4), 26 `MatPlotLibNet.AspNetCore` tests (+11), 4 of which are real-SignalR end-to-end round-trip tests using `TestServer` + `HubConnectionBuilder` with zero mocks.

Full architecture, event hierarchy, fluent builder reference, and browser-side dispatcher script docs in [[Bidirectional SignalR]].

---

### v1.1.4 âœ… complete â€” 2026-04-15

**v1.1.4 is a wrap-up quality release** â€” no new shipping minor version to chase; instead a deliberate pass of polish, consolidation, and bug-fixing across the whole rendering / layout / fluent-API surface. The library only ships what it actually does well, every documented feature has at least one sample and one dedicated test, and the fidelity + unit-test matrices are both at **100 % green**: **3 353 unit tests + 146 fidelity tests** (up from 3 328/3 329 + 144/146 at session start â€” every failure resolved, no tolerances relaxed).

#### Interactivity + Sankey overhaul âœ… done

- **Sankey renderer rewritten around an 8-step pipeline**: explicit column assignment (honours `SankeyNode.Column` override, falls back to BFS distance-from-source), `SankeyNodeAlignment` post-processing (`Justify` / `Left` / `Right` / `Center` â€” matches D3 `sankey*`), value-weighted greedy packing, iterative vertical relaxation (`SankeySeries.Iterations`, default 6 passes that shift each node toward the value-weighted centroid of its upstream + downstream neighbours), link rendering with `SankeyLinkColorMode.Source` / `Target` / `Gradient`, and a final label-drawing pass routed through `LabelLayoutEngine` for outer-label collision avoidance.
- **SVG `<linearGradient>` infrastructure** â€” new `SvgRenderContext.DefineLinearGradient` + `DrawPathWithGradientFill` helpers. `Gradient` is the new default `LinkColorMode`: each link gets its own `<defs><linearGradient gradientUnits="userSpaceOnUse">` block anchored to the link's bounding box. Non-SVG backends (Skia PNG) fall back to solid source colour.
- **`SankeyNode.SubLabel` / `SubLabelColor`** â€” optional secondary label drawn one line below the primary label at 80 % font size. Enables financial / KPI Sankeys where each node carries a metric ("$13.9B", "+2 % Y/Y"), optionally coloured green for positive deltas and red for negative deltas.
- **`SankeyNode.Column` explicit column override** â€” alluvial / time-step Sankeys where the same label reappears in multiple columns (`Home â†’ Product â†’ Home â†’ Cart`). When null (default), BFS assigns columns from link topology; when set, the override pins the node to its declared column.
- **`SankeySeries.InsideLabels`** â€” when set and `NodeWidth` is wide enough to host the measured label, labels are drawn centred inside the node rectangle in white instead of outside the rect.
- **Vertical orientation** â€” `SankeyOrientation.Vertical` lays out the flow top-to-bottom instead of left-to-right. The layout pipeline was refactored around abstract "primary" / "cross" axis helpers (`CrossCentre`, `CrossStart`, `CrossSize`, `WithCrossStart`) so a single control-flow serves both orientations without duplicating the algorithm.
- **Hover emphasis script** â€” new `Figure.EnableSankeyHover` flag + `FigureBuilder.WithSankeyHover()` embed `SvgSankeyHoverScript` in the SVG output. Every Sankey node rect carries `data-sankey-node-id`, every link path carries `data-sankey-link-source` / `data-sankey-link-target`; the script BFSes upstream + downstream from the hovered node and dims every unreachable link to 0.08 opacity (mirrors ECharts `focus: adjacency`). Keyboard-accessible via `tabindex="0"` + focus/blur.
- **Six new samples**: `images/sankey_process_distribution.svg` (5-column process-industry cascade with tonnage sub-labels and gradient links), `images/sankey_income_statement.svg` (J&J Q1 FY25 income statement with semantic green/red colouring and Y/Y change sub-labels), `images/sankey_customer_journey.svg` (4-timestep alluvial with explicit column pinning), `images/sankey_un_expenses.svg` (2-column baseline), `images/sankey_severity_cascade.svg` (dense 4-column patient-state cascade), `images/sankey_vertical.svg` (vertical conversion funnel).

#### Layout + label quality âœ… done

- **`LabelLayoutEngine`** â€” new iterative pair-wise repulsion engine for resolving overlap between data labels on dense pies, sunbursts, Sankeys, and bar charts. Uses the minimum-translation vector (MTV) between overlapping rectangles, with priority weighting and plot-bounds clamping. When a label moves more than 6 px from its anchor, records a leader-line anchor for the caller to draw a connector. Integrated into `PieSeriesRenderer`, `SunburstSeriesRenderer`, `SankeySeriesRenderer`, and `BarSeriesRenderer`. `TreemapSeriesRenderer` uses a per-cell measured-fit check via `ChartServices.FontMetrics` (each label is constrained to its own rect).
- **`AxesBuilder.NestedPie(TreeNode, configure?)`** â€” discoverability wrapper around `Sunburst(...)` with `InnerRadius = 0`. A two-level `TreeNode` renders as an inner pie + outer breakdown ring. New sample `images/nested_pie.svg`.
- **Treemap drilldown** â€” `Figure.EnableTreemapDrilldown` flag + `FigureBuilder.WithTreemapDrilldown()` embed `SvgTreemapDrilldownScript` in the SVG output. Click a rect to zoom into its subtree (viewBox-based transition), Escape unwinds. `TreemapSeriesRenderer` emits `data-treemap-node` (path-based ID: `0`, `0.0`, `0.0.1`, â€¦), `data-treemap-depth`, and `data-treemap-parent` on every rect, plus an invisible hit rect for interior nodes. Keyboard-navigable via `tabindex="0"` and ARIA roles. New sample `images/treemap_drilldown.svg`.
- **Outside legend positions** â€” four new `LegendPosition.Outside*` values place the legend box *outside* the plot area. New shared `LegendMeasurer` computes byte-identical box dimensions for `ConstrainedLayoutEngine` (pre-layout margin reservation) and `AxesRenderer.RenderLegend` (draw-time positioning). The hard `[10, 140]` right-margin clamp is dynamic: it raises to at least `legendBoxWidth + 40` for any `OutsideRight` legend. `AxesBuilder.HideAllAxes()` helper turns the plot area into a bare canvas for Sankey / treemap / sunburst where cartesian decoration is meaningless. New sample `images/legend_outside.svg`.
- **Nice-number view-limit expansion** â€” `AutoLocator.ExpandToNiceBounds` (existing helper that was dead code) is now wired into `CartesianAxesRenderer.ComputeDataRanges`. When an axis has no user-set min/max, no custom `TickLocator`, and no series registered sticky edges, the computed range is rounded *outward* to the nearest nice tick boundary (matches matplotlib's `MaxNLocator.view_limits`). Eventplot axis range `[-0.5, 3.5]` â†’ `[-1, 4]` with clean integer ticks.

#### Bug fixes âœ… done

- **`Projection3D` `distance:` argument was silently ignored** â€” the constructor stored `_distance` and exposed it via a getter but the matrix-construction step hard-coded `dist = 10`. Fixed by threading `_distance ?? DefaultDist` into the view + perspective matrices. `CameraPropertiesTests.Projection3D_Perspective_ParallaxEffect` was the only signal and is now green. Production impact zero (no caller passed an explicit distance).
- **`Stem3DSeries` was missing matplotlib's baseline polyline** â€” `ax.stem(x, y, z)` in matplotlib draws a `StemContainer.baseline` Line3D through every stem base; our renderer only drew the stems + markers. Fixed by collecting every projected base point and emitting `Ctx.DrawLines` at the end of the stem pass. New optional `Stem3DSeries.BaseLineColor` lets callers override the colour.
- **`EventplotSeries` tick-line extent** â€” `LineLength` default bumped 0.8 â†’ 1.0 (matches matplotlib's `linelengths` default), and `ComputeDataRange` now reports the enlarged Y-bbox `[-linelength/2, N-1+linelength/2]` instead of the bare row-index range. Combined with the new nice-bounds expansion, the 4-row eventplot reference now renders at the matplotlib `[-1, 4]` axis range.
- **Geo/Map subsystem removed** â€” `MapSeries`, `ChoroplethSeries`, `Src/MatPlotLibNet/Geo/` (GeoJSON reader/writer + projection classes), 7 test files, and the two `geo_*` samples were deleted entirely (~1 200 LOC). The earlier implementation only rendered coloured rectangles; shipping it under the "Geo / Map Projections" banner misrepresented capability. Real geographic support (Natural Earth coastlines, Albers / Lambert / Goode homolosine, per-feature hit testing) is deferred to a later milestone and will be designed from scratch.

#### Test matrix âœ… done

- **3 353 unit tests** (up from 3 328; +9 `LabelLayoutEngineTests`, +16 `SankeySeriesRenderTests` covering gradient emission, source/target/gradient modes, sub-labels, explicit column override, relaxation iterations, hover wiring, and vertical orientation, +8 `OutsideLegendLayoutTests`) â€” zero failures.
- **146/146 fidelity tests** â€” up from 144/146 at session start. The two latent failures (`classic/stem3d` and `classic/eventplot`) were real bugs, not tolerance drift: stem3d needed the baseline polyline, eventplot needed the nice-bounds round and the tick-line extent fix. No tolerances were relaxed to make them pass.

---

#### Earlier v1.1.4 work (pre-wrap-up) âœ… done

Three matplotlib v2 fidelity issues spotted by SVG side-by-side diffing against matplotlib 3.10 references.

#### Issue 1 â€” Bar gap âœ… done
- `BarSeries` / `CountSeries` / `OhlcBarSeries` now register `StickyXMin` / `StickyXMax` on their `DataRangeContribution`, mirroring matplotlib's `BarContainer.sticky_edges.x`. The existing sticky-edge clamp loop in `CartesianAxesRenderer.ComputeDataRanges` already consumed these fields â€” they just weren't being populated. Result: no more ~28 px gap between the X spines and the first/last bar on MatplotlibV2-themed bar charts.

#### Issue 2 â€” 3-D axis ticks âœ… done
- **New `Axis3D : Axis`** â€” sealed subclass that inherits every `Axis` property (label, Min/Max, `MajorTicks` / `MinorTicks`, `TickFormatter`, `TickLocator`) and is ready to carry 3-D-specific extensions. `Axis` itself is no longer sealed.
- **`Axes.ZAxis`** â€” new `Axis3D` property alongside `XAxis` / `YAxis`.
- **`AxesBuilder.SetZLabel(string)` / `SetZLim(double, double)`** â€” fluent Z-axis configuration.
- **`ThreeDAxesRenderer.Render3DAxisTicks`** â€” projects major + minor ticks along the three visible bounding-box edges (X on bottom-front, Y on bottom-right, Z on left-vertical). Every edge routes through a single DRY `RenderAxisEdgeTicks(axis, lo, hi, projectTick, edgeA, edgeB)` helper that honours every `TickConfig` field (`Visible`, `Length`, `Width`, `Color`, `LabelSize`, `LabelColor`, `Pad`) and the axis's `ITickFormatter` / `ITickLocator` â€” same nice-number algorithm as 2-D charts via the inherited `AxesRenderer.ComputeTickValues`. Previously 3-D charts drew the bounding box with zero tick marks.

#### Issue 3 â€” Ghost 2-D grid under 3-D charts âœ… done
- `FigureBuilder.WithCamera()` / `WithLighting()` call `EnsureDefaultAxes()` as a convenience side effect, which creates an empty 2-D `Axes` on the builder. When the user also called `.AddSubPlot(..., ax => ax.Surface(...))`, the empty default axes was *also* added to the figure at build time and rendered first â€” a full Cartesian grid with `[0, 1]` ticks and four spines appeared underneath the 3-D bounding box. Fix: only attach `_defaultAxes` to the figure when it carries at least one series **or** when no subplots were defined. A `_defaultAxes` created purely as a side effect of `WithCamera` / `WithLighting` is silently dropped.
- The three 3-D samples (`threed_surface_sinc`, `threed_scatter3d_paraboloid`, `threed_bar3d_interactive`) were updated to move `WithCamera` / `WithLighting` inside the `AddSubPlot` lambda so the camera settings actually reach the 3-D subplot rather than an unused sibling axes.

---

#### Deep-dive round â€” layout, SVG/PNG parity, new chart type âœ… done

A second pass on v1.1.4 tackled every remaining layout divergence between the SVG and PNG pipelines, introduced a new 3-D chart type from a user request, and removed several visible 3-D rendering regressions. Every symptom was traced back to a single root cause and fixed once at the right layer â€” no per-symptom patching.

- **`PlanarBar3DSeries` (new chart type)** â€” matplotlib's `ax.bar(xs, heights, zs=y, zdir='y')` equivalent ("2D bars in different planes" / skyscraper plot). Each bar is a flat translucent rectangle in the XZ plane at a fixed Y (no cuboid, no face shading). Full `Color + Colors[]` per-bar colour API matching the `ScatterSeries` / `PieSeries` convention â€” handles the three user-requested colour modes (per-Y / per-X / combined) through a single property with no callbacks. Wired via `AxesBuilder.PlanarBar3D(xs, ys, zs, configure)` + `Axes.PlanarBar3D`. Three new samples: `threed_planar_bars`, `threed_planar_bars_x0_highlight`, and the multi-series `threed_bar3d_grouped` (solid cuboid version, lifted from the same depth-queue work).

- **`DepthQueue3D` â€” cross-series 3-D depth composition** â€” new sink passed down to every 3-D series renderer via `SeriesRenderContext.DepthQueue`. Each renderer queues its drawable primitives as closures with a centroid depth; `ThreeDAxesRenderer.Render` flushes the queue once back-to-front after all series render. Lifts matplotlib's known limitation that repeated `ax.bar3d()` calls must be added in back-to-front insertion order â€” our output is now insertion-order-independent.

- **`LightingHelper.ShadeColor` â€” matplotlib face shading formula** â€” Bar3D used Lambertian `max(0, nÂ·L)` multiplied by the base colour, which dimmed away-facing faces to near-black on light hues like tomato. Replaced with matplotlib's exact `_shade_colors` formula: `k = 0.65 + 0.35 Â· dot(nÌ‚, lÌ‚)`, mapping raw `[âˆ’1, 1]` to `[0.3, 1.0]`. Hue preserved, 0.3Ã— floor prevents near-black. `Bar3DSeriesRenderer` now renders all six cuboid faces with their own shade values; `SurfaceSeriesRenderer` migrated to the same path.

- **`IFontMetrics` + `IGlyphPathProvider` â€” SVG/PNG byte-identical layout** â€” new pluggable services on `ChartServices`. Default implementations are pure-managed (`DefaultFontMetrics` uses per-character width table, glyph path provider defaults null). When `MatPlotLibNet.Skia` loads, its module initializer installs `SkiaFontMetrics` (bundled DejaVu Sans widths via `SKFont.MeasureText`) and `SkiaGlyphPathProvider` (real glyph outlines via `SKFont.GetGlyphPath` + `SKPath.ToSvgPathData`). Both `SvgRenderContext` and `SkiaRenderContext` delegate to these services, so layout and draw operations share the identical font source. **SVG text is now emitted as `<path>` elements with vector glyph outlines**, matching matplotlib's default `svg.fonttype='path'` behaviour â€” the SVG renders identically regardless of the viewer's installed fonts.

- **`ChartRenderer.PrepareSpacing` â€” shared layout resolution** â€” `SvgTransform.Render` was calling `Renderer.RenderAxes(...)` directly in a `Parallel.For` loop, bypassing `ChartRenderer.Render`'s `ConstrainedLayoutEngine.Compute(figure, ctx)` call that resolves `TightLayout` / `ConstrainedLayout` spacing. Result: any figure with those flags enabled had broken margins in the SVG output (axis labels overlapping data, colorbars clipped) while the PNG was correct. Fix: extracted `PrepareSpacing(Figure, IRenderContext)` as a pure function from `ChartRenderer` and had both render paths call it before `RenderBackground` / `ComputeSubPlotLayout`. Eliminated the `figure.Spacing = ...` mutation side effect â€” consecutive renders of the same figure are now independent.

- **`ChartRenderer.RenderAxes(figure, â€¦)` â€” explicit figure parameter** â€” `RenderAxes` previously read `figSize` from a private `_figure` field set only in `ChartRenderer.Render`. `SvgTransform.Render` therefore got `figSize == null`, so the 3-D renderer's matplotlib-exact square-cube layout was bypassed for SVG output â†’ different `cubeBounds` â†’ different projection â†’ different tick count than PNG. Fix: removed `_figure`, added `Figure figure` parameter to `RenderAxes`; also eliminates a latent race in the parallel subplot loop.

- **Sticky-edge clamp guard â€” overlays no longer clip underlying data** â€” `AreaSeries` (used by `FillBetween`, which Bollinger / Keltner / confidence bands plot through) and 14 other series registered `StickyXMin` / `StickyXMax` at their own data extent. The clamp loop in `CartesianAxesRenderer.ComputeDataRanges` unconditionally raised `xMin` to the sticky value whenever the aggregated range was below it, so a Bollinger band overlay on x=[19..49] clipped the underlying candlestick's legitimate x=[0..49] range. Fix: guard the clamp with `unpaddedXMin >= stickyXMin` (resp. `<= sticky Max`) â€” sticky edges now only constrain **margin padding**, not other series' **data**, matching matplotlib semantics. Same guard applied to `ThreeDAxesRenderer.Compute3DDataRanges`. Fixes `financial_dashboard.png`: all 50 candles visible again, Bollinger band fills only its own [19..49] portion. Also eliminated the latent "Z-range 1.020 vs 0.979 across consecutive renders" non-determinism.

- **`BuildUniformTickFormatter` â€” consistent decimal precision per axis** â€” fallback tick format used `G5`, which drops trailing zeros inconsistently: `0.5 / 1 / 1.5` instead of `0.5 / 1.0 / 1.5`. New `AxesRenderer.BuildUniformTickFormatter(double[] ticks)` helper computes the minimum decimal places needed from the tick step (e.g. step 0.5 â†’ 1 decimal, step 2.5 â†’ 1 decimal, step 1 â†’ 0 decimals) and returns a closure that formats every tick with that exact precision. Matches matplotlib's `ScalarFormatter`. Applied across every render path: 2-D Cartesian X/Y, secondary X/Y, polar radial ticks, horizontal and vertical colorbar ticks, and 3-D axis edge ticks. User-supplied `axis.TickFormatter` still wins when set.

- **3-D cube edges trimmed 12 â†’ 9 â€” no more front-silhouette diagonals** â€” `ThreeDAxesRenderer.Render` drew all 12 bounding-box edges, including the three "front" edges that don't bound any back pane (front-top, top-right, front-right-vertical). Those projected as visible diagonal lines cutting across the data area. Matplotlib omits them â€” we now do too. The remaining 9 edges are exactly those that bound the floor, back-left, and back-right panes.

- **Minor grid lines dropped from 3-D wall panes** â€” `Render3DGrid` was calling `DrawCubeFaceLines` twice (once for minor, once for major ticks), producing ~2Ã— the expected gridline density on every wall ("tussen grid" clutter between major ticks). Matplotlib draws minor grid only when explicitly requested via `ax.grid(which='both')`; we now match. Minor tick MARKS on the axis edges are still drawn by `Render3DAxisTicks` â€” only the wall-pane minor grid lines are suppressed.

- **`phase_f_indicators` sample uses `TightLayout()`** â€” the 2Ã—2 indicator grid relied on the theme-default vertical gap, which is tuned for single-row layouts. Top-row X-labels were colliding with bottom-row subplot titles. One-line fix: `.TightLayout()` on the figure builder so `ConstrainedLayoutEngine` measures the actual text extents and sizes the gap correctly.

All 27 sample figures regenerated with visually matching SVG + PNG output. No per-test migrations required â€” the layout changes flow through the existing fidelity harness automatically because text measurement and glyph rendering now go through the same Skia source in both backends.

---

### v1.1.3 âœ… complete â€” 2026-04-13

Dual-theme matplotlib fidelity sweep, three multi-subplot rendering fixes surfaced by the v1.1.2 `math_text` regression, **plus three latent rendering bugs caught by pixel-by-pixel inspection** of the bar chart sample. **3 378 unit tests + 146 fidelity tests green.**

#### Three multi-subplot rendering fixes âœ… done
- **Legend labels render mathtext** â€” `AxesRenderer.RenderLegend` now parses each label via `MathTextParser` and dispatches `DrawRichText`. Column widths measured against the parsed `RichText`. Fixes `$\alpha$ decay` rendering as raw LaTeX in legend entries.
- **Interior-subplot y-label gutter** â€” `ConstrainedLayoutEngine` widens `HorizontalGap` from non-leftmost subplots' `LeftNeeded`; renderer uses `MeasuredYTickMaxWidth` (captured during tick rendering) to compute the y-label x-offset dynamically instead of the hardcoded `PlotArea.X - 45`. Fixes interior y-labels rendering inside the previous subplot's plot area.
- **Dynamic suptitle height** â€” `ChartRenderer.RenderBackground` measures the actual title height (mathtext-aware via `MeasureRichText`) and `ConstrainedLayoutEngine` reserves `titleH + 8 + 12` px on `MarginTop`. Fixes suptitle/subplot-title collisions on figures with bold large suptitles.

#### Three latent rendering bugs âœ… done
- **Y-axis tick marks drawn at top of plot area** â€” `CartesianAxesRenderer` called `DrawTickMark(yAxisX, pt.Y, ...)` with arguments **swapped**. Function signature is `(tickPos, axisEdge, ...)`; for the y-axis path `tickPos` should be the Y coord of the tick and `axisEdge` should be the X of the spine. Result: every y-tick mark was a 4-pixel segment at `y = PlotArea.X` instead of at the correct row. Pre-existing since at least v0.8 â€” fidelity tests didn't catch it because the wrong pixels were too few to displace the perceptual-diff metrics. Fix: pass `(pt.Y, yAxisX, ...)`.
- **`SkiaRenderContext` ignored `rotation`** â€” only the SVG backend honoured rotated text. `DrawText`/`DrawRichText` calls with a `rotation` argument fell through to the `IRenderContext` default that **discards rotation**, drawing horizontally instead. Result: rotated y-axis labels rendered horizontal in PNG/PDF/GIF output, clipping off the figure left edge. Fix: add a rotation overload that wraps the draw in `_canvas.Save() / RotateDegrees(-rotation, x, y) / Restore()` (negative because matplotlib/SVG positive rotation is CCW while Skia's `RotateDegrees` is CW). Same fix for `DrawRichText`, including per-span super/subscript baseline offsets.
- **`ConstrainedLayoutEngine` reserved wrong width for rotated y-labels** â€” used `halfLabelWidth = MeasureText(label).Width / 2` plus a hardcoded `YLabelLeftPos = 45 px` offset, which is the correct math only if the label is *horizontal* (it isn't). With Skia now rotating the label correctly, the rotated text's horizontal footprint is the **label height**, not the text width. Fix: `leftNeeded = yMajor.Length + yMajor.Pad + maxYTickWidth + 12 + labelHeight + PadLeft` â€” same formula the renderer uses. Eliminates both the wasted left margin (when text width was over-reserved) and the clipping (when the renderer placed the label closer to the figure edge than the layout had reserved).

#### Dual-theme fidelity sweep âœ… done
- **`tools/mpl_reference/generate.py`** accepts `--style {classic,v2,both}` (default `both`); fixtures land in `Tst/MatPlotLibNet.Fidelity/Fixtures/Matplotlib/{classic,v2}/`. v2 fixtures generated via `plt.style.context('default')` (matplotlib v2+ tab10/DejaVu).
- **All 11 fidelity test files converted to `[Theory] [InlineData("classic")] [InlineData("v2")]`** â€” every test runs once per theme via `FidelityTest.ResolveTheme(themeId)` mapped to `Theme.MatplotlibClassic` / `Theme.MatplotlibV2`. **146 tests** = 73 fixtures Ã— 2 themes (12 core + 45 Phase 5 + 15 Phase 6 indicators + 1 new composition).
- **`Tst/MatPlotLibNet.Fidelity/Charts/CompositionFidelityTests.cs`** â€” new permanent regression guard for the user-reported `math_text` failure case (two side-by-side subplots, suptitle, mathtext labels + mathtext legends).
- **`FidelityTest.AssertFidelity` v2 tolerance relaxation** â€” `RMS Ã—1.5`, `Î”E Ã—1.7`, `SSIM âˆ’0.10`. Justified by matplotlib v2's tab10 anti-aliased blends (`#257AB5`, `#3785BB`) dominating the reference top-5 colour list while our SkiaSharp backend's sub-pixel blending produces different intermediate colours.

#### IRenderContext addition âœ… done
`IRenderContext.MeasureRichText(RichText, Font)` â€” default interface method that sums per-span widths at their effective font sizes. Lets the legend renderer measure mathtext at the rendered width.

---

### v1.1.2 âœ… complete â€” 2026-04-12

Matplotlib fidelity audit â€” visible margin/tick/spine corrections, a perceptual-diff test harness, and **57 fidelity tests** (12 core + 45 Phase 5) anchoring every renderable series that has a matplotlib reference. **3 378 unit tests + 57 fidelity tests green.**

#### Visible bug fixes âœ… done
- `SpinesConfig.LineWidth` default `1.0 â†’ 0.8` (matplotlib `axes.linewidth`).
- `Axis.TickLength` default `5.0 â†’ 3.5` (matplotlib `xtick.major.size`).
- `CartesianAxesRenderer.DrawTickMark` extends outward ticks inward by half the spine width, closing a subpixel gap.
- `MatplotlibClassic` / `MatplotlibV2` now ship `DefaultSpacing = SubPlotSpacing.FromFractions(0.125, 0.10, 0.12, 0.11)`, matching matplotlib's `figure.subplot.*`. Fixes a ~40-px leftward drift of the plot origin. Non-breaking for users on the default theme.

#### Fidelity test harness âœ… done
New `Tst/MatPlotLibNet.Fidelity/` xunit v3 Exe project with `FidelityTest` base, `FidelityToleranceAttribute`, and a pure-C# `PerceptualDiff` (RMS + block-SSIM + Î”E*76 top-5 color match). Python reference generator at `tools/mpl_reference/generate.py`, pinned to `matplotlib==3.10.*`, `seaborn==0.13.*`, `squarify==0.4.*`; generates `800 Ã— 600` PNGs at DPI 100 with fixed seed 42. Not run in CI â€” developers regenerate locally and commit the PNGs.

#### Theme plumbing âœ… done
`SeriesRenderContext.Theme` threaded through `SvgSeriesRenderer` and every `AxesRenderer.RenderSeries` overload. Adds `Theme.PatchEdgeColor`, `ViolinBodyColor`, `ViolinStatsColor` (nullable init properties) â€” `MatplotlibClassic` sets `#000000` / `#BFBF00` / `#FF0000` (empirically confirmed against matplotlib 3.10.8).

#### Renderer corrections âœ… done
- `HistogramSeries.Alpha` default `0.7 â†’ 1.0` (matplotlib hist bars are opaque); `HistogramSeriesRenderer` reads `PatchEdgeColor` from theme.
- `ViolinSeries.Alpha` default `0.7 â†’ 0.3` (matplotlib violin body alpha); `ViolinSeriesRenderer` body/stats colors from theme.
- `ScatterSeriesRenderer` marker radius = `sqrt(s / Ï€) Ã— (dpi / 72)` â€” matplotlib's ptÂ² convention, ~33 % larger than the previous `sqrt(s) / 2`.
- `ScatterSeriesRenderer` dispatches `MarkerStyle.Square` via `DrawRectangle` (previously fell through to `DrawCircle`).

#### API parity âœ… done
`AxesBuilder.Signal(y, sampleRate, xStart)` / `SignalXY(x, y)` â€” filled a parity gap (these only existed on `FigureBuilder`; every other series had both entrypoints).

#### Phase 5 coverage â€” 57 fidelity tests across 9 families âœ… done
`CoreChartFidelityTests` (12) Â· `XyChartFidelityTests` (10) Â· `GridChartFidelityTests` (8) Â· `FieldChartFidelityTests` (4) Â· `PolarChartFidelityTests` (3) Â· `CategoricalChartFidelityTests` (4) Â· `DistributionChartFidelityTests` (6, seaborn refs) Â· `ThreeDChartFidelityTests` (5, mpl_toolkits.mplot3d refs) Â· `FinancialChartFidelityTests` (1) Â· `SpecialChartFidelityTests` (4: sankey, table, treemap, radar).

**Out of Phase 5 scope â€” no matplotlib equivalent:** `GaugeSeries`, `SunburstSeries`, `FunnelSeries`, `ProgressBarSeries`, `DonutSeries`, `ChoroplethSeries`. These remain supported via their existing unit tests and render correctly under `MatplotlibClassic`; they're excluded from *fidelity* testing because there is no matplotlib reference image to diff against.

---

### v1.1.1 âœ… complete â€” 2026-04-12

NumPy-style numerics, polar heatmap, broken axis, and inset constrained-layout fix.

#### NumPy numeric core âœ… done
`Mat` (2-D matrix, SIMD operators), `Linalg` (Solve/Inv/Det/Eigh/Svd), `NpStats` (Diff/Median/Histogram/Argsort/Unique/Cov/Corrcoef), `NpRandom` (Normal/Uniform/Lognormal/Integers), `Fft.Inverse`/`Frequencies`/`Shift`. Zero new dependencies â€” pure C# + existing TensorPrimitives.

#### `PolarHeatmapSeries` âœ… done
Wedge/sector cells on a polar grid (wind rose, circular heatmap). 12-segment arc polygon per cell; `IColormappable` / `INormalizable` / `IColorBarDataProvider`; fluent `Axes.PolarHeatmap` / `AxesBuilder.PolarHeatmap`; JSON round-trip via `"polarheatmap"` type discriminator.

#### Broken / discontinuous axis âœ… done
`AxisBreak` sealed record + `BreakStyle` enum (`Zigzag`, `Straight`, `None`). `Axes.AddXBreak` / `AddYBreak`; `AxesBuilder.WithXBreak` / `WithYBreak`. `AxisBreakMapper` compresses the `DataTransform` range and draws visual markers. Full serialization round-trip.

#### Inset axes constrained-layout fix âœ… done
`AxesRenderer.ComputeInnerBounds()` virtual override in `CartesianAxesRenderer` returns the post-margin inner data area. `ChartRenderer.RenderAxes` uses it to position insets inside the data area when `ConstrainedLayout` is active. Added `Axes.InsetAxes` alias and `FigureBuilder.AddInset` entry point.

---

### v1.1.0 âœ… complete â€” 2026-04-12

Feature release (Tier 2 subset): perceptual colormaps, user-defined gradients, spline smoothing, mosaic layouts, and SIMD/benchmark improvements.

#### 2-A â€” Perceptual colormaps âœ… done
Five new `LinearColorMap` instances from Seaborn's perceptually-uniform palette: `rocket`, `mako`, `crest`, `flare`, `icefire`. Each auto-registers its `_r` reversed variant (10 new names total). Registered alongside existing `viridis`, `plasma`, `inferno`, `magma`, `cividis`.

#### 2-B â€” `LinearColorMap.FromList` âœ… done
Factory for user-defined gradients from a list of position/colour stops (shape in v1.1.2 was anonymous tuples; replaced with the named `ColorStop` record struct in v1.8.0). Validates at least 2 stops, auto-normalizes positions to [0,1], and auto-registers under the given name plus `name_r`.

#### 2-C â€” Spline smoothing (`LineSeries` / `AreaSeries`) âœ… done
`Smooth = true` + `SmoothResolution` (default 10) properties on both series types. Renderer applies **Fritsch-Carlson monotone-cubic interpolation** â€” no overshoot, monotonicity preserved. Properties round-trip via JSON.

#### 2-D â€” `Plt.Mosaic` string-pattern layout âœ… done
`Plt.Mosaic("AAB\nCCB", m => { m.Panel("A", ax => ...); })` â€” parses a mosaic string into a `GridSpec` layout. Repeated labels span multiple cells. `SubplotMosaicParser` validates rectangular regions; `MosaicFigureBuilder` exposes `Panel`, `Build`, `ToSvg`, and `Save`.

#### 2-E â€” Performance: benchmarks + VectorMath âœ… done
- `Surface3D_WithLighting`, `GeoMap_Equirectangular`, `Choropleth_Viridis` benchmarks added to `SvgRenderingBenchmarks`
- `VectorMath.SplitPositiveNegative`: replaced per-element branching with `TensorPrimitives.Max/Min` SIMD passes
- `VectorMath.CumulativeSum`: added `<remarks>` confirming no `TensorPrimitives` prefix-sum exists in .NET 10

---

### v1.0.3 âœ… complete â€” 2026-04-12

MIT relicense. No features, no behaviour changes â€” pure license and header swap.

---

### v1.0.1 âœ… complete â€” 2026-04-12

Four workstreams, all TDD-first (red â†’ green â†’ refactor), OO/SOLID/stacked-classes/DRY.
The test suite must stay green after every commit.

#### Phase 0 â€” Foundation âœ… done

Shared grouping infrastructure used by every phase below.

- `HueGroup` sealed record â€” `(Label, Color, double[] X, double[] Y)`
- `HueGrouper.GroupBy<T,TKey>()` â€” single-pass, first-seen order, Tab10 default palette
- `IEnumerable<T>` extension methods: `.Line(x, y, hue?, palette?)`, `.Scatter(...)`, `.Hist(...)` â†’ `FigureBuilder`
- **+23 tests**, all green

---

#### Phase 1 â€” SignalSeries + SignalXYSeries (P0) âœ… done

High-performance rendering for large datasets â€” 1 M to 10 M points rendered interactively,
with no unnecessary memory allocation on the hot path.

**Design â€” stacked classes:**
```
ChartSeries (abstract, existing)
 â””â”€â”€ XYSeries (abstract â€” XData gains virtual)
      â”œâ”€â”€ LineSeries / ScatterSeries / â€¦  (existing, unchanged)
      â”œâ”€â”€ SignalXYSeries  (sealed, NEW â€” non-uniform monotonic X, O(log n) viewport slice)
      â””â”€â”€ SignalSeries    (sealed, NEW â€” uniform sample rate, O(1) index arithmetic,
                           lazy XData materialization only if legacy code requests it)
```

Shared interface (`IMonotonicXY`) keeps the two renderers DRY â€” one `ApplyMonotonicDownsampling<T>`
helper on the base renderer, existing `LttbDownsampler` reused as-is.

**Sub-phases:**
1. `1a` â€” `XYSeries.XData` â†’ `virtual` (1-line, source-compatible)
2. `1b` â€” `IMonotonicXY` interface + `MonotonicViewportSlicer` + shared renderer helper
3. `1c` â€” `SignalXYSeries` first (simpler â€” validates the full pipeline before the lazy-X dance)
4. `1d` â€” `SignalSeries` (uniform sample rate, lazy `XData` override)
5. `1e` â€” Benchmarks: 100 k / 1 M / 10 M points, narrow/wide viewport; target < 16 ms/frame, zero gen-2 GC

**New:** `IMonotonicXY.cs`, `SignalSeries.cs`, `SignalXYSeries.cs`, `MonotonicViewportSlicer.cs`,
`SignalSeriesRenderer.cs`, `SignalXYSeriesRenderer.cs`, serialization factory + registry entries  
**Modified:** `XYSeries.cs` (+1 keyword), `ISeriesVisitor.cs` (+2), `SvgSeriesRenderer.cs` (+2),
`SeriesRenderer.cs` (+1 protected method), `SeriesRegistry.cs` (+2)

---

#### Phase 2 â€” MatPlotLibNet.DataFrame package (P0, parallelisable with Phase 1) âœ… done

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
`DataFrameColumnReader`; all grouping funnelled through `HueGrouper` (Phase 0). Zero new logic â€”
the two low-level building blocks handle everything.

**New:** `MatPlotLibNet.DataFrame.csproj`, `DataFrameFigureExtensions.cs`,
`DataFrameColumnReader.cs`, `DataFrameToHueGroups.cs`, `README.md`, `HowTo.md`

---

#### Phase 3 â€” Faceting OO layer (P1) âœ… done

Upgrades the existing shallow static `FigureTemplates.JointPlot/PairPlot/FacetGrid` into a
composable OO hierarchy that supports `hue:` grouping. The static faÃ§ade signatures stay
unchanged â€” existing callers are unaffected.

```
FacetedFigure (abstract â€” shared palette, title, spine policy, shared-axis wiring)
 â”œâ”€â”€ JointPlotFigure  (sealed â€” scatter + X marginal + Y marginal, hue-aware)
 â”œâ”€â”€ PairPlotFigure   (sealed â€” NÃ—N grid: diagonal = Hist/KDE, off-diagonal = Scatter)
 â””â”€â”€ FacetGridFigure  (sealed â€” one panel per category, O(n) grouping via HueGrouper)
```

_Can ship v1.0 without this and add it in v1.1 â€” the static faÃ§ades already work._

**New:** `FacetedFigure.cs`, `JointPlotFigure.cs`, `PairPlotFigure.cs`, `FacetGridFigure.cs`  
**Modified:** `FigureTemplates.cs` (3 method bodies become 3-line delegations)

---

#### Phase 4 â€” QuickPlot one-liner faÃ§ade (P2, last â€” payoff) âœ… done

One line from data to chart:

```csharp
QuickPlot.Line(x, y).Save("out.svg");
QuickPlot.Signal(samples, sampleRate: 44100).Save("audio.svg");
QuickPlot.Scatter(x, y, title: "My Chart").ToSvg();
QuickPlot.Hist(data, bins: 30).Build();
QuickPlot.Svg(fb => fb.Plot(x, y).WithTitle("..."));
```

Pure static faÃ§ade (~50 lines). `AxesBuilder.Signal` + `FigureBuilder.Signal` partial classes
wire up Phase 1's `SignalSeries`.

**New:** `QuickPlot.cs`, `AxesBuilder.Signal.cs`, `FigureBuilder.Signal.cs`

---

#### Shipping order

| Option | Phases | Days (single dev) |
|---|---|---|
| Sequential | 0 â†’ 1 â†’ 2 â†’ 3 â†’ 4 | ~10 |
| Two devs | 0, then 1 âˆ¥ 2, then 3 â†’ 4 | ~7 |
| **Fast ship (recommended)** | **0 + 1 + 2 + 4, defer Phase 3 to v1.1** | **~6** |

---

#### OO Maintenance â€” pre-release polish âœ… done

No behaviour changes â€” all tests green throughout. Seven sub-phases:

- **A â€” Tuple â†’ named record types** â€” `IndexRange` (+ `Count`, `IsEmpty`), `NormalizedPoint`, `GeoBounds` (+ `LonCenter`, `LatCenter`), `Normalized3DPoint`, `AdxResult`, `ConfidenceBand`; all call sites updated to use named members
- **B â€” DrawStyleInterpolation DRY** â€” extracted `DrawStyleInterpolation.Apply()` shared by `LineSeriesRenderer` and `AreaSeriesRenderer`; eliminated 38-line duplication
- **C â€” Series capability interfaces** â€” `IHasColor`, `IHasAlpha`, `IHasEdgeColor`, `ILabelable`; ~20 series gain the relevant interfaces on their `class` declaration lines; no new properties
- **D â€” `<example>` XML doc blocks** â€” added to `Plt`, `FigureBuilder`, `AxesBuilder`, `ThemeBuilder`, `FacetedFigure`; also added to all three `MatPlotLibNet.DataFrame` extension classes
- **E â€” `Func<T,T>` configure methods use existing state** â€” `WithTitle`, `SetXLabel`, `SetYLabel`, `WithColorBar` now pass the existing property value (not `new T()`) to the configure delegate; `WithSubPlotSpacing` parameter made optional
- **F â€” XML documentation sweep** â€” `<param>`/`<returns>` on all `VectorMath` methods and `ChartSerializer` factory methods; `<remarks>` blocks on `Projection3D`, `LeastSquares`, `UseBarSlotX`, `HueGrouper`, `DataTransform`, `IMonotonicXY`, `FacetGridFigure.Hue`, `Adx.ComputeFull`
- **G â€” DataFrame indicator + numerics bridges** â€” `DataFrameIndicatorExtensions` (16 methods covering SMA/EMA/RSI/Bollinger/OBV/MACD/DrawDown/ADX/ATR/CCI/WilliamsR/Stochastic/ParabolicSar/KeltnerChannels/VWAP) and `DataFrameNumericsExtensions` (PolyFit/PolyEval/ConfidenceBand); **+30 DataFrame tests** (24 â†’ 54)

---

### Tier 2 â€” v1.1 âœ… complete â€” 2026-04-12

- âœ… `SubplotMosaic` string-pattern layout (`Plt.Mosaic("AAB\nCCB")`)
- âœ… Additional colormaps: `rocket`, `mako`, `crest`, `flare`, `icefire` (+ `_r` reversed variants)
- âœ… `LinearColorMap.FromList` for user-defined gradients
- âœ… Spline / monotone-cubic smoothing for `LineSeries` and `AreaSeries`
- âœ… Inset axes constrained-layout fix + `Axes.InsetAxes` + `FigureBuilder.AddInset` (v1.1.1)
- âœ… Broken / discontinuous axis â€” `AxisBreak`, `BreakStyle`, `WithXBreak`/`WithYBreak` (v1.1.1)
- âœ… Polar heatmap series â€” `PolarHeatmapSeries` (v1.1.1)
- âœ… NumPy-style numerics â€” `Mat`, `Linalg`, `NpStats`, `NpRandom`, `Fft` extensions (v1.1.1)
- â­ True constrained-layout solver â€” deferred to Tier 3
- â­ Label collision-avoidance â€” deferred to Tier 3

---

### Tier 3 â€” v1.2+ (ideas, not committed)

- **Real LaTeX via KaTeX/MathJax** embedded in SVG
- **Brush-linked views** across subplots (crossfilter style)
- **Clipboard + Office export** for WinForms/WPF/MAUI
- **Zero-dependency streaming ring-buffer** series for desktop hosts
- **Live cookbook website** â€” one runnable example per chart type

---

### Earlier â€” v1.1.x and v1.0.x changelog (2026-04-12)

> Compact changelog summaries for the v1.1.x and v1.0.x line; for the deeper
> planning-narrative for the same versions see the
> ["v1.1.1 âœ… complete"](https://github.com/xkqg/MatPlotLibNet/wiki/Roadmap#v111--complete--2026-04-12) etc. sections above.

### v1.1.1 â€” 2026-04-12

NumPy-style numerics (`Mat`, `Linalg`, `NpStats`, `NpRandom`, `Fft` extensions), `PolarHeatmapSeries` (wind rose / circular heatmap), broken/discontinuous axis (`AxisBreak`, `BreakStyle`, `WithXBreak`/`WithYBreak`), inset axes constrained-layout fix (`ComputeInnerBounds`, `Axes.InsetAxes`, `FigureBuilder.AddInset`). 3,359 tests (+61).

#### Added
- `Mat` record struct â€” 2-D matrix, SIMD operators, transpose, row/col slices
- `Linalg` â€” Solve (LU), Inv, Det, Eigh (Jacobi), Svd (one-sided Jacobi); `EighResult` / `SvdResult`
- `NpStats` â€” Diff, Median, Histogram, Argsort, Unique, Cov, Corrcoef; `HistogramResult` / `UniqueResult`
- `NpRandom` â€” Normal (Box-Muller), Uniform, Lognormal, Integers
- `Fft.Inverse`, `Fft.Frequencies`, `Fft.Shift` (double[] and Complex[])
- `PolarHeatmapSeries` â€” wedge-sector polar grid, 12-segment arcs, colormappable, JSON round-trip
- `AxisBreak` sealed record + `BreakStyle` enum; `Axes.AddXBreak`/`AddYBreak`; `AxesBuilder.WithXBreak`/`WithYBreak`
- `AxisBreakMapper` â€” `IsInBreak`, `CompressedRange`, `Remap`
- `Axes.InsetAxes` â€” matplotlib-compatible alias for `AddInset`
- `FigureBuilder.AddInset` â€” add and configure an inset on any subplot by index
- `AxesRenderer.ComputeInnerBounds()` virtual; `CartesianAxesRenderer` override

---

### v1.1.0 â€” 2026-04-12

Feature release: perceptual colormaps (`rocket`, `mako`, `crest`, `flare`, `icefire` + `_r` reversed variants), `LinearColorMap.FromList` user-defined gradients, spline smoothing for `LineSeries`/`AreaSeries` (Fritsch-Carlson monotone-cubic), `Plt.Mosaic` string-pattern subplot layout, 3D/geo benchmarks, `VectorMath.SplitPositiveNegative` SIMD. 3,298 tests.

#### Added
- Perceptual colormaps: `rocket`, `mako`, `crest`, `flare`, `icefire` (+ `_r` reversed, 10 new names)
- `LinearColorMap.FromList` â€” user-defined gradients, auto-normalize, auto-register
- `LineSeries.Smooth` / `AreaSeries.Smooth` + `SmoothResolution` â€” monotone-cubic spline, JSON round-trip
- `Plt.Mosaic("AAB\nCCB")` â€” string-pattern subplot layout via `SubplotMosaicParser` + `MosaicFigureBuilder`
- `Surface3D_WithLighting`, `GeoMap_Equirectangular`, `Choropleth_Viridis` benchmarks

#### Changed
- `VectorMath.SplitPositiveNegative`: branchy scalar â†’ `TensorPrimitives.Max/Min` SIMD passes

---

### v1.0.3 â€” 2026-04-12

Relicensed from LGPL-3.0 to MIT across all 9 packages. No copyleft conditions â€” free for any use.

#### Changed
- License: LGPL-3.0 â†’ MIT (all source headers, `LICENSE` file, all `.csproj` files)

---

### v1.0.2 â€” 2026-04-12

Pipeline fix â€” `MatPlotLibNet.DataFrame` added to the CI publish pipeline so all 9 packages release automatically on every tagged release.

#### Fixed
- `MatPlotLibNet.DataFrame` missing from `MatPlotLibNet.CI.slnf` â€” never built, tested, or packed by the publish workflow
- `publish.yml` did not run DataFrame tests or pack the DataFrame project

---

### v1.0.1 â€” 2026-04-12

Dependency update release â€” all NuGet packages bumped to latest stable versions.

#### Changed
- `Microsoft.SourceLink.GitHub` `8.*` â†’ `10.*`
- `System.Numerics.Tensors` `9.*` â†’ `10.*` (aligned with .NET 10)
- `Microsoft.Data.Analysis` `0.22.*` â†’ `0.23.*`
- `BenchmarkDotNet` `0.14.*` â†’ `0.15.*`
- `HotChocolate.AspNetCore` `14.*` â†’ `15.*`
- `Microsoft.Maui.Controls` / `Microsoft.Maui.Graphics` `10.0.20` â†’ `10.0.51`
- `xunit.v3` `1.*` â†’ `3.*`

---

### v1.0.0 â€” 2026-04-12

#### Added
- **Phase 0** â€” `HueGroup` record, `HueGrouper`, `IEnumerable<T>` extension methods (`.Line`, `.Scatter`, `.Hist`); **+23 tests** (3,074 â†’ 3,097)
- **Phase 1** â€” `IMonotonicXY` interface, `MonotonicViewportSlicer`, `SignalXYSeries` (O(log n) via `Array.BinarySearch` with guard-point extension), `SignalSeries` (uniform sample rate, O(1) `IndexRangeFor`, lazy `XData` materialisation), `FigureBuilder.SignalXY()` / `Signal()`, matching renderers, JSON round-trip (`SeriesDto.SignalSampleRate?` / `SignalXStart?`), `SignalSeriesBenchmarks` (100k / 1M / 10M points, narrow + wide viewports); **+61 tests** (3,097 â†’ 3,158)
- **Phase 2** â€” new `MatPlotLibNet.DataFrame` NuGet subpackage (9th `.csproj`, targets `net10.0;net8.0`); `DataFrameColumnReader.ToDoubleArray` (null â†’ NaN, DateTime â†’ OADate) / `ToStringArray` (null â†’ ""); `DataFrameFigureExtensions.Line` / `Scatter` / `Hist` â€” extension methods on `Microsoft.Data.Analysis.DataFrame` that delegate all grouping logic to Phase 0's `EnumerableFigureExtensions` via private `readonly record struct` row carriers (`Xy`, `Xyh`, `Vh`); **+24 tests** (new `MatPlotLibNet.DataFrame.Tests` runner)
- **Phase 4** â€” `QuickPlot` one-liner static faÃ§ade (`Line` / `Scatter` / `Hist` / `Signal` / `SignalXY` returning `FigureBuilder`, optional `title:` param, + `Svg(Action<FigureBuilder>)` escape hatch); ~40 LoC pure delegation â€” zero logic duplication; **+20 tests** (3,158 â†’ 3,178)
- **Phase 3** â€” Faceting OO layer: abstract `FacetedFigure` + sealed `JointPlotFigure` / `PairPlotFigure` / `FacetGridFigure` (init-only props, hue-aware panels via `HueGrouper`); `FigureTemplates` statics refactored to 1-line delegations (behavior-preserving); private `readonly record struct HueRow` replaces internal tuples; **+21 tests** (3,178 â†’ 3,199)
- **OO Maintenance** â€” sub-phases Aâ€“G (named record types, DRY step interpolation, capability interfaces, XML examples, `Func<T,T>` baseline fixes, XML doc sweep, DataFrame indicator/numerics bridges); **+2 core tests** (3,199 â†’ 3,201); **+30 DataFrame tests** (24 â†’ 54); **total 3,255**

---

### Pre-v1.0 history â€” v0.9.x and v0.8.x

### v0.9.1 â€” 2026-04-12

#### Added

**Matplotlib Theme Pack**
- `Theme.MatplotlibClassic` â€” pre-2.0 look: white background, pure-black text, `bgrcmyk` 7-color cycle (`#0000FF`, `#008000`, `#FF0000`, `#00BFBF`, `#BF00BF`, `#BFBF00`, `#000000`), DejaVu Sans 12pt, grid hidden by default
- `Theme.MatplotlibV2` â€” modern (2017+) default: white background, soft-black `#262626` text, `tab10` 10-color cycle, DejaVu Sans 10pt, grid hidden by default
- `MatplotlibThemeFactory` (internal) â€” DRY shared `Build()` helper; `MatplotlibFontStack` (internal `record struct`) â€” named font-stack value type replaces positional tuple

#### Tests: 3,042 â†’ 3,074 (+32)

---

### v0.9.0 â€” 2026-04-11

#### Added

**Phase G â€” True 3-D**
- **Camera system**: `Axes.Elevation` (default 30Â°), `Axes.Azimuth` (default âˆ’60Â°), `Axes.CameraDistance` (null = orthographic, â‰¥ 2.0 = perspective); `AxesBuilder.WithCamera()` / `FigureBuilder.WithCamera()`
- **Perspective projection**: `Projection3D` gains optional `distance` parameter; scale = `d / (d âˆ’ viewDepth)` applied post-rotation; `Normalize()` method returns [âˆ’1,1] data coords for JS
- **Unified projection bug fix**: all 5 3D renderers now use `Context.Projection3D` (threaded from `ThreeDAxesRenderer`) instead of independent hardcoded `Projection3D(30, -60, ...)`; fixes user-set elevation/azimuth being ignored
- **Lighting model**: `ILightSource` interface; `DirectionalLight` sealed record (Lambertian: ambient + diffuseÂ·max(0, NÌ‚Â·LÌ‚)); `LightingHelper` static utility (`ComputeFaceNormal`, `ModulateColor`); `Axes.LightSource` property; `AxesBuilder.WithLighting()` / `FigureBuilder.WithLighting()`
- **Per-face shading**: `SurfaceSeriesRenderer` modulates quad color via face normal + `ILightSource`; `Bar3DSeriesRenderer` uses `LightingHelper` for top/front/side face lighting (falls back to legacy alpha shading when no light source)
- **Interactive 3D rotation**: `Figure.Enable3DRotation`; `IRenderContext.SetNextElementData` default no-op; `SvgRenderContext.Begin3DSceneGroup` emits `<g class="mpl-3d-scene" data-elevation/azimuth/distance>`; `data-v3d` attributes on all 3D polygons/circles; `Svg3DRotationScript` embedded JS â€” mouse drag (azimuth + elevation), keyboard arrows, Home reset, re-sorts by depth; `FigureBuilder.With3DRotation()`
- **Serialization fixes**: `SurfaceSeries`, `WireframeSeries`, `Scatter3DSeries` `ToSeriesDto()` now round-trips all properties; `AxesDto` gains `Elevation`, `Azimuth`, `CameraDistance`, `LightSourceType`; `FigureDto` gains `Enable3DRotation`; `SeriesRegistry` factories updated
- **`SeriesRenderContext`** gains `Projection3D?`, `ILightSource?`, `bool Emit3DData` init-only properties

#### Tests: 3,001 â†’ 3,042 (+41)

---

### v0.8.9 â€” 2026-04-11

#### Added

**Phase F â€” Geo / Map Projections**
- `IMapProjection` interface â€” `Project(lon, lat) â†’ (Nx, Ny)` in [0,1]Â²; `Bounds` property
- `EquirectangularProjection` (plate carrÃ©e) + `MercatorProjection` (Web Mercator, clamped to Â±85.05Â°); `MapProjections` static factory
- `GeoJsonDocument` / `GeoJsonFeatureCollection` / `GeoJsonFeature` / `GeoJsonGeometry` records; `GeoJsonGeometryType` enum; `GeoJsonReader.FromJson()` / `FromFile()`; `GeoJsonWriter.ToJson()`
- `MapSeries` â€” renders GeoJSON Polygon, MultiPolygon, LineString, MultiLineString, GeometryCollection using projection + `IRenderContext.DrawPolygon`
- `ChoroplethSeries : MapSeries` â€” per-feature fill color from `Values[i]` â†’ colormap (default Viridis); `VMin`/`VMax`/`Normalizer` support
- `ISeriesVisitor` â€” two new default (no-op) interface methods `Visit(MapSeries)` / `Visit(ChoroplethSeries)` for ISP safety
- `FigureBuilder.Map()` / `FigureBuilder.Choropleth()` + `Axes.Map()` / `Axes.Choropleth()` builder entry points
- `SeriesDto.GeoJson?` + `SeriesDto.Projection?`; `SeriesRegistry` entries `"map"` + `"choropleth"`; full JSON round-trip

#### Tests: 2,940 â†’ 3,001 (+61)

### v0.8.8 â€” 2026-04-11

#### Added

**Phase E â€” Accessibility**
- All SVG exports carry `role="img"` on root `<svg>`, `<title id="chart-title">` (alt text â†’ figure title fallback), optional `<desc id="chart-desc">`, `aria-labelledby`, `aria-describedby`
- `Figure.AltText?` + `Figure.Description?`; `FigureBuilder.WithAltText()` + `WithDescription()`; serialization round-trip (`FigureDto`)
- `SvgXmlHelper` â€” DRY XML escaping shared by `SvgRenderContext` and `SvgTransform`
- ARIA groups: `BeginAccessibleGroup(cssClass, ariaLabel)` on `SvgRenderContext`; legend group (`aria-label="Chart legend"`), colorbar group (`aria-label="Color bar"`), labeled series always wrapped
- **Keyboard navigation** in all 5 JS scripts: legend toggle (Enter/Space, `role="button"`, `aria-pressed`); highlight (focus/blur, `tabindex`); zoom/pan (`+`/`-`/arrows/Home, `tabindex`, `aria-roledescription`); selection (Escape cancel); tooltip (`role="tooltip"`, `aria-live="polite"`, focus/blur)
- `QualitativeColorMaps.OkabeIto` â€” 8-color palette safe for all 3 forms of color vision deficiency; registered as `"okabe_ito"` / `"okabe_ito_r"`
- `Theme.ColorBlindSafe` â€” Okabe-Ito cycle, white background, `"colorblind-safe"` name
- `Theme.HighContrast` â€” bold 13pt font, 1.5px dark grid, WCAG AAA target, `"high-contrast"` name

#### Tests: 2,880 â†’ 2,940 (+60)

### v0.8.7 â€” 2026-04-11

#### Added

**Phase D â€” Annotation System**
- `ConnectionStyle` enum (`Straight`, `Arc3`, `Angle`, `Angle3`) + `Annotation.ConnectionStyle` / `ConnectionRad` / `ArrowHeadSize` properties; `ConnectionPathBuilder` utility
- Extended `ArrowStyle` enum: `Wedge`, `CurveA/B/AB`, `BracketA/B/AB`; `ArrowHeadBuilder` utility (polygon + path heads)
- `BoxStyle` enum (`None`, `Square`, `Round`, `RoundTooth`, `Sawtooth`) + `Annotation.BoxStyle`, `BoxPadding`, `BoxCornerRadius`, `BoxFaceColor`, `BoxEdgeColor`, `BoxLineWidth`; `CalloutBoxRenderer` utility
- `ReferenceLine.Label` rendered: horizontal â†’ right-aligned at right edge; vertical â†’ left-aligned near top
- `SpanRegion` border lines: `LineStyle`, `LineWidth`, `EdgeColor?` properties; 4 border lines drawn when `LineStyle != None`
- `SpanRegion.Label?` property â€” horizontal spans draw top-left, vertical spans draw top-center
- Builder: `FigureBuilder` + `AxesBuilder` `Annotate(text, x, y, arrowX, arrowY, configure?)` overload; `FigureBuilder` now exposes `Annotate`, `AxHLine`, `AxVLine`, `AxHSpan`, `AxVSpan`
- Serialization: `AnnotationDto` + `SpanRegionDto` extended; full round-trip for all new properties

#### Tests: 2,814 â†’ 2,880 (+66)

### v0.8.6 â€” 2026-04-11

#### Added

**Gap Phase 3 â€” Series Enhancements**
- `HatchPattern` enum (9 values) + `HatchRenderer` static utility â€” no `IRenderContext` changes; uses existing clip + draw primitives
- Hatch properties on 6 series: `BarSeries`, `HistogramSeries`, `AreaSeries`, `StackedAreaSeries` (`Hatch` + `HatchColor`); `PieSeries` + `ContourfSeries` (`Hatches[]` per-slice/level)
- `AreaSeries.EdgeColor` + `AreaSeries.StepMode` (`StepsPre` / `StepsMid` / `StepsPost`)
- `StackedBaseline` enum (`Zero`, `Symmetric`, `Wiggle`, `WeightedWiggle`) + `BaselineHelper` â€” strategy via pure functions, Liskov preserved
- `ContourSeries.LevelValues` + `ContourfSeries.LevelValues` â€” explicit threshold overrides
- `SurfaceSeries.EdgeColor`, `RowStride`, `ColStride`
- `SaveOptions` record â€” `Dpi`, `PrettifySvg`, `SvgDecimalPrecision`, `Title`, `Author`

**Phase C â€” Layout Engine v2**
- `TwinY` â€” `Axes.TwinY()`, `SecondaryXAxis`, `PlotXSecondary()`, `ScatterXSecondary()`; top-edge ticks in `CartesianAxesRenderer`
- ConstrainedLayout spanning fix â€” edge-aware margin computation via `GetEffectivePosition()`; center subplots no longer inflate outer margins
- Figure-level ColorBar â€” `Figure.FigureColorBar`, `FigureBuilder.WithColorBar()`, `ChartRenderer.RenderFigureColorBar()`; horizontal + vertical orientations; SVG parallel-rendering path included

#### Tests: 2,730 â†’ 2,814 (+84)

### v0.8.5 â€” 2026-04-11

#### Added

**Gap Phase 2 â€” Chrome Configuration**
- `TextStyle` record â€” nullable partial font override with `ApplyTo(Font)` merge; used throughout the chrome system
- **Legend enrichment** â€” `NCols`, `FontSize`, `Title`, `TitleFontSize`, `FrameOn`, `FrameAlpha`, `FancyBox`, `Shadow`, `EdgeColor`, `FaceColor`, `MarkerScale`, `LabelSpacing`, `ColumnSpacing`; 6 new `LegendPosition` values; `WithLegend(Func<>)` overload; multi-column layout + shadow/fancy rendering
- **Title/Label styling** â€” `TitleLocation` enum (Left/Center/Right), `Axes.TitleLoc`, `Axes.TitleStyle`, `Axis.LabelStyle`; builder overloads with `Func<TextStyle,TextStyle>?`
- **Tick configuration** â€” `TickDirection` enum (In/Out/InOut), 7 new `TickConfig` properties: `Direction`, `Length`, `Width`, `Color?`, `LabelSize?`, `LabelColor?`, `Pad`; `DrawTickMark` helper
- **Grid enrichment** â€” `GridWhich` enum (Major/Minor/Both), `GridAxis` enum (X/Y/Both); `WithGrid(Func<>)` overload; minor grid lines at 5Ã— density
- **ColorBar enrichment** â€” `ColorBarOrientation` enum (Vertical/Horizontal), `Shrink`, `DrawEdges`, `Aspect`; full horizontal layout support
- **Spine enrichment** â€” `SpineConfig.Color?` + `SpineConfig.LineStyle`; per-spine color and dash pattern

#### Tests: 2,662 â†’ 2,730 (+68)

### v0.8.4 â€” 2026-04-11

#### Added

**Roadmap Phase B â€” Colormap Engine**
- `LinearColorMap` (public) â€” replaces internal `LerpColorMap`; `FromPositions` factory for arbitrary gradient stop positions
- `ListedColorMap` â€” discrete floor-index lookup; fixes all 10 qualitative maps (Tab10, Tab20, Set1â€“3, Pastel1â€“2, Dark2, Accent, Paired)
- Extreme values on `IColorMap` â€” default interface methods `GetUnderColor()` / `GetOverColor()` / `GetBadColor()`; `ReversedColorMap` swaps under/over
- 4 new normalizers: `SymLogNormalizer`, `PowerNormNormalizer`, `CenteredNormNormalizer`, `NoNormNormalizer`
- 13 new colormaps (65 total, 130 with reversed): `gray`, `spring`, `summer`, `autumn`, `winter`, `cool`, `afmhot`, `prgn`, `rdgy`, `rainbow`, `ocean`, `terrain`, `cmrmap`
- `ColorBarExtend` enum + `ColorBar.Extend` â€” under/over extension rectangles in color bar renderer
- `SurfaceSeries` implements `INormalizable`
- `ScatterSeries.C` â€” per-point scalar array for colormap lookup

**Gap Phase 1 â€” Core Series Properties**
- 30 new properties across 8 series: `LineSeries`, `ScatterSeries`, `BarSeries`, `HistogramSeries`, `PieSeries`, `BoxSeries`, `ViolinSeries`, `ErrorBarSeries`
- 4 new enums: `DrawStyle`, `BarAlignment`, `HistType`, `ViolinSide`

**SOLID/DRY Refactoring â€” Stacked Base Classes**
- `Indicator` + `CandleIndicator<T>` + `PriceIndicator<T>` â€” all 14 plotable indicators flow through the pipe
- `OhlcSeries`, `DatasetSeries`, `SeriesRenderer` with `ApplyAlpha()` + `ApplyDownsampling()`
- `UseBarSlotX()` â€” panel bar-slot context

#### Fixed
- Panel indicator alignment â€” RSI/Stochastic/MACD offset handled through the base class pipe

### v0.8.2 â€” 2026-04-11

#### Fixed
- **Y-axis label rotation** â€” labels now render rotated 90Â° instead of horizontally
- **Dollar sign in labels** â€” `MathTextParser` no longer strips lone `$` (currency symbol); requires paired `$â€¦$` for math mode
- **Heatmap / area series blank** â€” `SvgSeriesRenderer` now passes the correct `PlotArea` to area-based renderers
- **Indicator chaining crash** â€” `BollingerBands` followed by `Sma` now resolves original price data correctly

#### Added
- **`BarCenterFormatter`** â€” tick formatter for category labels centred under each bar
- **`DrawRichText` rotation** â€” rotated math-text Y-axis labels via `transform="rotate(â€¦)"` in SVG

### v0.8.1 â€” 2026-04-11

#### Added
- **PropCycler** â€” cycles Color, LineStyle, MarkerStyle, and LineWidth simultaneously; LCM-based wrap-around
- **Date Axis** â€” `AutoDateLocator` + `AutoDateFormatter`; `DateTime[]` overloads; interval range: years â†’ seconds
- **Math Text Parser** â€” LaTeX-like inline math: `$\alpha$`, `x^{2}`, `H_{2}O`; SVG `<tspan>` super/subscript
- **Constrained Layout Engine** â€” measures text extents, auto-computes exact margins
- **GIF Animation Export** â€” `AnimationBuilder.SaveGif()` / `ToGif()`; GIF89a, LZW, NETSCAPE2.0 loop; no FFmpeg

### v0.8.0 â€” 2026-03-xx

#### Added
- 17 new series (43 â†’ **60 total**)
- `FftHelper`, `DelaunayHelper`, `HierarchicalClusteringHelper`
- `PairPlotBuilder`, `FacetGridBuilder`, `ClustermapBuilder` templates
- 2,268 tests

### v0.7.0

#### Added
- `rcParams` / style sheets (`plt.style.use(â€¦)`)
- `ContourfSeries`, image interpolation, blend modes
- `KdeSeries`, `RegressionSeries` + LeastSquares
- `HexbinSeries` + HexGrid
- `JointPlotBuilder`
- Interactive SVG â€” legend toggle, highlight, rich tooltips, selection

### v0.6.x â€“ v0.4.x

#### Added
- OO refactor: `IHasDataRange`, `ISeriesSerializable`, `SeriesRegistry`
- Layout engine v1: GridSpec, shared axes, inset axes, spines
- SignalR live charts (Blazor, Angular, React, Vue)
- MAUI native control
- GraphQL subscriptions

