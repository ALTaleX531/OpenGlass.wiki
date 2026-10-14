# Preset library and packages

[Configuration design principles](Configuration-design) defines the distinction between editing, effective snapshots and preview checkpoints.

The **Preset library** stores saved configurations locally. ZIP packages are for import, export and sharing. A preset captures effective settings after HKCU/HKLM resolution, independently of the editing scope; automatic and theme-dependent values retain their meaning. The editor's scope determines where it is applied. See [Configuration and registry reference](Configuration-and-registry-reference) for lookup and application rules.

## Library operations

The library uses an Explorer-style details list with **Name, Accent color, Author, License and Status** columns. Rows use a 24-DIP image slot with centered 16-DIP color swatches, scaled for the current DPI without enlarging the text. Click a heading to sort or drag its edge to resize. Single-click selects; double-click or Enter applies the selected preset once. Automatic coloring uses a multicolor icon.

Right-click a preset for **Apply, Update, Export, Delete, Properties**. Right-click empty space for **New preset, Import, Refresh**. Empty-space context clears the previous selection. The keyboard menu key/Shift+F10 opens the same menu; F5 refreshes, Delete confirms deletion, and Esc clears selection. Import and Refresh appear only when no row is targeted. Properties follows Delete and opens a concise General page; Changes, Contents and License hold the detailed information. Descriptions use at most three visible lines; image previews fill the remaining space and resize with the window. Double-click an image to view it at its original size. Import uses the same layout, and batch import offers a list with per-entry properties. The Automatic swatch in the Glass colors palette uses a five-card fan with white outlines over a multicolor gradient. Small library icons show the multicolor gradient without the card fan. This denotes automatic mode, not a live accent-color preview, and needs no accent-color change listener. The bottom-left More menu normally contains Merge and Restore defaults; holding Shift while opening it also reveals Sync and the editing-scope switch. Sync requires a clean preview: Save or Revert pending changes first. It reloads the library together with GUI settings and diagnostics, using the existing library Refresh recovery/cleanup behavior, and never saves or reverts implicitly. Save/Revert remain on the right.

| Action | Behavior |
| --- | --- |
| New preset | Capture saved effective settings and resources into a new local entry. |
| Apply | Preview accepted content directly; Save accepts it and Revert restores the checkpoint. |
| Update | Replace the selected entry, including imported entries; the external ZIP is unchanged. |
| Import | Validate, preview, then **Trust and import**. It does not apply configuration. |
| Export | Create a ZIP from the saved entry, without rereading current settings. |
| Delete | Delete the library entry and files. Current resources and Revert remain independent. |

New/Update require clean configuration: Save or Revert pending edits first. Startup and a successful Revert are already clean. Import, Export, Properties and Delete remain available during a preview. Optional extraction fields start collapsed.

**Include accent color** initially reflects whether the original user's AutoColorization is disabled. Checked captures manual RGB; unchecked selects Automatic on application. Invalid/unreadable color state is reported. Colorless presets use the multicolor icon. In automatic mode, Custom follows the original interactive user's current accent RGB. Color/settings notifications and window reactivation queue a read-only refresh of the color swatches; this does not write configuration or change Save/Revert state. The Automatic icon itself remains fixed.

ZIP selection and drag/drop use the same verification and trust review. Review shows the target scope, planned changes, color choice, resource previews, ignored items, conversions and attached terms. Trust accepts only the reviewed content, not the author's identity; the digest is rechecked before publication. Accepted local content applies without repeated sensitive-setting/cross-layer prompts, while permissions and integrity checks still apply. Changed or unaccepted content needs explicit review through Properties or import. Batch import reviews all packages and never applies them; failures report any entries already imported. No action restarts DWM automatically.

## Preview checkpoints

