# DWM frame pipeline

This page describes the Desktop Window Manager stages that matter for backdrop glass and OpenGlass's responsibility at each boundary. Function names illustrate those responsibilities; exact hooks, ABIs and layout evidence belong in the source projections. See [Compatibility and DWM architectures](Compatibility-and-DWM-architectures) for the supported scope.

## Pipeline overview

```mermaid
flowchart TD
    A[Channel batches and animated properties] --> B[Update retained objects]
    B --> C[Traverse changed trees and collect dirty bounds]
    C --> D[Expand and merge target-space dirty regions]
    D --> E[Collect occlusion and glass coverage]
    E --> F[Draw visible dirty regions and custom glass]
    T[Activate the target and its device resources] --> F
    F --> G[End frame and present]
```

Native function boundaries and the ordering of target activation relative to preparation vary. Actual drawing must consume prepared dirty and occlusion data with the correct target selected. A device context obtained during an earlier stage does not establish which target will be drawn.

## 1. Apply control-side updates

uDWM and DirectComposition are the logical control side. They create resources and visuals, change properties, and submit command batches. dwmcore processes those commands before using the visual tree for the next frame.

Command dispatch updates resources such as geometries, brushes, transforms and render data. Animation advancement is another source of per-frame changes. OpenGlass captures durable glass-marker state at these native resource boundaries, with associations tied to resource lifetime.

The important distinction is:

- **resource update** changes the retained visual/resource graph
- **rendering** consumes the resulting graph
- **dirty propagation** connects the two by recording which previous pixels are no longer valid.

A property update that fails to mark the right visual or subtree dirty can leave a perfectly valid resource graph with stale output on screen.

## 2. PreCompute: turn visual changes into dirty regions

PreCompute is a non-rendering traversal. `CPreComputeContext` walks the visual tree, maintains transform and clip stacks, examines visual dirty flags and bounds, and contributes rectangles to a `CDirtyRegion`/`CDirtyRegion2` accumulator.

The traversal combines changed visual bounds with external target invalidation, transforms them conservatively into target space, and passes the collection to target-specific dirty processing. Tree and target objects can own different parts of this work; hooks must preserve their coordinate-space and lifetime boundaries.

PreCompute does not decide what is visible. It answers a different question: **which target-space pixels might have changed because the retained tree changed?**

## 3. Dirty-region optimization and where expansion belongs

A frame rarely needs a single full-screen rectangle, so DWM keeps a collection that lets unrelated changes stay separate. Too many tiny rectangles add traversal, command, and presentation overhead, while one large union redraws unchanged pixels. `CDirtyRegion::Optimize`/`CDirtyRegion2::Union` balances those costs and merges regions when the estimated overhead favors it.

Backdrop blur complicates the bounds. A glass pixel samples the pixels around it, so a nominal dirty rectangle is too small by the sampling radius: if a changed object lies just outside the glass rectangle but inside the blur kernel, the glass output still changes.

A correct glass integration expands dirty rectangles with these rules:

- convert the blur sampling radius into the current target's pixel space
- expand before occlusion is calculated, because the newly included background must not be discarded
- clip the expansion to the render-surface/device bounds
- merge overlapping expanded rectangles when possible
- preserve target-specific transforms, DPI, rotation, and supersampling
- do not replace the collection with an unconditional full-screen dirty region.

The best place to expand is normally at, or just around, the final dirty-rectangle optimization boundary, before `RenderDirtyRegion` consumes the set. Expanding before optimization lets overlapping samples collapse into fewer rectangles. Expanding an already optimized span can also work, but the overlapping results should be re-integrated, or the renderer may draw the same area repeatedly.

Dirty merging, occlusion and target-specific dirty storage form one coordinated pipeline. Preserve that relationship when choosing the expansion boundary.

Expanding only the clip passed to `DrawVisualTree` is too late if occlusion has already removed backdrop contributors. Expanding only the glass geometry is also insufficient when content behind stationary glass changes.

OpenGlass uses `GlassKernel::GetBlurExpansion` and architecture-specific `GlassIntegrity` hooks to carry this requirement into the modern dirty and occlusion paths. The exact hook can move, but the invariant does not: **the final regions presented to occlusion must already include the blur sampling expansion, and overlaps introduced by expansion should be integrated before drawing.**

