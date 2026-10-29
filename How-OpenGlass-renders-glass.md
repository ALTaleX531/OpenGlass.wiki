# How OpenGlass renders glass

OpenGlass carries a glass marker from window-management code into DWM's renderer, then ties backdrop drawing into dirty-region and occlusion processing. This page describes the production Legacy and experimental MILComp marker, draw, and reflection architectures.

The implementation differs between builds, but the division of responsibility stays the same:

- **`uDWM.dll` and DirectComposition/Windows.UI.Composition are the control side (the logical client).** They decide which windows and regions get a visual, build the visual/resource graph, and submit updates.
- **`dwmcore.dll` is the rendering side (the logical server).** It receives or realizes those resources, computes dirty and occlusion state, selects a desktop render target, and draws the visual tree.

These are logical roles inside DWM, not a process or security boundary. Custom glass takes four connected steps:

1. make the control side submit a durable marker for a glass region,
2. recognize that marker on the rendering side at a point where the correct geometry and current desktop render target are available,
3. expand redraw bounds to include the pixels sampled by the effect, and
4. preserve backdrop contributors during occlusion processing.

## The end-to-end model

```mermaid
flowchart LR
    A[Window, theme and configuration state] --> B[uDWM / DComp control objects]
    B --> C[Native visual or render resource carrying a glass marker]
    C --> D[Channel command or composition resource update]
    D --> E[dwmcore resource and visual tree]
    E --> F[Dirty-region and occlusion processing]
    F --> G[Draw hook with geometry, transform, Z and current target]
    G --> H[Backdrop copy or sampling]
    H --> I[Blur, colorization, material and reflection]
    I --> J[Selected desktop swap chain]
```

The marker carries geometry and window state to the custom draw. Dirty and occlusion integration keep its backdrop current and prevent clipping, trails, and unnecessary full-screen work.

## Native backdrop blur is the simpler option

Windows.UI.Composition's [`CompositionBackdropBrush`](https://learn.microsoft.com/en-us/uwp/api/windows.ui.composition.compositionbackdropbrush), introduced in Windows 10 build 14393, feeds the content behind a visual into an effect graph, so blur and related effects are available through the composition API.

The former OpenGlass `dcomp` branch used this model. Windows owns the backdrop brush, effect graph, resource scheduling, and compositor integration, which cuts down the private-renderer work.

OpenGlass uses a custom renderer because it wants control over:

- **Input geometry:** backdrop copies and draws can follow narrow frame regions rather than the full visual bounds.
- **Shaders and effect order:** OpenGlass implements its blur, Vista/Windows 7 colorization, afterglow, material, reflection, and HDR/scRGB handling.
- **Redraw cost:** dirty-region and occlusion hooks limit the background work needed for visible glass, while per-device resources are reused.

The cost is that the custom renderer must handle target selection, resource hazards, color space, redraw, occlusion, device loss, thumbnails, and shutdown itself. Renderer hot paths must avoid network requests, symbol lookup, registry access, and repeated allocations.

The name MILComp does not mean that OpenGlass hands blur to Windows.UI.Composition. MILComp uses composition visuals as the control-side carrier and to present reflections, but the main blur and colorization are still custom rendering done through dwmcore hooks.

## Problem 1: carry a glass marker from control to render

The marker tells dwmcore, "this native-looking region is not an ordinary solid fill, and invoke the OpenGlass renderer here." It has to survive the normal DWM update path.

A good marker is:

- created through native control-side objects, so DWM transports and owns it normally
- recognizable after serialization or realization on the server side
- extremely unlikely to collide with legitimate Windows content
- able to carry the minimum required state, such as active and maximized
- bounded to the intended visual or geometry lifetime
- harmless if OpenGlass is removed before the resource is redrawn
- representable without raw cross-layer pointers or global assumptions.

A carrier can be an encoded brush property, a distinctive clip, or a tracked resource update. Any repurposed state must be normalized before native processing, and side-table entries must be tied to the object's lifetime.

## Problem 2: choose a usable render interception point

The render hook has to run late enough that DWM has selected the current drawing pass, yet early enough that OpenGlass can replace or augment the native draw.

The ideal interception point exposes, or can reliably reach:

