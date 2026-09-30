# Preset packages

The GUI can import, create, apply, and remove OpenGlass preset packages, which are ordinary ZIP files. A package represents one system-wide OpenGlass configuration; only the five Windows colorization values and their Override forms are applied to the original interactive user's hive.

Use **Import...** or drop ZIP files anywhere on the elevated GUI. Dropping a single file offers **Import only** or **Import and apply**; dropping several validates and imports the whole batch without changing the current configuration. **Create from current preview...** captures the GUI's current state, including unsaved changes, without saving it or changing the Revert baseline. **Reset all settings...** returns all preset-pack settings to their defaults or inherited values, and you can still undo it until you save.

Every application starts with a review of its changes. Applying another package replaces the unsaved preview without asking you to save or discard it first. **Save** keeps the latest state, while **Revert** or closing the editor undoes all unsaved changes, including earlier manual edits. If an application fails, OpenGlass tries to restore only the state from just before that attempt and reports any rollback failure. Packages are immutable: Save and Revert never modify the ZIP or its deployed copy.

## Archive format

A package is a standard ZIP file with `manifest.json` at its root, and it uses no custom extension. The recommended filename is `<sanitized-name>-<uuid>.zip`.

```text
manifest.json
[LICENSE]
assets/
  theme-atlas.png
  theme-atlas.png.layout
  reflection.png
  material.png
```

New packages use schema version 2; version 1 remains readable. Version 2 has this top-level shape:

```json
{
  "schema_version": 2,
  "catalog_version": 1,
  "uuid": "00112233-4455-6677-8899-aabbccddeeff",
  "name": "Preset name",
  "description": "Optional preset description",
  "author": { "name": "Author", "homepage": "https://example.com" },
  "license": { "file": "LICENSE" },
  "settings": {},
  "assets": {}
}
```

The empty objects only illustrate the shape. `settings` must contain every preset setting the reader knows for the declared catalog version: a DWORD is an unsigned JSON integer, an asset is an object such as `{"asset":"assets/reflection.png"}`, and `null` removes the value during replacement. `assets` maps each packaged asset path to its `size` in bytes and its lowercase SHA-256 hash (`sha256`).

Unknown settings, and internal settings outside the preset surface, stay in the package's content digest but are neither applied nor exported; every import or apply review lists them as ignored. A newer nonzero `catalog_version` is accepted as long as the package otherwise validates. A package with an older catalog changes only the settings it knows and leaves later-added settings untouched.

The manifest requires a lowercase canonical UUID, a nonempty name and author name, and an absolute HTTP(S) author homepage; the description may be empty. Identical content with the same UUID is reused, and different content with that UUID is rejected, so any content change needs a new UUID.

## Licensing

`license` may be null. Otherwise the archive must contain a nonempty UTF-8 `LICENSE` at its root, and OpenGlass derives a short display name from it when possible.

Unless its text limits its scope, LICENSE applies to all copyrightable package content that the author is authorized to license, including manifest content, images, and layouts. Identify third-party assets and their terms in the same file. A package without LICENSE grants no additional rights. Author identity and licensing authority are unverified, because the format has no signature or trust chain.

## Deployment and validation

Imported content is deployed atomically under `%ProgramData%\OpenGlass\Presets\<uuid>\`. Its protected ACL grants SYSTEM and Administrators Full access, and Users and Window Manager Read/Execute access. Applying the package writes asset paths that point into that directory.

Packages are treated as hostile input. Import rejects path traversal, alternate data streams, duplicate names (compared case-insensitively), links and other nonregular entries, excessive paths, malformed archives, abnormal compression ratios, size or count violations, hash mismatches, invalid atlas layouts, and images that fail the bounded PNG structure/CRC or WIC conversion checks. PNG validation does not decode the entire DEFLATE pixel stream; the final decoding happens during rendering. Packages cannot contain scripts, shaders, DLLs, executables, or network assets.

After review, OpenGlass reopens the package and checks its normalized content digest before deploying or applying it. To apply a package, OpenGlass backs up both registry hives, writes each setting to its recommended location, and removes the copy in the other hive. If the application fails, OpenGlass tries to restore the registry and then remove any directory that attempt deployed. If the registry rollback fails, the failure is reported and the directory is kept so that asset paths in the registry stay valid.

The review shows the complete set/delete diff and flags sensitive changes, graphics that `dwm.exe` will decode, and values that require a restart. Sensitive changes need an additional confirmation. Applying a package never restarts DWM automatically.

## Removal and uninstall

A deployed package cannot be removed while a canonical asset setting references it.

Interactive uninstall has separate choices for deleting configuration (the current user's and the machine-wide settings) and for deleting installed packages. Configuration deletion is selected by default; package deletion is not. Only known OpenGlass values are removed, from the uninstalling user's HKCU and from HKLM. Other user profiles are left untouched and may need manual cleanup while signed in as those users.

Silent uninstall uses the same defaults: `/nodeleteconfig` keeps the current user's and machine-wide configuration, and `/deletepresets` removes `%ProgramData%\OpenGlass\Presets`.
