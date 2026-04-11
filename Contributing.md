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

Tests use **xUnit v3** compiled as .NET 10 executables. Use `dotnet run`, not `dotnet test`:

```bash
# Run tests for the core package
cd Tst/MatPlotLibNet
dotnet run

# Run tests for the Skia package
cd Tst/MatPlotLibNet.Skia
dotnet run
```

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
2. Add the class to `Src/MatPlotLibNet/Models/Series/` in the appropriate family folder.
3. Add a renderer in `Src/MatPlotLibNet/Rendering/SeriesRenderers/` — use `ApplyAlpha()` for alpha conversions, `ApplyDownsampling()` for XY data.
4. Add a builder method to `AxesBuilder`.
5. Add tests in `Tst/MatPlotLibNet/`.
6. Register the series in `SeriesRegistry` for JSON round-trip support.

## Adding a New Indicator

1. Pick the right base class: `CandleIndicator<T>` (needs OHLCV), `PriceIndicator<T>` (needs single price array), or `Indicator<T>` (other).
2. Add the class to `Src/MatPlotLibNet/Indicators/`.
3. Implement `Compute()` — use base helpers: `ComputeTrueRange()`, `ComputeTypicalPrice()`, `ComputeDonchianMid()`.
4. Implement `Apply()` — use base helpers: `PlotSignal()` for single lines, `PlotBands()` for band indicators, `MakeX()` for custom X coordinates.
5. Add a builder method to `AxesBuilder` — use `IsBarSlotContext()` for bar-chart offset.
6. Add tests in `Tst/MatPlotLibNet/Indicators/`.

---

## Pull Request Guidelines

- Keep PRs focused on a single change.
- Include tests for all new functionality.
- Ensure all existing tests pass before opening the PR.
- Update `howTo.md` or `README.md` if the change affects the public API.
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

By contributing, you agree that your contributions will be licensed under the [LGPL-3.0 License](https://github.com/xkqg/MatPlotLibNet/blob/main/LICENSE).
