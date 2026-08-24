# Troubleshooting and crash dumps

OpenGlass hooks private DWM implementation details. A crash may make the desktop flash, restart repeatedly, or become temporarily unusable, so keep recovery access available before testing an unfamiliar build.

## Compatibility warnings and projection failures

The new-Windows-version warning appears when either the `uDWM.dll` or `dwmcore.dll` projection schema does not list the current build in `known_builds`. This is a caution, not a support verdict. Choosing **No** ends initialization; choosing **Yes** continues to the independent module-range and exact projection checks.

If either module version is outside its schema's top-level range, initialization ends before symbol download or hook preparation and no projection is published. Inside the range, schema metadata must be structurally valid and every active Required Symbol must validate for both modules before either module publishes projected bindings. A missing or ambiguous Required Symbol, invalid metadata, or failure in either module keeps the complete projected binding set unpublished and the hook set inactive rather than starting partially.

The compatibility dialog's expanded details distinguish unresolved `uDWM.dll` and `dwmcore.dll` descriptors. Symbol download or retry can repair a missing local PDB, but it cannot make a mismatched ABI or unsupported module range valid.

## Symbols do not repair crashes

The GUI's **Download symbols** action is only a manual fallback when OpenGlass reports that it could not download the exact public PDBs for the current `uDWM.dll` or `dwmcore.dll` automatically. It prefetches those PDBs into the symbol cache. It does not repair a DWM crash, change rendering behavior, or provide any other recovery function.

If you experience a DWM crash, open an [OpenGlass GitHub issue](https://github.com/ALTaleX531/OpenGlass/issues/new) promptly and include the exact Windows build and revision plus a full dump. Reddit, Discord, and other third-party posts are not tracked as OpenGlass bug reports.

## Emergency recovery

Long-press <kbd>Ctrl</kbd>+<kbd>Win</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd> to terminate DWM if the system becomes unresponsive. Windows normally restarts it.

For risky testing, ensure WinRE or Safe Mode is available and keep the BitLocker recovery key, a restore point or image, and the previous matching Host/DLL pair accessible.

## Diagnosing opaque glass

If glass renders but remains opaque, open the GUI's **Diagnostics** tab and refresh **Transparency status**. It reports:

- the original interactive user's Windows transparency setting;
- the effective `ColorizationOpaqueBlend` value and whether it came from HKCU, HKLM, or the default;
- the current effective Windows power mode;
- the effective `DisableGlassOnBattery` value and its source; and
- the resulting reason transparency is enabled or suppressed.

This diagnostic is read-only. It is especially useful before changing registry values because Windows transparency, opaque blend, and the battery/energy-saver policy can independently make otherwise working glass appear opaque.

## Collecting a DWM dump

1. Open the elevated OpenGlass GUI.
2. Select **Diagnostics**.
3. Choose a dump directory or keep `%ProgramData%\OpenGlass\dumps`.
4. Select **Enable full dumps**.
5. Reproduce the problem once and preserve the resulting `.dmp` file.

This creates only the per-application key:

```text
HKLM\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps\dwm.exe
```

with `DumpType=2`, `DumpCount=1`, and an explicit expandable dump-folder path. **Disable dumps** removes only this per-application configuration. System-wide WER settings can still apply independently.

The installer provisions the default folder so Windows Error Reporting can collect DWM crashes while ordinary users cannot read them. Uninstall removes that installer-owned folder and its contents, but never deletes a custom folder selected by the user.

See Microsoft's [Collecting User-Mode Dumps](https://learn.microsoft.com/en-us/windows/win32/wer/collecting-user-mode-dumps) documentation for the underlying WER behavior.

## Filing an issue

Include:

- the exact Windows build and revision;
- the OpenGlass version and the installed DLL's Legacy or MILComp `FileDescription` suffix;
- complete reproduction steps;
- relevant OpenGlass registry settings or a preset package;
- the full DWM dump when a crash occurred; and
- screenshots or recordings for visual defects.

For an opacity problem, also include the complete **Transparency status** result. Do not report Insider or preview builds as supported-version regressions. Report whether the new-Windows-version warning appeared. If the compatibility dialog reports missing or ambiguous symbols, include its complete detail text and whether symbol download retry succeeded.
