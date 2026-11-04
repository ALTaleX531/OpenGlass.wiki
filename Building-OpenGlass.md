# Building OpenGlass

## Prerequisites

- Visual Studio 2026 with the Desktop development with C++ workload
- MSVC v145 C++ toolset
- Windows SDK 10.0
- Python 3.11+
- vcpkg manifest integration, using the repository's `vcpkg.json` and overlay ports in `ports/`
- NuGet dependencies from the repository, including VC-LTL and SourceLink

The GUI uses wxWidgets 3.3.4 with a Windows light/dark switching fix from the [pinned overlay](https://github.com/ALTaleX531/OpenGlass/blob/main/ports/wxwidgets/README.md). With vcpkg manifest installation enabled, local MSBuild builds recheck or update dependencies when overlay files are added, changed, or removed.

Run `vcpkg integrate install` once for your developer environment, then run the commands below from the repository root in a Visual Studio developer shell.

Install the pinned Python tool dependencies with the interpreter used by MSBuild's
`ProjectionPython` property. See [Python setup](https://github.com/ALTaleX531/OpenGlass/blob/main/tools/README.md#dependencies).

```powershell
python -m pip install -r requirements.txt
```

## Solution build

```powershell
msbuild OpenGlass.slnx /m /restore /p:RestorePackagesConfig=true /p:Configuration=Release /p:Platform=x64
```

This restores shared NuGet packages, then builds the solution.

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

### Optional single-project builds

Before the first standalone tests, theme-extension, or render-test build, restore shared NuGet packages because these projects lack their own `packages.config` and reuse solution packages:

```powershell
msbuild OpenGlass.slnx /m /t:Restore /p:RestorePackagesConfig=true /p:Configuration=Release /p:Platform=x64
```

To build only the theme extension, run:

```powershell
msbuild OpenGlassThemeExtension/OpenGlassThemeExtension.vcxproj /m /p:Configuration=Release /p:Platform=x64
```

The default output is `Build\x64\Release\common\OpenGlassThemeExtension.dll`. Developers can compile it themselves or download the separate unsigned DLL/PDB artifact described under [Automated CI](#automated-ci). It remains part of full solution builds and produces an unsigned DLL without an Inno Setup dependency. Building or downloading does not register it. See [Windows theme integration](Windows-theme-integration) for customization, manual installation and lifetime management.

## Packaging

Inno Setup is optional for ordinary builds. A Release or ReleaseSigned solution build produces the installer and symbol archive when `ISCC.exe` is available and skips the whole packaging step without failing when it is absent. The installer contains both architecture DLLs and writes only the one that matches the detected OS build. It does not include or manage the theme extension. To turn off packaging in a solution build, add `/p:OpenGlassInstallerEnabled=false`.

Every successful package run also creates `OpenGlassSymbols.zip`. It contains the architecture-specific DLL PDBs as `legacy/OpenGlass.pdb` and `milcomp/OpenGlass.pdb`, plus `OpenGlassHost.pdb` and `OpenGlassGUI.pdb` at the archive root.

To build the unified installer directly:

```powershell
msbuild Scripts/OpenGlass.Packaging.proj /m /p:Configuration=Release
```

This command requires Inno Setup and fails if it is missing. It requires shared NuGet packages already restored using Solution build or Optional single-project builds. It builds both DWM DLLs, the Host and GUI, then writes the installer and symbol archive to `Build\x64\<Configuration>\`. If the compiler is not on `PATH`, set `/p:OpenGlassIsccTool="C:\path\to\ISCC.exe"`.

## ReleaseSigned

Official releases use `ReleaseSigned`. It depends on the shared signing environment and uses macros that prevent signature abuse. A signed solution package keeps the original unsigned DWM DLLs, Host and GUI, then builds an unsigned `OpenGlassSetup.exe` from those files and the final `OpenGlassSetup.Signed.exe` from the signed ones. The developer theme extension stays unsigned and separate from both installers. Solution packaging uses the latest installed Windows SDK x64 `signtool.exe` when it can find one and otherwise falls back to `PATH`. A direct packaging invocation can set `OpenGlassSignTool` explicitly.

Never mix `ReleaseSigned` and ordinary Release binaries. A `ReleaseSigned` Host enforces Authenticode validation of its DLL and, if the Host itself has a valid signature, requires the DLL to carry the same signer certificate.

Signing credentials, certificate-provider authentication, formal tags, and GitHub Releases stay in the controlled manual release process, and GitHub Actions has no access to them.

## Automated CI

The `CI` workflow runs on pull requests targeting `main`, pushes to `main`, and manual dispatches. Its single **Build** job builds the full Release x64 solution, including both DWM architectures and the theme extension, checks outputs and the source tree, and uploads the applicable artifacts. Projection generation validates schemas and consumers during the build. CI does not execute Python or C++ tests or repeat the projection validators separately. `OpenGlassTests` and `OpenGlassRenderTest` are compiled as solution projects without being run.

Build prepares MSBuild, NuGet, and vcpkg once via `.github/actions/prepare-build/`. See [Windows dependency reuse](https://github.com/ALTaleX531/OpenGlass/blob/main/.github/actions/prepare-build/README.md) for cache details. It uploads its MSBuild binary log on failure when one exists.

Release and ReleaseSigned produce repository-relative source names without a leading separator. They also trim Windows SDK prefixes. Debug preserves full source paths, and CI passes trimming flags to dependency builds. PDBs retain full debug information and SourceLink, which matches trimmed repository paths. Compiler and linker records can still contain absolute checkout paths, and prebuilt libraries can retain vendor paths.

C++ modules using WIL retain standard CRT initialization, which supplies the originating module name in failure logs.

Keep `#include` path casing consistent with the filenames stored in Git so SourceLink URLs resolve correctly on GitHub.

Every successful Build job uploads a separate Actions artifact named `v<OpenGlassProductVersion>-theme-extension-unsigned`, retained for seven days. It contains exactly:

```text
OpenGlassThemeExtension.dll
OpenGlassThemeExtension.pdb
```

This artifact is available for pull requests, pushes and manual runs, including when `package_artifacts` is disabled. It is a developer test build, and it is not added to formal Release assets or the main installer. Follow [Windows theme integration](Windows-theme-integration) for manual registration and lifetime management.

Installer packaging remains separate. Pull requests never package installer or symbol artifacts. Pushes to `main` and manual `workflow_dispatch` runs with `package_artifacts` enabled (true by default) package them only when `ISCC.exe` is available. If `ISCC.exe` is missing, CI records the skip in the summary and produces no installer or symbol artifact. A successful Build still uploads the separate unsigned theme-extension artifact described above.

Packaged runs additionally upload `v<OpenGlassProductVersion>-unsigned`, retained for seven days. It contains exactly:

```text
OpenGlassSetup.exe
OpenGlassSymbols.zip
```

The theme extension DLL and PDB remain outside these packages. Neither artifact creates a Git tag or GitHub Release, and CI never runs `ReleaseSigned` or touches signing credentials.

## Tests

Complete relevant tests locally before pushing. `OpenGlassTests` is a local test workspace maintained around current development needs, without a long-term regression-coverage or product-quality guarantee. Actual target-system behavior is the primary acceptance criterion for runtime changes; builds and local test results do not substitute for exercising the affected DWM, service, GUI or desktop path. Record observed results and identify any target-system validation that was not run.

For exact validation commands, see [tests/README.md](https://github.com/ALTaleX531/OpenGlass/blob/main/tests/README.md), [OpenGlassTests/README.md](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlassTests/README.md), and [Maintaining DWM projections](Maintaining-DWM-projections#validation-commands).

`OpenGlassRenderTest.exe` compares production D2D four-stage, reference D2D rects, production D3D, and native D2D Scale(0.5)+GaussianBlur under default Speed settings. It records CPU time, GPU timestamp spans, and pixel differences against reference D2D rects. Place `OpenGlassRenderTest.png` in the working directory; it is drawn at native pixel size over black. Production D3D uses fixed sigma 3, while Gaussian evaluates the configured sigma at half size before a 2x output transform. Refer to the [comparison guide](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlassRenderTest/README.md) for details. Report whether the binary was built and manually exercised.

`OpenGlassTests.exe` checks the shared colorization calculations and the extension's color getter/setter registry behavior using isolated test keys, including Override precedence, opacity/alpha conversion and conditional AccentColorMenu writes. There is no separate theme-extension test project. COM registration, DUI behavior and real desktop integration still require manual verification, and registration commands are not automated build verification.

Generated projection files live only under each project's `$(IntDir)\Generated\Projection`. Never edit or commit them.
