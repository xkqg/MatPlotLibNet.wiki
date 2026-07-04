# Contributing

Thank you for your interest in contributing to MatPlotLibNet!

---

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- Visual Studio 2022 / VS Code / JetBrains Rider
- Git

---

## Getting Started

```bash
# Fork the repo on GitHub, then:
git clone https://github.com/<your-username>/MatPlotLibNet.git
cd MatPlotLibNet
git checkout -b feature/your-feature-name
```

---

## Project Structure

```
Src/                  Source projects (one folder per package)
  MatPlotLibNet/      Core — models, fluent API, SVG renderer, JSON
  MatPlotLibNet.Skia/ PNG/PDF/GIF export
  MatPlotLibNet.Blazor/
  ...

Tst/                  Test projects — mirrors Src/ layout exactly
  MatPlotLibNet/
  MatPlotLibNet.Skia/
  ...

Samples/              Runnable example projects
Benchmarks/           BenchmarkDotNet performance suite
```

Every `Src/X` folder has a matching `Tst/X` folder. Every new public class, method, or record gets at least one test.

---

## Building

```bash
dotnet build
```

---

## Running Tests

Tests use **xUnit v3** compiled as .NET 10 executables. Use `dotnet run`, **not** `dotnet test`:

```bash
# Core unit tests (8 592 tests as of v1.9.0; 3 known-bug skips)
dotnet run --project Tst/MatPlotLibNet/MatPlotLibNet.Tests.csproj

# Geo tests (178 tests as of v1.9.0)
dotnet run --project Tst/MatPlotLibNet.Geo/MatPlotLibNet.Geo.Tests.csproj

# Skia backend tests (PNG/PDF/GIF rendering, 81 tests as of v1.9.0)
dotnet run --project Tst/MatPlotLibNet.Skia/MatPlotLibNet.Skia.Tests.csproj

# Matplotlib fidelity tests (146 tests, dual-theme — 73 fixtures × classic + v2)
dotnet run --project Tst/MatPlotLibNet.Fidelity/MatPlotLibNet.Fidelity.Tests.csproj

# Other CI test projects added through Phases X.10/X.11/Y.7/Z.7:
dotnet run --project Tst/MatPlotLibNet.Blazor/MatPlotLibNet.Blazor.Tests.csproj          # 51 tests
dotnet run --project Tst/MatPlotLibNet.AspNetCore/MatPlotLibNet.AspNetCore.Tests.csproj  # 51 tests
dotnet run --project Tst/MatPlotLibNet.Interactive/MatPlotLibNet.Interactive.Tests.csproj # 41 (1 skip)
dotnet run --project Tst/MatPlotLibNet.GraphQL/MatPlotLibNet.GraphQL.Tests.csproj        # 21 tests
dotnet run --project Tst/MatPlotLibNet.DataFrame/MatPlotLibNet.DataFrame.Tests.csproj    # 54 tests
dotnet run --project Tst/MatPlotLibNet.Avalonia/MatPlotLibNet.Avalonia.Tests.csproj      # 18 tests
```

**Total CI test surface: 8 880+ main-project tests / 0 fail / 3 known skips across 9 projects** (v1.9.0 indicator expansion, 2026-04-23).

