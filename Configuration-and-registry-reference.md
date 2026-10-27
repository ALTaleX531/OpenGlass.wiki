# Configuration and registry reference

For the operation boundaries and their rationale, see [Configuration design principles](Configuration-design).

Use the OpenGlass GUI for normal configuration. Manual registry edits take effect only after a corresponding color/theme notification or an OpenGlass restart. Startup-only settings such as `DisabledHooks` always require a restart. The GUI can edit, save and revert configuration while OpenGlass is not loaded. DWM refresh delivery is best-effort and does not determine whether configuration writes or recovery succeeded; OpenGlass reads saved settings when it next loads. Automatic color selection still requires Explorer to calculate the wallpaper color.

The GUI writes settings immediately. **Save** synchronizes the current original-user RGB to AccentColorMenu and accepts the preview after that write succeeds; **Revert** or closing the editor restores the net changes made by this GUI across both configuration layers and the separate Windows state. No-op writes stay clean, and changing a value back removes its net change. Untouched external values are preserved. An external change to an already modified value does not discard its original rollback baseline. Failed restoration is reported and remains pending for retry. Esc is reserved for focused controls; it does not trigger global Revert.

The GUI requests administrator privileges at startup and preserves the original interactive user's identity, including when alternate administrator credentials are used. Service, symbol and diagnostic operations retain their own administrative targets and are independent of configuration Save/Revert.

## Editing scope and read order

To display changes made outside the GUI, hold **Shift** while opening **More**, then choose **Sync**. It reloads the current layer's controls and notices, Windows color state, the preset library, transparency/power diagnostics and dwm.exe WER configuration. Save or Revert all pending changes before using Sync. The option is disabled until the preview is clean, including any pending recovery, and the action checks again before running. It does not implicitly save or revert, write configuration or send a DWM refresh. It cannot run during a preview operation or shutdown. Library loading uses the existing Refresh recovery/cleanup behavior. Symbol-download progress and its selected inputs are preserved.

The editor defaults to HKLM. Launch `OpenGlassGUI.exe --scope=hkcu` to edit the original interactive user's configuration, or use `--scope=hklm` explicitly. Scope values are case-insensitive; invalid values and conflicting duplicate arguments are rejected. The scope is fixed for the window's lifetime. The title shows `(HKLM)` or `(HKCU: user)`.

Hold **Shift** while clicking **More** to reveal **Switch to HKCU/HKLM view**. Save or Revert pending edits and finish symbol downloads before switching. The editor opens a replacement window in the same process, retaining the original user, window placement and selected tab without changing configuration or accent color.

The **System** tab follows the selected scope too: `DisableGlassOnBattery`, `GlassSafetyZoneMode` and `DisabledHooks` are ordinary OpenGlass settings. Administrator privileges do not select their hive. WER dump configuration on **Diagnostics** remains an independent HKLM operation.

Both layers use `SOFTWARE\Microsoft\Windows\DWM`. HKCU here means the original interactive user, not the elevated administrator account. Controls show and edit only the selected layer. Missing or invalid values show the control's local default; values from the other layer are never copied into ordinary controls. A yellow warning icon in HKLM means the current user's HKCU setting takes precedence; the machine setting remains editable. An information icon in HKCU means no valid user value exists and HKLM is inherited at runtime. An explicitly stored value equal to the default is still a local setting, not inheritance. Tooltips explain only the layer relationship, without exposing internal Override variants. Accent RGB remains separate original-user Windows state.

Runtime lookup is independent of the editing scope:

| Property | Lookup order |
| --- | --- |
| Ordinary setting | HKCU → HKLM → built-in default |
| Overridable colorization setting | HKCU Override → HKLM Override → HKCU base → HKLM base → built-in default |

Invalid types are skipped. **Compatibility change:** a machine Override now takes precedence over a Windows user base value. Both Legacy and MILComp use this order. The GUI transparency diagnostics use the same effective DWORD lookup, including fallback to HKLM when the user value has an invalid type; the displayed source identifies the value actually selected.

