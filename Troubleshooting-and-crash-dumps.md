# Troubleshooting and crash dumps

OpenGlass hooks private DWM implementation details. A crash may make the desktop flash, restart repeatedly, or become temporarily unusable, so keep recovery access available before testing an unfamiliar build.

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

For an opacity problem, also include the complete **Transparency status** result. Do not report Insider or preview builds as supported-version regressions. If the compatibility dialog reports missing or ambiguous symbols, include its complete detail text and whether symbol download retry succeeded.
