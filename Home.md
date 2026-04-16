# MatPlotLibNet Wiki

> **Matplotlib-inspired charting for .NET** — SVG/PNG/PDF output, 67 series types, fluent API, and first-class support for Blazor, MAUI, Avalonia, Uno Platform, ASP.NET Core, and JS frameworks.

**Current version: 1.3.0** · [NuGet](https://www.nuget.org/profiles/xkqg) · [Changelog](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md) · [License: MIT](https://github.com/xkqg/MatPlotLibNet/blob/main/LICENSE)

> **v1.3.0 — Cross-platform native UI controls + MathText completion + 3-D round 2.**
>
> - **Native controls** — [`MplChartControl`](Interactive-Controls) (Avalonia 12) and [`MplChartElement`](Interactive-Controls) (Uno Platform) render charts natively via SkiaSharp — no browser, no WebView, no SignalR required. `IsInteractive="True"` enables local pan / zoom / reset / brush-select with rubber-band overlay, legend-toggle hit-testing, and hover tooltips. `.WithServerInteraction(hubConnection)` bridges native controls to a SignalR hub. Two new NuGet packages: `MatPlotLibNet.Avalonia` and `MatPlotLibNet.Uno`.
> - **MathText completion** — `\frac{a}{b}`, `\sqrt{x}`, `\sqrt[n]{x}`, accents (`\hat`, `\bar`, `\vec`, `\tilde`, `\dot`), font variants (`\mathrm`, `\mathbf`, `\mathit`, `\mathcal`, `\mathbb`), `\text{}`, spacing, scaling delimiters, and 45+ new symbol mappings.
> - **3-D round 2** — six new series: `Line3D`, `Trisurf3D` (Delaunay), `Contour3D` (marching squares), `Quiver3D` (vector field), `Voxels` (face-culled cubes), `Text3D` (3D annotations). Series count: 61 → 67.
>
> **3 842 tests green** across 9 test projects.

> **v1.2.2 — Brush-select + hover round-trip (deferred v1.2.0 items).** v1.2.0 shipped four mutation events (Zoom, Pan, Reset, LegendToggle) that rewrite the authoritative `Figure` and broadcast the updated SVG. v1.2.2 introduces the first two **notification events** — `BrushSelectEvent` and `HoverEvent` — that observe the user's gesture, route it to a per-chart handler in .NET code, and (for hover) return a caller-only response. Pure .NET round-trip, no mutation, no broadcast.
>
> **The architectural move:** every v1.2.0 event mutates. Notification events don't. v1.2.2 treats this as a subsystem extension — a new tier-2 abstract record `FigureNotificationEvent` that both new events stack under, mirroring how `AxisRangeEvent` stacks `ZoomEvent` / `ResetEvent` for mutations. The bug class "a notification event accidentally mutates the figure" is structurally impossible: `FigureNotificationEvent.ApplyTo` is `sealed override` and a no-op, so concrete subclasses cannot override it.
>
> - **Brush-select** (Shift+drag rubber-band) — fire-and-forget. Register a handler via `ChartSessionOptions.OnBrushSelect`; it receives the data-space `(X1, Y1) → (X2, Y2)` rectangle. Use it to log, filter, trigger downstream work. Figure never re-renders from a brush-select.
> - **Hover** (cursor movement) — request-response. Handler returns an HTML fragment; server delivers it to the **originating client only** via `IChartHubClient.ReceiveTooltipContent` — the first per-caller mechanism in the library (v1.2.0 only had group broadcast). Enables rich server-computed tooltips with live state, async queries, authenticated lookups.
> - **New fluent entry points**: `EnableBrushSelect()` and `EnableHover()` on `ServerInteractionBuilder`; `FigureRegistry.Register(chartId, figure, opts => opts.OnBrushSelect(...).OnHover(...))` overload. Backward compatible — v1.2.0/v1.2.1 code paths are untouched.
> - **Two new IIFE branches** in `SvgSignalRInteractionScript` (marker tokens `mplBrushSelect`, `mplHoverRoundtrip`) appended inline only when the respective flags are set. Throttled hover via a `pending` flag to prevent hub saturation.
> - **Test counts**: core `3 460 → 3 483` (+23 new tests, including 7 drift guards and 13 notification-event tests), AspNetCore `26 → 36` (+10 including 4 real-SignalR round-trip tests with TWO connected clients verifying caller-only responses). **3 519 passing** across 7 test projects. Every non-MAUI library builds **0 warnings / 0 errors**.

> **v1.2.1 — Font-factory subsystem fix + CI warning sweep.** A short follow-up to v1.2.0 that closes the real cause of the outside-legend clipping bug and wipes every warning off every non-MAUI project. The legend bug was patched in v1.2.0 for the legend path specifically; the root cause was eight duplicate themed-font factories across `AxesRenderer`, `ChartRenderer`, `ConstrainedLayoutEngine`, and `LegendMeasurer` that had silently drifted. v1.2.1 consolidates them into one `ThemedFontProvider` — single source of truth for every themed font in the render pipeline. Drift cannot happen because the formula lives in exactly one place.
>
> - **New `ThemedFontProvider`** — four methods (`TickFont`, `LabelFont`, `TitleFont`, `SupTitleFont`), each taking only a `Theme`. Every consumer (renderers + layout engine + measurer) now reads from this one class.
> - **Eight duplicate font factories deleted** across `AxesRenderer`, `CartesianAxesRenderer`, `ChartRenderer`, `ConstrainedLayoutEngine`, `LegendMeasurer`. The `PerAxesMetrics.Measure` signature drops its three font parameters and takes `(Axes, IRenderContext, Theme)`.
> - **Drift regression-test battery** — seven new semantic invariants in `MeasurerRendererDriftTests` (legend, Y-tick, X-tick, colorbar, axes title, suptitle, secondary X-axis) that assert "the engine reserves enough margin for what the renderer actually draws" — each test survives the refactor and guards against the whole bug class.
> - **CI warning sweep — every non-MAUI project at 0 warnings / 0 errors.** 5 stale `Color.Blue/Orange` CS0117 compile errors fixed in the WebApi + GraphQL samples (they had stopped compiling at some unknown point). 16 xUnit1051 warnings in three test files refactored to use `TestContext.Current.CancellationToken`. 1 CS0105 duplicate `@using` in the Blazor sample. 1 CS8625 null-literal-to-non-nullable in a polar-heatmap test.
> - **Regression check** — all 34 `images/*.svg` samples regenerated via the console runner. `git diff images/` shows zero changes beyond `legend_outside.{svg,png}` (the v1.2.1 legend fix itself). The refactor is byte-identical for every figure that wasn't affected by the bug.
> - **Tests** — 3 460 core (+6 new drift tests) + 26 AspNetCore + 54 DataFrame + 40 Skia + 28 Interactive + 22 Blazor + 12 GraphQL = **3 641 passing**, 0 failures across 7 test projects.

> **v1.2.0 — Bidirectional SignalR interactive charts.** The one-way server→browser push pipeline from v1.1.x gains a return channel: browser wheel-zoom, drag-pan, <kbd>Home</kbd>-reset, and legend-toggle events flow through `ChartHub` to a new `FigureRegistry`, which mutates the authoritative `Figure` on a per-chart background reader task (one `System.Threading.Channels.Channel<T>` per chart, single reader — structurally serial mutation, no locks) and re-publishes the updated SVG through the existing `IChartPublisher.PublishSvgAsync` fan-out. A burst of 50 wheel events in one frame coalesces to one re-render. The interaction layer is a three-tier stacked-record hierarchy — adding a new event type is a new subclass, no switch, no visitor, SOLID-OCP clean.
>
> - **[`MatPlotLibNet.Interaction` namespace](Bidirectional-SignalR#event-hierarchy)** — `FigureInteractionEvent` → `AxisRangeEvent` → `ZoomEvent` / `ResetEvent`, plus `PanEvent` and `LegendToggleEvent`. Self-applying records: `evt.ApplyTo(figure)` mutates in place.
> - **[`FigureRegistry` + `ChartSession` channel-based pub/sub](Bidirectional-SignalR#server-side)** — `Register(chartId, figure)` starts a per-chart reader task that drains the channel and coalesces bursts into a single re-render. `Publish(chartId, evt)` is the only external mutation path; the raw figure is not reachable through the public API.
> - **[`ChartHub` gains four client→server methods](Bidirectional-SignalR#hub)** — `OnZoom` / `OnPan` / `OnReset` / `OnLegendToggle`, each a one-line `_registry.Publish(...)`. Hub method latency is microseconds — the render happens asynchronously on the reader task.
> - **[`FigureBuilder.WithServerInteraction`](Bidirectional-SignalR#fluent-opt-in)** — one fluent entry point: `.WithServerInteraction("live-1", i => i.All())`. Sets `Figure.ChartId` and `Figure.ServerInteraction = true`, makes `SvgTransform` emit the new `SvgSignalRInteractionScript` instead of the client-side `SvgInteractivityScript` + `SvgLegendToggleScript` (the two scripts are mutually exclusive).
> - **[Two new samples](Bidirectional-SignalR#samples)** — `Samples/MatPlotLibNet.Samples.AspNetCore` (bare HTML + `@microsoft/signalr` from CDN, ~150 LOC user code) and `Samples/MatPlotLibNet.Samples.Blazor/Components/Pages/Interactive.razor` (route `/interactive`).
> - **Tests** — 3 445 core unit tests (was 3 423, +22) + 26 `MatPlotLibNet.AspNetCore` tests (was 15, +11), of which 4 are real-SignalR end-to-end round-trip tests using `TestServer` + `HubConnectionBuilder` with zero mocks.
>
> **Not in v1.2.0** — brush-select, hover round-trip, pluggable `IFigureInteractionHandler`, multi-viewer sync as a designed feature, 3-D round 2, mathtext completion (`\frac` / proper `\sqrt` / matrices), 2-D gaps (`fill_betweenx` / `matshow` / `spy`), Avalonia / Uno / WinUI 3 UI packages. See the [Roadmap](Roadmap) for what's planned where.

For earlier releases, see the [full CHANGELOG](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md) or the [Roadmap](Roadmap).

---

## Who Should Use This?

MatPlotLibNet is built for **.NET developers** who need charting that fits naturally into their existing stack — no JavaScript framework, no third-party SaaS, no extra runtime.

| You are… | MatPlotLibNet gives you… |
|---|---|
| **Blazor / ASP.NET Core developer** | Drop-in `<MplChart>` and `<MplLiveChart>` components; SignalR push; REST endpoint — all wired with standard DI |
| **MAUI developer** | Native `MplChartView` control via Microsoft.Maui.Graphics — no WebView |
| **Data scientist / analyst** | Inline SVG in Polyglot Notebooks or Jupyter; 62 series types; `MatPlotLibNet.DataFrame` for plotting, 16 financial indicators, and polynomial regression directly from `Microsoft.Data.Analysis.DataFrame` column names |
| **Financial / trading app developer** | Candlestick, OHLC, 13 technical indicators (SMA, EMA, RSI, MACD, Bollinger, Stochastic, …), backtesting panels |
| **Full-stack .NET + JS developer** | TypeScript clients for Angular, React, and Vue — same SignalR hub, same chart definitions |
| **Backend / headless pipeline** | Render SVG, PNG, PDF, or animated GIF server-side with zero UI dependencies |

---

## Why MatPlotLibNet?

### vs. ScottPlot / OxyPlot / LiveCharts2
These are excellent **WinForms / WPF / MAUI** renderers. MatPlotLibNet targets the **web and server** first: SVG rendered on the server, pushed to any browser client over SignalR. No canvas, no WebAssembly boot cost, no browser rendering differences.

### vs. Plotly.NET
Plotly.NET emits JavaScript that runs in the browser. MatPlotLibNet renders entirely in .NET — the browser receives finished SVG. That means **no JS dependency**, consistent output, inline SVG in the DOM (CSS-styleable, accessible, print-quality), and rendering that scales with your server hardware.

### vs. SciChart / Syncfusion
Commercial libraries with per-developer or per-app licensing. MatPlotLibNet is **MIT** — free for any use, open-source or commercial, with no copyleft conditions.

### Key differentiators at a glance

| | MatPlotLibNet |
|---|---|
| Rendering | Server-side SVG — zero client cost |
| Output | SVG, PNG, PDF, JSON, animated GIF |
| Real-time | SignalR push to Blazor, Angular, React, Vue |
| Series types | 67 — including 3D, polar, financial, hierarchical, Sankey |
| Math text | LaTeX-like inline math in any label or title |
| Performance | AVX SIMD coordinate transform, parallel subplot rendering |
| License | MIT — no copyleft, free for any use |
| Dependencies | Zero for SVG; SkiaSharp opt-in for PNG/PDF/GIF |

---

## Quick Start

```csharp
dotnet add package MatPlotLibNet
```

```csharp
Plt.Create()
   .WithTitle("Hello MatPlotLibNet")
   .Plot(x, y, s => { s.Color = Color.Blue; s.Label = "Data"; })
   .WithLegend()
   .Save("chart.svg");
```

![MatPlotLibNet dashboard](images/financial_dashboard.png)

---

## Wiki Pages

| Page | Contents |
|---|---|
| [[Getting Started]] | Installation, quick start, output formats (SVG/PNG/PDF/JSON/GIF) |
| [[Fluent Cheatsheet]] | One-page reference for `Plt` / `FigureBuilder` / `AxesBuilder` — ships with v1.1.4 |
| [[Package Map]] | All 12 NuGet packages + 3 JS packages explained |
| [[Notebooks]] | Polyglot Notebooks + Jupyter — inline SVG, Display(), tips |
| [[Chart Types]] | All 67 series types with code examples |
| [[Styling]] | Themes, colors, colormaps, rcParams, PropCycler |
| [[Advanced]] | Layouts, date axes, math text, animations, real-time charts |
| [[Interactive Controls]] | **New in v1.3.0** — Avalonia + Uno native controls, managed interaction layer, server mode |
| [[Bidirectional SignalR]] | **New in v1.2.0** — server-authoritative interactive charts, event hierarchy, `FigureRegistry`, hub wiring |
| [[Benchmarks]] | SVG rendering, SIMD transforms, indicators, JSON, PNG/PDF |
| [[Roadmap]] | Version history; v1.3.0 complete |
| [[Contributing]] | How to build, test, and contribute |

---

## At a Glance

| | |
|---|---|
| **Series types** | 67 — line, scatter, bar, financial, statistical, 3D, polar, hierarchical, Sankey, vector |
| **Output formats** | SVG (built-in), PNG, PDF, JSON, animated GIF |
| **Platforms** | .NET 10 / .NET 8, Blazor, MAUI, ASP.NET Core, Angular, React, Vue, Jupyter |
| **Real-time** | SignalR push to any connected client |
| **Math text** | LaTeX-like inline math: `$\alpha$`, `x^{2}`, `H_{2}O` |
| **Date axes** | Auto tick selection from years down to seconds |
| **Layout** | Constrained layout engine — auto-computes margins from text extents |
| **Transform** | AVX SIMD single-pass coordinate transform — up to 11.8× faster than naive |
| **Tests** | **3,353 unit tests + 146 dual-theme matplotlib fidelity tests** (73 fixtures × `MatplotlibClassic` + `MatplotlibV2`) — every chart pixel-verified against matplotlib 3.10.8 |
