# Porting OpenGlass to new Windows builds

OpenGlass depends on private DWM internals. Adapting to a new Windows build means finding what changed in the exact binary and updating the responsible layer, while keeping the rendering and lifecycle guarantees intact.

The central rule is:

> Preserve the intended visual behavior and safety contract, not a historical hook, class name, instruction sequence, or object layout.

This page describes the general adaptation process. For the glass-specific client/server model and a practical implementation path, start with [How OpenGlass renders glass](How-OpenGlass-renders-glass), then use [DWM frame pipeline](DWM-frame-pipeline) to trace the dirty-region, occlusion, and rendering stages. [Maintaining DWM projections](Maintaining-DWM-projections) covers the exact projection formats and commands, and [Compatibility and DWM architectures](Compatibility-and-DWM-architectures) covers the current architecture ranges and installer selection.

## Compatibility is a set of independent facts

A Windows release name is not a compatibility unit. Record the exact build and revision of both `uDWM.dll` and `dwmcore.dll`, along with their PE and CodeView identities, and treat the following as separate questions:

1. **Architecture:** Which compositor path implements the behavior—Legacy MIL, MILComp, or a future replacement?
2. **Capability:** Does the desired behavior still exist, and where is it produced and consumed?
3. **Symbol resolution:** Can every active Required logical Symbol be resolved uniquely for the exact PE/PDB pair?
4. **Layout:** Do the required private objects still contain semantically equivalent fields at verified offsets?
5. **Language ABI:** What are the exact parameter, return, object, and subobject types?
6. **Hook calling contract:** Do optimized callers rely on registers, SIMD lanes, flags, or wrapper behavior beyond the public Windows x64 ABI?
7. **Lifecycle:** Can hooks and resources be installed, published, removed, and drained as one transaction?
8. **Runtime behavior:** Does the complete injection and rendering path work on the exact OS, including startup, shutdown, recovery, and affected shell features?

No one fact proves another: a matching build number does not prove a matching PE, a matching symbol name does not prove ABI safety, and a successful build does not prove DWM runtime safety.

## Classify the change before editing

Most Windows updates fall into one or more of these categories:

| Change | Typical evidence | Correct response |
| --- | --- | --- |
| Servicing-only binary change | New PE/PDB identity; semantics and layouts independently unchanged | Add exact catalog evidence or a bounded projection case only after verification |
| Symbol spelling or emission change | Semantic target remains, but complete PDB name, inlining, or ICF changes | Add a disjoint binding, use another semantic anchor, or stop projecting the unused symbol |
| Layout change | Constructors and independent accessors use a different displacement | Add a bounded typed Layout case; update every affected consumer |
| ABI change | Parameter order/type, return type, subobject, or lowering changes | Create a separate typed logical Symbol and migrate callers |
| Private calling-contract change | Callers keep extra volatile state live across the call | Add the narrowest version-specific physical dispatcher or choose a safer hook point |
| Feature relocation | Old class or function disappears, but producer/consumer behavior exists elsewhere | Follow the behavior to the new pipeline and implement an architecture-private path |
| Feature removal | No feasible producer, consumer, or equivalent compositor capability remains | Disable the feature for that range or redesign it; do not fabricate compatibility |
| Architecture transition | Object model and rendering path change together | Add or extend an explicit architecture project; keep shared policy independent |

Don't patch around a failed check until you know which category applies. A special case that merely suppresses the failure turns an unsupported build into a DWM crash candidate.

## Adaptation workflow

### 1. Freeze the exact problem

Before analysis, record:

- Windows build and revision;
- architecture candidate;
- paths and SHA-256 hashes of `uDWM.dll` and `dwmcore.dll`;
- PE machine, `TimeDateStamp`, `SizeOfImage`, and file version;
- CodeView PDB basename, GUID, and age;
- matching PDB hashes when available;
- OpenGlass version and configuration;
- the first failing stage: warning, module range, symbol collection, validation, hook preparation, startup, rendering, or shutdown;
- a minimal reproduction and full DWM dump for a crash.

Keep the original sample unmodified. Folder names, update labels, image size, and nearby known revisions are only hints for discovery.

### 2. Establish the last known-good behavior

Use the nearest exact build that is already supported to identify the intended behavior and its invariants, without assuming that its private implementation carries forward. Describe the behavior in terms of observable producers and consumers—for example, which object creates a caption visual, which path supplies its color, and which compositor operation finally draws it.

This baseline lets you tell a Windows implementation change apart from an unrelated OpenGlass regression.

### 3. Build a capability map

Start from an observable result and trace in both directions:

- backward from the final draw, visual mutation, or composition commit;
- forward from the configuration, theme resource, window state, or DWM update that initiates it.

Identify:

