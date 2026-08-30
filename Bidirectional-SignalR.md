# Bidirectional SignalR Interactive Charts

> Browser interactions mutate the authoritative server-side `Figure` (mutation events), get observed by user handlers (brush-select), or query the server for caller-specific responses (hover). Mutation events shipped in **v1.2.0**, notification events (with the first per-caller response mechanism in the library) in **v1.2.2**. Pure .NET, no JavaScript charting library, server stays the source of truth.

## Why

Before this, browser gestures (wheel-zoom, drag-pan, legend click) were handled client-side via an IIFE manipulating the SVG — the server never knew the zoom level. Every gesture now invokes a `ChartHub` method with a typed payload; the server mutates the authoritative `Figure` and pushes the updated SVG back through the existing publish fan-out. Multi-viewer sync falls out of the SignalR group membership `ChartHub.Subscribe` already installs.

## Architecture at a glance

```
┌─ browser ─────────────────────┐           ┌─ .NET server ─────────────────────────┐
│ SVG with embedded IIFE       │           │  ChartHub  ·  FigureRegistry            │
│ SvgSignalRInteractionScript  │           │  ┌──────────────────────────────────┐  │
│   wheel → OnZoom ────────────┼─── JS SR ──┼─→│ Publish(chartId, evt)            │  │
│   drag  → OnPan              │           │  │ ↓ Channel<FigureInteractionEvent>│  │
│   Home  → OnReset            │           │  │ ↓                                │  │
│   click → OnLegendToggle     │           │  │ ChartSession.DrainAsync (1 task) │  │
│                              │           │  │ ↓ evt.ApplyTo(figure)            │  │
│ DOM swap ← UpdateChartSvg ◄──┼──── SR ────┼──│ ↓ PublishSvgAsync                │  │
│                              │           │  └──────────────────────────────────┘  │
└──────────────────────────────┘           └───────────────────────────────────────┘
```

One channel per chart, one reader task per chart, structurally serial mutation — no `SemaphoreSlim`, no `lock`, no `ConcurrentBag`. Hub method latency is bounded by the channel write; rendering happens off the hub call stack. A burst of 50 wheel events in one reader tick coalesces into one re-render.

## Event hierarchy

Self-applying records, three tiers of stacked inheritance. A new interaction type is a new subclass — no switch, no visitor, no dispatcher registry.

```csharp
namespace MatPlotLibNet.Interaction;

// Tier 1 — root. Carries ChartId + AxesIndex, exposes an abstract mutator.
public abstract record FigureInteractionEvent(string ChartId, int AxesIndex)
{
    public abstract void ApplyTo(Figure figure);
    protected Axes TargetAxes(Figure figure) => figure.SubPlots[AxesIndex];
}

// Tier 2 — events that directly overwrite axis limits.
// Factored out because ZoomEvent and ResetEvent share the exact same mutation.
// ApplyTo is sealed so subclasses cannot accidentally diverge.
public abstract record AxisRangeEvent(
    string ChartId, int AxesIndex,
    double XMin, double XMax, double YMin, double YMax)
    : FigureInteractionEvent(ChartId, AxesIndex)
{
    public sealed override void ApplyTo(Figure figure)
    {
        var ax = TargetAxes(figure);
        ax.XAxis.Min = XMin; ax.XAxis.Max = XMax;
        ax.YAxis.Min = YMin; ax.YAxis.Max = YMax;
    }
}

// Tier 3 — concrete events.
public sealed record ZoomEvent(/* … */) : AxisRangeEvent(/* … */);
public sealed record ResetEvent(/* … */) : AxisRangeEvent(/* … */);

// Delta-based — different shape, sibling of AxisRangeEvent.
public sealed record PanEvent(string ChartId, int AxesIndex, double DxData, double DyData)
    : FigureInteractionEvent(ChartId, AxesIndex)
{
    public override void ApplyTo(Figure figure)
    {
        var ax = TargetAxes(figure);
        if (ax.XAxis.Min is double xMin && ax.XAxis.Max is double xMax)
        { ax.XAxis.Min = xMin + DxData; ax.XAxis.Max = xMax + DxData; }
        // … same for Y …
    }
}

public sealed record LegendToggleEvent(string ChartId, int AxesIndex, int SeriesIndex)
    : FigureInteractionEvent(ChartId, AxesIndex)
{
    public override void ApplyTo(Figure figure)
    {
        var ax = TargetAxes(figure);
        if (ax.Series[SeriesIndex] is ChartSeries s)
            s.Visible = !s.Visible;
    }
}
```

### Why self-applying records beat a static mutator or a visitor

- **SOLID-O**: a new event type is a new subclass, no existing code changes.
- **SOLID-L**: `AxisRangeEvent.ApplyTo` is `sealed override` — `ZoomEvent`/`ResetEvent` cannot diverge from axis-range semantics.
- **DRY**: the axis-limit mutation lives in exactly one place.
- **No statics**: everything is instance state, testable against a throwaway `Figure`, no DI container.