**Save** synchronizes the current original-user ColorizationColor RGB to AccentColorMenu, ignoring policy and skipping an equal value, then accepts the preview only after success. **Revert** restores the GUI's net changes across both configuration layers and the separate Windows state. Manual recovery restores the changed Accent and DWM values from their independent raw backups, including each glass color's original alpha. Automatic recovery requests the current wallpaper color and recomputes DWM AccentColor. Palette/history and unrelated Windows side effects are not restored. Ordinary OpenGlass entries retain exact registry before-values, including absence; the Windows transparency mapping below never deletes EnableTransparency. Untouched external changes survive. Consecutive preset applications retain the first checkpoint; a failed application restores only the state immediately before that attempt. A failed rollback remains pending for retry.

After previewing A → B → C, **Revert** returns to the original checkpoint (window startup or the last Save), including undoing earlier pending manual edits. **Save** accepts C as the next checkpoint. To retain a preview for later use, accept it with **Save**, then choose **New preset...**; switching presets and closing do not save snapshots automatically. Normal close reverts pending changes.

List selection and Save/Revert are independent. Selecting a row does not apply it. Presets can combine with configuration in either layer, so the GUI does not mark, match or remember a current preset. Status reports trust or load problems. Save/Revert manage configuration changes and retained source notices, without changing library contents or selection. Esc only handles the focused control, including clearing list selection; use the Revert button to undo configuration changes.

## Archive format

A package is a standard ZIP with a root `manifest.json` and no custom extension. The recommended filename is `<sanitized-name>-<uuid>.zip`.

```text
manifest.json
[LICENSE]
assets/
  theme-atlas.png
  theme-atlas.png.layout
  reflection.png
  material.png
```

New packages use schema 3. Published schemas 1 and 2 remain readable. The top-level shape is:

```json
{
  "schema_version": 3,
  "catalog_version": 2,
  "uuid": "00112233-4455-6677-8899-aabbccddeeff",
  "name": "Preset name",
  "description": "Optional preset description",
  "author": { "name": "Author", "homepage": "" },
  "license": null,
  "rights": {
    "configuration": "openglass-attribution-v1",
    "license_scope": "image-assets",
    "sources": []
  },
  "accent_color": { "rgb": "#74B8FC" },
  "settings": {},
  "assets": {}
}
```

The empty objects illustrate the shape, not a complete package. `settings` must contain every recognized preset setting covered by the declared catalog version. DWORDs are unsigned 32-bit JSON integers; resources use objects such as `{"asset":"assets/reflection.png"}`. For ordinary settings, `{"state":"default"}` means no customization in the target layer and allows inheritance; the Windows transparency mapping below has its own explicit default. `assets` maps each resource path to its byte `size` and lowercase SHA-256 hash (`sha256`).

Transparency retains the existing `ColorizationOpaqueBlend` setting; `EnableTransparency` is never stored in a package. By default, capture inverts the original user's Windows transparency value, with missing/invalid values captured as 1 to preserve their disabled effect. Application maps zero or Default to an explicit `EnableTransparency=1` and nonzero to 0, regardless of editing scope. The Windows value is never deleted. Both DWM opaque-blend values remain untouched. With `--no-system-transparency`, capture and application use ordinary DWM configuration rules instead. This also applies to legacy packages without rewriting their contents. Save/Revert records the actual destination and its original raw value; recovery restores existing values exactly and restores absence as DWORD 0.

