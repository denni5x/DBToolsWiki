# Grid Place

Lay a set of blueprints out on a grid, one per slot. Good for showcasing a library side by side,
optionally on a platform.

## Quick start

1. Add blueprints with `Add`. `Clear` empties the list.
2. Set `X` (columns) and `Y` (layers upward). Rows along Z are added automatically until every
   blueprint has a slot.
3. Set `Gap` between slots.
4. Right-click to position the grid, then press `Enter`.

## Settings

| Setting | What it does |
|---|---|
| `Gap` | Space between slots on each axis. |
| `Fixed Size` / `Slot Size` | Sets the slot size yourself instead of using the largest blueprint. Each blueprint is centred in its slot. |
| `Center Block` | Makes slot sizes odd so every blueprint has one centre block. |
| `Relative` | Targets the block in front of the face you point at, rather than the face itself. |
| `Platform` → `Enable` | Builds a floor under the grid from `Inner Block` and `Outer Block`. |
| `Outer` / `Inner` | Border width around the whole grid, and between slots. |

## Keys

| Key | What it does |
|---|---|
| `Right mouse` | Position the grid |
| `Enter` | Paste |
| `Delete` | Clear the placement |
| `Escape` | Cancel |
