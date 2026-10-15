# Building OpenGlass

## Prerequisites

- Visual Studio 2026 with the Desktop development with C++ workload
- MSVC v145 C++ toolset
- Windows SDK 10.0
- Python 3
- vcpkg manifest integration, using the repository's `vcpkg.json` and overlay ports in `ports/`
- NuGet dependencies from the repository, including VC-LTL and SourceLink

Run `vcpkg integrate install` once for your developer environment, then run the commands below from the repository root in a Visual Studio developer shell.

Restore the shared NuGet packages before the first build, including when building only the theme extension or tests:

```powershell
msbuild OpenGlass.slnx /m /t:Restore /p:Configuration=Release /p:Platform=x64 /p:RestorePackagesConfig=true
```

The extension and test projects reuse the packages restored from the main projects' `packages.config` files. This is the same restore step used by CI; it does not compile the solution.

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

The default output is `Build\x64\Release\common\OpenGlassThemeExtension.dll`. Developers can compile it themselves or download the separate unsigned DLL/PDB artifact described under [Automated CI](#automated-ci). It remains part of full solution builds and produces an unsigned DLL without an Inno Setup dependency. Building or downloading does not register it. See [Windows theme integration](Windows-theme-integration) for customization, manual installation and lifetime management.

## ReleaseSigned

Official releases use `ReleaseSigned`. It depends on the shared signing environment and uses macros that prevent signature abuse. A signed solution package keeps the original unsigned DWM DLLs, Host and GUI, then builds an unsigned `OpenGlassSetup.exe` from those files and the final `OpenGlassSetup.Signed.exe` from the signed ones. The developer theme extension stays unsigned and separate from both installers. Solution packaging uses the latest installed Windows SDK x64 `signtool.exe` when it can find one and otherwise falls back to `PATH`; a direct packaging invocation can set `OpenGlassSignTool` explicitly.

Never mix `ReleaseSigned` and ordinary Release binaries. A `ReleaseSigned` Host enforces Authenticode validation of its DLL and, if the Host itself has a valid signature, requires the DLL to carry the same signer certificate.

Signing credentials, certificate-provider authentication, formal tags, and GitHub Releases stay in the controlled manual release process; GitHub Actions has no access to them.

## Automated CI

The `CI` workflow runs on pull requests targeting `main`, pushes to `main`, and manual dispatches. Its two jobs run in order:

1. **Verify** runs the Python tests and projection Symbol validation for both architectures, then builds only `OpenGlassTests.vcxproj` and runs its non-injecting C++ tests. A failed check or test prevents Build from starting.
2. **Build** runs after Verify succeeds and builds the full Release x64 solution, including both DWM architectures and the theme extension. It checks outputs and the source tree, then uploads the applicable artifacts. `OpenGlassRenderTest` is built, not run as an automated test.

Both jobs use `.github/actions/prepare-build/` for MSBuild, NuGet and vcpkg preparation. `VCPKG_COMMIT` pins vcpkg itself, including its helper scripts, and `VCPKG_FORCE_DOWNLOADED_BINARIES=1` selects that revision's specified build-tool versions. This keeps runner image updates to vcpkg, system CMake or PowerShell from changing these ABI inputs between jobs. The cache identity includes the pinned revision and tool selection; fallback caches still pass through vcpkg's ABI validation. Compiler changes can still legitimately require rebuilding dependencies. Dependency caches are saved before compilation so Build can reuse packages restored or built by Verify. Each job uploads its own MSBuild binary log on failure when one exists.

Both jobs build in `github.workspace` using the same dependency configuration and cache paths. Release builds trim repository and Windows SDK prefixes from embedded file names; the CI triplet also passes source-root trimming flags to dependency builds. SourceLink uses the project's trimmed source paths. PDBs retain full debug information and SourceLink; compiler and linker records can still contain absolute checkout paths, and prebuilt toolchain libraries can retain their vendor's paths.

Keep `#include` path casing consistent with the filenames stored in Git so SourceLink URLs resolve correctly on GitHub.

Every successful Build job uploads a separate Actions artifact named `v<OpenGlassProductVersion>-theme-extension-unsigned`, retained for seven days. It contains exactly:

```text
OpenGlassThemeExtension.dll
OpenGlassThemeExtension.pdb
```

The workflow checks that both files are nonempty and that the DLL is unsigned. This artifact is available for pull requests, pushes and manual runs, including when `package_artifacts` is disabled. It is a developer test build; it is not added to formal Release assets or the main installer. Follow [Windows theme integration](Windows-theme-integration) for manual registration and lifetime management.

Installer packaging remains separate:

- Pull requests do not package the installer or the main symbol archive.
- Pushes to `main` package and upload both.
- Manual runs use the `package_artifacts` switch, which is on by default and only controls installer/symbol packaging.

Packaged runs additionally upload `v<OpenGlassProductVersion>-unsigned`, retained for seven days. It contains exactly:

```text
OpenGlassSetup.exe
OpenGlassSymbols.zip
```

The workflow also checks that both staged DWM DLLs carry the expected architecture description, that the delivered DWM DLLs, Host, GUI and installer are unsigned, and that the symbol ZIP contains exactly the four nonempty PDBs listed above. The theme extension DLL and PDB remain outside these packages. Neither artifact creates a Git tag or GitHub Release, and CI never runs `ReleaseSigned` or touches signing credentials.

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
