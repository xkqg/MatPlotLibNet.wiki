# Migrating to 1.32.0

1.32.0 builds every package for .NET 10 and no older runtime. This page says what that means for a project on another runtime and what to
check in one on .NET 10 or .NET 11. For everything else that changed, read the
[changelog](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md).

## Which version you take

| Your project runs on | Take |
|---|---|
| .NET 10 or .NET 11 | 1.32.0 |
| .NET 8 or .NET 9 | stay on 1.31.1, the last release that builds for .NET 8 |

.NET 8 and .NET 9 are out of support, and .NET 10 is the supported runtime, so 1.32.0 offers no `net8.0` build. A project on .NET 8
cannot use 1.32.0: pin `1.31.1` until the project moves to .NET 10. The Windows packages target
`net10.0-windows10.0.19041.0` (`MatPlotLibNet.Wpf`), and a project that names its own target framework names that one.

## What to check on .NET 10

Nothing is removed or renamed. Three calls behave differently, and each is said by name:

1. **`FibonacciRetracement.Levels`** is a read-only list instead of a writable array. Reading it (`Levels[0]`, `foreach`) compiles as before;
   a program that wrote into it has to keep its own copy.
2. **A save to a format nobody writes** (`Save("chart.jpg")`) is refused with `MPL0026` and names the formats that are written. It used
   to write an SVG document under that name.
3. **Two arrays that pair and differ in length** are refused in one sentence that names both and their counts, with `MPL0028` in the
   `HelpLink`. It is still an `ArgumentException`; only a program that compared the old message text has to change.

## What is new, and optional

- **`MatPlotLibNet.Web`** is one package for a web app: it depends on the core, `MatPlotLibNet.AspNetCore` and `MatPlotLibNet.Blazor` at one
  version, so a project can name one package instead of three. It does not carry `MatPlotLibNet.Skia`, which a project that wants a PNG
  or a PDF adds itself. See the [[Package Map]].
- **Templates**: `dotnet new install MatPlotLibNet.Templates`, then `dotnet new mpl-console`, `mpl-wpf`, `mpl-blazor` or `mpl-blazor-live`.
- **Diagnostics with an id**: every reason the library speaks has an id from `MPL0001` to `MPL0028`, on `ChartDiagnostic.Id` and in the
  `HelpLink` of an exception.
