# Roadmap

---

## Released

### v0.8.3 — 2026-04-11
- **Stacked base classes** — DRY/SOLID/Liskov refactoring across all layers:
  - `CandleIndicator<T>` — OHLCV cache + shared computations for 7 HLC indicators
  - `PriceIndicator<T>` — shared `Prices` + PriceSource for 6 price indicators
  - `Indicator` enriched with `MakeX()`, `PlotSignal()`, `PlotBands()` — all indicators flow through the pipe
  - `OhlcSeries` — shared financial series base (Candlestick, OhlcBar)
  - `DatasetSeries` — shared distribution base (Stripplot, Swarmplot, Pointplot, Box, Violin)
  - `SeriesRenderer` enriched with `ApplyAlpha()` + `ApplyDownsampling()`
- **`UseBarSlotX()`** — panel indicators auto-align to bar centres
- **Panel indicator alignment fix** — RSI/Stochastic/MACD offset handled through the base class pipe

### v0.8.2 — 2026-04-11
- **Y-axis label rotation fix** — labels now render rotated 90° instead of horizontally
- **Dollar sign in labels** — `MathTextParser` no longer strips lone `$` (currency symbol); requires paired `$…$` for math mode
- **Heatmap / area series fix** — `SvgSeriesRenderer` now passes the correct `PlotArea` to area-based renderers (was always zero)
- **Indicator chaining fix** — `BollingerBands` followed by `Sma` now resolves original price data correctly
- **`BarCenterFormatter`** — tick formatter for category labels centred under each bar
- **`DrawRichText` rotation** — rotated math-text Y-axis labels via `transform="rotate(…)"` in SVG

### v0.8.1 — 2026-04-11
- **PropCycler** — cycles Color, LineStyle, MarkerStyle, and LineWidth simultaneously; LCM-based wrap-around; `ThemeBuilder.WithPropCycler()` and `FigureBuilder.WithPropCycler()`
- **Date Axis** — `AutoDateLocator` + `AutoDateFormatter`; `DateTime[]` overloads on `AxesBuilder` and `FigureBuilder`; interval range: years → seconds
- **Math Text Parser** — LaTeX-like inline math in all text elements; `$\alpha$`, `x^{2}`, `H_{2}O`; SVG `<tspan>` super/subscript; Unicode fallback for non-SVG backends
- **Constrained Layout Engine** — measures text extents, auto-computes exact margins; `TightLayout()` / `ConstrainedLayout()` on `FigureBuilder`
- **GIF Animation Export** — `AnimationBuilder.SaveGif()` / `ToGif()`; GIF89a, LZW, NETSCAPE2.0 loop; no FFmpeg dependency; 252-color quantization

### v0.8.0 — 2026-03-xx
- 17 new series (43 → **60 total**)
- `FftHelper`, `DelaunayHelper`, `HierarchicalClusteringHelper`
- `PairPlotBuilder`, `FacetGridBuilder`, `ClustermapBuilder` templates
- 2,268 tests

### v0.7.0
- `rcParams` / style sheets (`plt.style.use(…)`)
- `ContourfSeries`, image interpolation, blend modes
- `KdeSeries`, `RegressionSeries` + LeastSquares
- `HexbinSeries` + HexGrid
- `JointPlotBuilder`
- Interactive SVG — legend toggle, highlight, rich tooltips, selection

### v0.6.x – v0.4.x
- OO refactor: `IHasDataRange`, `ISeriesSerializable`, `SeriesRegistry`
- Layout engine v1: GridSpec, shared axes, inset axes, spines
- SignalR live charts (Blazor, Angular, React, Vue)
- MAUI native control
- GraphQL subscriptions

---

## Planned

### Phase B — Colormaps _(next)_
- Full perceptually-uniform colormap engine
- Custom color stops (arbitrary gradient definitions)
- Discrete / boundary-normalised colormaps
- `ColorMapRegistry` extension points for user-defined maps

### Phase C — Layout Engine v2
- Subplot grids with row/column spanning
- Inset axes improvements
- Twin axes (`twinx()`, `twiny()`)
- Figure-level colorbar placement

### Phase D — Annotation System
- Arrow annotations with head styles
- Callout boxes
- `axvline`, `axhline`, `axvspan`, `axhspan`
- Text annotations with connection patches

### Phase E — Accessibility
- `alt` text on SVG exports
- ARIA labels for interactive SVG elements
- High-contrast built-in palette
- Color-blind safe default cycle

### Phase F — Geo / Map Projections
- Basic map projections (equirectangular, Mercator)
- GeoJSON overlay support
- Choropleth series

### Phase G — True 3-D
- Perspective camera with configurable elevation / azimuth
- Per-face lighting model
- Interactive rotation (SVG + browser)

---

## Not Planned

- **TeX / full LaTeX rendering** — the math text parser covers common cases; full TeX would require a bundled engine and is out of scope
- **GPU acceleration** — the SVG renderer is CPU-bound by design; SkiaSharp handles raster workloads