## 4. Occlusion: a simulated draw

Occlusion is another visual-tree traversal, but it does not normally produce GPU pixels. It asks each visual or render resource what it would cover if drawn, while tracking transform, clip, opacity, Z/depth, and dirty bounds.

Native collection can replay render commands against an occlusion-only context or ask visuals and brushes directly for coverage. Both approaches describe what the retained content would cover during a real draw. Composition surfaces and overlay candidates participate in the same visibility decisions.

### Why glass is collected here

Glass is visually in front but depends on the pixels behind it. Treating it as an ordinary opaque occluder keeps its backdrop from being rendered, and disabling all occlusion is correct but wastes a great deal of work.

The occlusion traversal already has the information glass needs:

- exact transformed geometry
- clip state
- dirty rectangle
- Z/depth order
- visual/resource identity
- ordinary occluders above and below it.

OpenGlass therefore records marked glass geometry during this simulated draw and builds a depth-aware glass coverage set. Ordinary occlusion remains enabled outside regions that can contribute to visible glass.

See [Carrier selection](How-OpenGlass-renders-glass#carrier-selection) for how native coverage collection and target availability constrain the glass carrier.

## 5. RenderDirtyRegion: consume the prepared frame

The render target consumes the prepared dirty and occlusion data while drawing the required regions. Target-specific processing selects unoccluded dirty bounds, applies display/HDR/overlay decisions, establishes the current device target and GPU clip, then traverses the visual tree. End-of-frame processing determines whether presentation is required.

The drawing context, target texture and views must belong to this active path. Desktop targets, offscreen surfaces and snapshots cannot be treated as interchangeable merely because they expose the same graphics interfaces.

This stage is attractive for custom rendering because the current target is known, but it is also late: the dirty and occlusion inputs have already been prepared. A hook here can use the selected D2D/D3D target, but it cannot repair missing backdrop work unless the earlier pipeline stages were integrated correctly.

## 6. DrawVisualTree: actual rendering

`CDrawingContext::DrawVisualTree` is the real traversal rather than the simulation. It receives the selected dirty bounds and occlusion context, establishes GPU clips and transforms, walks the visual tree, skips covered nodes, clears when required, and invokes the actual resource/brush drawing paths.

OpenGlass should not replace the entire traversal. It uses narrow hooks where a marked glass resource and the current target coexist:

- Legacy reaches marked MIL geometry through render-data and `IDrawingContext::DrawGeometry`/D2D fill
- MILComp recognizes a tracked visual/clip and replaces `CColorBrush::Draw`/D2D fill
- shared realizers perform backdrop copy, blur, colorization, and material
- scoped state restoration returns the D2D/D3D context to the native traversal.

See [How OpenGlass renders glass](How-OpenGlass-renders-glass) for those architecture-specific marker and draw paths.

## What can be hooked at each stage

| Stage | Good uses | Poor uses |
| --- | --- | --- |
| Command/property update | Capture marker state, associate resource handles, observe lifetime | Draw pixels, as no current target exists yet |
| PreCompute | Add/transform dirty bounds, observe invalidation, expand before optimization | Decide final visibility without Z/occlusion |
| Dirty optimization | Expand and merge blur-dependent regions, bound redraw cost | Identify glass without a durable marker |
| Occlusion simulation | Collect glass coverage with geometry and Z, preserve backdrop contributors | Execute expensive blur or mutate GPU state |
| RenderDirtyRegion | Use optimized/unoccluded rectangles and current target | Recover backdrop work already discarded earlier |
| DrawVisualTree/resource draw | Execute custom D2D/D3D rendering for a recognized marker | Globally hook every draw without target/visual scoping |
| Present | Measure/present completed work | Insert geometry-dependent backdrop effects |

The strongest implementations usually give each of several stages one small responsibility, rather than using one large hook that tries to reconstruct the entire frame late.

## Related documentation

- [How OpenGlass renders glass](How-OpenGlass-renders-glass)
- [Maintaining DWM projections](Maintaining-DWM-projections)
- [Troubleshooting and crash dumps](Troubleshooting-and-crash-dumps)
