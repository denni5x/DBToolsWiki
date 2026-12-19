# 3D to MC

Turn a 3D model (OBJ, glTF/GLB, STL or PLY) into colour-matched blocks, smoothed with stairs,
slabs, walls and trapdoors.

## Quick start

1. `Browse` for a model. An OBJ finds its MTL automatically if the names match.
2. Set `Size` and `Rotation`.
3. Turn on `Smoothing` for curves and diagonals.
4. Click in the world to place the preview, then press `Place (Enter)`, or use `Copy` to send it
   to Axiom's clipboard.

## Settings

### Colour

| Setting | What it does |
|---|---|
| `Fill` | **Shell** builds only the surface. **Solid** fills the inside too. |
| `Brightness` | Raise it if the model looks dark or muddy. Textures often lack lighting. |
| `Hue` | Shifts every colour's hue. Greys stay grey. |
| `Block Filter` | Rules out kinds of blocks: `Solid`, `Opaque`, `Full Cube`, `Same Texture`, `No Ores`, `No Glazed`, `No Tile Entities`. |

### Smoothing

| Setting | What it does |
|---|---|
| `Trapdoors` | Uses trapdoors wherever they fit, for thinner detail. |
| `Colour Limit` / `Max Error` | Uses a full block where a shaped block would get the colour too wrong. Around 10 is strict, 60 allows almost anything. |
| `Backing` | Puts a full block under unsupported slabs and trapdoors. Use it when thin surfaces look see-through. |
| `Custom Blocks` | Picks which stairs, slabs, walls and trapdoors smoothing may use. |

### Palette

`Custom` limits the match to blocks you pick. `From Auto Result` fills the list with the blocks
the automatic match used, which is the quickest way to start a palette. `Export Palette` saves
the matched blocks as a new Axiom palette.

## Tips

- Very large models get slow. The tool warns past 400 blocks on the longest side.

## Keys

| Key | What it does |
|---|---|
| `Left mouse` | Place the preview, drag the gizmo |
| `Enter` | Place the blocks |
| `Escape` / `Delete` | Cancel the placement but keep the model |
