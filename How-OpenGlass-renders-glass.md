# How OpenGlass renders glass

OpenGlass carries a glass marker from window-management code into DWM's renderer, then ties backdrop drawing into dirty-region and occlusion processing. This page traces that path in Legacy and MILComp and explains how to find the equivalent behavior on a new compositor.

The implementation differs between builds, but the division of responsibility stays the same:

- **`uDWM.dll` and DirectComposition/Windows.UI.Composition are the control side (the logical client).** They decide which windows and regions get a visual, build the visual/resource graph, and submit updates.
- **`dwmcore.dll` is the rendering side (the logical server).** It receives or realizes those resources, computes dirty and occlusion state, selects a desktop render target, and draws the visual tree.

These are logical roles inside DWM, not a process or security boundary. Custom glass takes four connected steps:

1. make the control side submit a durable marker for a glass region;
2. recognize that marker on the rendering side at a point where the correct geometry and current desktop render target are available;
3. expand redraw bounds to include the pixels sampled by the effect;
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

The cost is that the custom renderer must handle target selection, resource hazards, color space, redraw, occlusion, device loss, thumbnails, and shutdown itself.

The name MILComp does not mean that OpenGlass hands blur to Windows.UI.Composition. MILComp uses composition visuals as the control-side carrier and to present reflections, but the main blur and colorization are still custom rendering done through dwmcore hooks.

## Start from behavior, not names

On an unfamiliar build, don't start by searching for the old OpenGlass hook names. First reconstruct the native path:

1. Find the object that owns the non-client background, client blur, accent, or equivalent surface.
2. Follow how that object creates a visual, brush, geometry, clip, or effect resource.
3. Follow the resource update across the uDWM/DComp-to-dwmcore boundary.
4. Identify the server-side object created from that update.
5. Trace that object through occlusion collection, dirty-region calculation, and final drawing.
6. Identify the first reliable draw point that has both the marked region and the currently selected desktop render target.

A class may disappear while its responsibilities live on elsewhere, so follow the whole chain before choosing a hook.

## Problem 1: carry a glass marker from control to render

The marker tells dwmcore, "this native-looking region is not an ordinary solid fill; invoke the OpenGlass renderer here." It has to survive the normal DWM update path.

A good marker is:

- created through native control-side objects, so DWM transports and owns it normally;
- recognizable after serialization or realization on the server side;
- extremely unlikely to collide with legitimate Windows content;
- able to carry the minimum required state, such as active and maximized;
- bounded to the intended visual or geometry lifetime;
- harmless if OpenGlass is removed before the resource is redrawn;
- representable without raw cross-layer pointers or global assumptions.

A carrier can be an encoded brush property, a distinctive clip, or a tracked resource update. Any repurposed state must be normalized before native processing, and side-table entries must be tied to the object's lifetime.

## Problem 2: choose a usable render interception point

The render hook has to run late enough that DWM has selected the current drawing pass, yet early enough that OpenGlass can replace or augment the native draw.

The ideal interception point exposes, or can reliably reach:

- the current `CDrawingContext` or equivalent;
- the D2D device context and/or D3D device context;
- the current device target, render-target view, texture, and shader-resource view;
- the current desktop render-target information and color space;
- the geometry or shape being drawn;
- world and device transforms;
- clip and visual bounds;
- current Z/depth and occlusion context;
- a point inside the active BeginDraw/render pass;
- a way to suppress the ordinary solid draw or restore DWM state afterward.

An arbitrary `ID2D1DeviceContext` is not enough. DWM owns multiple devices, off-screen surfaces, thumbnails, snapshots, and intermediate targets, and OpenGlass must render against the target selected by the current desktop drawing context. The current implementation verifies the drawing context's device target and obtains the target bitmap or D3D render-target resources from that active path.

The hook must also preserve all D2D/D3D state it changes: transform, primitive blend, antialias mode, target, viewport, shaders, bindings, and resource hazards. Backdrop rendering often has to read pixels that are also part of the current output, so copying or sampling must avoid read/write aliasing and use bounds derived from the current target.

## Problem 3: participate in redraw correctly

Backdrop glass depends on the pixels behind it, so its output can change even when the glass visual itself did not. Examples include:

