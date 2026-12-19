# Bulk Edit Blueprints

Rename, retag, re-author and re-angle many blueprints at once. Open it from **DBTools → Bulk
Edit Blueprints**.

{% hint style="warning" %}
**Back up your blueprint folder first.** These are file changes, and Axiom's undo can't reverse
them.
{% endhint %}

## Quick start

1. Browse your blueprint folder on the left and tick blueprints. Shift or Ctrl selects
   several. The selection stays when you change folders.
2. Turn on the groups you want on the right: **Name**, **Author**, **Tags**, **Thumbnail**.
3. `Apply`.

## Options

| Group | What it does |
|---|---|
| `Rename` | Adds a `Prefix` and `Suffix`. `{i}` in the suffix becomes a running number. |
| `Find & Replace` | Replaces plain text in names, every match. `Rename Files` also renames the `.bp` files on disk. |
| `Author` | Sets one author for the whole selection. |
| `Tags` | `Add` and `Remove` tags. `Remove` lists the tags in your selection. |
| `Thumbnail` | Sets a new `Angle` and re-renders the thumbnails. |

## Tips

- Only `Find & Replace` with `Rename Files` changes filenames. `Rename` alone changes the name
  stored inside the blueprint.
- If two blueprints end up with the same filename, the second gets `_1`, `_2` and so on.
- Tags in the `Add` box apply on every `Apply`. Clear them before the next batch.
- Check the selected count before applying. Blueprints ticked in other folders are included.
- The side panel is resizable, and hovering a long name shows it in full.
