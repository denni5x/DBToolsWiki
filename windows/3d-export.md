# 3D Export

Export part of your world as a textured 3D model (GLB or OBJ) for Blender and other 3D tools.
Open it from **DBTools → 3D Export**.

## Quick start

1. Pick what to export:
   - **Map** tab: drag a box on the top-down map.
   - **Axiom** tab: uses your current Axiom selection, any shape.
2. Set the height range with `Y`, or press `Clamp Y` to trim empty layers.
3. Choose `GLB` or `OBJ` and a folder.
4. Press `Export`. A progress bar shows the chunks as they're read, and `Cancel` stops the export.

Each export goes into its own `Build-<date>-<time>` folder inside the output folder. The default
output folder is `exports/` in your Minecraft folder.

## Settings

### View

| Setting | What it does |
|---|---|
| `Player`, `Camera` | Centre the map on you or on the camera |
| `Refresh` | Redraws the map |
| `Fit` | Zooms to the selection |
| `Grid` | Shows the chunk grid |
| `Snap` | Snaps the box to whole 16 × 16 chunks |

### Selection (Map tab)

| Setting | What it does |
|---|---|
| `X`, `Y`, `Z` | Start and end of the box. Scroll over a field to nudge it. |
| `Coordinates` | Starts a 32 × 32 box at the map centre, to type exact values |
| `Clamp Y` | Trims empty layers above and below the blocks |
| `Full Y` | The world's whole height |
| `Clear` | Removes the box (`Delete` does too) |

On the Axiom tab the selection comes from Axiom. Gold marks the selected columns.

### Output

| Setting | What it does |
|---|---|
| `GLB` | One file, textures included |
| `OBJ` | `model.obj`, `model.mtl` and a `textures` folder |
| `Choose Folder` | Where exports are saved |

## Multiplayer

On a server the export reads the chunks your game has loaded, and the server must allow block
export in Axiom. Striped chunks on the map aren't loaded yet. Fly over them, or use `Find Gap` to
jump to the first missing one. With `Remember` on, chunks stay cached after you fly away until you
disconnect or change dimension.

## Tips

- Only visible faces are exported. Blocks fully enclosed by solid blocks are skipped.

## Keys

| Key | What it does |
|---|---|
| `Left drag` | Draw the box, or move it and drag its corners (Map tab). Pans on the Axiom tab. |
| `Right drag`, `Middle drag` | Pan the map |
| `Scroll` | Zoom |
| `Delete` | Clear the box |
