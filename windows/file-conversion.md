# File Conversion

Convert whole folders between Axiom blueprints, schematics and Hytale prefabs. Open it from
**DBTools → File Conversion**.

{% hint style="warning" %}
Existing files in the output folder are overwritten, and there is no undo. Convert into an
empty folder if you're unsure.
{% endhint %}

Each tab converts every file directly inside the source folder. Subfolders are skipped.

## To Schematic

Blueprints → `.schem`. Pick both folders with `Browse` and press `Convert`.

`Version` exports for an older Minecraft version. This needs an Axiom Commercial License.
Without one it exports for the current version. Versions before 1.13 get `.schematic` instead of
`.schem`.

## To Blueprint

`.schem`, `.schematic` and `.litematic` → blueprints. `Save Air` keeps the empty space, so
pasting clears it. Use it for hollow builds.

## To Hytale

Blueprints or schematics → Hytale prefab JSON.

1. Pick the `Source` folder and whether it holds **Blueprints** or **Schematics**.
2. Keep `Use Default` for the built-in block mapping, or pick your own `.txt` file. To make one,
   `Export Default` and edit it.
3. Pick an `Output` folder.
4. `Anchor`: **Center** puts the origin bottom-middle. **Custom** uses one fixed point for the
   whole batch.
5. `Convert`. If a block has no mapping, a window asks for its Hytale name. Leave it empty to skip
   that block.
