*Read this page in [日本語](Manager-JA)*

# Pattern Manager
The Pattern Manager is a block used to organize and manage your saved patterns.

## Features
- Copy
- Rename
- Lock / Unlock
- Export
- Import
- Extract Patterns from Armor

## Feature Guides

### Copy Pattern (MANAGE Tab)
Duplicates an existing pattern onto a blank one.

1. Place the source pattern into the `ORIGINAL PATTERN` slot.
2. Place a blank Pattern into the `COPY` slot.
3. Click the `COPY` button to complete the duplication!

*Note: Locked patterns owned by other players cannot be copied.*

### Rename Pattern (MANAGE Tab)
Changes the name of a pattern design.

1. Place the pattern you want to rename into the `ORIGINAL PATTERN` slot.
2. Enter the new name into the black text field in the `RENAME` section.
3. Click the `RENAME` button to apply the new name!

*Note: Locked patterns owned by other players cannot be renamed.*

### Lock / Unlock (MANAGE Tab)
Toggles the lock status of a pattern. Locked patterns can only be used and modified by their owner.

1. Place the pattern you want to toggle into the `ORIGINAL PATTERN` slot.
2. In the `LOCK` section, an `UNLOCK` button will appear if the pattern is currently locked, or a `LOCK` button if it is unlocked.
3. Click the displayed button to toggle its state!

When a pattern is locked, a lock icon appears directly on the pattern's item icon as well as at the top-left of the `ORIGINAL PATTERN` slot.

*Note: Locked patterns owned by other players cannot be modified.*

### Export (MANAGE Tab)
Exports a pattern design as an `.nbt` file, allowing you to transfer and use it in other worlds.

1. Place the pattern you want to export into the `ORIGINAL PATTERN` slot.
2. Click the `EXPORT` button to complete the export!

Exported files are saved inside the `tailormade_exports` folder generated within your Minecraft game directory.

*Note: Locked patterns owned by other players cannot be exported.*

### Extract Pattern (EXTRACT Tab)
Restores a pattern item from an existing piece of tailored armor.

1. Place the tailored armor piece into the `TAILORED ARMOUR` slot.
2. Place a blank Pattern into the slot on the right.
3. Click the `EXTRACT` button to write the armor's design onto the pattern.

*Note: Designs cannot be extracted if the design currently applied to the armor is locked.*

### Import (IMPORT Tab)
Loads an `.nbt` file and writes it onto a pattern item.

1. Click the `SELECT` button to open your OS file selection dialog.
2. Select the `.nbt` file you wish to load.
3. If the file is valid, the pattern name will be displayed above the `SELECT` button, and the corresponding clothing part will be displayed below it.
4. Place a blank Pattern into the slot on the right.
5. Click the `IMPORT` button to write the imported data onto the pattern.