- a window moving behind a stationary glass frame;
- activation or maximization changing colorization;
- the glass window moving, resizing, snapping, or changing DPI;
- theme, power, transparency, material, or reflection settings changing;
- desktop, display, device, or swap-chain replacement;
- a live preview, clone, thumbnail, or transition drawing the visual elsewhere.

The blur kernel reads outside the glass geometry, so dirty bounds must include its sampling radius; otherwise edge samples can go stale and cause seams and trails. Limit the expansion to work that can affect visible glass.

A reliable adaptation identifies:

- where control-side visuals are marked dirty after their state changes;
- where dwmcore computes optimized dirty rectangles;
- how the blur expansion maps through world/device transforms;
- how device loss and target replacement invalidate cached resources;
- how cloned and off-screen visual trees inherit or reconstruct the marker.

The implementation should produce the smallest dirty region that is still sufficient for every sample read by the glass shader.

## Problem 4: participate in occlusion correctly

Ordinary opaque content lets DWM skip rendering whatever is behind it. Glass is different: it is visually in front, yet its result depends on the content behind it. If DWM treats a glass region as an ordinary opaque occluder, the backdrop may never be rendered. Disabling occlusion globally fixes that, but at the price of large, persistent GPU/CPU overhead.

The useful model is a depth-aware **glass coverage set**:

- record the device-space region and Z/depth of marked glass geometry;
- preserve background work that can contribute to that region;
- distinguish full coverage, partial coverage, and no coverage;
- expand coverage by the blur sampling radius where necessary;
- prevent small-node or overlay optimizations from skipping required backdrop content;
- remove coverage when the owning geometry, visual, or occlusion context is destroyed;
- keep ordinary non-glass occlusion behavior unchanged outside affected regions.

This logic does more than make the blur visible: it also prevents clipping at glass boundaries, stale islands during movement, incorrect direct-scanout/overlay decisions, and unnecessary full-screen redraw.

OpenGlass also maintains a glass safety zone for cases where DWM's normal dirty and occlusion decisions are too narrow for backdrop sampling. It is a bounded compatibility mechanism, not a substitute for understanding the native occlusion pipeline.

## Legacy implementation: mark a MIL draw command

The Legacy architecture uses the native MIL draw-stream path.

### Legacy control side

`GlassFrameHandler` obtains the native non-client or client-blur geometry in uDWM and replaces the ordinary instruction with native `CDrawGeometryInstruction` objects:

- a `CSolidColorLegacyMilBrushProxy` identifies the main glass effect;
- a `CImageLegacyMilBrushProxy` carries reflection rendering;
- the native geometry still describes the exact frame or blur region.

The main glass brush encodes a small marker in its floating-point alpha bits through `GlassKernel::AlphaChannelReinterpreter`. The marker records that the brush is OpenGlass glass, together with the active and maximized state, and travels as an ordinary brush property through the MIL channel. The reflection marker is an image-brush state that dwmcore can recognize—a null image source and an empty viewbox—while its other properties carry the reflection opacity and viewport.

Relevant code:

- [`Architecture/Legacy/GlassFrameHandler.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/Legacy/GlassFrameHandler.cpp)
- [`Architecture/Legacy/GlassEffectBrush.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/Legacy/GlassEffectBrush.cpp)
- [`Architecture/Legacy/GlassReflectionBrush.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/Legacy/GlassReflectionBrush.cpp)
- [`Architecture/Legacy/GlassKernel.hpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/Legacy/GlassKernel.hpp)

### Legacy rendering side

`CRenderData::TryDrawCommandAsDrawList` sees the realized draw-geometry command along with its brush and resource types. OpenGlass keeps marked (or potentially marked) geometry from disappearing into the cached draw-list fast path, then intercepts the corresponding `IDrawingContext::DrawGeometry` call.

At that point the renderer can reach:

- the realized geometry and rectangles;
- the world transform and current Z;
- the `COcclusionContext`;
- the current D2D context;
- the current `IDeviceTarget` or historical render target;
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
- [`Architecture/Legacy/GlassCoverageSet.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/Legacy/GlassCoverageSet.cpp)
- [`GlassSafetyZoneLayer.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/GlassSafetyZoneLayer.cpp)

## A useful failed prototype: ShapeVisual plus FillShapeWithBrush

