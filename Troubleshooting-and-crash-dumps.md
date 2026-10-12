# Troubleshooting and crash dumps

OpenGlass hooks private DWM internals. A crash can make the desktop flash, restart repeatedly, or become temporarily unusable, so keep recovery access available before testing an unfamiliar build.

## Compatibility warnings and projection failures

The new-Windows-version warning appears when either projection schema doesn't list its module's build in `known_builds`. Choosing **No** ends initialization, and **Yes** continues to the version and projection checks. The warning by itself doesn't determine whether the build is supported.

If `uDWM.dll` or `dwmcore.dll` is outside its schema's version range, initialization stops before symbol download or hook preparation. Within the range, both modules must pass metadata and required-symbol validation before any hooks start, so missing or ambiguous required symbols keep OpenGlass inactive.

Expand the compatibility dialog to see which module and symbols failed. Downloading the matching PDB can fix a missing symbol file, but it cannot fix unsupported layouts or calling conventions.

## Diagnostic permissions

Transparency and WER status queries do not require administrator privileges. GUI symbol downloads and WER configuration changes require elevation. Their controls are disabled without it, and the action handlers also check privileges; the rest of Diagnostics remains available. Selecting another symbol directory does not bypass this check. The default shared cache grants ordinary users read access, with write access reserved for administrators, SYSTEM and DWM.

The current GUI still elevates at startup because the shared preset library is protected in ProgramData. Per-control permission checks do not change that startup policy.

## Symbols do not repair crashes

OpenGlass first tries its built-in symbol catalog and falls back to matching public PDBs when needed. If automatic downloading fails, use the GUI's **Download symbols** action. It downloads the PDBs for the current `uDWM.dll` and `dwmcore.dll` into the selected cache folder (by default `%ProgramData%\OpenGlass\symbols`). It does not repair a DWM crash or change rendering behavior, and choosing a different download folder does not change the DLL's runtime cache path.

Report DWM crashes in an [OpenGlass GitHub issue](https://github.com/ALTaleX531/OpenGlass/issues/new), including the exact Windows build and revision and a full dump. Posts on third-party forums and chats are not tracked as OpenGlass bug reports.

## Emergency recovery

Hold <kbd>Ctrl</kbd>+<kbd>Win</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd> to terminate DWM if the system becomes unresponsive. Windows normally restarts it.

Before risky testing, make sure WinRE or Safe Mode is available, and keep the BitLocker recovery key, a restore point or image, and the previous matching Host/DLL pair within reach.

## Diagnosing opaque glass

If glass renders but stays opaque, open the GUI's **Diagnostics** tab and refresh **Transparency status**. It reports:

- the original interactive user's Windows transparency setting;
- the effective `ColorizationOpaqueBlend` value and whether it came from HKCU, HKLM, or the default;
- whether Windows Battery Saver or Energy Saver is active, using the same query as the renderers;
- the effective `DisableGlassOnBattery` value and its source; and
- the resulting reason that transparency is enabled or suppressed.

This check is read-only. Windows transparency, opaque blend, and energy saver can each make working glass look opaque.

## Collecting a crash dump

1. Open the elevated OpenGlass GUI.
2. Select **Diagnostics**.
3. Choose a dump folder, or keep the default `%ProgramData%\OpenGlass\dumps`.
4. Select **Enable full dumps**.
5. Reproduce the crash once, then save the resulting `.dmp` file before another crash replaces it.

This creates only the per-application key:

```text
HKLM\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps\dwm.exe
```

with `DumpType=2`, `DumpCount=1`, and a `REG_EXPAND_SZ` dump folder path; the folder is created first. Enabling and disabling take effect immediately and are independent of **Save** and **Revert**. **Disable dumps** removes only this per-application configuration and leaves existing dump files in place. System-wide WER settings can still apply independently.

The installer sets up the default folder so that Windows Error Reporting can collect DWM crashes while ordinary users cannot read the dumps. A custom folder must give the crashing DWM process the access it needs to write a dump. Uninstall removes the installer-owned folder and its contents but never deletes a custom folder you selected.

Microsoft's [Collecting User-Mode Dumps](https://learn.microsoft.com/en-us/windows/win32/wer/collecting-user-mode-dumps) documentation describes the underlying WER behavior.

## Collecting a hang dump

WER's crash settings don't capture a process that is merely hung. If the desktop is still usable, open Task Manager as administrator, go to **Details**, and find the `dwm.exe` for the affected session. Right-click it and choose **Create memory dump file** (the wording varies by Windows version), then keep the file from the location Task Manager shows. See Microsoft's [Task Manager guide](https://learn.microsoft.com/en-us/troubleshoot/windows-server/support-tools/support-tools-task-manager).

Capture the dump while the hang is still happening, before terminating DWM. If that isn't possible, use the emergency recovery shortcut and mention in your report that no hang dump could be captured.

## Filing an issue

Include:

- the exact Windows build and revision;
- the OpenGlass version and the installed DLL's Legacy or MILComp `FileDescription` suffix;
- complete reproduction steps;
- relevant OpenGlass registry settings or a preset package;
- the DWM dump for a crash or hang, if captured; and
- screenshots or recordings for visual defects.

For an opacity problem, also include the complete **Transparency status** result. Insider builds and other prerelease Windows versions are unsupported, so don't report problems on them as regressions on a supported version. Say whether the new-Windows-version warning appeared. If the compatibility dialog reports missing or ambiguous symbols, include its complete detail text and say whether retrying the symbol download helped.
