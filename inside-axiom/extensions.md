# Extensions

Small controls DBTools adds to Axiom's own screens. They carry no DBTools branding, so they're
easy to miss. The bigger one, the [Builder Inventory](builder-inventory.md), has its own page.

## Export Palette

A side tab in two Axiom screens that saves blocks as a new palette in Axiom's Palettes panel.

| Screen | What it exports |
|---|---|
| Colour picker | The ten blocks matching the picked colour. Named after the hex colour, like `Colour 7F3C1A`. |
| Gradient helper | The generated gradient, not your input blocks. Named `Gradient`, `Gradient (2)`… |

The button's tooltip shows whether it worked.

## Second fly speed bar

A second fly speed bar next to Axiom's in the hotbar screen. Set one bar to a fast travel speed
and the other to a slow detail speed, then swap between them with the **Toggle Fly Speed** key.

- The key is unbound by default. Set it in **Options → Controls → DBTools**.
- Dragging covers 1× to 10×. The arrow buttons go as low as 0.01× for creeping along a
  surface.
- Turn the bar off with `Second Bar` in [Settings](../windows/settings.md).
- It needs server support for fly speed. Without it, nothing happens.
- The second speed resets to 2× when the game restarts.