The first MILComp design used a Windows.UI.Composition `ShapeVisual`, a special brush, and dwmcore's `CDrawingContext::FillShapeWithBrush` to replace the non-client background. The investigation is recorded in [issue #260](https://github.com/ALTaleX531/OpenGlass/issues/260).

The prototype was abandoned even though it could produce glass in some cases:

1. **Missing occlusion coverage.** In the examined implementation, `ShapeVisual` did not override `CVisual::CollectOcclusion`; its vtable reached the empty base implementation.
2. **Too many additional layouts.** Supplying coverage required recovering the shape through a private object graph, adding several version-sensitive fields for one feature.
3. **Unreliable target selection.** HDR could use draw-list rendering, and some passes used intermediate buffers. Access to a D2D/D3D context did not establish that the desktop back buffer was selected.

The current design uses a rectangle visual with a distinctive combined-geometry clip. Native visual and brush collection provide the occlusion path, and the color-brush draw supplies the rendering hook.

## MILComp implementation: mark a composition visual and clip

The MILComp architecture targets build 28000 and later, whose compositor no longer offers the Legacy MIL brush pipeline described above. It remains experimental while features are incomplete. Its composition visuals carry state to the same shared glass realizers.

### MILComp control side

The uDWM/DComp side creates a native `CSolidRectangleVisual` inside the non-client background visual collection; its rectangle and color follow the window state. The visual receives a `CCombinedGeometryProxy` clip built from the intended glass region and a null second geometry.

During `CChannel::CombinedGeometryUpdate`, OpenGlass uses the command's `GeometryCombineMode` field to carry the active/maximized bits for that glass geometry. On the server side the status is captured, and the command is then patched to a valid union or intersection before native geometry processing. The native realized object therefore stays usable, while OpenGlass keeps an out-of-band association between that geometry and its glass state.

The marker is a sprite/color visual clipped by the tracked combined geometry. Reflection uses a child Windows.UI.Composition surface visual together with the underlying DComp visual proxy and compositor.

Relevant code:

- [`Architecture/MILComp/GlassFrameHandler.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/MILComp/GlassFrameHandler.cpp)
- [`Architecture/MILComp/ReflectionVisual.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/MILComp/ReflectionVisual.cpp)

### MILComp rendering side

`CCombinedGeometry::ProcessUpdate` records the marker state and normalizes the native command. `CVisual::SetClip` recognizes a `CSpriteVisual` that uses the combined geometry and tracks it as a glass visual. Object destructors remove the geometry and visual associations.

`CColorBrush::Draw` is the main interception point. It verifies that the current drawing context is drawing one of the tracked visuals, retrieves the visual's clip geometry, transform, current Z, occlusion context, D2D context, and current device target, and then calls the same shared glass realizers that Legacy uses. Ordinary color brushes and visuals go through the native draw.

Relevant code:

