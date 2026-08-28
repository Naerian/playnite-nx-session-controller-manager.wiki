# Creator designs

Controller Manager can install reviewed visual packs for controller notifications and the disconnect overlay. Creator designs may include layouts, colors, images, fonts and notification sounds. They are kept separate from plugin presets and imported visual profiles.

## Using creator designs

- Select **Appearance → Looks → Update designs** to download compatible releases from the official catalog.
- Select **Install creator design** to install a trusted `.csmtheme` file downloaded manually, including a pull-request test artifact.
- A creator design locks and dims the appearance controls it owns so the authored result is not changed accidentally.
- If a downloaded update is incompatible or unavailable, Controller Manager keeps the last compatible installed copy.
- `.csmtheme` is not registered as a Windows file type; install it from the settings panel instead of double-clicking it.

### `.csmtheme` and `.pcvisual`

| File | What it is | How it arrives | Can you delete it? |
| --- | --- | --- | --- |
| `.csmtheme` | Reviewed creator pack (manifest, layout JSON, assets) | **Update designs** (catalog) or **Install creator design** (manual) | Trash icon only for **manual** installs. Catalog packs such as NarianUX cannot be removed from the selector. |
| `.pcvisual` | Your exported snapshot of notifications, overlay and sounds | **Import visual profile** | Yes — trash in the Looks selector. |

Do not submit a `.pcvisual` as a creator theme.

If you delete the look that is currently selected, that surface switches to **Soft** (the first plugin preset, not Custom) and Soft is applied. Deleting a pack that supplied the selected sound pack restores the default plugin sound pack.

The delete icon appears only in the open dropdown, not on the closed ComboBox.

Authoring guides: **About** → English / Español, or the [Creator Themes Wiki](https://github.com/Naerian/controller-manager-creator-themes/wiki).

Before a local package is installed, Controller Manager shows its name, author and version, checks its schema and plugin compatibility, validates archive paths, sizes, file types, assets and appearance properties, and replaces an existing copy only after the complete package succeeds. Cancelling or rejecting a package preserves the installed design.

## Creating or contributing a design

The authoring format, templates, property reference, compatibility rules, validation, pull-request workflow and testing tools are maintained in the dedicated:

- [Controller Manager Creator Themes repository](https://github.com/Naerian/controller-manager-creator-themes)
- [Controller Manager Creator Themes Wiki](https://github.com/Naerian/controller-manager-creator-themes/wiki)

Fork the creator-theme repository—not the plugin repository—to contribute a design. Accepted designs become available through **Update designs** and do not require a new Controller Manager release.