- object creation and destruction;
- state ownership and reference counts;
- update and invalidation triggers;
- clone, snapshot, virtual-desktop, RTL, DPI, and inactive-window variants;
- the final renderer or visual carrier;
- shutdown and device-loss cleanup.

If the old anchor is missing, search for the behavior rather than for ever looser variants of the old name.

### 4. Select the architectural boundary

Limit shared code to stable policy, configuration, validation, lifecycle, and renderer-independent state. Put private compositor mechanics in the corresponding architecture directory and schema.

A new Windows implementation belongs in an existing architecture only if its object model, hook topology, and lifecycle remain compatible. When the compositor model changes, add an explicit architecture path instead of spreading version `#ifdef`s through shared code.

### 5. Prove private metadata semantically

For each required Symbol, Layout, vtable slot, pattern anchor, or adjusted `this` value:

1. locate the semantic producer or consumer;
2. derive the value from the exact binary;
3. cross-check it through an independent constructor, accessor, mutator, caller, or downstream use;
4. record ABI traps, ICF/inlining ambiguity, and subobject adjustment;
5. leave the item unsupported if the evidence is incomplete.

Exact paired PE/PDB resolution is necessary for symbol names but does not replace disassembly. Conversely, disassembly without an exact identity match is not production evidence for another binary.

### 6. Model the change instead of hiding it

