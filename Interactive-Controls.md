# Interactive Controls

Native chart controls for **Avalonia 12** and **Uno Platform** (WinUI 3) with 10 interaction modifiers â€” no browser, no WebView, no SignalR required.

> **All listed interactions are enabled in one switch** (`FigureBuilder.WithBrowserInteraction()`
> in browser hosts; the Avalonia / Uno / WPF controls' `IsInteractive` property in native hosts).
> The library decides which scripts/handlers to wire per chart and which to omit. There is no
> per-feature toggle for the user to manage.

## Interaction Gestures (v1.4.1, legend drag added v1.7.2 Phase S)

| Gesture | Modifier | What it does |
|---|---|---|
| Left drag | (none) | Pan axes |
| Scroll wheel | (none) | Zoom in/out |
| Right drag | (on 3D axes) | Rotate 3D camera |
| Ctrl + left drag | | Rectangle zoom â€” draw box, release zooms |
| Shift + left drag | | Brush select â€” draw rectangle, fires event |
| Alt + left drag | | Span select â€” horizontal X-range selection |
| Double-click | | Reset axes to auto-scale |
| Arrow keys | (on 3D axes) | Rotate Â±5Â° azimuth/elevation |
| Home | (on 3D axes) | Reset camera to default (30Â°, -60Â°) |
| Home / Escape | (on 2D axes) | Reset axes |
| Click legend item | | Toggle series visibility (or `Enter` / `Space` for keyboard) |
| **Press-and-hold legend item, drag, release** | | **Reposition the legend group** (v1.7.2 Phase S; client-only, lost on server re-render) |
| Hover | | Show nearest-point tooltip |
| Mouse move | (passive) | Crosshair lines at data coordinates |

## Quick start

### Avalonia

```bash
dotnet add package MatPlotLibNet.Avalonia
```

```xml
<local:MplChartControl Figure="{Binding MyFigure}" IsInteractive="True" />
```

### Uno Platform

```bash
dotnet add package MatPlotLibNet.Uno
```

```xml
<local:MplChartElement Figure="{x:Bind MyFigure}" IsInteractive="True" />
```

## Architecture

The managed interaction layer lives entirely in the **zero-dependency core package** (`MatPlotLibNet`). Platform controls translate native pointer/keyboard events into neutral `PointerInputArgs` / `ScrollInputArgs` / `KeyInputArgs` records, then delegate to `InteractionController`.

```
Native event (Avalonia / Uno / WinUI)
    â”‚
    â–¼
AvaloniaInputAdapter / UnoInputAdapter   â† platform-specific, ~30 lines each
    â”‚
    â–¼
InteractionController                    â† core, composes 6 modifiers
    â”‚
    â–¼
IInteractionModifier (first match wins)  â† core, one per gesture
    â”‚
    â–¼
FigureInteractionEvent                   â† core, same hierarchy as SignalR path
    â”‚
    â–¼
evt.ApplyTo(figure)  â†’  InvalidateVisual()   â† local mode (default)
    or
Action<FigureInteractionEvent> sink           â† server mode (opt-in)
```

### Controller

`InteractionController` is the central dispatcher. Two factory methods:

| Factory | Mode | Use case |
|---|---|---|
| `CreateLocal(figure, layout)` | Local | In-process mutation, control repaints automatically |
| `Create(figure, layout, sink)` | Custom | Forward events to SignalR, logging, or any `Action<FigureInteractionEvent>` |

### Modifiers (priority order)

| # | Modifier | Gesture | Event | Guard |
|---|---|---|---|---|
| 1 | `LegendToggleModifier` | Click on legend item | `LegendToggleEvent` | Hit-test in legend bounds |
| 2 | `ResetModifier` | Double-click or Home / Escape | `ResetEvent` | `ClickCount >= 2` or key match |
| 3 | `BrushSelectModifier` | Shift + left-drag | `BrushSelectEvent` | `Button == Left && Shift` |
| 4 | `PanModifier` | Left-drag (no Shift) | `PanEvent` | `Button == Left && !Shift` |
| 5 | `ZoomModifier` | Scroll wheel | `ZoomEvent` | Scroll inside plot area |
| 6 | `HoverModifier` | Mouse move, no button | `HoverEvent` | `Button == None` in plot area |

First matching modifier wins. Modifiers 1â€“4 are mutually exclusive (only one captures at a time). Modifiers 5â€“6 are passive (process independently).

### ChartLayout

`ChartLayout` converts pixel positions to data-space coordinates. Built from `ChartRenderer.ComputeLayout()` after each render pass.

| Method | Purpose |
|---|---|
| `HitTestAxes(pixelX, pixelY)` | Which subplot contains the point? |
| `PixelToData(pixelX, pixelY, axesIndex)` | Convert pixel â†’ data coordinates |
| `GetDataRange(axesIndex)` | Current axis limits (XMin, XMax, YMin, YMax) |
| `HitTestLegendItem(pixelX, pixelY, axesIndex)` | Which legend entry was clicked? |

### Event hierarchy

```
FigureInteractionEvent (abstract)
â”œâ”€â”€ AxisRangeEvent (abstract, sealed ApplyTo)
â”‚   â”œâ”€â”€ ZoomEvent        â† sets axis limits
â”‚   â””â”€â”€ ResetEvent       â† restores original limits
â”œâ”€â”€ PanEvent             â† translates axis limits by delta
â”œâ”€â”€ LegendToggleEvent    â† flips series visibility
â””â”€â”€ FigureNotificationEvent (abstract, sealed no-op ApplyTo)
    â”œâ”€â”€ BrushSelectEvent â† rectangular selection (fire-and-forget)
    â””â”€â”€ HoverEvent       â† data-space position (fire-and-forget)
```

**Mutation events** (ZoomEvent, PanEvent, ResetEvent, LegendToggleEvent) modify the figure and trigger a repaint. **Notification events** (BrushSelectEvent, HoverEvent) observe without mutating â€” `ApplyTo` is sealed empty.

## Custom event sink (server mode)

For SignalR-connected charts, construct the controller with a custom sink:

```csharp
var ctrl = InteractionController.Create(figure, layout, evt =>
{
    hubConnection.SendAsync("ApplyEvent", evt);
});
```

Or use the built-in extension method:

```csharp
chartControl.WithServerInteraction(hubConnection);
```

## Rubber-band visual

During a Shift+left-drag (brush select), a semi-transparent blue rectangle is drawn on the chart surface showing the current selection area. The rectangle is rendered directly on the Skia canvas after the chart, using the `BrushSelectState` exposed by the controller.

## Hover tooltip

When hovering over data in an interactive chart, a tooltip appears showing the nearest data point's series name and coordinates. The `NearestPointFinder` searches all visible series within a configurable pixel distance (default: 20px) and returns the closest match.

## Platform details

### Avalonia (`MplChartControl`)

- Inherits `Control`; renders via `ICustomDrawOperation` â†’ `ISkiaSharpApiLeaseFeature.Lease().SkCanvas`
- `AffectsRender<MplChartControl>(FigureProperty)` â€” auto-invalidates on `Figure` change
- Layout update marshalled to UI thread via `Dispatcher.UIThread.Post()`
- Targets `.NET 10` + `.NET 8`; requires `Avalonia 12.*` with Skia backend

### Uno (`MplChartElement`)

- Inherits `SKCanvasElement`; `RenderOverride(SKCanvas, Size)` hands the canvas directly
- `DependencyProperty` for `Figure` and `IsInteractive`
- Layout update marshalled via `DispatcherQueue.TryEnqueue()`
- Targets Windows 10 19041+, Android 21+, iOS 15+, macCatalyst 15+

## See also

- [[Package-Map]] â€” all 11+ packages at a glance
- [[Roadmap]] â€” shipped and planned releases
- [MatPlotLibNet.Avalonia README](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Avalonia/README.md)
- [MatPlotLibNet.Uno README](https://github.com/xkqg/MatPlotLibNet/blob/main/Src/MatPlotLibNet.Uno/README.md)
