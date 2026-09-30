# Configuration and registry reference

Use the OpenGlass GUI for normal configuration. Manual registry edits take effect only after a corresponding color/theme notification or an OpenGlass restart. Startup-only settings such as `DisabledHooks` always require a restart.

The GUI writes settings immediately. **Save** keeps the current state, while **Revert** or closing the editor undoes unsaved changes. If the restore fails, the GUI reports the error and keeps the editor open. The GUI asks for administrator privileges at startup and keeps the original interactive user's identity even when alternate administrator credentials are used.

## Read order and GUI write locations

For each documented value, the injected DLL checks these locations in order for the current session:

1. `HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\DWM`
2. `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\DWM`
3. the built-in default

The five Windows colorization properties can be overridden, so their full order is `HKCU Override → HKCU base → HKLM Override → HKLM base → default`.

The official GUI and preset packages manage one system-wide OpenGlass configuration, while the Windows colorization values stay per user:

| GUI write location | Settings |
| --- | --- |
| Original interactive user's `HKEY_USERS\<SID>\SOFTWARE\Microsoft\Windows\DWM` | `ColorizationColor`, `ColorizationAfterglow`, `ColorizationColorBalance`, `ColorizationAfterglowBalance`, and `ColorizationBlurBalance`, including each Override form |
| `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\DWM` | Every other public OpenGlass setting exposed by the GUI |

These are only the GUI's write locations; they do not restrict the DLL's lookup. Transformation packs, plug-ins, and manual configurations can still place any supported setting in either hive, and HKCU takes precedence.

On every startup, the GUI checks for settings stored outside these locations. If it finds any, it offers to migrate them, preserving their effective values and backing up both hives first. If you decline, the configuration stays unchanged and the GUI exits. If a migration fails, the GUI tries to restore both hives, reports any rollback failure, and does not open the editor. When there is nothing to migrate, no prompt appears.

Missing values fall back to built-in defaults. Inactive and maximized variants inherit their base value, and inactive-maximized variants inherit the inactive value. A property's reset button removes its stored copies from both hives, restoring inheritance or the default.

## Colorization settings

| Key name | Type | Description |
| --- | --- | --- |
| `ColorizationColor(Override)`<br>`ColorizationColorInactive`<br>`ColorizationAfterglow(Override)` | DWORD | ARGB glass color (alpha is ignored). The Inactive color is used by Vista glass, and afterglow by Windows 7 glass. |
| `ColorizationColorBalance(Override)`<br>`ColorizationAfterglowBalance(Override)`<br>`ColorizationBlurBalance(Override)` | DWORD | Windows 7 Aero composition parameters. |
| `GlassOpacity`<br>`GlassOpacityInactive` | DWORD | Vista glass color intensity from 0–100%; default 63%. |
| `ColorizationColorCaption` and its Inactive/Maximized variants | DWORD | Caption color in `0xBBGGRR`. `0xFFFFFFFF` uses the system color, `0xFFFFFFFE` reads the theme's `TEXTCOLOR`, and `0xFFFFFFFD` picks automatically. |
| `ColorizationOpaqueBlend` | DWORD | Controls whether the glass effect is opaque; default 0. |
| `ColorizationBaseTransparent`<br>`ColorizationBaseMaximized`<br>`ColorizationBaseOpaque` | DWORD | ARGB blend base. `0xFFFFFFFE` selects automatically and `0xFFFFFFFF` reads theme `COLORIZATIONCOLOR`. |
| `ColorizationOpaqueBlendPriority` | DWORD | `0` uses Vista selection, `1` uses Windows 7 selection, and `0xFFFFFFFF` selects from `GlassType`. |
| `ColorizationOpacity` and its Inactive/Maximized variants | DWORD | Additional 0–100% glass blending factors. `0xFFFFFFFE` selects automatically and `0xFFFFFFFF` reads theme `COLORIZATIONOPACITY`. |

The built-in Vista color presets write `ColorizationColorOverride` and derive `GlassOpacity` from the preset's alpha. The Windows 7 presets write the color, afterglow, and the three balance Override values. Neither kind changes opaque blend, reflection intensity, inactive colors, or the advanced blending settings; [preset packages](Preset-packages), by contrast, replace the wider configuration.

**Enable transparency** presents `ColorizationOpaqueBlend` inverted. The historical color-intensity controls use the classic 10–85% range, and Windows 7 values use the documented [`dwm_colorization_calculator`](https://github.com/ALTaleX531/dwm_colorization_calculator) conversion.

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