Coverage gate: total project coverage **98.7 % line / 95.7 % branch** — all 622 classes at ≥90/90 under the strict per-class gate. v1.9.0 adds 12 new indicators (Tier 3a Volume / Tier 3b Trend+Transform / Tier 3c Advanced+Cross-asset) with ≥90/90 coverage per class; no framework refactors this release; SVG output byte-identical vs v1.8.0. See [`docs/COVERAGE.md`](https://github.com/xkqg/MatPlotLibNet/blob/main/docs/COVERAGE.md) for the per-namespace breakdown.

### Behavioural test harness (Jint DOM stub)

SVG interaction scripts (legend drag, treemap drilldown, pan/zoom, etc.) are pinned by a Jint-backed DOM stub in [`Tst/MatPlotLibNet/Rendering/Svg/Interaction/`](https://github.com/xkqg/MatPlotLibNet/tree/main/Tst/MatPlotLibNet/Rendering/Svg/Interaction). Use `InteractionScriptHarness.FromBuilder(b => …)` to build a figure + run its embedded scripts, then dispatch synthetic events to elements and assert DOM mutations.

What the harness DOES simulate:
- Capture-phase ordering on `addEventListener` (`true` / `{ capture: true }`); capture listeners fire before bubble, in registration order (Phase T, v1.7.2)
- `stopPropagation()` actually halts the in-flight dispatch in both phases (Phase T)
- `document.elementFromPoint(x, y)` via the test-injectable `DomDocument.StubElementFromPoint` (Phase R)
- `document.currentScript` so multi-chart pages route their scripts correctly

What the harness does NOT simulate:
- Cross-element event bubbling — `Fire` walks listeners on the literal target only; tests needing delegation must fire directly at the element that owns the listener
- `setPointerCapture` target redirection — the stub is a no-op (use `StubElementFromPoint` to model the redirected click)
- A real layout engine (no `getBBox` / `getBoundingClientRect` math beyond a synthetic constant)

Sample drag-test pattern (mirrors `LegendDragTests.Drag_LegendItem_TranslatesLegendGroup_BeyondThreshold`):
```csharp
using var h = InteractionScriptHarness.FromBuilder(b => b
    .WithLegendToggle()
    .Plot(xs, ys, s => s.Label = "A"));
var item = h.Document.querySelector("[data-legend-index='0']")!;
item.Fire(new DomEvent("pointerdown") { clientX = 50, clientY = 50 });
item.Fire(new DomEvent("pointermove") { clientX = 110, clientY = 70 });
item.Fire(new DomEvent("pointerup")   { clientX = 110, clientY = 70 });
var legend = h.Document.querySelector("g.legend")!;
Assert.Contains("translate(60,20)", legend.getAttribute("transform") ?? "");
```

### Regenerating matplotlib reference fixtures

The fidelity suite compares MatPlotLibNet's PNG output pixel-by-pixel against PNGs generated by a pinned matplotlib (3.10.8). To regenerate them:

```bash
pip install -r tools/mpl_reference/requirements.txt
python tools/mpl_reference/generate.py --all --style both
```

Fixtures land under `Tst/MatPlotLibNet.Fidelity/Fixtures/Matplotlib/{classic,v2}/{name}.png`. The generator is **not run in CI** — developers regenerate locally and commit the PNGs whenever a renderer change is intended to be visible.

### What the fidelity tests check

Each fidelity test renders one chart through the full MatPlotLibNet pipeline (model → SVG renderer → SkiaSharp PNG export) and runs three independent metrics against the matplotlib reference:

- **RMS** — root-mean-square pixel error (0–255 scale)
- **SSIM** — block structural similarity (0–1, higher is better)
- **MaxColorDeltaE** — CIE ΔE\*76 between the 5 dominant colors (catches palette drift)

On failure a 3-panel side-by-side diff PNG (reference | actual | abs-difference heatmap) is emitted under `bin/Debug/net10.0/fidelity-failures/{theme}_{name}.diff.png` for visual triage.

---

## Coding Conventions

| Rule | Detail |
|---|---|
| **Records** | Prefer `record` / `record struct` for immutable data types |
| **No `Base` suffix** | Abstract classes get descriptive names, not `XyzBase` |
| **DRY generics** | Use stacked base classes — each layer enriches for specific behaviour: `Indicator` → `CandleIndicator<T>` / `PriceIndicator<T>`, `ChartSeries` → `OhlcSeries` / `DatasetSeries`, `SeriesRenderer` → shared helpers |
| **Fluent API** | Public builders chain with `return this` — keep the API intuitive and discoverable |
| **No statics for shared behavior** | Prefer generic base + overrides over static utility methods |
| **Minimal error handling** | Only validate at system boundaries (user input, external APIs) |
| **No speculative abstractions** | Build exactly what the task requires |

---

## Adding a New Series

1. Pick the right base class: `ChartSeries` (generic), `XYSeries` (X/Y data), `OhlcSeries` (financial OHLC), `DatasetSeries` (multi-dataset distribution).
2. Add the class to `Src/MatPlotLibNet/Models/Series/` in the appropriate family folder. Implement `ISeriesSerializable.ToSeriesDto()` **and** a static `FromSeriesDto(Axes, SeriesDto)` factory on the series itself — Information Expert; the series knows how to serialize *and* deserialize itself (v1.13.0 moved the deserialize side here from a central `ChartSerializer` switch).
3. Add a renderer in `Src/MatPlotLibNet/Rendering/SeriesRenderers/` — use `ApplyAlpha()` for alpha conversions, `ApplyDownsampling()` for XY data.
4. Add a builder method to `AxesBuilder`.
5. Add tests in `Tst/MatPlotLibNet/`.
6. Register the discriminator in `SeriesRegistry.RegisterDefaults()` — one `Register("discriminator", MySeries.FromSeriesDto)` line for JSON round-trip support. As of v1.13.0 this is the *only* file besides the series' own that a new series kind touches for serialization — 2 files total (the series' `FromSeriesDto` + this one `SeriesRegistry` line), no growing central switch.

## Adding a New Indicator

1. Pick the right base class: `CandleIndicator<T>` (needs OHLCV), `PriceIndicator<T>` (needs single price array), or `Indicator<T>` (other).
2. Add the class to `Src/MatPlotLibNet/Indicators/`.
3. Implement `Compute()` — use base helpers: `ComputeTrueRange()`, `ComputeTypicalPrice()`, `ComputeDonchianMid()`.
4. Implement `Apply()` — use base helpers: `PlotSignal()` for single lines, `PlotBands()` for band indicators, `MakeX()` for custom X coordinates.
5. Add a builder method to `AxesBuilder` — use `IsBarSlotContext()` for bar-chart offset.
6. Add tests in `Tst/MatPlotLibNet/Indicators/`.

---

## CI Checks

Three GitHub Actions workflows run on every PR:

| Workflow | Trigger | What it does |
|---|---|---|
| `ci.yml` | Every push / PR | Restore, build, and run all test suites via `dotnet run` |
| `publish.yml` | `release: [published]` | Packs all 9 packages in `MatPlotLibNet.CI.slnf` and pushes to NuGet |
| `release.yml` | `push: tags: v*` | Creates a GitHub Release with auto-generated notes |

The CI solution filter `MatPlotLibNet.CI.slnf` covers all cross-platform packages. `MatPlotLibNet.Maui` and `MatPlotLibNet.Skia` require Windows runners and are excluded from the Linux CI build.

**Adding a new package:** you must add both the `Src/` and `Tst/` `.csproj` paths to `MatPlotLibNet.CI.slnf`, and add the test runner line to `publish.yml`, otherwise the package will never be packed or published.

---

## Per-Package Developer Guides

Each subpackage ships a `howTo.md` alongside its `README.md` in `Src/<Package>/`. These cover integration patterns, gotchas, and advanced configuration specific to that package (e.g. Blazor component lifecycle, SignalR hub wiring, MAUI graphics surface). Update `howTo.md` when changing the public API of that package.

---

## Pull Request Guidelines

- Keep PRs focused on a single change.
- Include tests for all new functionality.
- Ensure all existing tests pass before opening the PR.
- Update `howTo.md` or `README.md` if the change affects the public API.
- Bump `<Version>` in all affected `.csproj` files (use `CHANGELOG.md` as the version source).
- CI must be green before merge — do not merge with failing checks.

---

## Reporting Issues

Use [GitHub Issues](https://github.com/xkqg/MatPlotLibNet/issues).

For bugs, include:
- Steps to reproduce
- Expected vs. actual output
- .NET version and OS

---

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](https://github.com/xkqg/MatPlotLibNet/blob/main/LICENSE).
