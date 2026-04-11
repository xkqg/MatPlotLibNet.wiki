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
| **DRY generics** | Use generic base classes with constrained type parameters rather than duplicating logic |
| **Fluent API** | Public builders chain with `return this` — keep the API intuitive and discoverable |
| **No statics for shared behavior** | Prefer generic base + overrides over static utility methods |
| **Minimal error handling** | Only validate at system boundaries (user input, external APIs) |
| **No speculative abstractions** | Build exactly what the task requires |

---

## Adding a New Series

1. Add the record to `Src/MatPlotLibNet/Series/` following the existing pattern.
2. Add a renderer in `Src/MatPlotLibNet/Rendering/Series/`.
3. Add a builder method to `AxesBuilder`.
4. Add tests in `Tst/MatPlotLibNet/Series/`.
5. Register the series in `SeriesRegistry` for JSON round-trip support.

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
