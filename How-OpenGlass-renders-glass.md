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

Windows.UI.Composition's [`CompositionBackdropBrush`](https://learn.microsoft.com/en-us/uwp/api/windows.ui.composition.compositionbackdropbrush) feeds the content behind a visual into an effect graph, so blur and related effects are available through the composition API.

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
- the selected target bitmap, backing texture, and subresource
- the current desktop render-target information and color space
- the geometry or shape being drawn
- world and device transforms
- clip and visual bounds
- current Z/depth and occlusion context
- a point inside the active BeginDraw/render pass
- a way to suppress the ordinary solid draw or restore DWM state afterward.

DWM maintains multiple devices, off-screen surfaces, thumbnails, snapshots, and intermediate targets. OpenGlass renders against the target bound to the active drawing context. Both renderers obtain the backing texture and selected subresource from that target's bitmap surface. For texture arrays, each draw samples and renders only the selected slice. Direct2D composes on the original target, preserving DWM's depth and clip. Direct3D creates matching target and source views from the bitmap's format. Array source views expose one slice to the existing `Texture2D` shaders. Sampleable textures use direct input. RT-only targets use a backdrop copy. Captures and intermediates retain the source's hardware protection.

`GlassIntegrity` gives each visual-tree draw a local target record. The renderer integration creates views on first Direct3D use and passes the texture, subresource, and views to the realizer. The standalone target helper owns those references, which the realizer borrows for that call. Rendering and copy dimensions follow the selected subresource. Nested trees own separate records and restore the parent record on return. Returning from the tree releases the target and views, independently of SafetyZone's background-strip buffers. Direct2D-only draws create no views.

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

The safety-zone layer saves the strips surrounding the dirty rectangle, renders the expanded area, then restores those strips on the same target subresource. Nested draws use separate layers, and temporary buffers retain the target's hardware protection.

## Themed window bounds

