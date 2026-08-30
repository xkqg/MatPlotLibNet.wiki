# Roadmap

Releases are **community-driven** — there is no fixed feature plan. Open a
[Discussion](https://github.com/xkqg/MatPlotLibNet/discussions) or an
[Issue](https://github.com/xkqg/MatPlotLibNet/issues) with what is missing for your use case; that is what steers
the next one.

The ongoing cadence is: bug fixes, documentation polish, and listening.

## Release history

Every release, with its migration notes, lives in the
[CHANGELOG](https://github.com/xkqg/MatPlotLibNet/blob/main/CHANGELOG.md) — the single source, kept next to the
code it describes. A one-paragraph summary of the newest releases is on the
[README](https://github.com/xkqg/MatPlotLibNet#-whats-next).

## Ideas parked

These are wanted but unscheduled — say so on an issue if one blocks you and it moves up:

- **Streaming variants of the non-classical indicators** — all 36 are streaming-capable; the streaming tier is
  not built yet.
- **Rolling-window Transfer Entropy** — the time-series form of the scalar TE that ships today.
- **Kraskov–Stögbauer–Grassberger Transfer Entropy** — continuous-variable estimator, more accurate than
  binning, heavy to implement.
- **Conditional Transfer Entropy** — controlling for a third variable.
- **Skia glyph-path provider for `SvgRenderContext`** — already wired through `ChartServices.GlyphPathProvider`;
  needs a Skia test fixture to drive the glyph-emit paths.
- **WPF in the CI matrix** — needs the Windows targeting pack on the Linux runner; today it builds with
  `EnableWindowsTargeting=true`.

## Not planned

- **Full TeX / LaTeX rendering** — the MathText parser covers the common cases; a bundled TeX engine is out of
  scope.
- **GPU acceleration** — the SVG renderer is CPU-bound by design; SkiaSharp carries the raster workloads.
