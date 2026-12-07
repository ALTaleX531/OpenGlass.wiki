# Changelog

## 3.1.0.4276

- Fix glass-frame rendering on system-backdrop windows with minimal or fully extended frame margins.

## 3.1.0.4275

- Update built-in DWM symbol catalogs for recent Windows updates.

## 3.1.0.4274

- Add structured bug and feature request forms.
- Automatically check reported versions, close reports for older builds with instructions to retest the current CI build, and request missing DWM crash details.

## 3.1.0.4273

- **MILComp:** Fix a DWM startup crash on recent Windows 11 26H1 updates.
- **MILComp:** Restore Disable modern borders on recent Windows 11 26H1 updates.
- Fix color preview and saving on systems with missing Windows color values.

## 3.1.0.4266

- Fix glass rendering and DWM crashes with texture-array targets.

## 3.1.0.4258

- Improve Direct2D and Direct3D rendering performance.
- Improve Direct3D rendering state isolation.

## 3.1.0.4226

- Restore recording-border, thumbnail and transition bounds for custom window frames without changing window-content clipping.
- Fix DWM crashes when a window title contains a line break.
- **Legacy:** keep swap-chain content beneath blurred glass in desktop composition.
- Improve configuration editor responsiveness and symbol-download cancellation.

## 3.1.0.4208

- Fix startup crashes caused by changes in DWM instruction ordering and extend crash-loop protection to cover crashes during initialization.
- Temporarily disable GlassFrameIntegrity pending a redesign.

## 3.1.0.4206

- Fix clipped window contents after restoring minimized system-backdrop windows.

## 3.1.0.4201