`accent_color: null` (or an absent field) enables automatic accent coloring and requests a wallpaper-color refresh. A stored RGB disables automatic coloring and applies that color. The same rule applies after legacy package conversion. The Windows color operation has a cross-layer exception: remove both color Overrides from original-user HKCU and HKLM, with each deletion included in Save/Revert. This is separate from ordinary configuration planning. ColorizationColor and ColorizationAfterglow always belong to original-user HKCU, even when the preset target is HKLM. The five Windows base color keys are not ordinary schema 3 settings: RGB uses `accent_color`, balances use only explicitly configured Overrides, and intensity uses `GlassOpacity`. Extraction never fills missing balance Overrides from Windows base values. Schema 3 ignores base balance fields; ignored fields remain in the original digest. GUI configuration writes and cleanup leave the three base balances untouched. The GUI never generates/applies ColorizationColorOverride or ColorizationAfterglowOverride. Old package entries are validated with the original digest, then ignored and listed in review; they are not fallback sources for RGB or alpha conversion. An independent legacy afterglow is also reported as ignored rather than synthesized as an Override. Newly captured/updated presets omit these settings. Manual directly writes both base RGB values and DWM AccentColor (0xFFBBGGRR) from the accent choice, then sends a targeted ImmersiveColorSet notification; Automatic requests wallpaper coloring, then synchronizes DWM AccentColor from the resulting ColorizationColor RGB before notifying DWM. Save separately synchronizes AccentColorMenu from the current RGB, skipping equal values and ignoring color-selection policies. Changed Accent and DWM values have independent recovery backups; Automatic recovery recomputes wallpaper RGB. Original package contents and runtime/manual support remain intact.

A package does not declare a scope. Unknown settings and internal or out-of-catalog settings remain in the original content digest, are ignored for registry writes and listed in reviews, and are not captured as editable settings in new snapshots. A newer nonzero catalog version alone does not cause rejection. An older catalog never removes settings introduced later.

The manifest requires a lowercase canonical UUID and nonempty name and author. The description may be empty; the author homepage may be empty or an absolute HTTP(S) URL. Identical content with the same UUID is reused; different content must receive a new UUID.

Schema 1/2 content is validated and its original digest calculated before in-memory conversion. Legacy `null` becomes an uncustomized state; the main base RGB uses accent_color; for compatibility, effective legacy base balances convert to balance Overrides, with explicit Overrides taking precedence. This exception also applies to explicit Merge, never to new preset capture, and never writes or deletes the bases. Existing intensity is retained; missing Win7 intensity can be derived from available legacy color alpha. No color information means no invented accent-color item. Conversion is shown during review and does not rewrite the source ZIP or deployed revision.

## Licensing

Ordinary setting controls display only their editing layer (or its local defaults), while New/Update continues to capture the effective configuration across both layers. Layer warning/inheritance icons explain this difference without replacing control values.

Update selection and configuration origin are separate: after applying A and saving, updating B retains A's configuration attribution and B's existing notices. Legacy configuration sources also retain their package-wide terms. Resource files retain flat source notices independently of the library; no ownership history is inferred.

New presets separate configuration terms from image terms. `rights.configuration` is `openglass-attribution-v1`, `rights.license_scope` is `image-assets`, and `rights.sources` retains known-source attribution.

`rights.inherited_licenses`, when present, records protected license texts that must remain verbatim in LICENSE (up to 256 entries). Publication preserves inherited terms and source notices while allowing new resource terms to be appended. This does not verify authorship or compatibility between licenses.

Under **OpenGlass Attribution v1**, configuration parameters, accent RGB and layout data may be used, copied, modified and shared for any purpose while retaining author identification and known-source notices. Redistributors may not impose proprietary restrictions on those permissions for the contributed configuration data. This applies only to rights the contributor can grant, does not grant rights to images or third-party content, and provides no warranty. It does not assert that every configuration value is independently copyrightable.

`LICENSE` applies to referenced texture, material, reflection and atlas images. Identify third-party image terms in that file. Layout data remains configuration. `license` is either `null` or `{"file":"LICENSE"}`; when present, the file must be nonempty UTF-8. A preset without images needs no image LICENSE. Absence of LICENSE grants no additional image rights.

Schema 1/2 imports and their derivatives retain the original license text and scope, including any limitations in that text. A derived schema 3 revision uses `rights.configuration: "legacy-package"` and `rights.license_scope: "package"`; conversion never silently relicenses it. Author and known-source attribution are preserved. The format has no signature or trust chain, so it does not verify authorship or licensing authority.

## Storage and validation