## Server side

Lives in `MatPlotLibNet.AspNetCore`.

### `FigureRegistry` (public)

```csharp
public sealed class FigureRegistry
{
    public FigureRegistry(IChartPublisher publisher);
    public void Register(string chartId, Figure figure);
    public ValueTask UnregisterAsync(string chartId);
    public bool Publish(string chartId, FigureInteractionEvent evt);
}
```

- Concrete class, no interface — YAGNI until a second implementation is needed.
- `ConcurrentDictionary<string, ChartSession>` inside.
- **No `TryGet(out Figure)`** — external callers cannot reach the raw figure or race the reader task. `Publish` is the only mutation path.
- Registered as a DI singleton by `services.AddMatPlotLibNetSignalR()`.

### `ChartSession` (internal)

One per registered chart. Owns an unbounded `Channel<FigureInteractionEvent>` with `SingleReader = true` and a background reader task that drains it:

```csharp
while (await reader.WaitToReadAsync(ct))
{
    var dirty = false;
    while (reader.TryRead(out var evt))
    {
        evt.ApplyTo(Figure);
        dirty = true;
    }
    if (dirty)
        await publisher.PublishSvgAsync(ChartId, Figure, ct);
}
```

The outer `WaitToReadAsync` wakes once per batch, the inner `TryRead` drains it, `PublishSvgAsync` fires once per batch — that's the coalescing. `DisposeAsync` completes the writer, cancels the reader, awaits shutdown.

### Hub methods

```csharp
public sealed class ChartHub : Hub<IChartHubClient>
{
    private readonly FigureRegistry _registry;
    public ChartHub(FigureRegistry registry) => _registry = registry;

    public Task Subscribe(string chartId)   => Groups.AddToGroupAsync(Context.ConnectionId, chartId);
    public Task Unsubscribe(string chartId) => Groups.RemoveFromGroupAsync(Context.ConnectionId, chartId);

    public void OnZoom(ZoomEvent evt)                 => _registry.Publish(evt.ChartId, evt);
    public void OnPan(PanEvent evt)                   => _registry.Publish(evt.ChartId, evt);
    public void OnReset(ResetEvent evt)               => _registry.Publish(evt.ChartId, evt);
    public void OnLegendToggle(LegendToggleEvent evt) => _registry.Publish(evt.ChartId, evt);
}
```

The four new methods are `void`, not `async Task` — the channel write is synchronous, so the hub call never awaits rendering. Subscribe/Unsubscribe are unchanged from v1.1.x.

## Notification events (v1.2.2)

v1.2.0/v1.2.1 events **mutate** the figure and trigger a re-render + broadcast. v1.2.2 adds two events that don't: `BrushSelectEvent` observes a Shift+drag rubber-band selection, `HoverEvent` queries the server for tooltip content at a cursor position. Both route to user-registered handlers on `ChartSession`; neither re-renders.

### Stacked hierarchy — the tier-2 split

A tier-2 abstract record for non-mutating events mirrors how `AxisRangeEvent` groups mutation events:

```csharp
public abstract record FigureNotificationEvent(string ChartId, int AxesIndex)
    : FigureInteractionEvent(ChartId, AxesIndex)
{
    public sealed override void ApplyTo(Figure figure) { /* intentionally empty */ }
}

public sealed record BrushSelectEvent(
    string ChartId, int AxesIndex,
    double X1, double Y1, double X2, double Y2)
    : FigureNotificationEvent(ChartId, AxesIndex);

public sealed record HoverEvent(
    string ChartId, int AxesIndex,
    double X, double Y,
    string? CallerConnectionId = null)
    : FigureNotificationEvent(ChartId, AxesIndex);
```

`sealed override` is load-bearing: notification events **cannot** override `ApplyTo` to mutate the figure. `ChartSession.DrainAsync` branches on a single `is FigureNotificationEvent` test — mutation events apply and publish, notification events just run their handler.

### Handler registration

A `Register` overload takes a `ChartSessionOptions` builder:

```csharp
var registry = app.Services.GetRequiredService<FigureRegistry>();
registry.Register("live-1", figure, opts => opts
    .OnBrushSelect(async evt =>
    {
        // Fire-and-forget observation — log, filter, trigger downstream work.
        Console.WriteLine($"User selected [{evt.X1}..{evt.X2}] × [{evt.Y1}..{evt.Y2}]");
    })
    .OnHover(async evt =>
    {
        // Request-response — return HTML fragment, delivered to originating caller only.
        var value = await LookupValueAtAsync(evt.X, evt.Y);
        return $"<b>{value:F3}</b> at ({evt.X:F1}, {evt.Y:F1})";
    }));
```

