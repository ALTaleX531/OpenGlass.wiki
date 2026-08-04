# Compatibility and DWM architectures

## Supported versions

- Windows 10 build 17763 (1809) through build 19045 (22H2)
- Windows 11 builds below 28000 with the Legacy package, including build 26200 (25H2)
- Windows 11 builds 28000 and later with the experimental MILComp package
- Windows Server 2022

Only Windows builds from the General Availability channel are supported. Canary, Dev, Beta, Release Preview, and Windows Server versions other than 2022 are unsupported. Running OpenGlass on an unsupported build can crash DWM.

## Choosing a package

One source tree builds two architecture-specific `OpenGlass.dll` files:

| Build target | Target builds | Integration path | Status |
| --- | --- | --- | --- |
| `OpenGlass.Legacy.vcxproj` | 17763 through 27999 | Legacy MIL compositor draw-stream hooks | Stable |
| `OpenGlass.MILComp.vcxproj` | 28000 and later | Windows.UI.Composition visual hooks | Experimental |

Use `OpenGlassSetup.Legacy.exe` below build 28000 and `OpenGlassSetup.MILComp.exe` on build 28000 or later. The Legacy DLL cannot support build 28000+ because the compositor path it hooks was removed; see [issue #260](https://github.com/ALTaleX531/OpenGlass/issues/260).

The MILComp path has been exercised on build 28000 and 28100, including virtual-desktop preview, symbol failure, download retry, and DWM recovery. These results apply only to the tested binaries. An unverified revision is not automatically supported merely because it belongs to the correct architecture family.

## Why marketing versions are insufficient

Windows release names are not a linear compatibility scale. OpenGlass evaluates three distinct facts:

1. the marketing release name, used only for user-facing context;
2. the exact OS build and revision, used to select version intervals; and
3. the compositor capabilities in the actual DWM binaries, used to select the integration architecture.

Microsoft describes Windows 11 26H1/build 28000 as a platform release for selected new devices rather than a conventional in-place feature update from 24H2 or 25H2. Windows Insider development can also use parallel build trains. Consequently, `26H1` or `26H2` alone cannot identify the correct OpenGlass package.

Upstream references:

- [Windows 11 release information](https://learn.microsoft.com/en-us/windows/release-health/windows11-release-information)
- [Build 28000 announcement](https://blogs.windows.com/windows-insider/2025/11/07/announcing-windows-11-insider-preview-build-28000-canary-channel/)
- [Parallel 26H1 Insider build trains](https://blogs.windows.com/windows-insider/2026/06/08/announcing-new-builds-8-june-2026-2/)
