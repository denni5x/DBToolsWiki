# BP→Path

Scatter blueprints along a curve: fence posts, street lamps, trees along a river, arches over a
path.

## Quick start

1. Add blueprints with `Add`, or `Add Clipboard` for what you just copied.
2. Right-click to start the path, then add and drag points.
3. Set `Distance`, the gap between placements.
4. `Paste (Enter)`.

Or load a preset. It brings back the settings and the blueprint list, but not the points.

## Settings

### Spacing and variety

| Setting | What it does |
|---|---|
| `Distance` | Gap along the curve. Scroll over it to nudge. |
| `Randomize` | Turns `Distance` into a min–max range, with a random gap for each placement. |
| `Order` | `Chance Based` picks by weight. `Alternating` cycles 1, 2, 3, 1, 2, 3, which suits paving or sleepers. |
| `Random Yaw`, `Random X/Z Flip` | Random turn and mirror for each placement. Good for rocks and bushes. |

### Direction

| Setting | What it does |
|---|---|
| `Orient` | Turns each blueprint to face along the path. Leave it off for round things like rocks. |
| `Free Rotation` | Bends each blueprint smoothly with the path's heading, slope and roll, instead of 90° steps. |
| `Roll` (per point) | Banks the blueprints around the path at the selected point. |

### Ground

| Setting | What it does |
|---|---|
| `Extend to Ground` | Stretches each blueprint down to the ground. For walls and pillars. |
| `Ground Snap` | Moves each blueprint up or down onto the ground without stretching. For trees and props. |
| `Contact` | With `Ground Snap`, rests each blueprint on its own lowest blocks, so an arch over a hump stands on both feet. |
| `Align` / `Max Tilt` | Tilts each blueprint to the slope under it, up to `Max Tilt`. |

### Placing

`Place` set to **Deferred** gives every placement its own handle before anything is written.
Drag a placement to move it, or drag its ring to turn it, then `Confirm`. The 64 nearest have
handles.

## Tips

- `Roll` and `Align` drop block entities such as chests and signs.
- `Distance` is a fixed gap. Swapping in a bigger blueprint can make them overlap.

## Keys

| Key | What it does |
|---|---|
| `Right mouse` | Start or extend the path |
| `Left mouse` | Select or drag a point |
| `Extrude` | Extend the path |
| `Enter` | Paste |
| `Delete` | Remove the selected point, or the whole path if none is selected |
| `Escape` | Deselect the point |

See also: [BP→Shape](bp-to-shape.md) for shapes, [Biome Brush](biome-brush.md) for scattering
over an area.
