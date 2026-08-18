# Compatibility and DWM architectures

## Supported versions

- Windows 10 build 17763 (1809) through build 19045 (22H2)
- Windows 11 builds below 28000 with the Legacy DWM architecture
- Windows 11 builds 28000 and later with the experimental MILComp DWM architecture
- Windows Server 2022

Only Windows builds from the General Availability channel are supported. Canary, Dev, Beta, Release Preview, and Windows Server versions other than 2022 are unsupported. Running OpenGlass on an unsupported build can crash DWM.

## Installer and DWM architectures

One source tree builds two architecture-specific `OpenGlass.dll` files:

| Build target | Target builds | Integration path | Status |
| --- | --- | --- | --- |
| `OpenGlass.Legacy.vcxproj` | 17763 through 27999 | Legacy MIL compositor draw-stream hooks | Stable |
| `OpenGlass.MILComp.vcxproj` | 28000 and later | Windows.UI.Composition visual hooks | Experimental |

Run `OpenGlassSetup.exe` on every supported system. The installer reads the exact Windows build and installs only the matching `OpenGlass.dll`: Legacy on builds 17763 through 27999, or MILComp on build 28000 and later. There is no manual architecture choice.

Both DLLs are carried inside the installer, but only one is written to the installation directory. If Windows is upgraded across the build 28000 boundary, run the installer again so the installed DLL matches the new compositor architecture. The Legacy DLL cannot support build 28000+ because the compositor path it hooks was removed; see [issue #260](https://github.com/ALTaleX531/OpenGlass/issues/260).

The MILComp path has been exercised on build 28000 and 28100, including virtual-desktop preview, symbol failure, download retry, and DWM recovery. These results apply only to the tested binaries. An unverified revision is not automatically supported merely because it belongs to the correct architecture family.

## Compatibility details

The installer uses the OS build only to select the DWM architecture. Runtime support still depends on the exact build and revision, the projected private layouts and symbols, and the capabilities verified in the corresponding DWM binaries. An architecture match alone does not establish support for an otherwise unverified Windows revision.

Use the exact build and revision reported by `winver` when checking compatibility or filing an issue. Release names are not precise enough to identify a supported binary.
