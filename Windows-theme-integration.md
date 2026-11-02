# Windows theme integration

The theme extension is a developer prototype that connects Windows theme application and the classic color panel to OpenGlass. It is available from source or as a separate unsigned [CI artifact](Building-OpenGlass#automated-ci), and is excluded from formal Release assets and the main installer.

<a id="build-and-customize"></a>
<a id="install"></a>
<a id="update-move-or-remove"></a>
<a id="migration-from-the-three-dll-build"></a>
<a id="migration-from-an-installer-managed-prototype"></a>
<a id="configuration-scope-and-colors"></a>
<a id="preview-save-cancel-and-automatic"></a>

For build instructions, installation, updates, unregistration, and user-observable behavior, see the authoritative [theme extension README](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlassThemeExtension/README.md).

<a id="registration-and-coverage"></a>

For internal COM activation, hooking boundaries, DUI projection, and color calculation architecture, see the implementation contract in [Design.md](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlassThemeExtension/Design.md).

The extension's private UI and COM dependencies have their own compatibility scope. Core DWM support, registration success and available imports alone do not establish that those native layouts and call paths are compatible.
