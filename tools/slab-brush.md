# Slab Brush

Paint over stepped terrain to smooth it with slabs, stairs and trapdoors.

## Quick start

1. Shape your terrain first. This is a finishing brush.
2. Pick a `Mode` and `Width`.
3. Right-click and paint along the steps. Strokes apply immediately, with no preview or
   `Enter`.

## Settings

| Setting | What it does |
|---|---|
| `Mode` | **Shave high edge** cuts the step down. **Raise low edge** builds it up. **Both (smoothest)** meets halfway. |
| `Width` | How many blocks back from each step get smoothed. 1 gives a bevel; more gives a gentle bank. |
| `Trapdoors` | Adds up to 4 rows of trapdoors past the slabs, so the slope eases down in smaller steps. |
| `Tops` / `Undersides` | Smooths the top of the terrain, the underside of overhangs (with top slabs and upside-down stairs), or both. |
| `Stairs` | Uses a stair instead of a slab on the innermost row, so the slope keeps more of its volume. |

Slabs, stairs and trapdoors are matched in colour to the block they replace. Axiom's mask and
selection limit what the brush changes.

## Tips

- Nothing happens on flat ground or on cliffs. The brush needs one-block steps to work on.
- Use Shave or Raise only when a path or foundation must keep its height.

## Keys

| Key | What it does |
|---|---|
| `Right mouse` | Paint |
| `Escape` | Cancel the current stroke |
| `Undo` | Axiom's undo |