Resource strings accept `REG_SZ` and `REG_EXPAND_SZ`; environment variables are not expanded. Presets capture the effective text, while Revert preserves the original registry type and bytes.

For valid values, 3.1.0 restores the ordering used before `d6b4414` (2026-08-02), reversing the intermediate order used through 3.0.2. See the [five affected pairs and rollback guidance](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlassGUI/Configuration.design.md#2-layer-display-inheritance-and-defaults) before upgrading.

Ordinary non-color edits and resets affect only the selected layer; color selection has the explicit two-Override cleanup described below. **Default means no customization in this scope**: removing a value restores normal inheritance, so a value in the other layer may still apply. No registry marker suppresses inheritance. Inactive and maximized variants retain their existing base-value fallback rules. An HKLM edit can remain hidden by an HKCU value; this is not a failed write and the GUI does not automatically delete the user value.

[Presets](Preset-packages) capture the effective configuration across both layers. For ordinary settings, applying explicit values to HKLM removes only the original user's conflicting values for covered settings; harmless same-value entries remain. Applying to HKCU preserves HKLM. An ordinary preset default deletes only the target-layer value in either case. Windows base colors are handled separately, not removed as preset cleanup. With system-transparency mapping enabled, `ColorizationOpaqueBlend` instead targets the original user's `EnableTransparency`, and Default explicitly writes 1; see [Colorization settings](#colorization-settings).

## Restore defaults

**Restore defaults...** in the bottom-left **More** menu removes all known OpenGlass custom settings in the current editing scope, including manual settings excluded from preset packages. It preserves Windows base colors, Windows transparency, unknown values, the other layer and separate diagnostic settings. Default means no customization in this scope, so values inherited from the other layer can still apply. If no values need removing, the operation leaves the preview unchanged and sends no DWM refresh.

Reset is an immediate preview: **Save** accepts it and **Revert** restores the captured raw values. A failed reset rolls back only that attempt. HKLM reset requires an elevated token. The GUI reports when reset settings require a DWM restart or sign-out; it does not perform either automatically.

## Optional merge

**Merge into HKLM...** or **Merge into HKCU...** in the bottom-left **More** menu follows the current editing scope. Startup does not require migration or reject a configuration using both layers.

The merge previews affected values, conflicts and source deletions using the current lookup order. It examines only HKLM and the original interactive user, preserves the five Windows base color values in both layers, and uses stable Override forms where needed for color configuration.

- **Into HKLM:** copy the effective configuration into the machine layer, then remove corresponding valid OpenGlass user values. This direction requires an elevated token.
- **Into HKCU:** establish the effective configuration in the original interactive user's layer and preserve all HKLM values for other users. This action does not itself require an elevated token; the GUI still elevates at startup.

Merge is disabled while preview changes are pending; **Save** or **Revert** them first. A clean startup also permits merging, just like preset extraction. Merge does not offer an implicit Save/Revert choice. Confirming it starts a pending preview: **Save** accepts the merge, while **Revert** or closing restores the pre-merge configuration. The operation backs up affected raw values in both layers, including absence, and reports any failure to restore them.

## Colorization settings

**Enable transparency** controls Windows transparency for the original interactive user by default, even in the HKLM view. It reads/writes `HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Themes\Personalize\EnableTransparency` (DWORD 0/1) and never deletes it. Missing/invalid values display as disabled. Save accepts the change; Revert/close restore existing raw values exactly, while an originally absent value is restored as DWORD 0. Failed-attempt and interrupted-operation recovery follow the same rule. Presets keep the existing `ColorizationOpaqueBlend` field: capture inverts the Windows boolean, with missing/invalid values captured as 1; application maps zero or Default to an explicit `EnableTransparency=1` and nonzero to 0. `EnableTransparency` itself never appears in a package. Merge and Restore defaults preserve this Windows setting.

Launch `OpenGlassGUI.exe --no-system-transparency` to use the previous behavior: the checkbox reads/writes `ColorizationOpaqueBlend` in the selected editing layer. You can combine this with `--scope=hkcu` or `--scope=hklm`; elevation and switching views preserve the option.

The following ten registry names are **OpenGlassGUI managed settings**. This is a GUI policy group, not a new registry value or a change to runtime compatibility.

| Managed settings | GUI rule | Scope |
| --- | --- | --- |
| `ColorizationColor`, `ColorizationAfterglow` | Manual directly updates their RGB while preserving each alpha; Automatic obtains RGB through the shell refresh. | Always the original interactive user's HKCU, including HKLM editing/application. |
| `ColorizationColorOverride`, `ColorizationAfterglowOverride` | Never capture, create or apply. Color operations always delete both variants in both hives; only checkpoint recovery may restore deleted values. | Original-user HKCU and HKLM, independent of the editing scope. |
| `ColorizationColorBalance`, `ColorizationAfterglowBalance`, `ColorizationBlurBalance` | Ignore in new preset capture, schema 3 application and ordinary GUI editing. Never directly write or delete. Schema 3 fields are reported ignored and remain in the original digest; compatibility conversion is specified below. | Neither layer is edited. |
| `ColorizationColorBalanceOverride`, `ColorizationAfterglowBalanceOverride`, `ColorizationBlurBalanceOverride` | The only balance configuration recorded and written by the GUI. Capture resolves explicit Overrides across both hives; absence means uncustomized. | Ordinary editing targets the selected layer; preset application and Merge retain their ordinary scope rules. |

Compatibility exception: schema 1/2 import and explicit Merge may convert effective legacy base balances to balance Overrides when no valid explicit Override takes precedence. They write only Overrides to the selected target and preserve all base keys. This preserves old appearance settings; it does not authorize new preset capture to promote Windows-generated balances. The runtime still accepts manually configured base/Override values. Windows API side effects are separate from GUI configuration writes; the accepted base-balance updates remain possible. Color Override cleanup occurs during color selection/preset application, not as unsolicited startup cleanup or during an unrelated edit.

| Key name | Type | Description |
| --- | --- | --- |
| `ColorizationColor(Override)`<br>`ColorizationColorInactive`<br>`ColorizationAfterglow(Override)` | DWORD | ARGB glass color (alpha is ignored). The Inactive color is used by Vista glass, and afterglow by Windows 7 glass. |
| `ColorizationColorBalance(Override)`<br>`ColorizationAfterglowBalance(Override)`<br>`ColorizationBlurBalance(Override)` | DWORD | Windows 7 Aero composition parameters. |
| `GlassOpacity`<br>`GlassOpacityInactive` | DWORD | Vista glass color intensity from 0–100%; default 63%. The GUI also stores the Windows 7 intensity slider in `GlassOpacity`; Windows 7 rendering uses the three balance values. |
| `ColorizationColorCaption` and its Inactive/Maximized variants | DWORD | Caption color in `0xBBGGRR`. `0xFFFFFFFF` uses the accent color, `0xFFFFFFFE` reads the theme's `TEXTCOLOR`, and `0xFFFFFFFD` picks automatically. |
| `ColorizationOpaqueBlend` | DWORD | Controls whether the glass effect is opaque; default 0. |
| `ColorizationBaseTransparent`<br>`ColorizationBaseMaximized`<br>`ColorizationBaseOpaque` | DWORD | ARGB blend base. `0xFFFFFFFE` selects automatically and `0xFFFFFFFF` reads theme `COLORIZATIONCOLOR`. |
| `ColorizationOpaqueBlendPriority` | DWORD | `0` uses Vista selection, `1` uses Windows 7 selection, and `0xFFFFFFFF` selects from `GlassType`. |
| `ColorizationOpacity` and its Inactive/Maximized variants | DWORD | Additional 0–100% glass blending factors. `0xFFFFFFFE` selects automatically and `0xFFFFFFFF` reads theme `COLORIZATIONOPACITY`. |

The **Glass colors** page provides Vista and Windows 7 color presets and one intensity control. Detailed colorization controls have been removed; manual balance and other advanced registry settings remain supported.

The color palette is an icon ListView with names below the swatches. Click or press **Enter/Space** to apply a color. For **Custom**, either key first selects its existing color; when already selected, either key opens the color dialog. Double-clicking Custom also opens the dialog. Canceling the dialog makes no further color change. An explicit Custom choice remains selected even when its color and intensity match a built-in swatch. This preference is local to the GUI, not saved in configuration or packages.

Entering the palette starts focus at the selected swatch. Arrow keys and Home/End move the visible focus highlight without applying a color; settings refreshes preserve ongoing keyboard navigation. The selection highlight stays consistent when focus moves or the window becomes inactive. The palette wraps to the available width and uses the page's scrolling.

The multicolor **Automatic** swatch sets the original user's AutoColorization=1 and synchronously sends the forced wallpaper-color request used by UpdateWallpaperTransition. Clicking it also obtains the native image-calculation alpha for the selected layer's GlassOpacity and, in Win7 mode, the three balance Overrides, within the same reversible preview. Balances use the original alpha directly; GlassOpacity is rounded to a percentage. The Shell's final registry alpha is not used as the calculation result. The inspected native algorithm normally bounds alpha to 125..175; see [the formula, fallback/cache behavior and percentage rounding](Configuration-design#native-alpha-and-later-wallpaper-changes). Later wallpaper changes update RGB while retaining this explicit strength. Automatic refresh/recovery and preset application retain their own intensity settings. Fixed/custom swatches set it to 0 and directly update ColorizationColor/ColorizationAfterglow RGB while preserving their alpha, and DWM AccentColor as 0xFFBBGGRR, then send a targeted ImmersiveColorSet notification. Explicit AccentColorMenu synchronization waits for Save and ignores color-selection policies. Both delete ColorizationColorOverride and ColorizationAfterglowOverride from original-user HKCU and HKLM, regardless of editing scope. ColorizationColor and ColorizationAfterglow target that user's HKCU even from an HKLM editor, so neither layer may retain a blocking color Override. Revert restores all four original values or absences. The new GUI does not create or apply either Override, including from old packages or Merge; rollback of its own deletion is the only write-back exception. They remain available to manual registry users at runtime. Access to both layers is required before changing colors; other users are not inspected. These original-user Windows operations are independent of editing scope. Color rollback restores mode/manual RGB through these mode-specific operations; Automatic recomputes from the current wallpaper. Direct Manual DWM writes and changed Accent values have raw backups. Automatic recomputes wallpaper RGB; palette/history and accepted side effects such as ColorPrevalence are not individually restored.

The intensity slider stores its value in the selected layer's `GlassOpacity`. Windows 7 mode also derives the three balance Overrides; it does not use the color alpha as slider storage. Manual changes to balance values do not recalculate the stored slider position. Color presets do not reset unrelated reflection, inactive-color or advanced blending settings.

**Enable transparency** displays Windows transparency by default; `--no-system-transparency` instead presents the selected layer's `ColorizationOpaqueBlend` inverted. The color-intensity control uses the classic 10–85% range; Windows 7 balance conversion follows the repository's colorization calculator. Color operations check registry access and the capabilities needed by their forward and recovery paths before modification. Manual directly writes DWM RGB; Automatic and its recovery require the original user's Explorer; leaving Automatic also checks that recovery capability before mutation. An unavailable DWM notification receiver does not itself block editing or recovery. Neither installs GUI color IAT hooks.

## Accent compatibility

The **Override accent** setting replaces eligible Accent blur and acrylic surfaces with OpenGlass effects on both renderers, without altering Windows accent RGB. It does not replace independently composed application backdrops or affect client blur. On the **System** tab, the **Compatibility mitigations** section contains the checkbox **Limit accent override to supported shell windows**, enabled by default. This permits taskbars, tagged Start menus, supported jump lists, taskbar thumbnails, and notification overflow, while leaving ordinary menus and drop-downs on native effects.

Clearing the checkbox allows other eligible Accent windows to use OpenGlass effects, though applications can opt out individually. Developers can configure window properties directly as described in [How OpenGlass renders glass](How-OpenGlass-renders-glass#application-window-properties). Changing this mitigation does not enable Override accent by itself.

## Glass settings

| Key name | Type | Description |
| --- | --- | --- |
| `GlassType` | DWORD | `0` for Windows Vista glass (default), `1` for Windows 7 glass. |
| `GlassOverrideAccent` | DWORD | Replaces accent-blur surfaces, such as the Windows 10 taskbar, on the Legacy renderer; default 0. Currently has no effect on MILComp. |
| `CustomThemeReflection` | String | Reflection texture stretched over the desktop and rendered above glass. |
| `ColorizationGlassReflectionIntensity` | DWORD | Overall reflection multiplier from 0–100%; default 0%. |
| `ColorizationGlassReflectionOpacity` and its Inactive/Maximized variants | DWORD | Base reflection opacity. `0xFFFFFFFE` selects automatically and `0xFFFFFFFF` reads the theme reflection opacity. |
| `ColorizationGlassReflectionParallaxIntensity` | DWORD | Reflection parallax intensity; default 13%. |
| `ColorizationGlassReflectionPolicy` | DWORD | Reflection targets: window frame `1<<0`, Aero Peek `1<<2`, Aero Snap `1<<3`, or `0xFFFFFFFF` everywhere available (default). MILComp currently uses only the window-frame target. |
| `BlurDeviation` | DWORD | Historical encoding of the blur amount for the non-D3D renderer: `BlurAmount = min(BlurDeviation × 0.3, 250)`. Default 30 gives amount 9; 0 disables blur. The GUI shows a rounded amount from 0–30 and writes the corresponding encoding. |
| `BlurOptimization` | DWORD | Non-D3D blur optimization: `0` speed (default), `1` balance, `2` quality. |
| `RoundRectRadius` | DWORD | Glass geometry radius; default 0, Windows 7 style 6. |
| `CustomThemeMaterial` | String | Texture tiled above glass regions. |
| `MaterialOpacity` | DWORD | Material opacity from 0–100%; default 0%. |
| `UseDirect3DRendering` | DWORD | Set to 1 for the D3D11 renderer; default 0. It ignores `BlurDeviation` and `BlurOptimization` and uses a fixed Gaussian σ of 3 px. |

`BlurDeviation` keeps Glass8's registry convention. The GUI labels the decoded value **Blur amount** because it is not interchangeable with a Gaussian σ or radius. Sampling and occlusion margins are calculated separately.

## Theme settings

| Key name | Type | Description |
| --- | --- | --- |
| `CaptionButtons` | DWORD | Caption-button style: `0` vanilla, `1` Vista, `2` Windows 7, `3` Windows 8. |
| `CenterCaption` | DWORD | `0` left, `1` centered, `2` Windows 8 centering. |
| `TextGlowMode` | DWORD | `0` none, `1` atlas glow, `2` atlas glow respecting theme opacity, `3` composited theme glow; the high word specifies glow size. |
| `CustomThemeAtlas` | String | PNG theme atlas with the same layout as the active msstyle. An adjacent `.layout` file may describe its layout. |
| `DisableModernBorders` | DWORD | Set to 1 to disable Windows 11 modern rounded borders. |

## Advanced settings

| Key name | Type | Description |
| --- | --- | --- |
| `DisableGlassOnBattery` | DWORD | Controls the response to Windows energy saver. `1` makes the rendered glass opaque while energy saver is active; `0` leaves its normal transparency unchanged. Default: `1`. |
| `DisabledHooks` | DWORD | Disables handler hooks at startup: `0x1` CaptionTextHandler, `0x2` AccentOverrider, `0x4` GlassFrameHandler, `0x8` GlassReflectionHandler, `0x10` CaptionMetricsTweaker. Combine bits as needed; default `0` disables none. Changes require restarting OpenGlass. The AccentOverrider and GlassReflectionHandler bits currently have no effect on MILComp. |
| `GlassSafetyZoneMode` | DWORD | Controls the extra rendering area used to protect blurred glass from occlusion clipping. `0` disables it, `1` applies it when the tracked glass coverage is visible, and `2` applies it for every otherwise eligible visual-tree draw. Values above `2` are clamped to `2`. Default: `1`. |

Both renderer architectures and GUI diagnostics share `Util::IsEnergySaverEnabled()` and `Util::IsTransparencyEnabled()` from `Common/SystemSettings.hpp`. The transparency query has an `HKEY` overload so the renderers and GUI can read the target user's Personalize key. `IsEnergySaverEnabled()` queries saver state synchronously with `NtPowerInformation(GetPowerSettingValue)`: first `GUID_POWER_SAVING_STATUS`, then `GUID_ENERGY_SAVER_STATUS` only when Battery Saver is off. An unsupported new GUID contributes no active state; other query failures are logged and return false. The second query still detects modern Standard mode when the legacy status is off. Each query reads the first DWORD entry directly because these status GUIDs publish the same state for AC and DC. In the renderers, startup configuration loading reads the current state; subsequent `WM_POWERBROADCAST` power-setting or power-status messages trigger a fresh query and redraw. Both saver GUIDs are subscribed because registration can succeed even for an unsupported GUID. Effective power mode values and OS build thresholds are not used to determine saver state.

Manual deliberately avoids SetUserColorPreference: its multi-step writes allow registry watchers to publish mixed or stale preferences and overwrite newer DWM RGB. The GUI directly writes DWM RGB during preview and synchronizes AccentColorMenu only on Save, without checking color-selection policies. It does not regenerate Start color, palette or history. Manual DWM persistence does not depend on watchers, although late external writes remain possible. Disabling automatic coloring or restoring Manual always writes AutoColorization=0, even for a previously absent value. See [Configuration design](Configuration-design#why-the-gui-avoids-setusercolorpreference) for the rationale and known limitations.

Manual directly updates original-user ColorizationColor/ColorizationAfterglow RGB while preserving each alpha, and writes DWM AccentColor as opaque COLORREF. Automatic uses the synchronous Shell request and synchronizes DWM AccentColor from its resulting RGB. Neither preview path explicitly synchronizes AccentColorMenu. Save reads the current original-user ColorizationColor RGB and writes AccentColorMenu only when different, regardless of editing layer or color-selection policies. The write participates in the existing recovery transaction before the checkpoint is accepted; failure leaves prior previews pending. Shell Automatic requests may themselves change AccentColorMenu, and those actual changes retain raw recovery. The GUI never changes policies, calls private DWM color Get/Set APIs, or normalizes base balances. DWM refresh remains best effort; registry/file recovery remains retryable. Windows can still apply policy colors or consume the previous menu preference during preview. See the core design for these limits.

In the inspected uxtheme versions, an effective `NoChangingStartMenuBackground` flag blocks the getter branch that can call `SetColorPreferenceHelper` and broadcast `WM_SETTINGCHANGE / ImmersiveColorSet`. This can reduce repeated GUI refreshes, but does not disable registry watchers or all broadcasts. Policy refresh can itself notify, and deleting the registry value does not clear a previously cached flag on reread. See [the policy notes](Configuration-design#color-selection-policies) for the value, call conditions and version limits.
