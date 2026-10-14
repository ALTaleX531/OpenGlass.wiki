# OpenGlass Wiki

OpenGlass restores Aero-style glass effects by loading an architecture-specific `OpenGlass.dll` into `dwm.exe`. The installer picks the right DLL for your Windows build automatically. Because OpenGlass hooks private DWM internals, check that your exact build is supported and keep a way to recover.

Windows 11 26H2 is supported starting with OpenGlass 3.0.2.3749. [Compatibility and DWM architectures](Compatibility-and-DWM-architectures) lists the supported versions and explains the difference between Legacy and MILComp.

## User documentation

- [Compatibility and DWM architectures](Compatibility-and-DWM-architectures)
- [Configuration design principles](Configuration-design)
- [Configuration and registry reference](Configuration-and-registry-reference)
- [Preset library and packages](Preset-packages)
- [Troubleshooting and crash dumps](Troubleshooting-and-crash-dumps)

## Developer documentation

- [Changelog](Changelog)
- [Building OpenGlass](Building-OpenGlass)
- [Windows theme integration — developer extension](Windows-theme-integration)
- [How OpenGlass renders glass](How-OpenGlass-renders-glass)
- [DWM frame pipeline](DWM-frame-pipeline)
- [Porting OpenGlass to new Windows builds](Porting-OpenGlass-to-new-Windows-builds)
- [Maintaining DWM projections](Maintaining-DWM-projections)
- [Pre-resolved symbol catalog](Pre-resolved-symbol-catalog)

The [main repository](https://github.com/ALTaleX531/OpenGlass) has download links, a short project overview, credits, and support information.