- [`Architecture/MILComp/GlassRenderer.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/MILComp/GlassRenderer.cpp)
- [`Architecture/MILComp/GlassIntegrity.cpp`](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/Architecture/MILComp/GlassIntegrity.cpp)

### MILComp redraw and occlusion

Because the carrier is now a visual rather than a Legacy draw command, occlusion is integrated through visual collection and brush hooks:

- `CVisual::CollectOcclusion` scopes the currently tracked glass visual;
- `CColorBrush::AddOcclusionInformation` records its clip geometry into the glass coverage set;
- combined-geometry status supplies active/maximized state;
- `COcclusionContext` hooks expand dirty regions and preserve backdrop contributors;
- optimized-rect, overlay, visual-tree, and safety-zone paths prevent narrow native decisions from producing glass artifacts.

The data structures differ from Legacy, but the invariant is the same: mark glass on the control side, recognize it at the server draw, and teach redraw and occlusion that the region depends on its backdrop instead of being ordinarily opaque.

## What Legacy and MILComp have in common

| Concern | Legacy | MILComp | Stable idea |
| --- | --- | --- | --- |
| Control carrier | MIL geometry instruction and brush proxy | Solid rectangle composition visual and combined-geometry clip | Use a native object that survives the control-to-render path |
| State marker | Encoded solid-brush alpha bits | Combined-geometry mode captured in a side table | Carry only the minimum durable glass state |
| Server recognition | Render command, brush type/state, geometry | Tracked sprite visual and clip geometry | Recognize the marker before replacing the draw |
| Main draw hook | `IDrawingContext::DrawGeometry` / D2D fill | `CColorBrush::Draw` / D2D fill | Intercept where geometry and current target coexist |
| Render target | Current Legacy drawing-context device target | Current MILComp drawing-context device target | Render only into the selected desktop pass |
| Occlusion source | Geometry observed during `COcclusionContext` drawing | Visual/brush occlusion collection | Track depth-aware backdrop-dependent coverage |
| Reflection | Marked Legacy image brush | Windows.UI.Composition surface child | Keep auxiliary effects native to the architecture |

On a new compositor, reconstruct the responsibilities in the last column before carrying over any individual hook.

## How to approach a third, unknown architecture

When neither current path survives:

1. **Find the region owner.** Trace non-client/client blur bounds and window-state updates through resize, activation, maximize, DPI, theme, and destruction.
2. **Choose a native carrier.** Prove how its identity, geometry, and state reach the renderer and how native semantics are restored.
3. **Follow realization.** Locate resource updates, constructors, resource tables, clip assignment, and tree insertion. Hook lifetime boundaries before recording associations.
4. **Find the desktop draw.** Require geometry, transforms, Z/occlusion, and the active D2D/D3D target together.
5. **Trace redraw and visibility.** Cover invalidation, dirty optimization, occlusion, overlays, direct scanout, thumbnail/transition clones, and device or swap-chain replacement.
6. **Connect shared rendering.** Call shared colorization, blur, material, and reflection only after the carrier and target are reliable. Keep transport details inside the architecture implementation.

## A practical first contribution

For a developer starting with OpenGlass:

1. Build and debug a supported version first.
2. Trace one existing glass frame from `GlassFrameHandler` to `GlassRenderer` and `GlassIntegrity`.
3. Change only a diagnostic or marker observation before changing rendering.
4. Verify the exact current D2D target, transform, geometry, and Z in the debugger.
5. Disable the custom draw and prove the native fallback remains intact.
6. Render a solid debug color only inside the intended marked geometry.
7. Add backdrop sampling without blur.
8. Add blur expansion and occlusion coverage.
9. Add colorization/material/reflection one at a time.
10. Test movement, resize, occlusion, thumbnails, DPI, device loss, and unload after every stage.

This order separates marker, target-selection, shader, and redraw/occlusion failures.

## Correctness and performance checklist

Before calling a new renderer usable, verify:

- the marker never collides with ordinary visuals or brushes;
- active/maximized and other encoded state is updated and cleaned up;
- the hook runs only for the intended visual and render pass;
- the current desktop target and color space are known;
- backdrop copies do not read and write the same resource illegally;
- every D2D/D3D state mutation is restored;
- blur sampling bounds are included in dirty and occlusion calculations;
- translucent glass does not become an opaque occluder;
- non-glass content keeps native occlusion efficiency;
- moving content behind stationary glass redraws correctly;
- moving glass leaves no trails or stale borders;
- partial occlusion, multiple displays, DPI, RTL, HDR/scRGB, and rounded regions remain correct;
- thumbnails, Peek, Snap, live preview, lock/unlock, and virtual desktops do not lose the marker;
- per-device resources are reused and released on device loss;
- render hot paths avoid network, symbol, registry, and repeated allocation work;
- shutdown closes admission and removes hooks, then drains active calls before releasing visual associations, marker maps, and GPU resources.

## Common mistakes

- Choosing a visual carrier whose geometry can only be recovered by projecting a large private object graph.
- Using a global "current window" without a scoped render/validation lifetime.
- Reusing Legacy brushes in an architecture that removed the MIL resource path.
- Hiding redraw errors behind unconditional full-screen invalidation. Legacy must not call `ForceRender()`, and MILComp keeps only its compositor-specific calls.

## Related documentation

- [DWM frame pipeline](DWM-frame-pipeline)
- [Porting OpenGlass to new Windows builds](Porting-OpenGlass-to-new-Windows-builds)
- [Compatibility and DWM architectures](Compatibility-and-DWM-architectures)
- [Maintaining DWM projections](Maintaining-DWM-projections)
- [Troubleshooting and crash dumps](Troubleshooting-and-crash-dumps)
