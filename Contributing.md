# Contributing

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
dotnet build MatPlotLibNet.CI.slnf -c Release
```

This is the solution filter CI builds. A bare `dotnet build` in the repository root takes the full
`MatPlotLibNet.slnx`, which also holds the Maui head and so needs the Maui workload installed. A build ends with
0 warnings and 0 errors.

---

## Running Tests

Tests use **xUnit v3** compiled as .NET 10 executables. Use `dotnet run`, **not** `dotnet test`:

```bash
# Core unit tests
dotnet run --project Tst/MatPlotLibNet/MatPlotLibNet.Tests.csproj

# One test class (the built executable takes an xunit filter)
Tst/MatPlotLibNet/bin/Release/net10.0/MatPlotLibNet.Tests.exe -filter "/*/*/LegendTests/*"

# The other packages each have a suite of their own, run the same way:
dotnet run --project Tst/MatPlotLibNet.Geo/MatPlotLibNet.Geo.Tests.csproj
dotnet run --project Tst/MatPlotLibNet.Skia/MatPlotLibNet.Skia.Tests.csproj
dotnet run --project Tst/MatPlotLibNet.Blazor/MatPlotLibNet.Blazor.Tests.csproj
dotnet run --project Tst/MatPlotLibNet.Avalonia/MatPlotLibNet.Avalonia.Tests.csproj
dotnet run --project Tst/MatPlotLibNet.AspNetCore/MatPlotLibNet.AspNetCore.Tests.csproj
dotnet run --project Tst/MatPlotLibNet.Interactive/MatPlotLibNet.Interactive.Tests.csproj
dotnet run --project Tst/MatPlotLibNet.GraphQL/MatPlotLibNet.GraphQL.Tests.csproj
dotnet run --project Tst/MatPlotLibNet.DataFrame/MatPlotLibNet.DataFrame.Tests.csproj
dotnet run --project Tst/MatPlotLibNet.Mcp/MatPlotLibNet.Mcp.Tests.csproj
dotnet run --project Tst/MatPlotLibNet.Verso/MatPlotLibNet.Verso.Tests.csproj

# Every C# block of this wiki, compiled (needs the wiki cloned beside the repository)
git clone https://github.com/xkqg/MatPlotLibNet.wiki.git ../MatPlotLibNet.wiki
dotnet run --project Tst/MatPlotLibNet.Wiki/MatPlotLibNet.Wiki.Tests.csproj

# Matplotlib fidelity tests: no workflow runs them
dotnet run --project Tst/MatPlotLibNet.Fidelity/MatPlotLibNet.Fidelity.Tests.csproj
```

CI runs the core suite, the ten package suites above and the wiki suite. The Wpf, Uno and Maui suites need Windows
or a workload and are outside the CI filter. The fidelity suite is run by no workflow: run it yourself when you
change how something is drawn.

Every class has to clear the strict per-class coverage gate of at least 90 % line and 90 % branch coverage. The gate
is run with `tools/coverage/run.ps1 -Check -Strict`, and [`docs/COVERAGE.md`](https://github.com/xkqg/MatPlotLibNet/blob/main/docs/COVERAGE.md)
holds the per-namespace breakdown.

### Behavioural test harness (Jint DOM stub)

SVG interaction scripts (legend drag, treemap drilldown, pan/zoom, etc.) are tested against a Jint-backed DOM stub in [`Tst/MatPlotLibNet/Rendering/Svg/Interaction/`](https://github.com/xkqg/MatPlotLibNet/tree/main/Tst/MatPlotLibNet/Rendering/Svg/Interaction). `InteractionScriptHarness.FromBuilder(b => …)` builds a figure, runs its embedded scripts, then dispatches synthetic events and asserts DOM mutations.

What the harness DOES simulate:
- Capture-phase ordering on `addEventListener` (`true` / `{ capture: true }`); capture listeners fire before bubble listeners, in registration order
- `stopPropagation()` halts the in-flight dispatch in both phases
- `document.elementFromPoint(x, y)` via the test-injectable `DomDocument.StubElementFromPoint`
- `document.currentScript` so multi-chart pages route their scripts correctly

What the harness does NOT simulate:
- Cross-element event bubbling — `Fire` walks listeners on the literal target only; tests needing delegation must fire directly at the element that owns the listener
- `setPointerCapture` target redirection — the stub is a no-op (use `StubElementFromPoint` to model the redirected click)
- A real layout engine (no `getBBox` / `getBoundingClientRect` math beyond a synthetic constant)

Sample drag-test pattern (mirrors `LegendDragTests.Drag_LegendItem_TranslatesLegendGroup_BeyondThreshold`):
<!-- needs: Tests -->
```csharp
using var h = InteractionScriptHarness.FromBuilder(b => b
    .WithLegendToggle()
    .Plot([1.0, 2.0, 3.0], [4.0, 5.0, 6.0], s => s.Label = "A"));
