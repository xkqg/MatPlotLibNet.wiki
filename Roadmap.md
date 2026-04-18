# Roadmap

---

## Planned

### ✅ v1.3.0 — "Cross-Platform UI Coverage" — shipped 2026-04-16

Two new packages plus a managed interaction layer in core. Desktop .NET developers can render and interact with charts natively without any browser, JavaScript, or SignalR dependency.

- **`MatPlotLibNet.Avalonia`** — `MplChartControl : Control`. Renders via SkiaSharp through Avalonia's `ISkiaSharpApiLeaseFeature`. `IsInteractive = true` wires local pan / zoom / reset / brush-select.
- **`MatPlotLibNet.Uno`** — `MplChartElement : SKCanvasElement`. `RenderOverride(SKCanvas, Size)` hands the canvas directly to `SkiaRenderContext`. Targets Windows, Android, iOS, macCatalyst via Uno.WinUI 5.x.
- **Managed interaction layer in core** — `IInteractionController` + `InteractionController` composing six `IInteractionModifier` implementations. `ChartLayout` pixel↔data coordinate transform. Five platform-neutral input arg types. All six v1.2.0 events reused unchanged.
- **`IChartRenderer.ComputeLayout(Figure, IRenderContext)`** — computes pixel-space plot areas without rendering, used by controls to build `ChartLayout` after each render pass.
- **Full interaction polish** — legend-toggle hit-testing via `LayoutResult` + `LegendItemBounds`, rubber-band selection overlay (`BrushSelectState`), hover tooltips via `NearestPointFinder`, server-mode adapter (`.WithServerInteraction(hubConnection)` for Avalonia and Uno).
- **MathText completion** — `\frac`, `\sqrt`, `\sqrt[n]{}`, accents (`\hat`, `\bar`, `\vec`, `\tilde`, `\dot`), font variants (`\mathrm`, `\mathbf`, `\mathit`, `\mathcal`, `\mathbb`), `\text{}`, spacing, scaling delimiters, 96 symbol mappings total.
- **3-D round 2** — six new series: `Line3D`, `Trisurf3D` (Delaunay), `Contour3D` (marching squares), `Quiver3D` (vector field), `Voxels` (face-culled cubes), `Text3D` (3D annotations). Series count: 61 → 67.
- **4 028 tests green** across 11 test projects.

### ✅ v1.4.0 — "Streaming & Realtime" — shipped 2026-04-17

First-class live data support. Dashboards and telemetry feeds can append data points without rebuilding the figure.

- **4 streaming series types** — `StreamingLineSeries`, `StreamingScatterSeries`, `StreamingSignalSeries`, `StreamingCandlestickSeries`, backed by `DoubleRingBuffer` with thread-safe snapshot pattern. Series count: 70 → 74.
- **`StreamingFigure`** — wraps `Figure` with render throttling (configurable 16ms–1000ms), data version tracking, and auto-scaling axes via `AxisScaleMode` (`Fixed`, `AutoScale`, `SlidingWindow`, `StickyRight`).
- **11 streaming indicators** — SMA, EMA, RSI, Bollinger, MACD, OBV, ATR, Stochastic, WilliamsR, CCI, VWAP. All O(1) per append, auto-attach to `StreamingCandlestickSeries` via `BarAppended` event.
- **5 platform streaming controls** — `MplStreamingChartControl` (Avalonia), `MplStreamingChartElement` (Uno), `MplStreamingChartView` (MAUI), `MplStreamingChart` (Blazor), `StreamingChartSession` (ASP.NET Core).
- **SVG diff engine** — compares previous/current SVG, produces minimal patch (~10x smaller).
- **Rx `IObservable<T>` adapter** — `SubscribeTo()` extension methods for reactive pipelines.
- **Builder API** — `StreamingPlot()`, `StreamingScatter()`, `StreamingSignal()`, `StreamingCandlestick()`, `BuildStreaming()`.
- **4 183 tests green** across 11 test projects.

### ✅ v1.4.1 — "Interactive Polish" — shipped 2026-04-17

Closes the interactivity gap with matplotlib. 9 interaction modifiers (was 6).

- **`Rotate3DModifier`** — right-drag on 3D axes rotates camera. Arrow keys ±5°. Home resets. `Rotate3DEvent` mutates azimuth/elevation.
- **`RectangleZoomModifier`** — Ctrl+drag zoom box. `RectangleZoomEvent : AxisRangeEvent`.
- **`CrosshairModifier`** — passive vertical + horizontal lines at mouse position.
- **`SpanSelectModifier`** — Alt+drag selects X-range. `SpanSelectEvent : FigureNotificationEvent`.
- **`ViewHistoryManager`** — back/forward through zoom/pan snapshots (50-entry stack per axes).
- **`DataCursorEvent`** + **`PinnedAnnotation`** — click-to-pin data point callout.
- **`InteractionToolbar`** — platform-agnostic toolbar state: Pan/Zoom/Rotate3D/Home/DataCursor buttons.
- **`TickConfig.Mirror`** — ticks on both sides (Y left+right or X top+bottom). `.WithYTicksMirrored()`.
- **`WithTightMargins()`** — data touches axis spines (margin = 0).
- **4 234 tests green** across 11 test projects.

### ✅ v1.5.0 — "3-D Enhancements" — shipped 2026-04-17

- **`Pane3DConfig`** — configurable floor/left-wall/right-wall colors + alpha + visibility. Builder: `.WithPane3D()`. Theme: `Pane3DColor`.
- **3D colorbar** — `ThreeDAxesRenderer` now calls `RenderColorBar()`. Colormapped 3D series display gradient legend strip.
- **JS depth re-sort** — `resortDepth()` + `avgViewZ()` in `Svg3DRotationScript`. Correct painter's algorithm occlusion at all rotation angles.
- **4 246 tests green** across 11 test projects.

### ✅ v1.6.0 — "Polish + Geographic Projections" — shipped 2026-04-17

- **`MatPlotLibNet.Geo`** — 12th NuGet package: 5 map projections (PlateCarree, Mercator, Robinson, Orthographic, LambertConformal), GeoJSON parser, Natural Earth 110m data, `GeoPolygonSeries`, cartopy-like extension API.
- **Multi-page PDF** — `PdfTransform.TransformMultiPage()` renders multiple figures as pages.
- **FuncAnimation** — declarative animation wrapper around existing GIF encoder.
- **Symlog axis** — `SymlogTransform` + `SymlogLocator` + `.WithSymlogYScale()` builder.
- **Data-aware crosshair** — `CrosshairState.SnappedPoint` snaps to nearest data point.
- **4 246 tests green** across 13 NuGet packages.

### ✅ v1.7.2 — "Interaction subsystem hardened (13-phase TDD plan + matplotlib-parity follow-on) + Coverage Uplift + Phase-9 Dedup + CI Hardening" — shipped 2026-04-18

Continuation of the v1.7.1 stabilisation track. **Now the stable release.**

**Matplotlib-parity follow-on (Phases A–C + F, post-13-phase) — summary:**

Phase F added three-tier subgroup structure (`mpl-3d-back` / `mpl-3d-data` / `mpl-3d-front`) inside the 3D scene group. JS depth-resort is now scoped to `mpl-3d-data` only — back panes and axis infrastructure can never paint over back-corner surface quads regardless of camera angle. Mirrors matplotlib's fixed tier draw order (axes3d.py:458-470). New `ThreeDPaneOcclusionTests.cs` stacked Theory over 5 camera angles asserts the DOM invariant.


The 13-phase work fixed the wiring; this follow-on fixes the two end-to-end behaviours that still weren't right: (1) 3D drag was captured by the 2D pan handler instead of rotating the camera; (2) the JS reproject used a simplified projection that disagreed with server-side `Projection3D`, causing a visible cube jump on first drag. Root-cause fixes (no bandaids), full matplotlib pipeline ported to JS, drag math + 2D wheel-zoom rate now match matplotlib's formulas exactly.

