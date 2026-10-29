# Troubleshooting and crash dumps

OpenGlass hooks private DWM internals. A crash can make the desktop flash, restart repeatedly, or become temporarily unusable, so keep recovery access available before testing an unfamiliar build.

## Emergency recovery

Hold <kbd>Ctrl</kbd>+<kbd>Win</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd> to terminate DWM if the system becomes unresponsive. Windows normally restarts it.

DWM crashes can trigger the recovery dialog. **Abort** stops the service. **Retry** tries loading again. **Ignore** leaves the current replacement DWM process running without OpenGlass.

Before risky testing, make sure WinRE or Safe Mode is available, and keep the BitLocker recovery key, a restore point or image, and the previous matching Host/DLL pair within reach.

## Compatibility warnings and projection failures

When a compatibility warning appears, choosing **No** stops startup, while **Yes** proceeds with compatibility checks. Proceeding does not guarantee that the build is supported, because failed version-range or required compatibility checks reject initialization.

Expand the compatibility dialog to see failure details. Downloading a matching PDB can resolve a missing symbol file, but it cannot fix unsupported layouts or calling conventions.

## Diagnostic permissions

Transparency and diagnostic queries are read-only and do not require administrator privileges. GUI symbol downloads and Windows Error Reporting configuration changes require elevation. The current GUI requests elevation at startup.

## Symbols do not repair crashes

Downloading matching symbol files is normal when installing OpenGlass or updating Windows. An exact hit in the built-in catalog can skip these downloads. If automatic downloading fails, go to the **Diagnostics** tab, find the **Symbols** section, enter your chosen path in **Cache path**, and select **Download symbols**. By default, it downloads the PDBs for `uDWM.dll` and `dwmcore.dll` into `%ProgramData%\OpenGlass\symbols`. It does not repair a DWM crash or change rendering behavior, and choosing a different download folder does not change the DLL's runtime cache path.

## Diagnosing opaque glass

If glass renders but stays opaque, go to the **Diagnostics** tab, locate **Transparency status**, and select **Refresh**. Check the **Result** line first to see why transparency is on or off.

This panel shows read-only status from your Windows account and active settings:

- **Windows transparency**: whether your personal Windows transparency setting is turned on.
- **Opaque blend**: whether glass is forced opaque by ColorizationOpaqueBlend, along with its source (personal HKCU, shared HKLM, or default).
- **Energy saver**: whether Windows Battery Saver or Energy Saver is currently active. An active energy saver can make otherwise-working glass opaque.
- **Opaque on saver**: whether transparency is configured to turn off while energy saver is active, along with its source.
- **Result**: the final calculated reason transparency is allowed or suppressed.

To change OpenGlass appearance or transparency options, see the [configuration guide](Configuration-and-registry-reference). Energy saver is controlled in Windows.

## Collecting a crash dump

1. Open the elevated OpenGlass GUI.
2. Select **Diagnostics**.
3. In the **WER crash dumps** section, enter a path in **Dump folder**, or keep the default `%ProgramData%\OpenGlass\dumps`.
4. Select **Enable full dumps**. The status should show **Enabled for dwm.exe: full dump, keep 1**.
5. Reproduce the crash once, then copy and save the resulting `.dmp` file before another crash replaces it.

This enables crash dumps specifically for `dwm.exe`. Enabling and disabling take effect immediately and are independent of **Save** and **Revert**. Disabling removes only this per-application configuration and leaves existing dump files in place. System-wide WER settings can still apply independently.

The installer sets up the default folder so that Windows Error Reporting can collect DWM crashes while ordinary users cannot read the dumps. A custom folder must give the crashing DWM process the access it needs to write a dump. Uninstall removes the installer-owned folder and its contents but never deletes a custom folder you selected.

Microsoft's [Collecting User-Mode Dumps](https://learn.microsoft.com/en-us/windows/win32/wer/collecting-user-mode-dumps) documentation describes the underlying WER behavior.

## Collecting a hang dump

WER's crash settings don't capture a process that is merely hung. If the desktop is still usable, open Task Manager as administrator, go to **Details**, and find the `dwm.exe` for the affected session. Right-click it and choose **Create memory dump file** (the wording varies by Windows version), then keep the file from the location Task Manager shows. See Microsoft's [Task Manager guide](https://learn.microsoft.com/en-us/troubleshoot/windows-server/support-tools/support-tools-task-manager).

Capture the dump while the hang is still happening, before terminating DWM. If that isn't possible, use the emergency recovery shortcut and mention in your report that no hang dump could be captured.

## Filing an issue

Report bugs and crashes in [GitHub Issues](https://github.com/ALTaleX531/OpenGlass/issues/new). Include:

- the exact Windows build and revision shown by `winver`,
- the OpenGlass version and the installed `OpenGlass.dll` variant (find this by right-clicking `OpenGlass.dll`, selecting **Properties** > **Details**, and checking whether the **File description** ends in Legacy or MILComp),
- complete reproduction steps,
- relevant OpenGlass registry settings or a preset package,
- the DWM dump for a crash or hang, if captured, and
- screenshots or recordings for visual defects.

For an opacity problem, also include the complete **Transparency status** result. Insider builds and other prerelease Windows versions are unsupported, so don't report problems on them as regressions on a supported version. Say whether the new-Windows-version warning appeared. If the compatibility dialog reports missing or ambiguous symbols, include its complete detail text and say whether retrying the symbol download helped.
