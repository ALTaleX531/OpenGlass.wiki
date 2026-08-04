# Building OpenGlass

## Prerequisites

- Visual Studio 2026 with the Desktop development with C++ workload
- MSVC v145 C++ toolset
- Windows SDK 10.0
- Python 3
- vcpkg manifest integration
- the repository's NuGet dependencies, including VC-LTL and SourceLink

Run `vcpkg integrate install` once for the active developer environment.

## Solution build

```powershell
msbuild OpenGlass.slnx /m /restore /p:Configuration=Release /p:Platform=x64
```

The solution contains shared Host and GUI projects plus two explicit DLL projects:

- `OpenGlass.Legacy.vcxproj` for builds below 28000
- `OpenGlass.MILComp.vcxproj` for builds 28000 and later

The source tree intentionally keeps ordinary `Debug`, `Release`, and `ReleaseSigned` configurations. Architecture selection is performed by the two DLL projects rather than by configuration-name proliferation.

Output is isolated as follows:

```text
Build\x64\<Configuration>\common\
Build\x64\<Configuration>\legacy\
Build\x64\<Configuration>\milcomp\
Cache\<ProjectName>\x64\<Configuration>\
```

Host and GUI are built once into `common`; each architecture receives its own `OpenGlass.dll`, PDB, generated projection metadata, and intermediates.

## Packaging

Inno Setup is optional for ordinary builds. A Release or ReleaseSigned solution build creates both installers when `ISCC.exe` is available and reports a nonfatal skip when it is absent. Set `OpenGlassInstallerEnabled=false` to suppress packaging explicitly.

Each successful package also creates `OpenGlassSymbols.Legacy.zip` or `OpenGlassSymbols.MILComp.zip`, containing the matching DLL, Host, and GUI PDBs.

Build one package explicitly with:

```powershell
msbuild Scripts/OpenGlass.Packaging.proj /m /p:Configuration=Release /p:Architecture=legacy
msbuild Scripts/OpenGlass.Packaging.proj /m /p:Configuration=Release /p:Architecture=milcomp
```

The two installers represent one mutually exclusive product and must combine the common binaries with only the matching architecture DLL.

## ReleaseSigned

Official releases use `ReleaseSigned`, which depends on the shared signing environment and uses macros that prevent signature abuse. Never mix `ReleaseSigned` binaries with ordinary Release binaries; signed and unsigned components are not compatible.

## Tests

```powershell
msbuild OpenGlassTests/OpenGlassTests.vcxproj /m /p:Configuration=Release /p:Platform=x64
Build\x64\Release\common\OpenGlassTests.exe
```

`OpenGlassRenderTest.exe` is an interactive GPU/effect benchmark, not a hermetic automated test. Report separately whether it was built and whether it was exercised manually.

Generated projection files belong only under each project's `$(IntDir)\Generated\Projection`. Do not edit or commit them.
