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

MILComp remains experimental because some features are not yet implemented, and the [configuration reference](Configuration-and-registry-reference) notes which settings it does not fully support.

Only the General Availability versions above are supported. OpenGlass supports x64 Windows only. Windows Insider builds, other prerelease versions, and Windows Server versions other than 2022 are unsupported, and running OpenGlass on them can crash DWM.

### Windows 11 release names and build trains

Release names don't follow the order of the compositor architectures: 26H2 uses build 26300, while 26H1 uses build 28000. 24H2, 25H2, and 26H2 follow the Legacy path, and 26H1 follows MILComp. Microsoft's [Windows 11 release information](https://learn.microsoft.com/en-us/windows/release-health/windows11-release-information) lists the OS builds and servicing updates for each release.

When checking compatibility or filing an issue, use the exact OS build and revision shown by `winver`. Release names are too imprecise to identify a supported binary. A DWM DLL's internal file version can differ from the OS build.

## Installer and DWM architectures

The installer automatically installs the matching `OpenGlass.dll` for your build: Legacy for builds 17763 through 27999, and MILComp for build 28000 and later. Falling within an architecture's range does not mean every build in that range is supported. If Windows is upgraded across the build 28000 boundary, run the installer again to install the matching binary.

For implementation details and architecture separation, see [Runtime design](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Runtime.design.md#shared-and-private-ownership) and [How OpenGlass renders glass](How-OpenGlass-renders-glass). Legacy's compositor hooks are not available on the MILComp path (see [issue #260](https://github.com/ALTaleX531/OpenGlass/issues/260)).

## Compatibility decisions

Whether OpenGlass works depends on the exact build and revision. Startup checks may reject incompatible binaries before hooking begins. For implementation details, see [Module ranges and recognized builds](Maintaining-DWM-projections#module-ranges-and-recognized-builds).
