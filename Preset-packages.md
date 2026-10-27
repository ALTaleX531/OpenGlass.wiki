# Preset library and packages

> [!NOTE]
> This guide describes preset management in the upcoming OpenGlass v3.1.0, which is in development and has not been formally released.

Presets let you save, reuse, and share your OpenGlass appearance configurations using ZIP packages.

A preset captures the appearance and settings in use across both personal and shared scopes. When you apply a preset, the active GUI view, personal (`HKCU`) or shared (`HKLM`), determines where ordinary settings are written (for Windows color and transparency exceptions, see [Colorization settings](Configuration-and-registry-reference#colorization-settings)). For details on how personal and shared configuration layers interact, see [Editing scope and read order](Configuration-and-registry-reference#editing-scope-and-read-order).

## Library operations

The library details list displays **Name**, **Accent color**, **Author**, **License**, and **Status** columns. A multicolor icon in the Accent color column indicates automatic coloring. Single-clicking selects a row, but selection alone does not apply anything. Double-clicking a preset or pressing Enter applies it as a live preview.

Right-click a preset for **Apply**, **Update**, **Export**, **Delete**, and **Properties**. Right-click empty space for **New preset**, **Import**, and **Refresh**. Import and Refresh appear only when no row is selected.

| Action | Behavior |
| --- | --- |
| New preset | Capture the current saved appearance and resources into a new local entry. |
| Apply | Try the saved appearance. Keep it with Save and undo with Revert. |
| Update | Capture the current saved appearance, settings, and resources to replace the selected local entry (including imported ones), leaving the external ZIP unchanged. |
| Import | Validate and review a package, then choose **Trust and import**. It does not apply configuration. |
| Export | Create a ZIP from the saved entry, without rereading current settings. |
| Delete | Delete the library entry and its files. |

Saving settings does not create or update a library entry on its own. If a preview has changes you want to keep, click **Save** first, then choose **New preset** or **Update**. If no changes are pending, such as after opening the GUI or a successful Revert, create or update directly because Save is disabled.

Import, Export, Properties, and Delete remain available during a preview.

When creating or updating a preset, **Include accent color** affects later application only and never applies colors immediately. Checking the box records the current color for manual coloring. Leaving it unchecked records automatic coloring.

Choosing **Import** or dropping a ZIP onto the main OpenGlass window opens a review window before you choose **Trust and import**. Trust indicates acceptance of the reviewed content itself, not a verified author identity. Changed or unaccepted entries must be reviewed through Properties or import before they can be applied. Batch import processes each package individually, and a failure keeps earlier successfully imported entries in the library. No library action restarts DWM.

## Preview checkpoints

Applying a preset starts a live preview. **Save** keeps preview changes and synchronizes the signed-in user's Windows menu accent preference. If saving fails, your preview remains active so you can retry or revert. **Revert** undoes pending GUI changes across personal and shared scopes while preserving unrelated external changes. For detailed Windows color and transparency recovery rules, see [Colorization settings](Configuration-and-registry-reference#colorization-settings).

A failed application tries to undo that attempt. If recovery fails, it remains pending and can be retried.

When you preview presets in sequence, such as A, then B, and then C, **Revert** returns to the initial preview state from startup or your last Save. **Save** accepts preset C as your current configuration. Closing the window normally reverts pending changes.

OpenGlass does not mark or track a current preset. The Status column reports trust or loading errors.

Only one OpenGlass window can preview configuration at a time, even across Windows accounts. Finish pending changes in the other window with Save, Revert, or by closing normally, then retry. If an operation is interrupted, recovery is prompted when the same Windows account next tries to change settings, not automatically on startup, and you may need to retry if it fails.

## Archive format

Preset packages are standard ZIP archives containing a root `manifest.json`, an optional `LICENSE` file, and an optional `assets/` directory when resources are included. New packages use schema 3, while published schemas 1 and 2 remain supported for import. Packages contain only declarative settings and image assets. They cannot contain scripts, shaders, DLLs, executables, or network assets.

For the complete ZIP layout, manifest schema, UUID rules, settings formatting, and integrity validation contracts, see the authoritative repository specifications in [package format](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlassGUI/Presets.md#archive-format) and [validation rules](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlassGUI/Presets.md#validation-boundary).

<a id="author-and-license"></a>

## Licensing

Updating an entry retains existing configuration attribution and external notices without inferring ownership history.

Metadata is editable for both local and imported entries. Specifying an Author with a LICENSE file identifies the declared rights holder. Without LICENSE, Author identifies a reference source rather than verified ownership. An absent LICENSE displays as "Not provided".

New presets separate configuration permissions from image terms:

- Configuration parameters, accent RGB, and layout data use [OpenGlass Attribution v1](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlassGUI/Presets.md#openglass-attribution-v1). Permissions apply only to contributed configuration and convey no image rights, warranties, or ownership certifications.
- Referenced texture, reflection, material, and atlas images are governed by `LICENSE`. A preset without image assets requires no LICENSE file, and absence of LICENSE grants no additional image rights.
- Older packages and derivative presets preserve their original terms and license scopes.

For detailed rights and schema rules, see [Author and attached terms](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlassGUI/Presets.md#author-and-attached-terms).

<a id="storage-and-resource-lifetime"></a>

## Storage and validation

Preset entries are stored under `%ProgramData%\OpenGlass\Presets\Library`.

Updating or deleting a library entry does not affect your active appearance or your ability to revert an ongoing preview.

For storage and format details, see [Library, admission and resources](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlassGUI/Presets.md#library-admission-and-resources).

## Removal and uninstall

Interactive uninstall offers separate options for configuration deletion and preset library deletion. Configuration cleanup is enabled by default, while preset library removal is disabled by default. Uninstall removes only known OpenGlass values in HKLM and the elevated uninstaller account's HKCU, leaving other user profiles preserved. Entering credentials for another administrator leaves the original user account settings intact.

Silent uninstall accepts the following switches:

- `/nodeleteconfig`: Preserves configuration and managed resources.
- `/deletepresets`: Deletes `%ProgramData%\OpenGlass\Presets`. This does not imply preserving configuration. Configuration cleanup remains enabled by default unless `/nodeleteconfig` is specified. Resources belonging to other user profiles remain untouched.