Both handlers run on the session's drain task — same single-reader guarantee, no locking needed. Brush-select is `Func<BrushSelectEvent, ValueTask>` (no return value); hover is `Func<HoverEvent, ValueTask<string?>>` — return `null` for "no tooltip".

### Caller-only response — `ICallerPublisher`

Hover targets a single client. Earlier versions broadcast everything via `Clients.Group(chartId)`; `ICallerPublisher.SendTooltipAsync(connectionId, chartId, html)` uses `Clients.Client(connectionId).ReceiveTooltipContent(...)` instead, keeping `ChartSession` independent of `IHubContext`. `HoverEvent.CallerConnectionId` is stamped server-side from `Context.ConnectionId` — clients cannot spoof another user's connection.

```csharp
public void OnHover(HoverEventPayload payload)
{
    var evt = new HoverEvent(
        payload.ChartId, payload.AxesIndex, payload.X, payload.Y,
        CallerConnectionId: Context.ConnectionId);
    _registry.Publish(evt.ChartId, evt);
}
```

Verified by `SignalRInteractionTestsV122.OnHover_ReturnsTooltip_ToCallerOnly_NotToOtherSubscribers` — two connected clients, only the hovering one gets `ReceiveTooltipContent`.

---

## Fluent opt-in

```csharp
var figure = Plt.Create()
    .WithTitle("Bidirectional demo")
    .Plot(xs, ys)
    .WithServerInteraction("live-1", i => i
        .EnableZoom()
        .EnablePan()
        .EnableReset()
        .EnableLegendToggle())
    .Build();

// equivalent, shorter:
var figure = Plt.Create()
    .Plot(xs, ys)
    .WithServerInteraction("live-1", i => i.All())
    .Build();
```

What `WithServerInteraction` does:

1. Sets `Figure.ChartId = "live-1"`.
2. Sets `Figure.ServerInteraction = true`.
3. For each opted-in event type, flips the matching `EnableZoomPan` / `EnableLegendToggle` flag — existing flag-checking code keeps working.
4. `SvgTransform.Render` branches on `ServerInteraction`: when `true` it emits `SvgSignalRInteractionScript` and skips the local `SvgInteractivityScript` / `SvgLegendToggleScript` — mutually exclusive, no double-handling.

`ServerInteractionBuilder` is a small public class with fluent `EnableZoom()` / `EnablePan()` / `EnableReset()` / `EnableLegendToggle()` / `All()` methods that return `this`.

## DI registration

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddMatPlotLibNetSignalR();   // v1.2.0: now also registers FigureRegistry

var app = builder.Build();
app.MapChartHub();                             // unchanged

// register a live figure
var registry = app.Services.GetRequiredService<FigureRegistry>();
registry.Register("live-1", figure);

app.Run();
```

## Browser-side dispatcher script

When `Figure.ServerInteraction == true`, `SvgTransform` emits `SvgSignalRInteractionScript` into the `<svg>` output — a single IIFE, marker token `mplSignalRInteraction`:

1. Discovers the JS-side `HubConnection` via `window.__mpl_signalr_connection`; a graceful no-op if not found.
2. Reads `data-chart-id` off the root `<svg>` element.
3. Wires listeners:
   - `wheel` → new x/y limits relative to cursor → `connection.invoke('OnZoom', { chartId, axesIndex: 0, xMin, xMax, yMin, yMax })`
   - `pointerdown` / `pointermove` / `pointerup` → data-space delta → `connection.invoke('OnPan', { chartId, axesIndex: 0, dxData, dyData })`
   - `keydown` `Home` → `connection.invoke('OnReset', { chartId, axesIndex: 0, xMin, xMax, yMin, yMax })` with initial limits baked in at render time
   - `click` on any ancestor with `data-series-index` → `connection.invoke('OnLegendToggle', { chartId, axesIndex: 0, seriesIndex })`

The host page creates the `HubConnection` and exposes it as `window.__mpl_signalr_connection`:

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/microsoft-signalr/8.0.0/signalr.min.js"></script>
<script>
    const conn = new signalR.HubConnectionBuilder()
        .withUrl('/charts-hub')
        .withAutomaticReconnect()
        .build();
    window.__mpl_signalr_connection = conn;
    conn.on('UpdateChartSvg', (id, svg) => {
        if (id === 'live-1') document.getElementById('host').innerHTML = svg;
    });
    conn.start().then(() => conn.invoke('Subscribe', 'live-1'));
</script>
```

Re-expose the connection on the global in your `UpdateChartSvg` callback if you replace the SVG DOM wholesale — the script re-runs on every mount.

## Samples

Two runnable samples ship with v1.2.0:

### `Samples/MatPlotLibNet.Samples.AspNetCore`

