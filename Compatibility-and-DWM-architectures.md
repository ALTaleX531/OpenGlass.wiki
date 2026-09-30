# Compatibility and DWM architectures

## Supported versions

| Windows version | OS build | OpenGlass implementation | Status |
| --- | --- | --- | --- |
| Windows 10 1809–22H2 | 17763–19045 | Legacy | Stable |
| Windows 11 21H2, 22H2, 23H2 | 22000, 22621, 22631 | Legacy | Stable |
| Windows 11 24H2, 25H2 | 26100, 26200 | Legacy | Stable |
| Windows 11 26H2 | 26300 | Legacy | Stable |
| Windows 11 26H1 | 28000 | MILComp | Experimental |
| Windows Server 2022 | 20348 | Legacy | Supported |

OpenGlass 3.0.2.3749 adds official support for Windows 11 26H2 and fixes the inactive window border regression reported after KB5124010 ([issue #367](https://github.com/ALTaleX531/OpenGlass/issues/367)).

MILComp remains experimental because some features are not yet implemented; the [configuration reference](Configuration-and-registry-reference) notes which settings it does not fully support.

Only the General Availability versions above are supported. Windows Insider builds, other prerelease versions, and Windows Server versions other than 2022 are unsupported, and running OpenGlass on them can crash DWM.

### Windows 11 release names and build trains

Release names don't follow the order of the compositor architectures: 26H2 uses build 26300, while 26H1 uses build 28000. 24H2, 25H2, and 26H2 follow the Legacy path, and 26H1 follows MILComp. Microsoft's [Windows 11 release information](https://learn.microsoft.com/en-us/windows/release-health/windows11-release-information) lists the OS builds and servicing updates for each release.

The OS version and a DWM DLL's file version can differ. Report the OS build shown by `winver`; projection maintenance uses each DWM DLL's own file version.

## Installer and DWM architectures

One source tree builds two architecture-specific `OpenGlass.dll` files:

| Build target | Target builds | Integration path | Status |
| --- | --- | --- | --- |
| `OpenGlass.Legacy.vcxproj` | 17763 through 27999 | Legacy MIL compositor draw-stream hooks | Stable |
| `OpenGlass.MILComp.vcxproj` | 28000 and later | Windows.UI.Composition visual hooks | Experimental |

The installer reads the Windows build and installs only the matching `OpenGlass.dll`: Legacy for builds 17763 through 27999, MILComp for build 28000 and later. Falling inside one of these ranges does not mean every build in it is supported.

If Windows is upgraded across the build 28000 boundary, run the installer again to get the matching DLL. Legacy's compositor hooks are not available on the MILComp path (see [issue #260](https://github.com/ALTaleX531/OpenGlass/issues/260)).

## Compatibility decisions

OpenGlass makes four separate compatibility decisions:

1. **Installer architecture selection.** The OS build selects the Legacy or MILComp DLL, with the switch at build 28000.
2. **Module range.** Each `uDWM.dll` and `dwmcore.dll` schema declares its architecture's version range, and `ModuleRegistry::Freeze` rejects versions outside it before symbol collection or hook preparation.
3. **Recognized build warning.** A schema's `known_builds` list controls only the new-Windows-version warning, which is suppressed only when both module registries recognize their current build. Recognition does not mean the build is supported.
4. **Exact runtime readiness.** Both modules must resolve and validate every active Required projection before either publishes its slots or variables. Support additionally requires semantic evidence from the binaries and testing on the real OS.

In other words, the installer uses the OS build only to pick the DWM architecture. Whether OpenGlass actually works depends on the exact build and revision, the projected private layouts and symbols, verified hook calling contracts, and the capabilities of the corresponding DWM binaries. An architecture match, an open-ended module range, or a `known_builds` entry is never enough to establish support on its own.

When checking compatibility or filing an issue, use the exact build and revision shown by `winver`; release names are too imprecise to identify a supported binary.