- **3D drag now ROTATES the camera, not pans the chart.** Root cause was a 2D/3D event collision: the SVG-root `setPointerCapture` overrode the scene's, stealing the drag for 2D pan. Fixed via `e.stopPropagation()` on the 3D handler + the 2D handler bailing when an `.mpl-3d-scene` is present (matches matplotlib's `NavigationToolbar2` disabling Pan/Zoom on 3D axes).
- **Full matplotlib `Projection3D` ported to JS** — first-drag visual continuity (no cube jump). Server and client agree to within 1 px at every camera angle (verified against the playground's actual 20×20 sinc surface on `[-3, 3]²`, not just synthetic [0, 1]³ cubes).
- **Drag math = matplotlib `_on_move`** — `dazim = -(dx/w)·180`, `delev = -(dy/h)·180`. Full-axes drag = 180° (was: fixed `0.5°/pixel` + inverted azimuth sign). ±90° elev clamp removed.
- **2D wheel-zoom rate = `0.85^step`** (matplotlib `NavigationToolbar2.scroll_handler`).
- **`x` / `y` modifier keys** lock pan to one axis (matplotlib `_base.py:format_deltas`).

**Browser-interaction headline fixes:**
- 2D scroll-wheel actually zooms (was passive-listener silently scrolling page).
- 3D rotation moves the entire scene — axes, grid, panes, ticks, labels — not just data polygons.
- 3D scroll-wheel zoom + Home-key full reset.
- Pointer Events + pinch-to-zoom across every script (touch parity).
- Per-chart isolation across 8 scripts (no more multi-chart cross-talk).
- Themable opacity / transition tokens via `WithInteractionTheme`.
- URL-hash state persistence (opt-in) — refresh keeps zoom/pan.
- 3D lighting recomputation hooks under rotation.
- Original-opacity preservation across hover cycles.
- Treemap "Press Esc to zoom out" hint; tooltip focus position fix.
- New Jint-backed behavioural test harness — replaces static-emission tests with real event simulation.

- **`FigureBuilder.WithBrowserInteraction()` now also enables 3D rotation, treemap drilldown, and sankey hover** — was documented as "ALL browser-side interactions" but only enabled the 2D-flavoured set (ZoomPan / RichTooltips / LegendToggle / Highlight / Selection). The playground 3D Surface example with Browser Interaction toggled on now responds to drag-to-rotate.
- **`Theme Comparison` cookbook image now actually shows six different themes** (was six identical Default-theme renders). Themes are figure-scoped (matplotlib parity) so the new image renders six small figures and composites them into a 2×3 grid via SkiaSharp (PNG) and nested `<svg><g transform>` (SVG).
- **6-batch post-tag uplift wave (Phases A-F)** — NEAR-bucket polish, direct-invocation tests for 22 SeriesRenderers (17 graduated to 100/100), 16 series added to the central `AllSeriesTests` Theory pool with 5 new cross-cutting Theory methods, 5 streaming indicators graduated, 8 ColorMap normalizer + 3 TickFormatter + 3 Geo edge-case test files, 11 misc long-tail classes graduated. **+1 192 tests** (4 276 → 5 569).
- **Phase-9 deduplication** — 78 per-series default-property tests (`DefaultColor_IsNull`, `Accept_DispatchesToVisitor`, `Implements_<Interface>`, etc.) folded into the central `AllSeriesTests` Theory pattern. Net delta: 5 569 → **5 468 tests**, zero coverage regression. Adding a new series only requires one line in `AllSeriesInstances` plus its corresponding `Visit` overload — that single addition runs ~12 conformance tests automatically.
- **CI hardening** — `Tst/MatPlotLibNet.Skia/MatPlotLibNet.Skia.Tests.csproj` adds `SkiaSharp.NativeAssets.{Linux.NoDependencies, Win32, macOS}`. SkiaSharp 3.x split native libs into per-OS packages; the v1.7.1 hotfix installed `libfontconfig1`/`libfreetype6` (font deps) but not the binary itself. CI was passing intermittently from cached transitive pulls.
- **Coverage gate** — sub-90/90 class count went 241 → **154**; default-mode regression check stays green; 14 documented exemptions added for sample / interface / JS-template code. Baseline regenerated.
- **Two real bugs surfaced for follow-up** (tracked in CHANGELOG): `BaselineHelper.ComputeWiggle/ComputeWeightedWiggle` throw on empty input; `SymLogNormalizer.Normalize(NaN)` throws.
- **All 13 csproj `<Version>` bumped 1.7.1 → 1.7.2.**

**Phase L follow-on (post-F.2–K work, closes 7 user-reported defects + 1 long-standing tight-margins bug):**

- **L.1 / L.2 — Responsive SVG by default.** SVG root now emits `style="max-width:100%;height:auto"` so charts scale fluidly with their container while `viewBox` preserves aspect. Pixel `width` / `height` attributes stay on the element so `naturalWidth` (client-side PNG export) keeps working. Opt out with `FigureBuilder.WithResponsiveSvg(false)` for byte-identical pre-v1.7.2 SVG. 7 new tests in `ResponsiveSvgTests.cs`.
- **L.5 — Playground Width / Height sliders removed.** Now redundant with responsive default — the chart fills its pane automatically. Intrinsic aspect changed to 800 × 450 (16:9 widescreen) for viewBox + `.WithSize(...)` code snippet.
- **L.6 — Scatter Plot marker controls now work.** Pre-fix `BuildScatter` resolved `opts.ResolvedMarker` but never assigned it to the series, and the Line-style / Line-width controls were shown even though scatter has no line. Split `SupportsLineControls` → `SupportsLineControls` (excludes Scatter) + `SupportsMarkerControls` (Line / Scatter / Multi-Series). 4 new tests.
- **L.7 — Playground `<iframe srcdoc>` HTML wrap.** Bare SVG in `srcdoc` landed in SVG-in-HTML parse context where inline `<script>` elements don't execute reliably, breaking all pan/zoom/tooltip/rotate/selection interactions. New `SvgIframeWrapper.WrapForIframe` wraps the SVG in a self-contained HTML document. 5 new tests in `SvgIframeWrapperTests.cs`.
- **L.8 — Tick-label rotation.** New `TickConfig.LabelRotation` + `AxesBuilder.WithXTickLabelRotation(double)` / `WithYTickLabelRotation(double)`. When no manual rotation is set AND adjacent X-tick labels would overlap (measured via `Ctx.MeasureText`), the renderer auto-rotates to 30° (matplotlib `Figure.autofmt_xdate` parity). Fixes the Candlestick playground's garbled X-axis. 9 new tests in `TickLabelRotationTests.cs`.
- **L.9 — Contour colormap routing + registry strict-mode.** `AxesBuilder.WithColorMap(string)` now **throws** `ArgumentException` listing registered names when passed an unknown name (was silent no-op → renderer fell back to Viridis, masking typos). Playground `BuildContour` sets `s.ColorMap` directly inside the series lambda. 13 new tests verifying all nine playground colormaps produce distinct contour SVG + strict-mode throws.
- **L.11 — `WithTightMargins()` now actually makes data touch the spines.** Pre-fix `Range1D.ExpandedToNiceBoundsIfAuto` still widened the axis to the next "nice" tick boundary even when `Margin == 0`, contradicting the playground checkbox label "Tight margins (data touches spines)". Added `axis.Margin == 0` to the guard clause. 3 new tests.

- **5 693 tests green** across 9 test projects covering 13 NuGet packages (was 5 594 pre-Phase L, 5 543 at tag, 4 275 at v1.7.1, 3 967 in v1.7.0).

**Phase M follow-on (post-Phase-L user-reported regressions, 2 defects + 1 deeper bug):**

- **M.1 — Playground "Open in new tab" HTML wrap.** Pre-fix: the toolbar button's JS created a blob with `type: 'image/svg+xml'`, opening the chart as a standalone SVG document — `style="max-width:100%;height:auto"` (Phase L.2) didn't force viewport-fill in that context, AND embedded pan/zoom/tooltip scripts didn't execute reliably. `OpenInNewTab` now reuses `SvgIframeWrapper.WrapForIframe` (same wrapper as the L.7 iframe preview); JS blob MIME flipped to `text/html`. Both interactions and viewport-fill now work. 2 new regression tests.
- **M.2 — Shared `MarkerRenderer` fixes 11 silently-broken marker shapes.** `MarkerStyle` has 13 members (Circle / Square / Triangle / TriangleDown / TriangleLeft / TriangleRight / Diamond / Cross / Plus / Star / Pentagon / Hexagon / None) but pre-fix `LineSeriesRenderer` drew every marker as a circle (single unconditional `DrawCircle`) and `ScatterSeriesRenderer` honoured only Square vs a catch-all circle. **10 shapes on scatter and 11 on line charts silently collapsed to circles.** Phase L.6's scatter wiring fix was correct but insufficient — the renderers never had the shape code. New `Src/MatPlotLibNet/Rendering/MarkerRenderer.cs`: internal static helper with 13-way dispatch over `DrawCircle` / `DrawRectangle` / `DrawPolygon` / `DrawLine`. Both renderers delegate via one call each (SRP + DRY — no shape duplication). 19 Theory cases pin the SVG primitive per shape.

- **5 714 tests green** across 9 test projects covering 13 NuGet packages (was 5 693 pre-Phase M).

**Phase N follow-on (root-cause response to the Phase L/M bug-hunting marathon):**

- **N.1 — Magic-string elimination (playground).** User repeatedly said "never use magic strings in C#, use enums / typed names" and the Phase L/M bug-hunting loop kept tripping over exactly that anti-pattern (string `MarkerStyle` + resolver switch; `Dictionary<string, Func>` keyed by free-form example names; `SupportsLineControls(string) => name is "Line Chart" or …`). Phase N.1 replaces all of it: new `PlaygroundExample` enum (16 values with `[Description]` for display names) backs the example dispatcher; `PlaygroundOptions` carries typed `Theme` / `LineStyle` / `MarkerStyle` / `IColorMap` properties (no more `ResolvedMarker` / `ResolvedLineStyle` / `ResolvedTheme` switches); Razor page binds typed enum fields and iterates `Enum.GetValues<T>()` so a typo in the playground is now a compiler error. 7 new tests in `PlaygroundExampleEnumTests.cs`.
- **N.2 — Enum contract test harness.** Phase M.2 discovered 11 of 13 `MarkerStyle` values silently collapsed to Circle; no existing test caught it because tests asserted "property was set" not "output honoured the value." New internal `EnumOutputContract.EveryValueRendersDistinctOutput<TEnum>(...)` helper applies "every enum value must produce byte-distinct SVG" as a Theory. Six high-risk enums covered: `TickDirection` (3), `HistType` (3), `BoxStyle` (5), `ConnectionStyle` (4), `ArrowStyle` (10), `AxisScale` (5). **First-run hit surfaced 3 more silent-collapse bugs** in `ArrowHeadBuilder` + `CartesianAxesRenderer`:
  - `ArrowStyle.CurveA` and `CurveB` render identical SVG (renderer doesn't distinguish source-end vs target-end curved arrowheads).
  - `ArrowStyle.BracketA` and `BracketB` render identical SVG (same pattern for bracket arrowheads).
  - `AxisScale.Logit` collapses to `AxisScale.Linear` (logit transform not implemented).

  Each is documented as a `[Fact(Skip = …)]` bug-fix canary test — un-skip when the underlying renderer is patched.

- **5 730 tests green** (3 known-bug skips documenting the silent-collapses above) across 9 test projects covering 13 NuGet packages (was 5 714 pre-Phase N).

**Phase O follow-on (enum binary-compatibility hardening — user flagged the risk the moment Phase N landed):**

- **Every public enum now has explicit ordinals.** User raised the real-world risk: reordering / inserting / deleting enum values shifts ordinals, silently breaking cross-assembly IL and any persisted integer form. "The fix isn't to go back to magic strings — it's to use enums with discipline." Phase O applies that discipline across all 45 public enums in `Src/MatPlotLibNet/` + `Samples/MatPlotLibNet.Playground/`: every member now carries an explicit `= N`. Source reordering can no longer shift binary ordinals.
- **`EnumOrdinalContractTests` — CI gate.** New internal `EnumOrdinalSnapshot.Pinned` dictionary pins every public enum's `(name → ordinal)` mapping. A Theory test asserts the live reflection state matches. A discovery Fact uses reflection over the public assemblies to ensure any new public enum must be registered in the snapshot (preventing a silent "unpinned enum" regression). 46 new tests total.
- **Append-only rule documented** in every enum's XML `<remarks>` — developers see the contract at the point of edit.
- **Defensive `JsonStringEnumConverter`** registered in `ChartSerializer`. Current DTOs already string-convert enums manually, so output is byte-identical; the converter catches any future DTO that wires an enum-typed property directly, so no integer ordinal can ever leak into persisted JSON.

- **5 776 tests green** (3 known-bug skips) across 9 test projects covering 13 NuGet packages (was 5 730 pre-Phase O).

### ✅ v1.7.1 — "Bug fixes + Coverage Gate + Playground Polish + 8-phase Coverage Uplift" — shipped 2026-04-18

- **9 silent-failure bugs fixed** — geo extensions silently dropped series, broken-axis didn't compress data, symlog didn't transform data, playground grid toggle was inverted, `SymlogTransform.Forward/Inverse` threw on NaN, `Robinson.Forward` threw on NaN, `AreaSeries`/`BarSeries`/`XYSeries.ComputeDataRange` threw on empty input.
- **`WithBrowserInteraction()` now actually exists** — was documented in v1.7.0 but never implemented.
- **Coverage gate** — ≥90% line + ≥90% branch enforced via CI per class with baseline regression protection. See [`COVERAGE.md`](https://github.com/xkqg/MatPlotLibNet/blob/main/docs/COVERAGE.md).
- **Playground SOLID refactor** — `PlaygroundOptions` + `PlaygroundExamples` registry. Save SVG / PNG / Code buttons, "Open in new tab", browser-interactive toggle, all 26 themes, 15 examples.
- **Cookbook enriched** — every page (25 of 25) gained full fluent API options sections + property tables. 13 new rendered images.
- **8-phase coverage uplift** — math primitives, all 13 geo projections, renderers, series models, animation/interaction, builders, indicators.
- **`MatPlotLibNet.Geo.Tests`** — dedicated test project (was empty dir).
- **4 275 tests green** across 13 NuGet packages (was 3 967).

### ✅ v1.7.0 — "MathText + Geo Parity + Themes + WPF + Browser" — shipped 2026-04-17

- **MathText operator limits** — `\int_a^b`, `\sum_{i=0}^n`, `\lim`, matrices (`\begin{pmatrix}`). `\iint`, `\iiint`, `\oint`.
- **13 map projections** (was 5) — Mollweide, Sinusoidal, AlbersEqualArea, AzimuthalEquidistant, Stereographic, TransverseMercator, NaturalEarth, EqualEarth.
- **Natural Earth 110m embedded** — coastlines (134 features), countries (177), lakes. Edge handling (dateline, NaN, clipping).
- **26 theme presets** (was 10) — Cyberpunk, Nord, Dracula, Monokai, Catppuccin, Gruvbox, OneDark, GitHub, +8 more.
- **MatPlotLibNet.Wpf** — 13th NuGet. Native WPF control with all 9 interaction modifiers.
- **Browser-interactive SVG** — `.WithBrowserInteraction()` embeds pan/zoom/tooltip/legend-toggle JS (the API itself was added in v1.7.1; v1.7.0 docs documented it as forthcoming).
- **25 cookbook pages** (was 15) — geographic, themes, interactive SVG, pie/donut, distribution, polar, error bars, broken axes, animation, symlog.
- **v1.7.0 benchmarks** — RingBuffer 40M/sec, MathText 473K/sec, 13 projections 6-83M/sec, SVG 1.12ms.
- **3D origin tick fix** — z=0 tick now visible on all bar charts.
- **4 276 tests green** across 13 NuGet packages.

---

### 🧭 Stabilisation phase — started with v1.7.1, continued in v1.7.2

After eleven feature releases (v1.0 → v1.7.2) MatPlotLibNet now covers the **practical 90% of matplotlib's surface**: 74 series types, 13 map projections with embedded Natural Earth data, 26 themes, MathText with operator limits and matrices, streaming with O(1) indicators, native UI controls for Blazor / Avalonia / Uno / WPF / MAUI, fidelity tests against a pinned matplotlib reference, and 13 NuGet packages.

**The focus shifts from "ship more features" to:**

- 🐛 **Bug fixes only** — no new public API. Driven by community use and the `≥90/90` coverage gate.
- 🧪 **Test coverage uplift** — eight-phase plan in [`COVERAGE.md`](https://github.com/xkqg/MatPlotLibNet/blob/main/docs/COVERAGE.md). Current baseline 85.2% line / 68.4% branch, target 94% / 90%.
- 📚 **Documentation polish** — cookbook examples, API XML doc completeness.
- 🌱 **Listening** — what should v2 be? Open a [Discussion](https://github.com/xkqg/MatPlotLibNet/discussions) or [Issue](https://github.com/xkqg/MatPlotLibNet/issues) with what's missing for your use case.

The list under **v1.8.0+** below is no longer a commitment — it's a parking lot of ideas that may or may not happen depending on community input. The next major direction will be guided by what real users need, not by a feature checklist.

---

### v1.8.0+ — "Remaining Polish" 📅

- Colormap designer + `LinearSegmentedColormap` equivalent
- Financial indicator registry with fluent API
- Contour line labels (marching squares)
- `imshow` post-processing filters
- Unit-aware axis
- Thumbnail / gallery preview rendering
- `.mplnet` binary save for figure reproducibility

---

### v1.2.2 ✅ complete — 2026-04-15

**v1.2.2 — Brush-select + hover round-trip (deferred v1.2.0 items).** v1.2.0 shipped four mutation events (Zoom, Pan, Reset, LegendToggle). v1.2.2 introduces the first two **notification events** — `BrushSelectEvent` and `HoverEvent` — that observe without mutating. New tier-2 abstract record `FigureNotificationEvent` sits alongside `AxisRangeEvent`; `sealed override ApplyTo` makes notification events structurally unable to mutate the figure. Brush-select routes to a fire-and-forget handler; hover routes to a request-response handler whose HTML output is delivered to the **originating client only** via the first `Clients.Caller` mechanism in the library. Test counts: core `3 460 → 3 483`, AspNetCore `26 → 36`, total **3 519 green**. Every non-MAUI library at 0 warnings / 0 errors. Full details in [[Bidirectional SignalR]].

---

### v1.2.1 ✅ complete — 2026-04-15

**v1.2.1 — Font-factory subsystem fix + CI warning sweep.** A small follow-up to v1.2.0 that closes the real root cause of the outside-legend clipping bug (eight duplicate themed-font factories across four files that had silently drifted) and wipes every warning off every non-MAUI project. Consolidates into one `ThemedFontProvider` — single source of truth for every themed font in the render pipeline. Covered by a seven-test drift regression battery. All 34 sample images regenerate byte-identically except `legend_outside` (the fix itself). Every non-MAUI library at **0 warnings / 0 errors**. 3 641 tests passing across 7 test projects.

- **Outside legend clipping** (was present in v1.1.4 and shipped unnoticed into v1.2.0 despite the v1.1.4 changelog claim that the new `LegendMeasurer` made margin reservation pixel-accurate). Two different `TickFont` factories had silently drifted: `AxesRenderer.TickFont()` built a 12 pt font while `ConstrainedLayoutEngine.TickFont(theme)` built a 10 pt font and passed it to `LegendMeasurer.MeasureBox`. The measurer underreported by 20.88 px on the 4-entry `legend_outside` sample, which was enough to chop the `exp(-x/5)·cos(x)` label off the right edge of the figure. Fix: `LegendMeasurer.MeasureBox` no longer accepts an externally-supplied tick font — it derives the legend font internally from the `Theme` using the exact same formula `AxesRenderer.TickFont()` uses, so callers cannot pass the wrong size. Covered by two new regression tests — `LegendMeasurerDriftTests` (asserts measurer byte-matches drawn rect) and `OutsideLegendClippingTests` (asserts the legend rect fits inside the figure for both `OutsideRight` and `OutsideLeft`).
- **Ten pre-existing CI warnings cleaned up** — three cross-project `cref`s in `Models` / `Styling` that couldn't resolve to `Rendering/SeriesRenderers/*`, two possible-null `Context.Area.PlotBounds` dereferences in `BarSeriesRenderer` / `SankeySeriesRenderer`, one unused `minorWidth` local in `ThreeDAxesRenderer`, four badly-formed XML comments at `ThreeDAxesRenderer.cs:405` (raw `<`/`>` in `-90° < azim < 0°`), plus `NestedPie` / `X` / `Y` / `Z` crefs, two missing `<param name="depthQueue">` tags, three Skia xmldoc issues (`SKFont.MeasureText(string)`, misplaced `<paramref name="text"/>`, CA2255 on `[ModuleInitializer]`), and `NU5128` on `MatPlotLibNet.Notebooks`'s package-with-no-lib/ layout. All eight non-MAUI libraries now build **0 warnings / 0 errors**.
- **Tests** — 3 454 core (+9 net: 3 new regression tests + 6 from the CI-warning fix sweep), 26 `MatPlotLibNet.AspNetCore`, all green.

---

### v1.2.0 ✅ complete — 2026-04-15

**v1.2.0 — Bidirectional SignalR interactive charts.** The one-way server→browser push pipeline from v1.1.x gains a return channel. Browser wheel-zoom, drag-pan, <kbd>Home</kbd>-reset, and legend-toggle events now flow through `ChartHub` to a new `FigureRegistry`, which mutates the authoritative `Figure` on a per-chart background reader task (one `System.Threading.Channels.Channel<T>` per chart, single reader — structurally serial mutation, no locks) and re-publishes the updated SVG through the existing `IChartPublisher.PublishSvgAsync` fan-out. A burst of 50 wheel events in one frame coalesces to one re-render. Deliberately a single-pillar release — brush-select, hover round-trip, multi-viewer sync, and cross-platform UI coverage are all deferred so the interaction vocabulary can be defined once and reused by everything that follows.

**Highlights**

- **`MatPlotLibNet.Interaction` namespace** — three-tier stacked-record event hierarchy (`FigureInteractionEvent` → `AxisRangeEvent` → `ZoomEvent` / `ResetEvent`, plus `PanEvent` and `LegendToggleEvent`). Self-applying: `evt.ApplyTo(figure)` mutates in place. Adding a new event type is a new subclass, no switch, no visitor, SOLID-OCP clean.
- **`FigureRegistry` + `ChartSession` channel-based pub/sub** — `Register(chartId, figure)` installs a per-chart background reader task that drains events in order and coalesces bursts into a single re-render. `Publish(chartId, evt)` is the only external mutation path; the raw figure is not reachable through the public API.
- **`ChartHub` gains four client→server methods** — `OnZoom(ZoomEvent)`, `OnPan(PanEvent)`, `OnReset(ResetEvent)`, `OnLegendToggle(LegendToggleEvent)`. Each is a one-line `_registry.Publish(evt.ChartId, evt)`; the hub method is `void` (not `async Task`) because the channel write is synchronous and rendering happens off the hub call stack.
- **`FigureBuilder.WithServerInteraction`** — fluent opt-in: `.WithServerInteraction("live-1", i => i.All())`. Sets `Figure.ChartId` and `Figure.ServerInteraction = true`, makes `SvgTransform` emit the new `SvgSignalRInteractionScript` instead of the client-side `SvgInteractivityScript` + `SvgLegendToggleScript` (the two scripts are mutually exclusive — no double-handling).
- **Two new samples** — `Samples/MatPlotLibNet.Samples.AspNetCore` (bare HTML + `@microsoft/signalr` from CDN, ~150 LOC user code) and `Samples/MatPlotLibNet.Samples.Blazor/Components/Pages/Interactive.razor` (route `/interactive`).
- **Tests** — 3 445 core unit tests (+22 vs v1.1.4), 26 `MatPlotLibNet.AspNetCore` tests (+11), 4 of which are real-SignalR end-to-end round-trip tests using `TestServer` + `HubConnectionBuilder` with zero mocks.

Full architecture, event hierarchy, fluent builder reference, and browser-side dispatcher script docs in [[Bidirectional SignalR]].

---

### v1.1.4 ✅ complete — 2026-04-15

**v1.1.4 is a wrap-up quality release** — no new shipping minor version to chase; instead a deliberate pass of polish, consolidation, and bug-fixing across the whole rendering / layout / fluent-API surface. The library only ships what it actually does well, every documented feature has at least one sample and one dedicated test, and the fidelity + unit-test matrices are both at **100 % green**: **3 353 unit tests + 146 fidelity tests** (up from 3 328/3 329 + 144/146 at session start — every failure resolved, no tolerances relaxed).

#### Interactivity + Sankey overhaul ✅ done

- **Sankey renderer rewritten around an 8-step pipeline**: explicit column assignment (honours `SankeyNode.Column` override, falls back to BFS distance-from-source), `SankeyNodeAlignment` post-processing (`Justify` / `Left` / `Right` / `Center` — matches D3 `sankey*`), value-weighted greedy packing, iterative vertical relaxation (`SankeySeries.Iterations`, default 6 passes that shift each node toward the value-weighted centroid of its upstream + downstream neighbours), link rendering with `SankeyLinkColorMode.Source` / `Target` / `Gradient`, and a final label-drawing pass routed through `LabelLayoutEngine` for outer-label collision avoidance.
- **SVG `<linearGradient>` infrastructure** — new `SvgRenderContext.DefineLinearGradient` + `DrawPathWithGradientFill` helpers. `Gradient` is the new default `LinkColorMode`: each link gets its own `<defs><linearGradient gradientUnits="userSpaceOnUse">` block anchored to the link's bounding box. Non-SVG backends (Skia PNG) fall back to solid source colour.
- **`SankeyNode.SubLabel` / `SubLabelColor`** — optional secondary label drawn one line below the primary label at 80 % font size. Enables financial / KPI Sankeys where each node carries a metric ("$13.9B", "+2 % Y/Y"), optionally coloured green for positive deltas and red for negative deltas.
- **`SankeyNode.Column` explicit column override** — alluvial / time-step Sankeys where the same label reappears in multiple columns (`Home → Product → Home → Cart`). When null (default), BFS assigns columns from link topology; when set, the override pins the node to its declared column.
- **`SankeySeries.InsideLabels`** — when set and `NodeWidth` is wide enough to host the measured label, labels are drawn centred inside the node rectangle in white instead of outside the rect.
- **Vertical orientation** — `SankeyOrientation.Vertical` lays out the flow top-to-bottom instead of left-to-right. The layout pipeline was refactored around abstract "primary" / "cross" axis helpers (`CrossCentre`, `CrossStart`, `CrossSize`, `WithCrossStart`) so a single control-flow serves both orientations without duplicating the algorithm.
- **Hover emphasis script** — new `Figure.EnableSankeyHover` flag + `FigureBuilder.WithSankeyHover()` embed `SvgSankeyHoverScript` in the SVG output. Every Sankey node rect carries `data-sankey-node-id`, every link path carries `data-sankey-link-source` / `data-sankey-link-target`; the script BFSes upstream + downstream from the hovered node and dims every unreachable link to 0.08 opacity (mirrors ECharts `focus: adjacency`). Keyboard-accessible via `tabindex="0"` + focus/blur.
- **Six new samples**: `images/sankey_process_distribution.svg` (5-column process-industry cascade with tonnage sub-labels and gradient links), `images/sankey_income_statement.svg` (J&J Q1 FY25 income statement with semantic green/red colouring and Y/Y change sub-labels), `images/sankey_customer_journey.svg` (4-timestep alluvial with explicit column pinning), `images/sankey_un_expenses.svg` (2-column baseline), `images/sankey_severity_cascade.svg` (dense 4-column patient-state cascade), `images/sankey_vertical.svg` (vertical conversion funnel).

#### Layout + label quality ✅ done

- **`LabelLayoutEngine`** — new iterative pair-wise repulsion engine for resolving overlap between data labels on dense pies, sunbursts, Sankeys, and bar charts. Uses the minimum-translation vector (MTV) between overlapping rectangles, with priority weighting and plot-bounds clamping. When a label moves more than 6 px from its anchor, records a leader-line anchor for the caller to draw a connector. Integrated into `PieSeriesRenderer`, `SunburstSeriesRenderer`, `SankeySeriesRenderer`, and `BarSeriesRenderer`. `TreemapSeriesRenderer` uses a per-cell measured-fit check via `ChartServices.FontMetrics` (each label is constrained to its own rect).
- **`AxesBuilder.NestedPie(TreeNode, configure?)`** — discoverability wrapper around `Sunburst(...)` with `InnerRadius = 0`. A two-level `TreeNode` renders as an inner pie + outer breakdown ring. New sample `images/nested_pie.svg`.
- **Treemap drilldown** — `Figure.EnableTreemapDrilldown` flag + `FigureBuilder.WithTreemapDrilldown()` embed `SvgTreemapDrilldownScript` in the SVG output. Click a rect to zoom into its subtree (viewBox-based transition), Escape unwinds. `TreemapSeriesRenderer` emits `data-treemap-node` (path-based ID: `0`, `0.0`, `0.0.1`, …), `data-treemap-depth`, and `data-treemap-parent` on every rect, plus an invisible hit rect for interior nodes. Keyboard-navigable via `tabindex="0"` and ARIA roles. New sample `images/treemap_drilldown.svg`.
- **Outside legend positions** — four new `LegendPosition.Outside*` values place the legend box *outside* the plot area. New shared `LegendMeasurer` computes byte-identical box dimensions for `ConstrainedLayoutEngine` (pre-layout margin reservation) and `AxesRenderer.RenderLegend` (draw-time positioning). The hard `[10, 140]` right-margin clamp is dynamic: it raises to at least `legendBoxWidth + 40` for any `OutsideRight` legend. `AxesBuilder.HideAllAxes()` helper turns the plot area into a bare canvas for Sankey / treemap / sunburst where cartesian decoration is meaningless. New sample `images/legend_outside.svg`.
- **Nice-number view-limit expansion** — `AutoLocator.ExpandToNiceBounds` (existing helper that was dead code) is now wired into `CartesianAxesRenderer.ComputeDataRanges`. When an axis has no user-set min/max, no custom `TickLocator`, and no series registered sticky edges, the computed range is rounded *outward* to the nearest nice tick boundary (matches matplotlib's `MaxNLocator.view_limits`). Eventplot axis range `[-0.5, 3.5]` → `[-1, 4]` with clean integer ticks.

#### Bug fixes ✅ done

- **`Projection3D` `distance:` argument was silently ignored** — the constructor stored `_distance` and exposed it via a getter but the matrix-construction step hard-coded `dist = 10`. Fixed by threading `_distance ?? DefaultDist` into the view + perspective matrices. `CameraPropertiesTests.Projection3D_Perspective_ParallaxEffect` was the only signal and is now green. Production impact zero (no caller passed an explicit distance).
- **`Stem3DSeries` was missing matplotlib's baseline polyline** — `ax.stem(x, y, z)` in matplotlib draws a `StemContainer.baseline` Line3D through every stem base; our renderer only drew the stems + markers. Fixed by collecting every projected base point and emitting `Ctx.DrawLines` at the end of the stem pass. New optional `Stem3DSeries.BaseLineColor` lets callers override the colour.
- **`EventplotSeries` tick-line extent** — `LineLength` default bumped 0.8 → 1.0 (matches matplotlib's `linelengths` default), and `ComputeDataRange` now reports the enlarged Y-bbox `[-linelength/2, N-1+linelength/2]` instead of the bare row-index range. Combined with the new nice-bounds expansion, the 4-row eventplot reference now renders at the matplotlib `[-1, 4]` axis range.
- **Geo/Map subsystem removed** — `MapSeries`, `ChoroplethSeries`, `Src/MatPlotLibNet/Geo/` (GeoJSON reader/writer + projection classes), 7 test files, and the two `geo_*` samples were deleted entirely (~1 200 LOC). The earlier implementation only rendered coloured rectangles; shipping it under the "Geo / Map Projections" banner misrepresented capability. Real geographic support (Natural Earth coastlines, Albers / Lambert / Goode homolosine, per-feature hit testing) is deferred to a later milestone and will be designed from scratch.

#### Test matrix ✅ done

- **3 353 unit tests** (up from 3 328; +9 `LabelLayoutEngineTests`, +16 `SankeySeriesRenderTests` covering gradient emission, source/target/gradient modes, sub-labels, explicit column override, relaxation iterations, hover wiring, and vertical orientation, +8 `OutsideLegendLayoutTests`) — zero failures.
- **146/146 fidelity tests** — up from 144/146 at session start. The two latent failures (`classic/stem3d` and `classic/eventplot`) were real bugs, not tolerance drift: stem3d needed the baseline polyline, eventplot needed the nice-bounds round and the tick-line extent fix. No tolerances were relaxed to make them pass.

---

#### Earlier v1.1.4 work (pre-wrap-up) ✅ done

Three matplotlib v2 fidelity issues spotted by SVG side-by-side diffing against matplotlib 3.10 references.

#### Issue 1 — Bar gap ✅ done
- `BarSeries` / `CountSeries` / `OhlcBarSeries` now register `StickyXMin` / `StickyXMax` on their `DataRangeContribution`, mirroring matplotlib's `BarContainer.sticky_edges.x`. The existing sticky-edge clamp loop in `CartesianAxesRenderer.ComputeDataRanges` already consumed these fields — they just weren't being populated. Result: no more ~28 px gap between the X spines and the first/last bar on MatplotlibV2-themed bar charts.

#### Issue 2 — 3-D axis ticks ✅ done
- **New `Axis3D : Axis`** — sealed subclass that inherits every `Axis` property (label, Min/Max, `MajorTicks` / `MinorTicks`, `TickFormatter`, `TickLocator`) and is ready to carry 3-D-specific extensions. `Axis` itself is no longer sealed.
- **`Axes.ZAxis`** — new `Axis3D` property alongside `XAxis` / `YAxis`.
- **`AxesBuilder.SetZLabel(string)` / `SetZLim(double, double)`** — fluent Z-axis configuration.
- **`ThreeDAxesRenderer.Render3DAxisTicks`** — projects major + minor ticks along the three visible bounding-box edges (X on bottom-front, Y on bottom-right, Z on left-vertical). Every edge routes through a single DRY `RenderAxisEdgeTicks(axis, lo, hi, projectTick, edgeA, edgeB)` helper that honours every `TickConfig` field (`Visible`, `Length`, `Width`, `Color`, `LabelSize`, `LabelColor`, `Pad`) and the axis's `ITickFormatter` / `ITickLocator` — same nice-number algorithm as 2-D charts via the inherited `AxesRenderer.ComputeTickValues`. Previously 3-D charts drew the bounding box with zero tick marks.

#### Issue 3 — Ghost 2-D grid under 3-D charts ✅ done
- `FigureBuilder.WithCamera()` / `WithLighting()` call `EnsureDefaultAxes()` as a convenience side effect, which creates an empty 2-D `Axes` on the builder. When the user also called `.AddSubPlot(..., ax => ax.Surface(...))`, the empty default axes was *also* added to the figure at build time and rendered first — a full Cartesian grid with `[0, 1]` ticks and four spines appeared underneath the 3-D bounding box. Fix: only attach `_defaultAxes` to the figure when it carries at least one series **or** when no subplots were defined. A `_defaultAxes` created purely as a side effect of `WithCamera` / `WithLighting` is silently dropped.
- The three 3-D samples (`threed_surface_sinc`, `threed_scatter3d_paraboloid`, `threed_bar3d_interactive`) were updated to move `WithCamera` / `WithLighting` inside the `AddSubPlot` lambda so the camera settings actually reach the 3-D subplot rather than an unused sibling axes.

---

#### Deep-dive round — layout, SVG/PNG parity, new chart type ✅ done

A second pass on v1.1.4 tackled every remaining layout divergence between the SVG and PNG pipelines, introduced a new 3-D chart type from a user request, and removed several visible 3-D rendering regressions. Every symptom was traced back to a single root cause and fixed once at the right layer — no per-symptom patching.

- **`PlanarBar3DSeries` (new chart type)** — matplotlib's `ax.bar(xs, heights, zs=y, zdir='y')` equivalent ("2D bars in different planes" / skyscraper plot). Each bar is a flat translucent rectangle in the XZ plane at a fixed Y (no cuboid, no face shading). Full `Color + Colors[]` per-bar colour API matching the `ScatterSeries` / `PieSeries` convention — handles the three user-requested colour modes (per-Y / per-X / combined) through a single property with no callbacks. Wired via `AxesBuilder.PlanarBar3D(xs, ys, zs, configure)` + `Axes.PlanarBar3D`. Three new samples: `threed_planar_bars`, `threed_planar_bars_x0_highlight`, and the multi-series `threed_bar3d_grouped` (solid cuboid version, lifted from the same depth-queue work).

- **`DepthQueue3D` — cross-series 3-D depth composition** — new sink passed down to every 3-D series renderer via `SeriesRenderContext.DepthQueue`. Each renderer queues its drawable primitives as closures with a centroid depth; `ThreeDAxesRenderer.Render` flushes the queue once back-to-front after all series render. Lifts matplotlib's known limitation that repeated `ax.bar3d()` calls must be added in back-to-front insertion order — our output is now insertion-order-independent.

- **`LightingHelper.ShadeColor` — matplotlib face shading formula** — Bar3D used Lambertian `max(0, n·L)` multiplied by the base colour, which dimmed away-facing faces to near-black on light hues like tomato. Replaced with matplotlib's exact `_shade_colors` formula: `k = 0.65 + 0.35 · dot(n̂, l̂)`, mapping raw `[−1, 1]` to `[0.3, 1.0]`. Hue preserved, 0.3× floor prevents near-black. `Bar3DSeriesRenderer` now renders all six cuboid faces with their own shade values; `SurfaceSeriesRenderer` migrated to the same path.

- **`IFontMetrics` + `IGlyphPathProvider` — SVG/PNG byte-identical layout** — new pluggable services on `ChartServices`. Default implementations are pure-managed (`DefaultFontMetrics` uses per-character width table, glyph path provider defaults null). When `MatPlotLibNet.Skia` loads, its module initializer installs `SkiaFontMetrics` (bundled DejaVu Sans widths via `SKFont.MeasureText`) and `SkiaGlyphPathProvider` (real glyph outlines via `SKFont.GetGlyphPath` + `SKPath.ToSvgPathData`). Both `SvgRenderContext` and `SkiaRenderContext` delegate to these services, so layout and draw operations share the identical font source. **SVG text is now emitted as `<path>` elements with vector glyph outlines**, matching matplotlib's default `svg.fonttype='path'` behaviour — the SVG renders identically regardless of the viewer's installed fonts.

- **`ChartRenderer.PrepareSpacing` — shared layout resolution** — `SvgTransform.Render` was calling `Renderer.RenderAxes(...)` directly in a `Parallel.For` loop, bypassing `ChartRenderer.Render`'s `ConstrainedLayoutEngine.Compute(figure, ctx)` call that resolves `TightLayout` / `ConstrainedLayout` spacing. Result: any figure with those flags enabled had broken margins in the SVG output (axis labels overlapping data, colorbars clipped) while the PNG was correct. Fix: extracted `PrepareSpacing(Figure, IRenderContext)` as a pure function from `ChartRenderer` and had both render paths call it before `RenderBackground` / `ComputeSubPlotLayout`. Eliminated the `figure.Spacing = ...` mutation side effect — consecutive renders of the same figure are now independent.

- **`ChartRenderer.RenderAxes(figure, …)` — explicit figure parameter** — `RenderAxes` previously read `figSize` from a private `_figure` field set only in `ChartRenderer.Render`. `SvgTransform.Render` therefore got `figSize == null`, so the 3-D renderer's matplotlib-exact square-cube layout was bypassed for SVG output → different `cubeBounds` → different projection → different tick count than PNG. Fix: removed `_figure`, added `Figure figure` parameter to `RenderAxes`; also eliminates a latent race in the parallel subplot loop.

- **Sticky-edge clamp guard — overlays no longer clip underlying data** — `AreaSeries` (used by `FillBetween`, which Bollinger / Keltner / confidence bands plot through) and 14 other series registered `StickyXMin` / `StickyXMax` at their own data extent. The clamp loop in `CartesianAxesRenderer.ComputeDataRanges` unconditionally raised `xMin` to the sticky value whenever the aggregated range was below it, so a Bollinger band overlay on x=[19..49] clipped the underlying candlestick's legitimate x=[0..49] range. Fix: guard the clamp with `unpaddedXMin >= stickyXMin` (resp. `<= sticky Max`) — sticky edges now only constrain **margin padding**, not other series' **data**, matching matplotlib semantics. Same guard applied to `ThreeDAxesRenderer.Compute3DDataRanges`. Fixes `financial_dashboard.png`: all 50 candles visible again, Bollinger band fills only its own [19..49] portion. Also eliminated the latent "Z-range 1.020 vs 0.979 across consecutive renders" non-determinism.

- **`BuildUniformTickFormatter` — consistent decimal precision per axis** — fallback tick format used `G5`, which drops trailing zeros inconsistently: `0.5 / 1 / 1.5` instead of `0.5 / 1.0 / 1.5`. New `AxesRenderer.BuildUniformTickFormatter(double[] ticks)` helper computes the minimum decimal places needed from the tick step (e.g. step 0.5 → 1 decimal, step 2.5 → 1 decimal, step 1 → 0 decimals) and returns a closure that formats every tick with that exact precision. Matches matplotlib's `ScalarFormatter`. Applied across every render path: 2-D Cartesian X/Y, secondary X/Y, polar radial ticks, horizontal and vertical colorbar ticks, and 3-D axis edge ticks. User-supplied `axis.TickFormatter` still wins when set.

- **3-D cube edges trimmed 12 → 9 — no more front-silhouette diagonals** — `ThreeDAxesRenderer.Render` drew all 12 bounding-box edges, including the three "front" edges that don't bound any back pane (front-top, top-right, front-right-vertical). Those projected as visible diagonal lines cutting across the data area. Matplotlib omits them — we now do too. The remaining 9 edges are exactly those that bound the floor, back-left, and back-right panes.

- **Minor grid lines dropped from 3-D wall panes** — `Render3DGrid` was calling `DrawCubeFaceLines` twice (once for minor, once for major ticks), producing ~2× the expected gridline density on every wall ("tussen grid" clutter between major ticks). Matplotlib draws minor grid only when explicitly requested via `ax.grid(which='both')`; we now match. Minor tick MARKS on the axis edges are still drawn by `Render3DAxisTicks` — only the wall-pane minor grid lines are suppressed.

- **`phase_f_indicators` sample uses `TightLayout()`** — the 2×2 indicator grid relied on the theme-default vertical gap, which is tuned for single-row layouts. Top-row X-labels were colliding with bottom-row subplot titles. One-line fix: `.TightLayout()` on the figure builder so `ConstrainedLayoutEngine` measures the actual text extents and sizes the gap correctly.

All 27 sample figures regenerated with visually matching SVG + PNG output. No per-test migrations required — the layout changes flow through the existing fidelity harness automatically because text measurement and glyph rendering now go through the same Skia source in both backends.

---

### v1.1.3 ✅ complete — 2026-04-13

Dual-theme matplotlib fidelity sweep, three multi-subplot rendering fixes surfaced by the v1.1.2 `math_text` regression, **plus three latent rendering bugs caught by pixel-by-pixel inspection** of the bar chart sample. **3 378 unit tests + 146 fidelity tests green.**

#### Three multi-subplot rendering fixes ✅ done
- **Legend labels render mathtext** — `AxesRenderer.RenderLegend` now parses each label via `MathTextParser` and dispatches `DrawRichText`. Column widths measured against the parsed `RichText`. Fixes `$\alpha$ decay` rendering as raw LaTeX in legend entries.
- **Interior-subplot y-label gutter** — `ConstrainedLayoutEngine` widens `HorizontalGap` from non-leftmost subplots' `LeftNeeded`; renderer uses `MeasuredYTickMaxWidth` (captured during tick rendering) to compute the y-label x-offset dynamically instead of the hardcoded `PlotArea.X - 45`. Fixes interior y-labels rendering inside the previous subplot's plot area.
- **Dynamic suptitle height** — `ChartRenderer.RenderBackground` measures the actual title height (mathtext-aware via `MeasureRichText`) and `ConstrainedLayoutEngine` reserves `titleH + 8 + 12` px on `MarginTop`. Fixes suptitle/subplot-title collisions on figures with bold large suptitles.

#### Three latent rendering bugs ✅ done
- **Y-axis tick marks drawn at top of plot area** — `CartesianAxesRenderer` called `DrawTickMark(yAxisX, pt.Y, ...)` with arguments **swapped**. Function signature is `(tickPos, axisEdge, ...)`; for the y-axis path `tickPos` should be the Y coord of the tick and `axisEdge` should be the X of the spine. Result: every y-tick mark was a 4-pixel segment at `y = PlotArea.X` instead of at the correct row. Pre-existing since at least v0.8 — fidelity tests didn't catch it because the wrong pixels were too few to displace the perceptual-diff metrics. Fix: pass `(pt.Y, yAxisX, ...)`.
- **`SkiaRenderContext` ignored `rotation`** — only the SVG backend honoured rotated text. `DrawText`/`DrawRichText` calls with a `rotation` argument fell through to the `IRenderContext` default that **discards rotation**, drawing horizontally instead. Result: rotated y-axis labels rendered horizontal in PNG/PDF/GIF output, clipping off the figure left edge. Fix: add a rotation overload that wraps the draw in `_canvas.Save() / RotateDegrees(-rotation, x, y) / Restore()` (negative because matplotlib/SVG positive rotation is CCW while Skia's `RotateDegrees` is CW). Same fix for `DrawRichText`, including per-span super/subscript baseline offsets.
- **`ConstrainedLayoutEngine` reserved wrong width for rotated y-labels** — used `halfLabelWidth = MeasureText(label).Width / 2` plus a hardcoded `YLabelLeftPos = 45 px` offset, which is the correct math only if the label is *horizontal* (it isn't). With Skia now rotating the label correctly, the rotated text's horizontal footprint is the **label height**, not the text width. Fix: `leftNeeded = yMajor.Length + yMajor.Pad + maxYTickWidth + 12 + labelHeight + PadLeft` — same formula the renderer uses. Eliminates both the wasted left margin (when text width was over-reserved) and the clipping (when the renderer placed the label closer to the figure edge than the layout had reserved).

#### Dual-theme fidelity sweep ✅ done
- **`tools/mpl_reference/generate.py`** accepts `--style {classic,v2,both}` (default `both`); fixtures land in `Tst/MatPlotLibNet.Fidelity/Fixtures/Matplotlib/{classic,v2}/`. v2 fixtures generated via `plt.style.context('default')` (matplotlib v2+ tab10/DejaVu).
- **All 11 fidelity test files converted to `[Theory] [InlineData("classic")] [InlineData("v2")]`** — every test runs once per theme via `FidelityTest.ResolveTheme(themeId)` mapped to `Theme.MatplotlibClassic` / `Theme.MatplotlibV2`. **146 tests** = 73 fixtures × 2 themes (12 core + 45 Phase 5 + 15 Phase 6 indicators + 1 new composition).
- **`Tst/MatPlotLibNet.Fidelity/Charts/CompositionFidelityTests.cs`** — new permanent regression guard for the user-reported `math_text` failure case (two side-by-side subplots, suptitle, mathtext labels + mathtext legends).
- **`FidelityTest.AssertFidelity` v2 tolerance relaxation** — `RMS ×1.5`, `ΔE ×1.7`, `SSIM −0.10`. Justified by matplotlib v2's tab10 anti-aliased blends (`#257AB5`, `#3785BB`) dominating the reference top-5 colour list while our SkiaSharp backend's sub-pixel blending produces different intermediate colours.

#### IRenderContext addition ✅ done
`IRenderContext.MeasureRichText(RichText, Font)` — default interface method that sums per-span widths at their effective font sizes. Lets the legend renderer measure mathtext at the rendered width.

---

### v1.1.2 ✅ complete — 2026-04-12

Matplotlib fidelity audit — visible margin/tick/spine corrections, a perceptual-diff test harness, and **57 fidelity tests** (12 core + 45 Phase 5) anchoring every renderable series that has a matplotlib reference. **3 378 unit tests + 57 fidelity tests green.**

#### Visible bug fixes ✅ done
- `SpinesConfig.LineWidth` default `1.0 → 0.8` (matplotlib `axes.linewidth`).
- `Axis.TickLength` default `5.0 → 3.5` (matplotlib `xtick.major.size`).
- `CartesianAxesRenderer.DrawTickMark` extends outward ticks inward by half the spine width, closing a subpixel gap.
- `MatplotlibClassic` / `MatplotlibV2` now ship `DefaultSpacing = SubPlotSpacing.FromFractions(0.125, 0.10, 0.12, 0.11)`, matching matplotlib's `figure.subplot.*`. Fixes a ~40-px leftward drift of the plot origin. Non-breaking for users on the default theme.

#### Fidelity test harness ✅ done
New `Tst/MatPlotLibNet.Fidelity/` xunit v3 Exe project with `FidelityTest` base, `FidelityToleranceAttribute`, and a pure-C# `PerceptualDiff` (RMS + block-SSIM + ΔE*76 top-5 color match). Python reference generator at `tools/mpl_reference/generate.py`, pinned to `matplotlib==3.10.*`, `seaborn==0.13.*`, `squarify==0.4.*`; generates `800 × 600` PNGs at DPI 100 with fixed seed 42. Not run in CI — developers regenerate locally and commit the PNGs.

#### Theme plumbing ✅ done
`SeriesRenderContext.Theme` threaded through `SvgSeriesRenderer` and every `AxesRenderer.RenderSeries` overload. Adds `Theme.PatchEdgeColor`, `ViolinBodyColor`, `ViolinStatsColor` (nullable init properties) — `MatplotlibClassic` sets `#000000` / `#BFBF00` / `#FF0000` (empirically confirmed against matplotlib 3.10.8).

#### Renderer corrections ✅ done
- `HistogramSeries.Alpha` default `0.7 → 1.0` (matplotlib hist bars are opaque); `HistogramSeriesRenderer` reads `PatchEdgeColor` from theme.
- `ViolinSeries.Alpha` default `0.7 → 0.3` (matplotlib violin body alpha); `ViolinSeriesRenderer` body/stats colors from theme.
- `ScatterSeriesRenderer` marker radius = `sqrt(s / π) × (dpi / 72)` — matplotlib's pt² convention, ~33 % larger than the previous `sqrt(s) / 2`.
- `ScatterSeriesRenderer` dispatches `MarkerStyle.Square` via `DrawRectangle` (previously fell through to `DrawCircle`).

#### API parity ✅ done
`AxesBuilder.Signal(y, sampleRate, xStart)` / `SignalXY(x, y)` — filled a parity gap (these only existed on `FigureBuilder`; every other series had both entrypoints).

#### Phase 5 coverage — 57 fidelity tests across 9 families ✅ done
`CoreChartFidelityTests` (12) · `XyChartFidelityTests` (10) · `GridChartFidelityTests` (8) · `FieldChartFidelityTests` (4) · `PolarChartFidelityTests` (3) · `CategoricalChartFidelityTests` (4) · `DistributionChartFidelityTests` (6, seaborn refs) · `ThreeDChartFidelityTests` (5, mpl_toolkits.mplot3d refs) · `FinancialChartFidelityTests` (1) · `SpecialChartFidelityTests` (4: sankey, table, treemap, radar).

**Out of Phase 5 scope — no matplotlib equivalent:** `GaugeSeries`, `SunburstSeries`, `FunnelSeries`, `ProgressBarSeries`, `DonutSeries`, `ChoroplethSeries`. These remain supported via their existing unit tests and render correctly under `MatplotlibClassic`; they're excluded from *fidelity* testing because there is no matplotlib reference image to diff against.

---

### v1.1.1 ✅ complete — 2026-04-12

NumPy-style numerics, polar heatmap, broken axis, and inset constrained-layout fix.

#### NumPy numeric core ✅ done
`Mat` (2-D matrix, SIMD operators), `Linalg` (Solve/Inv/Det/Eigh/Svd), `NpStats` (Diff/Median/Histogram/Argsort/Unique/Cov/Corrcoef), `NpRandom` (Normal/Uniform/Lognormal/Integers), `Fft.Inverse`/`Frequencies`/`Shift`. Zero new dependencies — pure C# + existing TensorPrimitives.

#### `PolarHeatmapSeries` ✅ done
Wedge/sector cells on a polar grid (wind rose, circular heatmap). 12-segment arc polygon per cell; `IColormappable` / `INormalizable` / `IColorBarDataProvider`; fluent `Axes.PolarHeatmap` / `AxesBuilder.PolarHeatmap`; JSON round-trip via `"polarheatmap"` type discriminator.

#### Broken / discontinuous axis ✅ done
`AxisBreak` sealed record + `BreakStyle` enum (`Zigzag`, `Straight`, `None`). `Axes.AddXBreak` / `AddYBreak`; `AxesBuilder.WithXBreak` / `WithYBreak`. `AxisBreakMapper` compresses the `DataTransform` range and draws visual markers. Full serialization round-trip.

#### Inset axes constrained-layout fix ✅ done
`AxesRenderer.ComputeInnerBounds()` virtual override in `CartesianAxesRenderer` returns the post-margin inner data area. `ChartRenderer.RenderAxes` uses it to position insets inside the data area when `ConstrainedLayout` is active. Added `Axes.InsetAxes` alias and `FigureBuilder.AddInset` entry point.

---

### v1.1.0 ✅ complete — 2026-04-12

Feature release (Tier 2 subset): perceptual colormaps, user-defined gradients, spline smoothing, mosaic layouts, and SIMD/benchmark improvements.

#### 2-A — Perceptual colormaps ✅ done
Five new `LinearColorMap` instances from Seaborn's perceptually-uniform palette: `rocket`, `mako`, `crest`, `flare`, `icefire`. Each auto-registers its `_r` reversed variant (10 new names total). Registered alongside existing `viridis`, `plasma`, `inferno`, `magma`, `cividis`.

#### 2-B — `LinearColorMap.FromList` ✅ done
Factory for user-defined gradients from `(double Position, Color Color)` pairs. Validates at least 2 stops, auto-normalizes positions to [0,1], and auto-registers under the given name plus `name_r`.

#### 2-C — Spline smoothing (`LineSeries` / `AreaSeries`) ✅ done
`Smooth = true` + `SmoothResolution` (default 10) properties on both series types. Renderer applies **Fritsch-Carlson monotone-cubic interpolation** — no overshoot, monotonicity preserved. Properties round-trip via JSON.

#### 2-D — `Plt.Mosaic` string-pattern layout ✅ done
`Plt.Mosaic("AAB\nCCB", m => { m.Panel("A", ax => ...); })` — parses a mosaic string into a `GridSpec` layout. Repeated labels span multiple cells. `SubplotMosaicParser` validates rectangular regions; `MosaicFigureBuilder` exposes `Panel`, `Build`, `ToSvg`, and `Save`.

#### 2-E — Performance: benchmarks + VectorMath ✅ done
- `Surface3D_WithLighting`, `GeoMap_Equirectangular`, `Choropleth_Viridis` benchmarks added to `SvgRenderingBenchmarks`
- `VectorMath.SplitPositiveNegative`: replaced per-element branching with `TensorPrimitives.Max/Min` SIMD passes
- `VectorMath.CumulativeSum`: added `<remarks>` confirming no `TensorPrimitives` prefix-sum exists in .NET 10

---

### v1.0.3 ✅ complete — 2026-04-12

MIT relicense. No features, no behaviour changes — pure license and header swap.

---

### v1.0.1 ✅ complete — 2026-04-12

Four workstreams, all TDD-first (red → green → refactor), OO/SOLID/stacked-classes/DRY.
The test suite must stay green after every commit.

#### Phase 0 — Foundation ✅ done

Shared grouping infrastructure used by every phase below.

- `HueGroup` sealed record — `(Label, Color, double[] X, double[] Y)`
- `HueGrouper.GroupBy<T,TKey>()` — single-pass, first-seen order, Tab10 default palette
- `IEnumerable<T>` extension methods: `.Line(x, y, hue?, palette?)`, `.Scatter(...)`, `.Hist(...)` → `FigureBuilder`
- **+23 tests**, all green

---

#### Phase 1 — SignalSeries + SignalXYSeries (P0) ✅ done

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

#### Phase 2 — MatPlotLibNet.DataFrame package (P0, parallelisable with Phase 1) ✅ done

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

#### Phase 3 — Faceting OO layer (P1) ✅ done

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

#### Phase 4 — QuickPlot one-liner façade (P2, last — payoff) ✅ done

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

#### OO Maintenance — pre-release polish ✅ done

No behaviour changes — all tests green throughout. Seven sub-phases:

- **A — Tuple → named record types** — `IndexRange` (+ `Count`, `IsEmpty`), `NormalizedPoint`, `GeoBounds` (+ `LonCenter`, `LatCenter`), `Normalized3DPoint`, `AdxResult`, `ConfidenceBand`; all call sites updated to use named members
- **B — DrawStyleInterpolation DRY** — extracted `DrawStyleInterpolation.Apply()` shared by `LineSeriesRenderer` and `AreaSeriesRenderer`; eliminated 38-line duplication
- **C — Series capability interfaces** — `IHasColor`, `IHasAlpha`, `IHasEdgeColor`, `ILabelable`; ~20 series gain the relevant interfaces on their `class` declaration lines; no new properties
- **D — `<example>` XML doc blocks** — added to `Plt`, `FigureBuilder`, `AxesBuilder`, `ThemeBuilder`, `FacetedFigure`; also added to all three `MatPlotLibNet.DataFrame` extension classes
- **E — `Func<T,T>` configure methods use existing state** — `WithTitle`, `SetXLabel`, `SetYLabel`, `WithColorBar` now pass the existing property value (not `new T()`) to the configure delegate; `WithSubPlotSpacing` parameter made optional
- **F — XML documentation sweep** — `<param>`/`<returns>` on all `VectorMath` methods and `ChartSerializer` factory methods; `<remarks>` blocks on `Projection3D`, `LeastSquares`, `UseBarSlotX`, `HueGrouper`, `DataTransform`, `IMonotonicXY`, `FacetGridFigure.Hue`, `Adx.ComputeFull`
- **G — DataFrame indicator + numerics bridges** — `DataFrameIndicatorExtensions` (16 methods covering SMA/EMA/RSI/Bollinger/OBV/MACD/DrawDown/ADX/ATR/CCI/WilliamsR/Stochastic/ParabolicSar/KeltnerChannels/VWAP) and `DataFrameNumericsExtensions` (PolyFit/PolyEval/ConfidenceBand); **+30 DataFrame tests** (24 → 54)

---

### Tier 2 — v1.1 ✅ complete — 2026-04-12

- ✅ `SubplotMosaic` string-pattern layout (`Plt.Mosaic("AAB\nCCB")`)
- ✅ Additional colormaps: `rocket`, `mako`, `crest`, `flare`, `icefire` (+ `_r` reversed variants)
- ✅ `LinearColorMap.FromList` for user-defined gradients
- ✅ Spline / monotone-cubic smoothing for `LineSeries` and `AreaSeries`
- ✅ Inset axes constrained-layout fix + `Axes.InsetAxes` + `FigureBuilder.AddInset` (v1.1.1)
- ✅ Broken / discontinuous axis — `AxisBreak`, `BreakStyle`, `WithXBreak`/`WithYBreak` (v1.1.1)
- ✅ Polar heatmap series — `PolarHeatmapSeries` (v1.1.1)
- ✅ NumPy-style numerics — `Mat`, `Linalg`, `NpStats`, `NpRandom`, `Fft` extensions (v1.1.1)
- ⏭ True constrained-layout solver — deferred to Tier 3
- ⏭ Label collision-avoidance — deferred to Tier 3

---

### Tier 3 — v1.2+ (ideas, not committed)

- **Real LaTeX via KaTeX/MathJax** embedded in SVG
- **Brush-linked views** across subplots (crossfilter style)
- **Clipboard + Office export** for WinForms/WPF/MAUI
- **Zero-dependency streaming ring-buffer** series for desktop hosts
- **Live cookbook website** — one runnable example per chart type

---

## Changelog

### v1.1.1 — 2026-04-12

NumPy-style numerics (`Mat`, `Linalg`, `NpStats`, `NpRandom`, `Fft` extensions), `PolarHeatmapSeries` (wind rose / circular heatmap), broken/discontinuous axis (`AxisBreak`, `BreakStyle`, `WithXBreak`/`WithYBreak`), inset axes constrained-layout fix (`ComputeInnerBounds`, `Axes.InsetAxes`, `FigureBuilder.AddInset`). 3,359 tests (+61).

#### Added
- `Mat` record struct — 2-D matrix, SIMD operators, transpose, row/col slices
- `Linalg` — Solve (LU), Inv, Det, Eigh (Jacobi), Svd (one-sided Jacobi); `EighResult` / `SvdResult`
- `NpStats` — Diff, Median, Histogram, Argsort, Unique, Cov, Corrcoef; `HistogramResult` / `UniqueResult`
- `NpRandom` — Normal (Box-Muller), Uniform, Lognormal, Integers
- `Fft.Inverse`, `Fft.Frequencies`, `Fft.Shift` (double[] and Complex[])
- `PolarHeatmapSeries` — wedge-sector polar grid, 12-segment arcs, colormappable, JSON round-trip
- `AxisBreak` sealed record + `BreakStyle` enum; `Axes.AddXBreak`/`AddYBreak`; `AxesBuilder.WithXBreak`/`WithYBreak`
- `AxisBreakMapper` — `IsInBreak`, `CompressedRange`, `Remap`
- `Axes.InsetAxes` — matplotlib-compatible alias for `AddInset`
- `FigureBuilder.AddInset` — add and configure an inset on any subplot by index
- `AxesRenderer.ComputeInnerBounds()` virtual; `CartesianAxesRenderer` override

---

### v1.1.0 — 2026-04-12

Feature release: perceptual colormaps (`rocket`, `mako`, `crest`, `flare`, `icefire` + `_r` reversed variants), `LinearColorMap.FromList` user-defined gradients, spline smoothing for `LineSeries`/`AreaSeries` (Fritsch-Carlson monotone-cubic), `Plt.Mosaic` string-pattern subplot layout, 3D/geo benchmarks, `VectorMath.SplitPositiveNegative` SIMD. 3,298 tests.

#### Added
- Perceptual colormaps: `rocket`, `mako`, `crest`, `flare`, `icefire` (+ `_r` reversed, 10 new names)
- `LinearColorMap.FromList` — user-defined gradients, auto-normalize, auto-register
- `LineSeries.Smooth` / `AreaSeries.Smooth` + `SmoothResolution` — monotone-cubic spline, JSON round-trip
- `Plt.Mosaic("AAB\nCCB")` — string-pattern subplot layout via `SubplotMosaicParser` + `MosaicFigureBuilder`
- `Surface3D_WithLighting`, `GeoMap_Equirectangular`, `Choropleth_Viridis` benchmarks

#### Changed
- `VectorMath.SplitPositiveNegative`: branchy scalar → `TensorPrimitives.Max/Min` SIMD passes

---

### v1.0.3 — 2026-04-12

Relicensed from LGPL-3.0 to MIT across all 9 packages. No copyleft conditions — free for any use.

#### Changed
- License: LGPL-3.0 → MIT (all source headers, `LICENSE` file, all `.csproj` files)

---

### v1.0.2 — 2026-04-12

Pipeline fix — `MatPlotLibNet.DataFrame` added to the CI publish pipeline so all 9 packages release automatically on every tagged release.

#### Fixed
- `MatPlotLibNet.DataFrame` missing from `MatPlotLibNet.CI.slnf` — never built, tested, or packed by the publish workflow
- `publish.yml` did not run DataFrame tests or pack the DataFrame project

---

### v1.0.1 — 2026-04-12

Dependency update release — all NuGet packages bumped to latest stable versions.

#### Changed
- `Microsoft.SourceLink.GitHub` `8.*` → `10.*`
- `System.Numerics.Tensors` `9.*` → `10.*` (aligned with .NET 10)
- `Microsoft.Data.Analysis` `0.22.*` → `0.23.*`
- `BenchmarkDotNet` `0.14.*` → `0.15.*`
- `HotChocolate.AspNetCore` `14.*` → `15.*`
- `Microsoft.Maui.Controls` / `Microsoft.Maui.Graphics` `10.0.20` → `10.0.51`
- `xunit.v3` `1.*` → `3.*`

---

### v1.0.0 — 2026-04-12

#### Added
- **Phase 0** — `HueGroup` record, `HueGrouper`, `IEnumerable<T>` extension methods (`.Line`, `.Scatter`, `.Hist`); **+23 tests** (3,074 → 3,097)
- **Phase 1** — `IMonotonicXY` interface, `MonotonicViewportSlicer`, `SignalXYSeries` (O(log n) via `Array.BinarySearch` with guard-point extension), `SignalSeries` (uniform sample rate, O(1) `IndexRangeFor`, lazy `XData` materialisation), `FigureBuilder.SignalXY()` / `Signal()`, matching renderers, JSON round-trip (`SeriesDto.SignalSampleRate?` / `SignalXStart?`), `SignalSeriesBenchmarks` (100k / 1M / 10M points, narrow + wide viewports); **+61 tests** (3,097 → 3,158)
- **Phase 2** — new `MatPlotLibNet.DataFrame` NuGet subpackage (9th `.csproj`, targets `net10.0;net8.0`); `DataFrameColumnReader.ToDoubleArray` (null → NaN, DateTime → OADate) / `ToStringArray` (null → ""); `DataFrameFigureExtensions.Line` / `Scatter` / `Hist` — extension methods on `Microsoft.Data.Analysis.DataFrame` that delegate all grouping logic to Phase 0's `EnumerableFigureExtensions` via private `readonly record struct` row carriers (`Xy`, `Xyh`, `Vh`); **+24 tests** (new `MatPlotLibNet.DataFrame.Tests` runner)
- **Phase 4** — `QuickPlot` one-liner static façade (`Line` / `Scatter` / `Hist` / `Signal` / `SignalXY` returning `FigureBuilder`, optional `title:` param, + `Svg(Action<FigureBuilder>)` escape hatch); ~40 LoC pure delegation — zero logic duplication; **+20 tests** (3,158 → 3,178)
- **Phase 3** — Faceting OO layer: abstract `FacetedFigure` + sealed `JointPlotFigure` / `PairPlotFigure` / `FacetGridFigure` (init-only props, hue-aware panels via `HueGrouper`); `FigureTemplates` statics refactored to 1-line delegations (behavior-preserving); private `readonly record struct HueRow` replaces internal tuples; **+21 tests** (3,178 → 3,199)
- **OO Maintenance** — sub-phases A–G (named record types, DRY step interpolation, capability interfaces, XML examples, `Func<T,T>` baseline fixes, XML doc sweep, DataFrame indicator/numerics bridges); **+2 core tests** (3,199 → 3,201); **+30 DataFrame tests** (24 → 54); **total 3,255**

---

## Released

### v0.9.1 — 2026-04-12

#### Added

**Matplotlib Theme Pack**
- `Theme.MatplotlibClassic` — pre-2.0 look: white background, pure-black text, `bgrcmyk` 7-color cycle (`#0000FF`, `#008000`, `#FF0000`, `#00BFBF`, `#BF00BF`, `#BFBF00`, `#000000`), DejaVu Sans 12pt, grid hidden by default
- `Theme.MatplotlibV2` — modern (2017+) default: white background, soft-black `#262626` text, `tab10` 10-color cycle, DejaVu Sans 10pt, grid hidden by default
- `MatplotlibThemeFactory` (internal) — DRY shared `Build()` helper; `MatplotlibFontStack` (internal `record struct`) — named font-stack value type replaces positional tuple

#### Tests: 3,042 → 3,074 (+32)

---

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
