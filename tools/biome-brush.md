# Biome Brush

Paint an area, then stack layers of blocks, blueprints and plants on it. Tune everything live
before a single block is written.

## Quick start

1. Load a preset, or build a stack with `+ Terrain`, `+ Objects` and `+ Plants`.
2. Right-click to paint. The result appears as you go.
3. Adjust any layer. The whole painted area updates, and nothing is written yet.
4. `Enter` to apply. The painted area clears, ready for the next patch.

Turn on `Instant` to apply each stroke on release instead.

## Brush

| Setting | What it does |
|---|---|
| `Mode` | `Paint` or `Erase` the painted area. |
| `Strength` | **Coverage, not opacity.** At 0.5, half the columns change fully and the rest stay untouched. Low-strength passes around the edge give a natural border. |
| `Defer` | While painting, shows the area as an outline and works out the blocks on release. Use it with a wide brush. |
| `Minecraft Biome` | Also sets the Minecraft biome. It snaps to 4×4×4 cells and adds its own undo step. |

## Layers

Layers apply top to bottom. Each has `Enabled`, `Solo` (preview only this layer), `Mask` and
`Density`. `Density` thins that one layer on the same painted area, so a single stroke can give
full grass and scattered trees.

| Layer | Key settings |
|---|---|
| **Terrain**: a band of blocks | `Offset` (-64 to 64) and `Depth` set where the band sits relative to the surface. A positive offset puts snow *on* the ground. `Blocks` is a noise mix. |
| **Objects**: scattered blueprints | `Spacing` is the minimum gap, as a % of each object's footprint. `Y Offset` sinks or raises the set, and each blueprint has its own X/Y/Z offset on top. `Weight` 0 keeps an entry but skips it. |
| **Plants**: Minecraft plants | One plant per column from a weighted list. Tall plants are placed whole. |

`Mask` on the biome or on a layer opens Axiom's Mask window for that mask. It's tested at the
surface, so a layer masked to steep ground keeps its full depth.

## WorldPainter

`Export .layer` saves the biome as a WorldPainter custom layer. `Import .layer` adds one to the
current stack, with its objects saved into your blueprint library. Both report what couldn't be
carried across. Imported objects come out sparser than in WorldPainter, so lower `Spacing` to
match.

## Tips

- Undo with a painted area up clears the area. With nothing painted, it's Axiom's undo.
- The brush paints the surface under it, so it works under overhangs and next to
  cliffs.

## Keys

| Key | What it does |
|---|---|
| `Right mouse` | Paint or erase |
| `Enter` | Apply |
| `Delete` | Clear the painted area |
| `Undo` | Clear the painted area, or Axiom's undo if nothing is painted |
| `Escape` | Cancel the stroke |