Library entries and fixed configuration resources use protected ACLs: SYSTEM and Administrators Full access, Users and Window Manager Read/Execute access. Local acceptance records are never exported.

Local captures and imported archives share snapshot validation. ZIP input is checked for traversal, alternate data streams, duplicate casing, links and nonregular entries, invalid UTF-8, entry/size/compression limits, hashes, PNG structure and CRCs, WIC compatibility and atlas layout grammar. PNG checks do not decode the complete DEFLATE pixel stream; final decoding happens during rendering. Packages cannot contain scripts, shaders, DLLs, executables or network assets. After review, the archive is reopened and its normalized content digest checked before deployment or application.

Before state changes, the GUI prepares resources and a complete application plan, including target writes, any blocking HKCU values to remove, and the Windows color operation. Capability checks precede color changes. Rollback affects the current attempt's modifications, preserving the previous preview. The forced wallpaper-color refresh uses a bounded synchronous request to Explorer. Potential Shell/write targets are backed up first, then actual AccentColorMenu side effects and directly written DWM values are reconciled; unchanged entries are removed from the journal. Manual recovery restores changed raw values, while Automatic recovery recomputes the current wallpaper RGB and DWM AccentColor. The GUI does not journal later asynchronous Windows writes. These checks do not serialize unrelated Windows processes or prevent later external color writes.

## Removal and uninstall

Removing an entry deletes its library directory. Active configuration and rollback resources remain independent. Cleanup failures are reported and retried on refresh. Old compatibility directories remain; other users are not scanned.

Interactive uninstall separately offers configuration deletion and preset-library deletion. Configuration deletion is selected by default; library deletion is not. Only known OpenGlass values in the uninstalling user's HKCU and HKLM are removed. Other user profiles are preserved and may need manual cleanup while signed in as those users.

Silent uninstall uses the same defaults: `/nodeleteconfig` preserves configuration and its managed resources; `/deletepresets` removes `%ProgramData%\OpenGlass\Presets` without deleting fixed current resources. Other-user resources are preserved.

## Storage and resource lifetime

Each entry has one current directory in `%ProgramData%\OpenGlass\Presets\Library`. Updates use temporary staging/recovery directories, not permanent revisions or a library index. Broken entries are reported individually. Delete actually removes library content; failed cleanup is reported and retried.

Applied resources have fixed paths in `%ProgramData%\OpenGlass\Configuration\Machine` or `Configuration\Users\<original SID>`. Eligible protected files use hard links first, then copies; writable external sources are copied. Updates replace file directory entries and never rewrite shared file content or ACLs. Deleting a preset leaves active/rollback links valid. Storage is released when the last needed link is removed.

Resource contents and absence participate in Save/Revert, including changes at the same path and paired atlas/layout updates. Failed attempts restore the preceding preview. A GUI writer lock prevents competing configuration previews; interrupted operations require recovery by their original user. Successful operations do not create persistent drafts. The old indexed library is imported once without moving old live resources or modifying registry state; old paths are retained for compatibility.

Uninstall has independent library and configuration choices. Library cleanup preserves fixed current resources. Configuration cleanup targets machine and uninstall-account resources only; other users are preserved.

## Author and LICENSE

For new presets, Author with LICENSE identifies the declared LICENSE rights holder; without LICENSE it identifies a reference source, not ownership. OpenGlass does not verify either claim. Without source metadata, New preset starts with `Untitled preset` and the last entered author, falling back to the original interactive user's account name. Both fields are editable; a suggested account name does not verify rights. Source and Update metadata retain their existing values. Missing LICENSE is shown as Not provided.

Metadata is editable for imported and local entries. Known sources and attached third-party terms are preserved as flat notices, without an import-based edit lock or a license-prefix template. Updating one's own entry can change its own terms while retaining external terms. New LICENSE applies to images; configuration, accent RGB and layout retain OpenGlass Attribution v1. Legacy packages retain original author information and license scope. Active-resource notices survive library deletion and restart.