Resolve metadata at startup, reuse typed declarations, and keep version differences in the schema. See [Core projection design principles](Maintaining-DWM-projections#core-projection-design-principles).

Represent private functions and fields in the architecture's projection schema:

- use typed logical Symbols with non-overlapping version bindings;
- keep incompatible ABIs as separate Symbols;
- use typed Layout cases with exact exclusive right boundaries;
- keep Optional or inactive calls ABI-compatible through their declared fallback;
- remove unused Required descriptors rather than preserving obsolete startup gates;
- keep projected wrappers as pure typed dispatches.

Keep raw offsets, fake padded classes, name-only matching, and version guesses out of handlers.

### 7. Design the hook and lifecycle together

A hook is not finished once its detour attaches. Define the whole ownership transaction:

- preparation resolves every symbol, pattern, vtable, import, and expected instruction without mutating the target;
- one engine-owned transaction installs or removes all physical mutations;
- multiple consumers of one physical function share one dispatcher chain;
- shutdown closes admission, calls `DwmFlush()` once without the DWM lock, removes hooks under that lock, releases it, and waits for active calls to drain;
- every resource and private reference has one documented owner and one balanced release path;
- unexpected bytes, ownership conflicts, transaction failure, and rundown timeout fail fast.

Audit every ordinary C++ detour against optimized direct callers. If a private calling contract can't be preserved narrowly, choose another hook point. Legacy must not call `ForceRender()`, while MILComp keeps its compositor-specific calls. Custom-theme teardown must keep its synchronous `WM_THEMECHANGED` notification: send it outside the DWM lock, after its hooks and window procedure have been removed and before the theme is unloaded.

### 8. Implement the smallest coherent path

Prefer a clean architecture-private implementation over a maze of shared conditionals. Migrate every caller in the affected range, and remove obsolete aliases, manual offsets, and dead wrappers. Avoid unrelated feature work while the compatibility boundary is moving.

Hot DWM paths must not do avoidable allocation, locking, registry access, symbol lookup, version-case scanning, disk or network I/O, or repeated object construction. Compute and validate cold metadata before publishing it.

### 9. Validate in distinct layers

Each layer answers a different question:

| Layer | Proves | Does not prove |
| --- | --- | --- |
| Schema and source validation | Metadata structure, ranges, typed consumers, catalog consistency | Binary meaning or runtime safety |
| Paired PE/PDB audit | Exact identity and complete-name-to-RVA resolution | Layout semantics or hook calling contract |
| IDA/disassembly audit | Field meaning, ABI, caller behavior, ownership, semantic anchors | Real-OS integration |
| Release builds and unit tests | Compilation, generated metadata, non-injecting contracts | DWM rendering and unload behavior |
| Exact-OS runtime test | Injection, rendering, feature behavior, shutdown and recovery on that sample | Unanalyzed future revisions |

Do the first injection on a non-primary test machine with a local operator, verified WinRE or Safe Mode access, an offline procedure for disabling the service, a stored BitLocker recovery key, a restore image, and the previous matching Host/DLL pair. Never do it over the machine's only remote connection. A VM can pre-screen installation and failure paths, but it cannot establish GPU behavior, DWM recovery, multi-display handling, or real compositor stability.

For a runtime adaptation, exercise at least:

- service start, pause/continue where applicable, and stop;
- symbol-catalog hit and PDB fallback;
- normal DWM startup and OpenGlass unload;
- active/inactive, maximize/restore, snap, Aero Peek, and live preview;
- virtual-desktop creation, switching, and thumbnails;
- DPI, RTL, theme change, lock/unlock, sign-out, and multiple sessions where relevant;
- display, device, power-mode, and composition-surface changes;
- the emergency recovery hotkey;
- a full dump for every new crash or heap-corruption signal.

An interactive render benchmark or a single successful desktop session is not an automated test.

### 10. Publish support conservatively

A build is supportable only when both modules and the affected runtime path have evidence. Keep these states distinct:

- architecture range accepted;
- build recognized for warning policy;
- projections statically resolvable;
- semantics audited;
- exact OS runtime tested;
- formally released.

Versions outside the architecture range, or that fail Required projection validation, stay inert before any hooks are installed. An unrecognized build can proceed after the user accepts the version warning and validation passes, but that is not a claim of support. Neither an open-ended range nor a successful symbol download proves compatibility.

## Future-build decision tree

```mermaid
flowchart TD
    A[New exact uDWM and dwmcore samples] --> B{Existing architecture model still applies?}
    B -- No --> C[Map the new compositor and define an explicit architecture boundary]
    C --> D{Required behavior still exists?}
    B -- Yes --> D
    D -- No --> E{Equivalent behavior can be redesigned from available capabilities?}
    E -- No --> O[Disable the feature for this range]
    E -- Yes --> F[Audit exact Symbols, Layouts, ABIs, callers and ownership]
    D -- Yes --> F
    F --> G{Evidence complete and cross-checked?}
    G -- No --> H[Remain unsupported and collect more evidence]
    G -- Yes --> I[Implement the smallest architecture-private change]
    I --> J[Static validation and paired PE/PDB audit]
    J --> K[Exact-binary semantic audit]
    K --> L[Exact-OS runtime and recovery validation]
    L --> M{All modules and affected paths pass?}
    M -- No --> H
    H -- New evidence --> F
    M -- Yes --> N[Recognize, document and release support]
```

## Invariants that survive implementation changes

These contracts should remain true even if every private DWM class changes:

- no projected address is published until both modules validate;
- out-of-range or unresolved Required projections prevent hook publication;
- target mutation is one transaction;
- physical hooks have one owner and replacement chains are explicit;
- shutdown drains active calls before code or resources are released;
- runtime lookup is independent of the editor scope: ordinary values use HKCU before HKLM, while color Overrides in either layer precede base values;
- exact catalog records are selected by PE/CodeView identity, not version text alone;
- private fields are accessed through typed projections;
- architecture-private mechanics do not leak into shared business logic;
- failures report the actual unsupported or unresolved condition instead of pretending to recover;
- Legacy and MILComp behavior is never inferred from a marketing name alone;
- emergency recovery remains available.

## Common failed approaches

Avoid these patterns:

- copying offsets or RVAs from the nearest revision;
- treating one absent decorated name as proof that a class or feature was removed;
- making every missing Symbol Optional to pass startup;
- widening a binding or Layout to an unanalyzed future range;
- using image size as a capability detector;
- detouring the first function with a convenient name without auditing callers;
- adding sleeps, retries, or redraws to conceal ownership and ordering bugs;
- publishing one module or component while another Required dependency failed;
- running registry, network, PDB, or descriptor work in a render hot path;
- restoring hooks or instruction bytes manually outside the shared transaction;
- declaring support after static resolution but before semantic and runtime validation;
- carrying an old hook forward after Windows moved the behavior to a different compositor layer.

## Evidence record for an adaptation

Keep a reviewable record containing:

- exact sample identities and hashes;
- selected architecture and why;
- old and new producer/consumer call chains;
- each changed Symbol, Layout, vtable slot, pattern, ABI, and ownership rule;
- independent cross-checks and unresolved ambiguity;
- schema and source diffs, with generated output kept as build artifacts;
- tests and builds run;
- exact runtime scenarios exercised;
- crash dumps and debugger conclusions;
- unsupported ranges and deliberately disabled behavior;
- final support statement, limited to the evidence actually obtained.

This record should let a future maintainer repeat the reasoning without trusting the conclusion blindly.

## Related documentation

- [How OpenGlass renders glass](How-OpenGlass-renders-glass)
- [DWM frame pipeline](DWM-frame-pipeline)
- [Compatibility and DWM architectures](Compatibility-and-DWM-architectures)
- [Maintaining DWM projections](Maintaining-DWM-projections)
- [Pre-resolved symbol catalog](Pre-resolved-symbol-catalog)
- [Building OpenGlass](Building-OpenGlass)
- [Troubleshooting and crash dumps](Troubleshooting-and-crash-dumps)
