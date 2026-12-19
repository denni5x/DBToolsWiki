# Erosion

Paint where the rain falls. The water runs downhill, cuts channels, and leaves fans of sediment
and scree where it slows down.

## Quick start

1. Load a preset: `Basic Erosion`, `Full Erosion` or `Green Hills`.
2. Right-click and paint **along the ridge**, where the water starts, not the slope you want
   changed. The erosion happens downhill of the stroke.
3. Wait a moment. A rough result appears right away and sharpens over about a second.
4. Adjust settings. The same stroke re-runs, and nothing is written yet.
5. `Enter` to apply.

`From Selection` uses the top of Axiom's selection as the water source instead of a stroke.
`Instant` applies on release.

## Settings

### Brush

| Setting | What it does |
|---|---|
| `Mode` | `Paint` adds water source, `Erase` removes it |
| `Strength` | How much water a stroke paints, relative to `Amount` |

### Erosion

| Setting | What it does |
|---|---|
| `Amount` | Water per painted column. More cuts deeper and joins channels. It's also what makes the run slow, so raise it last. |
| `Depth` | How deep a channel cuts. Around 0.05 gives channels. Past about 0.2 everything becomes a trench. |
| `Width` | How wide one stream cuts. 2–3 gives visible channels, 0 gives thin grooves. |
| `Reach`, `Lifetime` | How far the water may travel. Raise both for longer channels. |
| `Relief` | Spares raised bumps and ribs, so the slope stays rocky instead of being worn smooth. |
| `Droplets` (folded) | Fine-tuning: `Pickup`, `Settling`, `Straightness`, `Gravity`, `Evaporation`, `Uphill`, `Seed`. |

### Slopes and shaping

| Setting | What it does |
|---|---|
| `Angle` | The steepest slope loose ground holds. Steeper ground slumps into scree. |
| `Passes` | How far slumped material slides. 0 turns slumping off. |
| `Max Cut` / `Max Fill` | Caps how far one column may move. |
| `Feather` | Fades the result out at the edges, so it blends into untouched terrain. |
| `Clear Plants` | Removes plants and snow left floating above a cut. |

### Colouring

Colouring changes only blocks, never the terrain's shape. Each part takes its own block mix and
`Layers` depth.

| Part | Where it lands |
|---|---|
| `Sediment` | The fans where water dropped its load. Off, they copy the column's top block. |
| `Scree` | Where loose ground slid to rest. Needs `Passes` above 0. |
| `Bare Rock` | Faces steeper than `Slope`. Keep `Layers` deep so dirt doesn't show on cliffs. |
| `Water Courses` | Where the most water ran. Works even with no erosion, as a drainage preview. |

### Scatter

Places blueprints using one of the run's maps: on scree, along water courses, on bare rock, and
so on. `Threshold` keeps them to the core of that map. Scree and Bare Rock need their Colouring
on.

## Tips

- If nothing changes, raise `Amount` or `Depth`. The status line says so too.
- `Enter` clears the painted area so the next run doesn't erode the same ground twice.
- With a painted area up, Undo clears it. Otherwise it's Axiom's undo, and one undo takes back
  the whole erosion.
- The area is capped at 768 blocks a side.

## Keys

| Key | What it does |
|---|---|
| `Right mouse` | Paint the water source |
| `Enter` | Apply |
| `Delete` | Clear the painted area |
| `Undo` | Clear the painted area, or Axiom's undo if nothing is painted |
| `Escape` | Cancel the stroke |

See also: [River](river-tool.md) for a single river along a course you choose.