- **MILComp:** restore Aero Peek glass frames, fades, and reflections, and fix preview shifting, clipping, and window reflection parallax.
- **MILComp:** implement accent blur and acrylic overrides, and fix opaque whole-client blur and incorrect client-blur reflection movement under DPI scaling.
- **MILComp:** fix custom atlas caption-button height and unintended position changes, and add atlas caption-button glow.
- **Accent compatibility:** limit overrides to supported shell windows by default, with a restriction toggle and an application opt-out. See [Accent compatibility](Configuration-and-registry-reference#accent-compatibility).
- **Window appearance:** add application properties to override active and maximized appearance on both renderers, and remove Legacy Accent's forced-active assumption while keeping active/inactive appearance synchronized. See [application window properties](How-OpenGlass-renders-glass#application-window-properties).
- **Window frames:** preserve application-defined extended-frame margins with a non-zero top margin when removing system backdrops.
- **Custom themes:** fix recording border, thumbnail, and maximize/restore animation bounds, including delayed refresh when OpenGlass loads or unloads or the theme or atlas changes.
- **Accent animations:** fix backgrounds becoming transparent in cloned windows.
- **Previews:** fix missing caption-button glyphs, glass borders, and black Accent backgrounds on Windows 10 1809 and 1903, and omit unwanted Accent blur from glass-only previews.
- **Accent lifecycle:** fix an initialization crash and resource leaks after closing overridden windows.
- **GUI icon:** replace the previous Fluent icon with glass-window and registry artwork. See [icon sources and modifications](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlassGUI/Assets/README.md).
- **CI dependency reuse:** cache the installed vcpkg tree and pinned integration for an exact toolchain/dependency match. Verify and Build share matching caches, and misses retain ABI-checked binary/download reuse. See [the build guide](Building-OpenGlass#automated-ci).
- **GUI appearance and composition:** update wxWidgets to 3.3.4, fix pages and controls retaining old colours after light/dark changes, and refresh preset thumbnails without rebuilding library rows. Windows 7 Aero gains an initially collapsed **Composition parameters** section with three independent balance Override sliders. See [colorization settings](Configuration-and-registry-reference#colorization-settings).
- **Shared DWM runtime:** unify entry, engine lifecycle, coverage storage, kernel calculations, caption sizing, centering, clone-state and glow-parameter helpers across Legacy and MILComp while retaining architecture-specific hooks, typed occlusion queries and MILComp-only `ForceRender` calls. See [DWM architectures](Compatibility-and-DWM-architectures#installer-and-dwm-architectures).
- **Projection tools:** select CPU separately from the DWM backend, select platform range groups and whole catalog overrides, and isolate acquisition caches. See [CPU target selection](https://github.com/ALTaleX531/OpenGlass/blob/main/tools/README.md#cpu-target-selection).
- **Caption glow:** fix DWrite glow clipping and oversized shadow render targets.
- **Diagnostics:** correct trimmed source paths and SourceLink mappings, and restore module names in failure logs.

## 3.1.0.4047

- **Custom theme atlas:** match `DWMWindow` themes by class so atlas replacement survives theme-cache changes.
- **Configuration loading:** apply machine settings and defaults when the session is inactive or its user registry is unavailable.
- **Build and CI:** separate verification from full builds and trim source paths while preserving SourceLink. See [the build guide](Building-OpenGlass#automated-ci).

## 3.1.0.4043

- **Developer theme extension:** add a single unsigned DLL for Windows theme application and the classic color page, including the transparency checkbox, localized swatch labels, Automatic RGB alignment with the Shell and OpenGlass color/balance writes. Developers customize it from source or use the separate unsigned CI DLL/PDB artifact, and manage its registration themselves. It participates in solution/CI builds but is excluded from installer packages and formal Release assets. See [Windows theme integration](Windows-theme-integration).
- **Windows transparency:** the GUI controls the original user's `EnableTransparency` by default. Presets retain the `ColorizationOpaqueBlend` field and map its boolean inversely. Default explicitly enables transparency. Preview and recovery never delete the Windows preference. `--no-system-transparency` restores the ordinary DWM mapping. See [the mapping and recovery rules](Configuration-and-registry-reference#colorization-settings).
- **Automatic intensity:** explicit Automatic selection uses the native wallpaper calculation's alpha for `GlassOpacity` and Windows 7 balances. The theme extension retains native alpha while using the Shell's applied RGB. Later wallpaper changes remain a separate Windows behavior. See [the alpha limitation](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlassGUI/Configuration.design.md#native-automatic-alpha-and-later-wallpapers).
- **Accent publication:** GUI preview no longer explicitly synchronizes `AccentColorMenu`. Save publishes the current RGB regardless of color-selection policy, skipping equal values and retaining retryable recovery on failure. Actual Shell side effects during Automatic still participate in recovery. The extension separately follows the native setter's persistence flag, which is not exclusive to Save.

## 3.1.0.3901

- **Configuration editing:** edit HKLM by default or the original user's HKCU, with layer-specific controls, reversible previews and optional merging. Startup no longer requires migration. Shift+More switches the editing view after pending changes are resolved. This restores user-layer editing discussed in [#350](https://github.com/ALTaleX531/OpenGlass/issues/350).
- **Preset library:** capture effective configuration across both layers, and review and trust ZIP imports before applying them. Schema 3 presets are scope-independent. Applied resources have fixed locations independent of the library, so updating or deleting a preset does not break current configuration or Revert. See [Preset library and packages](Preset-packages) for operations, format and licensing.
- **Color handling:** store intensity in `GlassOpacity` and write balance Overrides without directly changing Windows base balances. Color choices remove both color Overrides from both layers. Manual preserves the two glass-color alpha values, updates DWM AccentColor, and synchronizes a changed accent preference unless forced-color policy blocks it. Automatic requests wallpaper coloring, then synchronizes the permitted accent preference and DWM AccentColor from the result. Color refresh uses targeted ImmersiveColorSet notifications without GUI calls to private DWM Get/Set APIs. Background balance resets are described in [#4](https://github.com/ALTaleX531/OpenGlass/issues/4), [#265](https://github.com/ALTaleX531/OpenGlass/issues/265) and [#340](https://github.com/ALTaleX531/OpenGlass/issues/340). Color masking is discussed in [#356](https://github.com/ALTaleX531/OpenGlass/issues/356). See [color settings](Configuration-and-registry-reference#colorization-settings) and [the design rationale](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlassGUI/Configuration.design.md#why-manual-does-not-use-setusercolorpreference).
- **Installer and interface:** the completion-page launch starts the GUI as the original user before its own authenticated elevation. The GUI gains a new Fluent-derived icon with embedded attribution.
- **Dependencies and repainting:** update wxWidgets to 3.3.3, KNSoft.NDK/SlimDetours and SourceLink dependencies. Buffer color-swatch painting and coalesce accent notifications to reduce GUI flicker.

### Lookup compatibility

Overridable values now resolve in this order:

```text
HKCU Override → HKLM Override → HKCU base → HKLM base → default
```

For valid values, this restores the order preceding `d6b4414` (2026-08-02). From that commit through 3.0.2, HKCU base masked HKLM Override. The affected bases are `ColorizationColor`, `ColorizationAfterglow`, `ColorizationColorBalance`, `ColorizationAfterglowBalance` and `ColorizationBlurBalance`, each with its corresponding `Override` variant. Ordinary settings still resolve HKCU → HKLM → default.

See the [backup and rollback guidance](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlassGUI/Configuration.design.md#2-layer-display-inheritance-and-defaults) before upgrading.

See [Configuration and registry reference](Configuration-and-registry-reference) for the editing, merge and managed-color rules. Existing schema 1/2 packages remain readable after validation and conversion, and their original files and licensing are preserved.

## 3.0.2.3749

Adds Windows 11 26H2 support and fixes the inactive window border regression following KB5124010 ([#367](https://github.com/ALTaleX531/OpenGlass/issues/367)). Windows 11 26H1 uses the experimental MILComp implementation. See [Compatibility and DWM architectures](Compatibility-and-DWM-architectures).
