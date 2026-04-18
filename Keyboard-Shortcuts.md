# Keyboard Shortcuts

Reference table for every keyboard shortcut exposed by MatPlotLibNet's browser-side interaction scripts. Each row lists the key, the interaction it drives, the script that handles it, and the matplotlib equivalent (where one exists).

Enable the relevant script via `FigureBuilder.WithZoomPan()`, `.WithBrowserInteraction()`, `.WithLegendToggle()`, `.WithTreemapDrilldown()`, etc. See [Home](Home) for the one-call convenience.

## 2D charts — `SvgInteractivityScript`

| Key | Action | matplotlib parity |
|---|---|---|
| `+` / `=` | Zoom in (10 %) | `NavigationToolbar2` (via toolbar, not default keymap) |
| `-` | Zoom out (10 %) | `NavigationToolbar2` |
| `Arrow Left/Right/Up/Down` | Pan by ~20 data-units of viewBox | — (matplotlib relies on drag) |
| `Home` | Reset to original viewBox | matplotlib: `h, r, home` all map to Home |
| Double-click (mouse) | Reset to original viewBox | matplotlib: home button |
| Hold `x` then drag | Pan locked to X axis | matplotlib `_base.py:format_deltas` — same key |
| Hold `y` then drag | Pan locked to Y axis | matplotlib `_base.py:format_deltas` — same key |

Wheel, pinch, pan and reset are all detailed in [Interactive Controls](Interactive-Controls).

## 3D charts — `Svg3DRotationScript`

| Key | Action | matplotlib parity |
|---|---|---|
| `Arrow Left/Right` | Rotate azimuth by ∓5° | matplotlib axes3d — same direction |
| `Arrow Up/Down` | Rotate elevation by ±5° | matplotlib axes3d — same direction |
| `+` | Decrease camera distance by 0.5 (zoom in) | — (matplotlib 3D has no default keymap) |
| `-` | Increase camera distance by 0.5 (zoom out) | — |
| `Home` | Reset `elevation` / `azimuth` / `distance` to initial | matplotlib axes3d home |
| Drag (pointer) | Rotate camera; full-axes drag = 180° | matplotlib axes3d `_on_move` (Phase B.2) |
| Wheel | Change camera distance (always works — Phase F.3) | — (matplotlib 3D) |

## Legend items — `SvgLegendToggleScript`

| Key | Action | WCAG |
|---|---|---|
| `Enter` | Toggle series visibility (same as click) | 2.1.1 Level A |
| `Space` | Toggle series visibility (same as click) | 2.1.1 Level A |

Each legend badge also carries `role="button"`, `tabindex="0"`, and toggles `aria-pressed` so assistive tech announces state changes.

## Rich tooltips — `SvgCustomTooltipScript`

| Key | Action |
|---|---|
| `Tab` (focus) | Move to next tooltip target; tip appears at element bounds |
| `Shift+Tab` (focus) | Move to previous tooltip target |
| `Blur` (Tab away) | Hides tooltip |

Focus positioning honours `getBoundingClientRect()` (Phase 12 of v1.7.2 plan) — keyboard focus no longer jumps the tip to `(0, 0)`.

## Selection (Shift-drag brush) — `SvgSelectionScript`

| Key | Action |
|---|---|
| `Shift + pointerdown`→`pointermove`→`pointerup` | Create selection rectangle, emit `mpl:selection` `CustomEvent` with `{x1, y1, x2, y2}` payload |
| `Escape` (during drag) | Cancel selection — rectangle removed, **no event dispatched** |

## Treemap drilldown — `SvgTreemapDrilldownScript`

| Key | Action |
|---|---|
| `Enter` / `Space` (on focused tile) | Drill in — animate `viewBox` to tile bounds; push onto drill stack |
| `Escape` | Pop drill stack one level; animate back to parent bounds |
| (Hint) "Press Esc to zoom out" text appears inside SVG whenever the stack is non-empty |

Transition duration is themable via `WithInteractionTheme(new InteractionTheme(TreemapTransitionMs: 600))` — the script reads `data-mpl-treemap-transition-ms` attribute on the SVG and honours it (Phase G.6 fix).

## Sankey hover — `SvgSankeyHoverScript`

| Key | Action |
|---|---|
| `Tab` → focus a node | Emphasise upstream + downstream reachable links (keyboard parity with mouse hover) |
| `Shift+Tab` → blur | Restore all links to their base opacity |

Every node rect receives `tabindex="0"` so the focus chain walks the graph.

## SignalR server-routed (`WithServerInteraction(...)`) — `SvgSignalRInteractionScript`

All of the 2D shortcuts above are intercepted and forwarded to the SignalR hub as `OnZoom` / `OnPan` / `OnReset` / `OnLegendToggle` / `OnBrushSelect` / `OnHover` invocations. The hub mutates the server-side figure and pushes the updated SVG back to all connected clients. See [Bidirectional SignalR](Bidirectional-SignalR).

## Accessibility notes

- Every interactive element receives `role="button"`, `tabindex="0"`, and an `aria-label` appropriate to its context. Enter / Space activate as expected per WCAG 2.1.1 Level A.
- The 3D `<g class="mpl-3d-scene">` also carries `tabindex="0"` so keyboard users can rotate it with arrows + reset with Home after tabbing to it.
- The tooltip `<div>` has `role="tooltip"` and `aria-live="polite"` so screen readers announce content on hover and focus.
- See also [Accessibility](Accessibility) for the broader a11y contract.
