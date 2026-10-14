# Building OpenGlass

## Prerequisites

- Visual Studio 2026 with the Desktop development with C++ workload
- MSVC v145 C++ toolset
- Windows SDK 10.0
- Python 3
- vcpkg manifest integration, using the repository's `vcpkg.json` and overlay ports in `ports/`
- NuGet dependencies from the repository, including VC-LTL and SourceLink

Run `vcpkg integrate install` once for your developer environment, then run the commands below from the repository root in a Visual Studio developer shell.

## Solution build

```powershell
msbuild OpenGlass.slnx /m /restore /p:Configuration=Release /p:Platform=x64
```

The solution contains shared Host and GUI projects, one developer theme extension DLL project, and two DWM DLL projects, one per architecture:

- `OpenGlass.Legacy.vcxproj` for builds 17763 through 27999
- `OpenGlass.MILComp.vcxproj` for builds 28000 and later

Use `Release` for local verification. `Debug` is for debugging, and `ReleaseSigned` requires the shared signing environment described below.

Output goes to separate directories:

```text
Build\x64\<Configuration>\common\
Build\x64\<Configuration>\legacy\
Build\x64\<Configuration>\milcomp\
Cache\<ProjectName>\x64\<Configuration>\
```

The Host, GUI and theme extension are built once into `common`, while each architecture gets its own `OpenGlass.dll`, PDB, generated projection metadata, and intermediates.

## Packaging

Inno Setup is optional for ordinary builds. A Release or ReleaseSigned solution build produces the installer and symbol archive when `ISCC.exe` is available and skips the whole packaging step without failing when it is absent. The installer contains both architecture DLLs and writes only the one that matches the detected OS build. It does not include or manage the theme extension. To turn off packaging in a solution build, add `/p:OpenGlassInstallerEnabled=false`.

Every successful package run also creates `OpenGlassSymbols.zip`. It contains the architecture-specific DLL PDBs as `legacy/OpenGlass.pdb` and `milcomp/OpenGlass.pdb`, plus `OpenGlassHost.pdb` and `OpenGlassGUI.pdb` at the archive root.

To build the unified installer directly:

```powershell
msbuild Scripts/OpenGlass.Packaging.proj /m /p:Configuration=Release
```

This command requires Inno Setup and fails if it is missing. It restores and builds both DWM DLLs, the Host and GUI, then writes the installer and symbol archive to `Build\x64\<Configuration>\`. If the compiler is not on `PATH`, set `/p:OpenGlassIsccTool="C:\path\to\ISCC.exe"`.

To build only the theme extension, run:

```powershell
msbuild OpenGlassThemeExtension/OpenGlassThemeExtension.vcxproj /m /p:Configuration=Release /p:Platform=x64
```

The default output is `Build\x64\Release\common\OpenGlassThemeExtension.dll`. Developers compile it themselves; its DLL and PDB are not uploaded as CI artifacts. It remains part of full solution builds and produces an unsigned DLL without an Inno Setup dependency. Building does not register it. See [Windows theme integration](Windows-theme-integration) for customization, manual installation and lifetime management.

## ReleaseSigned

Official releases use `ReleaseSigned`. It depends on the shared signing environment and uses macros that prevent signature abuse. A signed solution package keeps the original unsigned DWM DLLs, Host and GUI, then builds an unsigned `OpenGlassSetup.exe` from those files and the final `OpenGlassSetup.Signed.exe` from the signed ones. The developer theme extension stays unsigned and separate from both installers. Solution packaging uses the latest installed Windows SDK x64 `signtool.exe` when it can find one and otherwise falls back to `PATH`; a direct packaging invocation can set `OpenGlassSignTool` explicitly.

Never mix `ReleaseSigned` and ordinary Release binaries. A `ReleaseSigned` Host enforces Authenticode validation of its DLL and, if the Host itself has a valid signature, requires the DLL to carry the same signer certificate.

Signing credentials, certificate-provider authentication, formal tags, and GitHub Releases stay in the controlled manual release process; GitHub Actions has no access to them.

## Automated CI

The `CI` workflow runs on pull requests targeting `main`, pushes to `main`, and manual dispatches:

- Pull requests run the Python tests, projection Symbol validation for both architectures, a Release solution build including the theme extension, the non-injecting C++ tests, and output and source-tree checks. They do not package.
- Pushes to `main` run the same checks and also package and upload the unified, unsigned installer and symbol archive.
- Manual runs have a `package_artifacts` switch, which is on by default.

Packaged runs upload a single Actions artifact named `v<OpenGlassProductVersion>-unsigned`, retained for seven days. It contains exactly:

```text
OpenGlassSetup.exe
OpenGlassSymbols.zip
```

The workflow also checks that both staged DWM DLLs carry the expected architecture description, that the delivered DWM DLLs, Host, GUI and installer are unsigned, and that the symbol ZIP contains exactly the four nonempty PDBs listed above. The theme extension is compiled with the solution, while its DLL and PDB remain outside artifacts. The artifact name does not create a Git tag or GitHub Release, and CI never runs `ReleaseSigned` or touches signing credentials.

## Tests

```powershell
python -m unittest discover -s Scripts -p "test_*.py"
python -m unittest discover -s .agents/skills/maintain-dwm-offsets/tests -p "test_*.py"
python Scripts/maintain_symbol_catalog.py verify .
python .agents/skills/maintain-dwm-offsets/scripts/validate_projection_symbols.py . --architecture legacy
python .agents/skills/maintain-dwm-offsets/scripts/validate_projection_symbols.py . --architecture milcomp
msbuild OpenGlassTests/OpenGlassTests.vcxproj /m /p:Configuration=Release /p:Platform=x64
Build\x64\Release\common\OpenGlassTests.exe
```

`OpenGlassRenderTest.exe` is an interactive GPU/effect benchmark, not a hermetic automated test. When reporting results, say separately whether it was built and whether it was run manually.

`OpenGlassTests.exe` checks the shared colorization calculations and the extension's color getter/setter registry behavior using isolated test keys, including Override precedence, opacity/alpha conversion and conditional AccentColorMenu writes. There is no separate theme-extension test project. COM registration, DUI behavior and real desktop integration still require manual verification; registration commands are not automated build verification.

Generated projection files live only under each project's `$(IntDir)\Generated\Projection`. Never edit or commit them.
