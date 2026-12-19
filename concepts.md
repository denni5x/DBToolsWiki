# Concepts

The few ideas every DBTools tool shares. The tool pages assume them.

## Where to find things

DBTools is an Axiom add-on. It shows up in three places:

| Where | What's there |
|---|---|
| **Axiom's toolbar** | The thirteen [tools](README.md#tools). Select one and it takes your clicks. |
| **The DBTools menu** on Axiom's menu bar | [Bulk Edit Blueprints](windows/bulk-edit-blueprints.md), [File Conversion](windows/file-conversion.md), [Node Editor](windows/node-editor.md), [Layouts and Styles](windows/layouts-and-styles.md), [Settings](windows/settings.md) |
| **Inside Axiom's own screens** | The [Builder Inventory](inside-axiom/builder-inventory.md) and smaller [extensions](inside-axiom/extensions.md), with no DBTools branding on them |

If you can't find a feature, check the menu bar first.

## Preview, then Enter

Most tools show what *would* happen and write nothing until you press **Enter**. Dragging a
slider before that is free.

- **Undo** after Enter is Axiom's undo, shared with Axiom's own edits.
- **Undo** before Enter, in the Biome Brush and Erosion tool, clears the painted area instead.
- **Escape** cancels a live placement. With nothing to cancel, it reaches the game menu.
- **Instant Apply** (Biome Brush, Erosion) commits each stroke on release, with no preview.
- The **Slab Brush** has no preview either: strokes apply as you paint.

Menu windows work on files, not the world, so they have **no undo**. Back up before bulk
changes.

## Masks

DBTools uses Axiom's masks, built in Axiom's Mask window. A tool only takes the Mask window
when you press its mask button (`Edit Biome Mask`, `Layer Mask`). A mask is saved with the
biome or layer it belongs to.

A mask is tested **once per column, at the surface**. A layer masked to "steeper than 45°"
keeps its full depth. An object such as a tree is placed whole or not at all.

### Coverage, not opacity

Strength is **coverage**. At 50%, half the columns change completely and the rest stay
untouched. Nothing is blended. The pattern depends on position, so it holds still while you
drag a slider.

## Presets

Tree, BP→Path, Biome Brush, River and Erosion have a preset row under the panel header. A
preset saves the panel's settings, and for BP→Path and the Biome Brush the blueprints too. Blueprints are saved as references to their
files, so a shared preset finds them in the other person's library. A missing one shows up
with a `Reselect` button.

What you painted or drew (a brush area, a path's points) is **not** saved. It belongs to the
spot you were working in.

## Keys

DBTools adds one Minecraft keybinding, **Toggle Fly Speed**, unbound by default (Options →
Controls → DBTools). Everything else uses Axiom's own actions:

| Action | Usual meaning |
|---|---|
| `Enter` | Commit the preview |
| `Right mouse` | Start a stroke or placement |
| `Escape` | Cancel the live placement |
| `Delete` | Clear the preview or painted area |

Each tool page lists the keys that tool uses. The only tool with its own number key is
**Prototype**, on `9`.

## Terms

**Blueprint**: an Axiom blueprint, read from Axiom's blueprint browser. DBTools has no format
of its own.

**Column mask**: the area you paint with the Biome Brush or Erosion tool. It's where you're
working, so presets don't keep it.

**Layer**: one entry in a Biome Brush stack. See [Biome Brush → Layers](tools/biome-brush.md#layers).

## Where files live

| What | Where |
|---|---|
| Config | `config/dbtools/dbtools.json` |
| Blueprints | Axiom's blueprint folder |
| Create Tool output | Set with `Browse` in the tool's `Save` section |
| Conversion folders | Set per tab in [File Conversion](windows/file-conversion.md) |
| Node graphs | `config/dbtools/node_graphs/` |
| 3D exports | `exports/` in your Minecraft folder, or the folder set in [3D Export](windows/3d-export.md) |