`GlassFrameIntegrity` aligns recording borders, full-window thumbnails and transition bounds with custom window frames, excluding their shadows while preserving native window-content clipping and clone state. Theme and atlas changes refresh existing borders and thumbnails. See [window frame bounds](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Runtime.design.md#window-frame-bounds).

## Legacy implementation: mark a MIL draw command

The Legacy architecture uses the native MIL draw-stream path.

### Legacy control side

`GlassFrameHandler` obtains the native non-client or client-blur geometry in uDWM and replaces the ordinary instruction with native `CDrawGeometryInstruction` objects:

- a `CSolidColorLegacyMilBrushProxy` identifies the main glass effect
- a `CImageLegacyMilBrushProxy` carries reflection rendering
- the native geometry still describes the exact frame or blur region.

The main glass brush encodes a small marker in its floating-point alpha bits through `GlassInfra::AlphaChannelReinterpreter`. The marker records that the brush is OpenGlass glass, together with the active and maximized state, and travels as an ordinary brush property through the MIL channel. The reflection marker is an image-brush state that dwmcore can recognize, having a null image source and an empty viewbox, while its other properties carry the reflection opacity and viewport.

Preview clones retain caption-button glyphs and the appropriate frame inventory. Full-window previews include the non-client frame and overridden Accent background. Glass-only previews keep the theme frame, border and shadow without duplicating background blur. Any temporary source-state changes made during cloning are restored before returning, and native animation and ownership remain intact.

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

The solid brush's alpha marker is decoded there. A valid marker selects blur/colorization/material rendering, while an ordinary brush keeps the native solid-color path. Reflection is recognized separately from the image-brush marker. `ID2D1DeviceContext::FillGeometry` is the final narrow point where the custom realizer is applied, with D2D/D3D state preserved and restored around it. Direct3D glass drawing uses a realizer-owned context state on DWM's single-threaded device and switches back to the caller's state before native rendering resumes.

Both realizers balance background-copy area against command overhead. Original drawing rectangles are disjoint. Expanded copy ranges and merged bounding boxes can overlap. Direct2D derives margins from the blur expansion used by dirty-region tracking: it clips drawing rectangles, expands them, clips them to the geometry bounding box and source bitmap, and rounds outward to source texels before coalescing. The caller materializes the background before capture, and the immediate context orders copies before effects. The final effect build selects native drawing or banded batching.

Direct2D batches adjacent bands through four stages using two scratch buffers: prepare Scale/Crop/Border input, blur horizontally, reuse the first buffer for vertical blur and colorization, then compose into the original rectangles. Batching follows the owned effect graph and preserves sampling coordinates across scratch stages. Shared-input reads complete before composition writes to the target. Scratch passes execute in an independent context, with the caller's clipping, render target, and depth binding applied during final composition. The per-context realizer owns reusable buffers and graph references, reconnects inputs after effect resets, and releases resources through the existing rundown cleanup. See [the batching contract](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Runtime.design.md#direct2d-effect-batching).

Relevant code:

- [`Architecture/Legacy/GlassRenderer.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/Legacy/GlassRenderer.cpp)
- [`Architecture/Legacy/GlassReflectionHandler.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/Legacy/GlassReflectionHandler.cpp)
- [`GlassRealizer.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/GlassRealizer.cpp)
- [`GlassEffectBatch.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/GlassEffectBatch.cpp)
- [`D3DGlassRealizer.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/D3DGlassRealizer.cpp)

### Legacy redraw and occlusion

`GlassIntegrity` observes marked solid geometry during `COcclusionContext` processing and records depth-aware glass coverage. It expands dirty inputs by the blur radius, keeps optimizations from dropping nodes that contribute to glass, and uses bounded safety-zone layers where needed. The coverage set is tied to native occlusion objects and cleaned up with them.

Swap-chain content contributing to visible blur must remain in the composed desktop rather than a separate hardware overlay. Overlay eligibility is checked against depth-aware glass coverage, preserving native eligibility outside the regions needed for blur.

Relevant code:

- [`Architecture/Legacy/GlassIntegrity.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/Legacy/GlassIntegrity.cpp)
- [`GlassCoverageSet.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/GlassCoverageSet.cpp)
- [`GlassSafetyZoneLayer.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/GlassSafetyZoneLayer.cpp)

## Carrier selection

The MILComp carrier must participate in native occlusion collection and expose its glass marker when the current desktop target is available. A draw hook with access to a D2D/D3D context alone does not meet those requirements: the context can belong to an intermediate or offscreen pass.

The rectangle visual and distinctive combined-geometry clip provide both boundaries. Native visual and brush collection supply coverage, and the color-brush draw supplies geometry and the active target. The earlier prototype investigation is recorded in [issue #260](https://github.com/ALTaleX531/OpenGlass/issues/260).

## MILComp implementation: mark a composition visual and clip

MILComp uses composition visuals in place of Legacy MIL draw commands to carry state to the same shared glass realizers. See [Compatibility and DWM architectures](Compatibility-and-DWM-architectures) for the supported build ranges and feature status.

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

When using native Accent clones, both renderers preserve the source Accent's parent-visibility state, allowing native background updates during animations. This follows AccentOverrider hook enablement independently of Accent eligibility or opt-out status. Native clone exclusions, animation opacity and resource ownership remain intact.

| Concern | Legacy | MILComp | Stable idea |
| --- | --- | --- | --- |
| Control carrier | MIL geometry instruction and brush proxy | Solid rectangle composition visual and combined-geometry clip | Use a native object that survives the control-to-render path |
| State marker | Encoded solid-brush alpha bits | Combined-geometry mode captured in a side table | Carry only the minimum durable glass state |
| Server recognition | Render command, brush type/state, geometry | Tracked sprite visual and clip geometry | Recognize the marker before replacing the draw |
| Main draw hook | `IDrawingContext::DrawGeometry` / D2D fill | `CColorBrush::Draw` / D2D fill | Intercept where geometry and current target coexist |
| Render target | Current D2D target bitmap | Current D2D target bitmap | Create views for the selected texture subresource |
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