- the current `CDrawingContext` or equivalent
- the D2D device context and/or D3D device context
- the current device target, render-target view, texture, and shader-resource view
- the current desktop render-target information and color space
- the geometry or shape being drawn
- world and device transforms
- clip and visual bounds
- current Z/depth and occlusion context
- a point inside the active BeginDraw/render pass
- a way to suppress the ordinary solid draw or restore DWM state afterward.

An arbitrary `ID2D1DeviceContext` is not enough. DWM owns multiple devices, off-screen surfaces, thumbnails, snapshots, and intermediate targets, and OpenGlass must render against the target selected by the current desktop drawing context. The current implementation verifies the drawing context's device target and obtains the target bitmap or D3D render-target resources from that active path.

The hook must also preserve all D2D/D3D state it changes: transform, primitive blend, antialias mode, target, viewport, shaders, bindings, and resource hazards. Backdrop rendering often has to read pixels that are also part of the current output, so copying or sampling must avoid read/write aliasing and use bounds derived from the current target.

## Problem 3: participate in redraw correctly

Backdrop glass depends on the pixels behind it, so its output can change even when the glass visual itself did not. Examples include:

- a window moving behind a stationary glass frame
- activation or maximization changing colorization
- the glass window moving, resizing, snapping, or changing DPI
- theme, power, transparency, material, or reflection settings changing
- desktop, display, device, or swap-chain replacement
- a live preview, clone, thumbnail, or transition drawing the visual elsewhere.

For power-state handling, startup configuration loading reads the current saver state, and subsequent `WM_POWERBROADCAST` power-setting or power-status messages trigger a fresh query and redraw. Both `GUID_POWER_SAVING_STATUS` and `GUID_ENERGY_SAVER_STATUS` are subscribed because registration can succeed even for an unsupported GUID. This is handled by the renderers, distinct from the theme extension having no such notifications.