h.Simulate("[data-legend-index='0']", "pointerdown", e => { e.clientX = 50; e.clientY = 50; });
h.Simulate("[data-legend-index='0']", "pointermove", e => { e.clientX = 110; e.clientY = 70; });
h.Simulate("[data-legend-index='0']", "pointerup",   e => { e.clientX = 110; e.clientY = 70; });
var legend = h.Document.querySelector("g.legend")!;
Assert.Contains("translate(60,20)", legend.getAttribute("transform") ?? "");
```

### Regenerating matplotlib reference fixtures

The fidelity suite compares MatPlotLibNet's PNG output pixel-by-pixel against PNGs generated by a pinned matplotlib (3.10.8). To regenerate them:

```bash
pip install -r tools/mpl_reference/requirements.txt
python tools/mpl_reference/generate.py --all --style both
```

Fixtures are written under `Tst/MatPlotLibNet.Fidelity/Fixtures/Matplotlib/{classic,v2}/{name}.png`. The generator is **not run in CI**; developers regenerate the PNGs locally and commit them whenever a renderer change is intended to be visible.

### What the fidelity tests check

Each fidelity test renders one chart through the full MatPlotLibNet pipeline (model, then SVG renderer, then SkiaSharp PNG export) and runs three independent metrics against the matplotlib reference:

- **RMS** — root-mean-square pixel error (0–255 scale)
- **SSIM** — block structural similarity (0–1, higher is better)
- **MaxColorDeltaE** — CIE ΔE\*76 between the 5 dominant colors (catches palette drift)

On failure, a 3-panel side-by-side diff PNG (reference, actual, absolute-difference heatmap) is written under `bin/Debug/net10.0/fidelity-failures/{theme}_{name}.diff.png` for visual triage.

---

## Coding Conventions

| Rule | Detail |
|---|---|
| **Records** | Prefer `record` / `record struct` for immutable data types |
| **No `Base` suffix** | Abstract classes get descriptive names, not `XyzBase` |
| **DRY generics** | Use stacked base classes, where each layer adds the behaviour for one specific case: `Indicator` is the base of `CandleIndicator<T>` and `PriceIndicator<T>`, `ChartSeries` is the base of `OhlcSeries` and `DatasetSeries`, and `SeriesRenderer` holds the shared helpers |
| **Fluent API** | Public builders chain with `return this` — keep the API intuitive and discoverable |
| **No statics for shared behavior** | Prefer a generic base class with overrides over static utility methods |
| **Minimal error handling** | Only validate at system boundaries (user input, external APIs) |
| **No speculative abstractions** | Build exactly what the task requires |

---

## Adding a New Series

1. Pick the right base class: `ChartSeries` (generic), `XYSeries` (X/Y data), `OhlcSeries` (financial OHLC), `DatasetSeries` (multi-dataset distribution).
2. Add the class to `Src/MatPlotLibNet/Models/Series/` in the appropriate family folder. Implement `ISeriesSerializable.ToSeriesDto()` **and** a static `FromSeriesDto(Axes, SeriesDto)` factory on the series itself, following the Information Expert pattern: the series serializes *and* deserializes itself.
3. Add a renderer in `Src/MatPlotLibNet/Rendering/SeriesRenderers/` — use `ApplyAlpha()` for alpha conversions, `ApplyDownsampling()` for XY data.
4. Add a builder method to `AxesBuilder`.
5. Add tests in `Tst/MatPlotLibNet/`.
6. Register the discriminator in `SeriesRegistry.RegisterDefaults()` with one `Register("discriminator", MySeries.FromSeriesDto)` line; this gives the series JSON round-trip support. The registry is the only other file a new series kind touches for serialization, so there is no central switch that grows with every series.

## Adding a New Indicator

1. Pick the right base class: `CandleIndicator<T>` (needs OHLCV), `PriceIndicator<T>` (needs single price array), or `Indicator<T>` (other).
2. Add the class to `Src/MatPlotLibNet/Indicators/`.
3. Implement `Compute()` — use base helpers: `ComputeTrueRange()`, `ComputeTypicalPrice()`, `ComputeDonchianMid()`.
4. Implement `Apply()` — use base helpers: `PlotSignal()` for single lines, `PlotBands()` for band indicators, `MakeX()` for custom X coordinates.
5. Add a builder method to `AxesBuilder` — use `IsBarSlotContext()` for bar-chart offset.
6. Add tests in `Tst/MatPlotLibNet/Indicators/`.

---

## CI Checks

The repository has six GitHub Actions workflows. Three of them are the ones a contribution meets:

| Workflow | Trigger | What it does |
|---|---|---|
| `ci.yml` | Every push / PR | Restore, build, and run all test suites via `dotnet run` |
| `publish.yml` | `release: [published]` | Packs every package in `MatPlotLibNet.CI.slnf` and pushes them to NuGet. The package count is whatever the filter carries; a test checks that every packable project is published by some workflow |
| `release.yml` | `push: tags: v*` | Creates a GitHub Release with auto-generated notes |

The other three publish the documentation site (`pages.yml`), the MCP server to the MCP registry
(`publish-mcp-registry.yml`) and the Uno package (`push-uno.yml`).

The CI solution filter `MatPlotLibNet.CI.slnf` covers all cross-platform packages, including `MatPlotLibNet.Mcp`. `MatPlotLibNet.Maui` requires Windows runners and is packed by the platform job instead.

**Adding a new package:** you must add both the `Src/` and `Tst/` `.csproj` paths to `MatPlotLibNet.CI.slnf`, and add the test runner line to `publish.yml`, otherwise the package will never be packed or published.

---

## Per-Package Developer Guides

Each subpackage ships a `howTo.md` alongside its `README.md` in `Src/<Package>/`, covering integration patterns, gotchas, and advanced configuration (e.g. Blazor component lifecycle, SignalR hub wiring, MAUI graphics surface). Update it when changing that package's public API.

---

## Pull Request Guidelines

- Keep PRs focused on a single change.
- Include tests for all new functionality.
- Ensure all existing tests pass before opening the PR.
- Update `howTo.md` or `README.md` if the change affects the public API.
- Leave `<Version>` alone: the maintainer names the version and sets it in every `.csproj` and in the MCP manifest at once.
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