Bare ASP.NET Core + static HTML page: builds a 200-point sinusoid figure, `.WithServerInteraction("live-1", i => i.All())`, registers it, serves `/api/chart/live.svg`, loads `@microsoft/signalr` from CDN. ~150 LOC total, no Blazor/Razor dependency.

```
dotnet run --project Samples/MatPlotLibNet.Samples.AspNetCore
# → http://localhost:5000
```

### `Samples/MatPlotLibNet.Samples.Blazor/Components/Pages/Interactive.razor`

Blazor equivalent at route `/interactive`. Uses raw `<div>` + `<script>` + JS-side SignalR rather than `MplLiveChart`, since the bidirectional path needs a shared `window.__mpl_signalr_connection`. Demonstrates `Dispose` via `UnregisterAsync`.

## `ChartSubscriptionClient` lifecycle (v1.13.0 fix)

`ChartSubscriptionClient` (`MatPlotLibNet.Blazor`) wraps a SignalR `HubConnection`, subscribing to `UpdateChartSvg` / `UpdateChart` — what `MplChart` / `MplLiveChart` use under the hood. v1.13.0 fixed two lifecycle bugs and clarified a third:

- **Double-connect is now safe.** A second `ConnectAsync` call used to silently orphan the prior `HubConnection`, which (with `WithAutomaticReconnect`) kept reconnecting forever. `ConnectAsync` now tears down any existing connection (`DisposeCurrentHubAsync`) first.
- **Subscription tokens are tracked, not discarded.** `On(...)` handler registrations are captured as `IDisposable` tokens and disposed on teardown.
- **Teardown races are observable, not silent.** A `HubConnection.DisposeAsync()` throw during a race is now caught and reported via `ChartDiagnostics.Emit(...)` — `Dispose`/`DisposeAsync` still never throws.
- **Shared-client note — `MplLiveChart` no longer disposes an injected client.** The optional `Client` parameter (`IChartSubscriptionClient?`) lets `MplLiveChart.DisposeAsync()` dispose only the client it created itself. Pass your own instance to share one connection across components.

## Testing

- **`Tst/MatPlotLibNet/Interaction/FigureInteractionEventTests.cs`** — 13 tests: each event's `ApplyTo`, abstractness guards, inheritance shape, record equality, `PanEvent` null-limit no-op.
- **`Tst/MatPlotLibNet.AspNetCore/FigureRegistryTests.cs`** — 7 tests with a fake `IChartPublisher`: unknown-chart publish returns false, single-event mutation + publish, burst coalescing (50 events → bounded publishes), mixed event order, `UnregisterAsync` shutdown, legend-toggle flip.
- **`Tst/MatPlotLibNet.AspNetCore/SignalRInteractionTests.cs`** — 4 real-SignalR round-trip tests (`TestServer` + `HubConnectionBuilder`, no mocks), one per hub method.
- **`Tst/MatPlotLibNet/Rendering/Svg/SvgSignalRInteractionScriptTests.cs`** — 6 tests: script emission toggle, `data-chart-id` attribute, local scripts suppressed when the dispatcher takes over.
- **`Tst/MatPlotLibNet/Builders/FigureBuilderServerInteractionTests.cs`** — 9 tests: flag routing, chaining, default off-state, `ServerInteractionBuilder` return-this semantics.

**Test totals as of v1.3.0:** 4 028 green across 11 test projects — core 3 647, Fidelity 146, Skia 40, Avalonia 8, Uno 8, MAUI 27, Blazor 22, AspNetCore 36, Interactive 28, GraphQL 12, DataFrame 54.

## What shipped after v1.2.0

| Item | Status | Version |
|---|---|---|
| Brush-select + hover round-trip | Done | v1.2.2 — see [Notification events](#notification-events-v122) above |
| Native controls (Avalonia 12 + Uno) | Done | v1.3.0 — see [[Interactive Controls]] |
| 3-D round 2 (6 new series) | Done | v1.3.0 — see [[Chart Types]] |
| MathText completion | Done | v1.3.0 — see [[Advanced]] |
| Server-mode adapter for native controls | Done | v1.3.0 — `.WithServerInteraction(hubConnection)` |
| Legend toggle in native controls | Done | v1.3.0 — `LegendToggleModifier` hit-testing |
| Rubber-band selection visual | Done | v1.3.0 — `BrushSelectState` overlay |
| Hover tooltip in native controls | Done | v1.3.0 — `NearestPointFinder` local lookup |

### Still deferred

- **Pluggable `IFigureInteractionHandler`** — a per-chart handler interface beyond the built-in six `IInteractionModifier` implementations. v1.2.2 added per-chart callbacks via `ChartSessionOptions` instead.
- **Multi-viewer sync as a designed feature** — today it's a side-effect of SignalR group fan-out with last-writer-wins. A real story needs per-viewer interaction cursors and conflict resolution.

See [[Roadmap]] for the full list.
