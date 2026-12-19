# River

Carve a river, stream, canal or canyon. Draw the course as points, or drop one source and let
the water find its own way downhill. The tool cuts the channel, shapes the banks, fills the
water and scatters blueprints along it.

## Quick start

1. Load `River Example` or `Canyon Example` from the presets.
2. Right-click to place points. Two are enough for a preview.
3. On the **Course** tab, pick `Height` first:
   - **Exact Y**: the water sits where you placed the points, and ground is built up to meet it.
   - **Drop To Ground**: points drop onto the terrain, and ground is only ever cut away.
4. Set `Width` and `Depth` on **Channel**, then press `Enter`.

### From a source

Turn on `Generate`, right-click to drop a source, and the tool traces the river downhill, wider
where more water collects. Then:

- `Place` (or `Enter`) builds it as traced.
- `Edit` turns the trace into normal points you can move.

| Setting | What it does |
|---|---|
| `Radius` | How far around the source the terrain is read. Raise it if the river stops at the edge. |
| `Smoothing` | Higher follows the valley, 0 follows every bump. |
| `Max Grade`, `Slope`, `Uphill` | How the route handles steep ground. Raise `Uphill` for rivers, set it to 0 for roads. |
| `Length`, `Stop At Water` | Where the river ends: after a distance, or at a sea, lake or river. |
| `Tolerance`, `Spacing` | How many points the trace becomes. Low tolerance keeps every bend. |
| `Flow Width` | Sizes each point by how much water reaches it, from `Source` to `Mouth`. |

The status line shows the length and why the river ended.

## Tabs

| Tab | What to look at |
|---|---|
| **Water** | `Dry Bed` turns it into a gully or canyon tool. `Merge` flows into existing water, `Feather` turns the shore into a beach, `Drain` removes ponds the river cuts through. `Headroom` and `Open Sky` clear space above. |
| **Course** | `Height` (see above). `Surface`: **Continuous** slopes smoothly, **Level Pools** steps down in flat pools. Use `Pools` and `Waterfalls` if the steps get too tall. `Downhill` stops the water from ever climbing. |
| **Terrain Limits** | `Max Raise` / `Max Lower` cap how far ground may move. `Contain` raises banks so water never stands above ground. `Match Terrain` fills built-up ground with the local block. |
| **Channel** | `Width`, `Depth`, `Taper` from start to end, and the `Bed Profile` (Flat, V, U, Parabola). |
| **Banks** | Bank `Width`, `Height`, `Slope` and `Blend`, plus `Smoothing` to remove stair-steps. |
| **Variation** | One noise field that wobbles width, depth and banks. `Per Axis` sets a separate scale for X, Y and Z. |

Under the tabs, **Points** shows overrides for the selected point (width, depth, banks, height),
and **Blueprints** has three scatter groups: on the bed, in the shallows, and on the shore.

Every block mix (bed, bank, shore, substrate) can be emptied. The river then only moves ground
without changing what it's made of.

## Tips

- Pick `Height` before tuning anything else. It changes what every other number does.
- Pools that don't connect mean the step is taller than the channel is deep. Raise `Pools` or
  turn on `Waterfalls`.
- `Smooth` (on the Water tab) is visual only. Minecraft levels the water again when the chunk
  updates.
- Presets don't store points or the source.

## Keys

| Key | What it does |
|---|---|
| `Right mouse` | Add a point, or drop/move the source |
| `Left mouse` | Select or drag a point (Ctrl/Cmd adds to the selection) |
| `Extrude` | Extrude the selected point |
| `Enter` | Build the river |
| `Delete` | Delete the selected point, or clear everything if none is selected |
| `Escape` | Deselect |

See also: [Erosion](erosion.md) lets water choose the route across a whole slope.
