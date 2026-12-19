# Node Editor

Build terrain, biomes and blueprint placement as a node graph. Change one node and everything
after it updates. Open it from **DBTools → Node Editor**. Opening it deselects your Axiom tool.

## Quick start

1. Add nodes and connect their pins. Pin shapes show what kind of data they carry.
2. Click a node to edit it in the parameters panel on the right.
3. Connect the last node to `Output`.
4. **File → Save** (`Ctrl+S`) to keep the graph under a name. **File → Load** opens it again.

To develop against a real build, start from `Selection` (press `Capture`). To work safely away
from your world, use `Test Terrain`.

## Nodes

| Category | Nodes |
|---|---|
| Start | `Block Position`, `Selection`, `Noise`, `Displacement Map` |
| Generation | `Shape`, `Tree`, `Blueprint`, `Test Terrain` |
| Transform | `Biome`, `Mask From Noise`, `Offset Region`, `Displace`, `Surface Displace`, `Offset Position`, `Combine Region`, `Colorize`, `Mask` |
| End | `Output` |

### Worth knowing

| Node | What it does |
|---|---|
| `Selection` | Copies Axiom's selection into the graph. `Solid Only` skips plants and water. |
| `Surface Displace` | Pushes a surface in or out along its own direction, so it also works on cliffs and overhangs. `Mode` is Grow, Melt or Both. `Edge Mask` keeps cracks sharp, and `Shapes` finishes with colour-matched slabs and stairs. |
| `Displacement Map` | Tiles a grayscale image (PNG or JPG, 16-bit kept) over a surface. Gray leaves it unchanged, light pushes out, dark pushes in. Set `Black` and `White` strength separately. `Voronoi Crack` adds cell-edge cracks. |
| `Biome` | Applies a [Biome Brush](../tools/biome-brush.md) stack to a region. It shows the stack's masks but doesn't apply them. |
| `Mask From Noise` | Turns noise into a mask. Close `Low` and `High` together for a hard edge, or spread them for a soft one. |
| `Test Terrain` | A noise surface to tune against before using a real build. |

A simple start: `Selection` → `Surface Displace` (with a `Displacement Map` plugged in) →
`Output`.

## Menus

| Menu | Contains |
|---|---|
| **File** | New, Load, Save, Save As |
| **Edit** | Select All, Copy/Paste (`Ctrl+C` / `Ctrl+V`), Add Group, Group Selection |
| **View** | Fit All, Focus Selection, Sidebar, Parameters, Keep Previews |

To switch window layouts automatically when the editor opens and closes, see
[Layouts and Styles](layouts-and-styles.md).

## Tips

- Deleting nodes can't be undone. Copy or save before big changes.
- Closing the editor leaves you with no Axiom tool selected.