Dirty bounds must include the blur sampling footprint under the correct world and device transforms to cover every shader sample. Separately, device loss and target replacement invalidate cached resources, while cloned or offscreen visual trees must preserve or reconstruct the marker. See [Dirty-region optimization and where expansion belongs](DWM-frame-pipeline#3-dirty-region-optimization-and-where-expansion-belongs).

## Problem 4: participate in occlusion correctly

Ordinary opaque content lets DWM skip rendering whatever is behind it. Glass is different: it is visually in front, yet its result depends on the content behind it. If DWM treats a glass region as an ordinary opaque occluder, the backdrop may never be rendered. Disabling occlusion globally fixes that, but at the price of large, persistent GPU/CPU overhead.

OpenGlass maintains a depth-aware glass coverage set tracking device-space Z and coverage for marked glass, preserving behind-glass contributors, applying blur sampling expansion, cleaning up on destruction, preserving ordinary occlusion outside required regions, and maintaining bounded safety-zone behavior when native decisions are too narrow. See [Occlusion: a simulated draw](DWM-frame-pipeline#4-occlusion-a-simulated-draw).

## Themed window bounds

`GlassFrameIntegrity` aligns recording borders, thumbnails, and transition bounds with the visible themed frame on both renderers, excluding shadows. Bounds and the window's content clip refresh after atlas layout changes, including restoration from minimization. Loading or unloading OpenGlass and changing the theme or atlas take effect without waiting for a resize or mouse movement. Native coordinate conversion, maximized clipping, and frozen clone margins are preserved, independently of the selected glass effect. See [window frame bounds](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Runtime.design.md#window-frame-bounds).

## Legacy implementation: mark a MIL draw command

The Legacy architecture uses the native MIL draw-stream path.

### Legacy control side

`GlassFrameHandler` obtains the native non-client or client-blur geometry in uDWM and replaces the ordinary instruction with native `CDrawGeometryInstruction` objects:

- a `CSolidColorLegacyMilBrushProxy` identifies the main glass effect
- a `CImageLegacyMilBrushProxy` carries reflection rendering
- the native geometry still describes the exact frame or blur region.

The main glass brush encodes a small marker in its floating-point alpha bits through `GlassInfra::AlphaChannelReinterpreter`. The marker records that the brush is OpenGlass glass, together with the active and maximized state, and travels as an ordinary brush property through the MIL channel. The reflection marker is an image-brush state that dwmcore can recognize, having a null image source and an empty viewbox, while its other properties carry the reflection opacity and viewport.

On Windows 10 1809 and 1903, preview clones retain native caption-button bitmap and glyph states. Full-window previews use the non-client frame, whereas glass-only previews retain their squeegee selection. Full-window overridden Accent clones capture their rendered instructions and children rather than recreating a native fill, while glass-only passes omit that background and retain the native Accent border and shadow inventory. On Legacy builds 26100 and newer, OpenGlass temporarily selects a transparent Accent policy for glass-only clones of tracked overridden source Accent state 1, then restores the source policy before returning. Builds 19041, 20348, 22000, and 22621 follow native clone behavior.

Relevant code:

- [`Architecture/Legacy/GlassFrameHandler.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/Legacy/GlassFrameHandler.cpp)
- [`Architecture/Legacy/GlassEffectBrush.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/Legacy/GlassEffectBrush.cpp)
- [`Architecture/Legacy/GlassReflectionBrush.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/Legacy/GlassReflectionBrush.cpp)
- [`Architecture/Legacy/GlassInfra.hpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/Legacy/GlassInfra.hpp)

### Legacy rendering side

`CRenderData::TryDrawCommandAsDrawList` sees the realized draw-geometry command along with its brush and resource types. OpenGlass keeps marked (or potentially marked) geometry from disappearing into the cached draw-list fast path, then intercepts the corresponding `IDrawingContext::DrawGeometry` call.

At that point the renderer can reach:

- the realized geometry and rectangles
- the world transform and current Z
- the `COcclusionContext`
- the current D2D context
- the current `IDeviceTarget` or historical render target
- the selected target bitmap/texture, render-target view, and shader-resource view.

The solid brush's alpha marker is decoded there. A valid marker selects blur/colorization/material rendering, while an ordinary brush keeps the native solid-color path. Reflection is recognized separately from the image-brush marker. `ID2D1DeviceContext::FillGeometry` is the final narrow point where the custom realizer is applied, with D2D/D3D state preserved and restored around it.

Relevant code:

- [`Architecture/Legacy/GlassRenderer.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/Legacy/GlassRenderer.cpp)
- [`Architecture/Legacy/GlassReflectionHandler.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/Legacy/GlassReflectionHandler.cpp)
- [`GlassRealizer.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/GlassRealizer.cpp)
- [`D3DGlassRealizer.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/D3DGlassRealizer.cpp)

### Legacy redraw and occlusion

`GlassIntegrity` observes marked solid geometry during `COcclusionContext` processing and records depth-aware glass coverage. It expands dirty inputs by the blur radius, keeps optimizations from dropping nodes that contribute to glass, and uses bounded safety-zone layers where needed. The coverage set is tied to native occlusion objects and cleaned up with them.

Relevant code:

- [`Architecture/Legacy/GlassIntegrity.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/Legacy/GlassIntegrity.cpp)
- [`GlassCoverageSet.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/GlassCoverageSet.cpp)
- [`GlassSafetyZoneLayer.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/GlassSafetyZoneLayer.cpp)

## A useful failed prototype: ShapeVisual plus FillShapeWithBrush

The first MILComp design used a Windows.UI.Composition `ShapeVisual`, a special brush, and dwmcore's `CDrawingContext::FillShapeWithBrush` to replace the non-client background. The investigation is recorded in [issue #260](https://github.com/ALTaleX531/OpenGlass/issues/260).

The prototype was abandoned even though it could produce glass in some cases:

1. **Missing occlusion coverage.** In the examined implementation, `ShapeVisual` did not override `CVisual::CollectOcclusion`. Its vtable reached the empty base implementation.
2. **Too many additional layouts.** Supplying coverage required recovering the shape through a private object graph, adding several version-sensitive fields for one feature.
3. **Unreliable target selection.** HDR could use draw-list rendering, and some passes used intermediate buffers. Access to a D2D/D3D context did not establish that the desktop back buffer was selected.

The current design uses a rectangle visual with a distinctive combined-geometry clip. Native visual and brush collection provide the occlusion path, and the color-brush draw supplies the rendering hook.

## MILComp implementation: mark a composition visual and clip

The MILComp architecture targets build 28000 and later, whose compositor no longer offers the Legacy MIL brush pipeline described above. It remains experimental while features are incomplete. Its composition visuals carry state to the same shared glass realizers.

### MILComp control side

The uDWM/DComp side creates a native `CSolidRectangleVisual` inside the non-client background visual collection. Its rectangle and color follow the window state. The visual receives a `CCombinedGeometryProxy` clip built from the intended glass region and a null second geometry.

During `CChannel::CombinedGeometryUpdate`, OpenGlass uses the command's `GeometryCombineMode` field to carry the active/maximized bits for that glass geometry. On the server side the status is captured, and the command is then patched to a valid union or intersection before native geometry processing. The native realized object therefore stays usable, while OpenGlass keeps an out-of-band association between that geometry and its glass state.

The marker is a sprite or color visual clipped by the tracked combined geometry. Non-client, client-blur, and Accent carriers share marker construction and active/maximized encoding. After a successful native client-blur update, OpenGlass marks the retained native clip without changing its region, including NULL blur regions that use rectangular or window geometry. Reflection uses child Windows.UI.Composition surface visuals managed per window and per Accent background layer, reusing native clones. Client-blur reflection viewport placement cancels the carrier's scale so DPI-unaware clients align correctly.

Aero Peek transitions between native ordinary and glass-frame captures using the native timeline, reversals, and cleanup. The glass-frame capture retains the theme atlas frame without non-client or client blur. Glass-only overridden Accent clones use native transparent-gradient policy while preserving border and shadow flags, preventing background blur from rebuilding inside the capture. Resource updates replace frozen captures so their contents match the new display bounds, and reflections remain separate clipped children outside the captured source. `CAcrylicSheet` stays independent of this path.

Accent override uses the same glass carrier inside the native accent background. Native policies, primary and transition opacity, clips, and hollow centers are retained, and disabling the option restores the native path. Marker state refreshes even when the native fill is not rebuilt. Glass-only preview captures omit the window reflection because preview presentation provides it. Independently composed application backdrops remain outside this mechanism.

Relevant code:

- [`Architecture/MILComp/GlassFrameHandler.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/MILComp/GlassFrameHandler.cpp)
- [`Architecture/MILComp/AccentOverrider.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/MILComp/AccentOverrider.cpp)
- [`Architecture/MILComp/GlassFrameEnhancer.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/MILComp/GlassFrameEnhancer.cpp)
- [`Architecture/MILComp/GlassReflectionHandler.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/MILComp/GlassReflectionHandler.cpp)
- [`Architecture/MILComp/ReflectionVisual.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/MILComp/ReflectionVisual.cpp)

### MILComp rendering side

`CCombinedGeometry::ProcessUpdate` records the marker state and normalizes the native command. `CVisual::SetClip` recognizes a `CSpriteVisual` that uses the combined geometry and tracks it as a glass visual. Object destructors remove the geometry and visual associations.

`CColorBrush::Draw` is the main interception point. It verifies that the current drawing context is drawing one of the tracked visuals, retrieves the visual's clip geometry, transform, current Z, occlusion context, D2D context, and current device target, and then calls the same shared glass realizers that Legacy uses. Ordinary color brushes and visuals go through the native draw.

Relevant code:

- [`Architecture/MILComp/GlassRenderer.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/MILComp/GlassRenderer.cpp)
- [`Architecture/MILComp/GlassIntegrity.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/MILComp/GlassIntegrity.cpp)

### MILComp redraw and occlusion

Because the carrier is now a visual rather than a Legacy draw command, occlusion is integrated through visual collection and brush hooks:

- `CVisual::CollectOcclusion` scopes the currently tracked glass visual.
- `CColorBrush::AddOcclusionInformation` records its clip geometry into the glass coverage set.
- Combined-geometry status supplies active/maximized state.
- `COcclusionContext` hooks expand dirty regions and preserve backdrop contributors.
- Optimized-rect, overlay, visual-tree, and safety-zone paths prevent narrow native decisions from producing glass artifacts.

MILComp visual-tree bounds preserve the full three-dimensional depth interval when the safety-zone path expands the XY drawing region, including offscreen captures used by Aero Peek.

The data structures differ from Legacy, but the invariant is the same: mark glass on the control side, recognize it at the server draw, and teach redraw and occlusion that the region depends on its backdrop instead of being ordinarily opaque.

## What Legacy and MILComp have in common

`GlassKernel` calculates reflection viewport placement, RTL mirroring, parallax, and scaling for both renderers. Legacy converts its native double-precision scale at the brush boundary, while each renderer retains its own brushes, visuals, and resource lifetimes.

When using native Accent clones, both renderers preserve the source Accent's parent-visibility state, allowing native background updates during animations. This repair follows AccentOverrider hook enablement independently of Accent eligibility or opt-out status. It preserves native clone options, animation opacity, and resource ownership. Native state-3 clone exclusion on builds 19041 and 20348 is retained.

| Concern | Legacy | MILComp | Stable idea |
| --- | --- | --- | --- |
| Control carrier | MIL geometry instruction and brush proxy | Solid rectangle composition visual and combined-geometry clip | Use a native object that survives the control-to-render path |
| State marker | Encoded solid-brush alpha bits | Combined-geometry mode captured in a side table | Carry only the minimum durable glass state |
| Server recognition | Render command, brush type/state, geometry | Tracked sprite visual and clip geometry | Recognize the marker before replacing the draw |
| Main draw hook | `IDrawingContext::DrawGeometry` / D2D fill | `CColorBrush::Draw` / D2D fill | Intercept where geometry and current target coexist |
| Render target | Current Legacy drawing-context device target | Current MILComp drawing-context device target | Render into the active context's selected target |
| Occlusion source | Geometry observed during `COcclusionContext` drawing | Visual/brush occlusion collection | Track depth-aware backdrop-dependent coverage |
| Reflection | Marked Legacy image brush | Windows.UI.Composition surface child | Keep auxiliary effects native to the architecture |

On a new compositor, reconstruct the responsibilities in the last column before carrying over any individual hook.

## Application window properties

### Application Accent opt-out

An application can keep native Accent rendering on its window on both renderers by setting the nonzero `OpenGlass.NoAccentOverride` HWND property. This window property is not a registry setting, takes priority even when `EnableUxMitigation=0`, and does not suppress client blur or other features. By default, `EnableUxMitigation` restricts Accent override to shell windows eligible under [Accent compatibility](Configuration-and-registry-reference#accent-compatibility). The shared classifier uses window classes and properties rather than executable names or application engines.

```cpp
SetPropW(hwnd, L"OpenGlass.NoAccentOverride", reinterpret_cast<HANDLE>(1));
// Submit the application's Accent policy as usual.
```

Set the property before the first Accent request. Changing it alone does not notify DWM, so an existing window is reevaluated only on an actual Accent update such as a resize. Resubmitting an unchanged policy does not guarantee a refresh. Use `RemovePropW(hwnd, L"OpenGlass.NoAccentOverride")` to permit overrides on the next update. The application owns the property and its cleanup.

### Application appearance-state overrides

Applications can set `OpenGlass.ActivationOverride` and `OpenGlass.MaximizationOverride` on their own top-level HWND to override the active and maximized appearance used by both renderers. A value of 1 forces false and 2 forces true. Zero, absence, and other values retain native fallback and the transition-on-maximized rule, though explicit false overrides that transition rule.

```cpp
SetPropW(hwnd, L"OpenGlass.ActivationOverride", reinterpret_cast<HANDLE>(2)); // active appearance
SetPropW(hwnd, L"OpenGlass.MaximizationOverride", reinterpret_cast<HANDLE>(1)); // restored appearance
// RemovePropW restores the usual state for that property.
```

These properties control glass, reflection, and caption text appearance. They do not activate, maximize, or reposition the actual window, enable Accent override, bypass its whitelist, or override `OpenGlass.NoAccentOverride`. Set them before the first draw. Changes alone do not notify DWM, so existing visuals update on the next corresponding DWM redraw such as a resize. Applications own the properties and their cleanup. Layered shell windows that need an active appearance can opt in explicitly, as Legacy no longer forces Accent to always active.

## Related documentation

- [DWM frame pipeline](DWM-frame-pipeline)
- [Compatibility and DWM architectures](Compatibility-and-DWM-architectures)
- [Maintaining DWM projections](Maintaining-DWM-projections)
- [Troubleshooting and crash dumps](Troubleshooting-and-crash-dumps)
