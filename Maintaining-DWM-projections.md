# Maintaining DWM projections

OpenGlass models the private `uDWM.dll` and `dwmcore.dll` ABI with generated, typed Symbol and Layout handles backed by module registries that are built at startup. The Legacy and MILComp schemas are independent, because shared class or symbol names do not imply compatible object layouts or function ABIs.

The editable inventories are:

```text
OpenGlass/ProjectionSchemas/legacy/udwm.json
OpenGlass/ProjectionSchemas/legacy/dwmcore.json
OpenGlass/ProjectionSchemas/milcomp/udwm.json
OpenGlass/ProjectionSchemas/milcomp/dwmcore.json
```

Generated C++ is a build artifact, never a second data source.

## Core projection design principles

1. **Resolve metadata at startup.** After `Freeze` and commit, field access loads the selected offset and calculates an address, and projected calls go through the selected typed slot. Rendering code must not scan cases, allocate, lock, or do registry or symbol work to get at metadata.
2. **Declare each contract once.** Shared consumers use generated typed handles, and incompatible function ABIs stay separate logical Symbols instead of being hidden behind casts.
3. **Keep version differences explicit.** Stable IDs, non-overlapping bindings, bounded Layout cases, fallbacks, and evidence notes belong in the independent architecture schemas.

## Schema and runtime contract

All four inventories use `schema_version: 4`. Stable IDs identify logical Symbols, but matching is decided solely by the exact `symbol_names` in the selected binding. Do not add name-only, substring, decorated-name, or first-match fallbacks.

### Module ranges and recognized builds

The optional top-level `min_inclusive` and `max_exclusive` values bound a module's whole inventory, and `ModuleRegistry::Freeze` rejects any version outside that range before symbol collection or hook preparation:

- Legacy covers `[17763.0, 28000.0)`.
- MILComp starts at `28000.0` and deliberately has no upper bound.

Every schema also has a required `known_builds` list. Startup skips the new-Windows-version warning only when both `uDWM.dll` and `dwmcore.dll` recognize their current build. An unrecognized build can continue once the user accepts the warning, but it must still pass projection validation. Recognition proves neither semantics nor real-OS support.

A Layout case's `until` value is an exclusive right boundary. A final `otherwise: true` case carries the last known offset through later versions within the module range; it does not prove that an unaudited binary kept that layout.

### Symbols, bindings, and ABI

Each logical Symbol owns one typed slot and a non-empty, ordered `bindings` array. Every binding holds exact `symbol_names` and one `[min_inclusive, max_exclusive)` resolution interval. Bindings within a logical Symbol must not overlap, and a version that no binding covers makes the Symbol inactive rather than unresolved. Merge versioned entries only when their module, semantic target, kind/usage, requirement, fallback, and underlying ABI are all identical. If an ABI changes, keep separate typed logical Symbols even when their intervals don't overlap.

There are only two exceptional projected ABI forms:

- `discard_return`, when the canonical wrapper intentionally ignores an older return value;
- `extra_trailing_argument`, when the canonical wrapper supplies one extra trailing Win64 argument.

Both require an explicit source `type` and are checked at compile time. Neither permits reordered, removed, or incompatible middle arguments.

Both modules resolve as a single startup prerequisite: `Reset → Collect → Validate → Commit`. Neither publishes slots or projected variables unless both validate. Required applies only when a logical Symbol has an active binding for the current version, so inactive gaps don't take part in Required validation. A version-inactive or Optional projected function needs an ABI-compatible fallback, and without one the generated code uses the typed FailFast thunk.

Every projected wrapper must be `inline` and consist only of an `OPENGLASS_MUSTTAIL return Projection::Invoke<&Target>(...)` dispatch. Outside Debug, an emitted wrapper must use a tail call, though LTCG may inline it; Debug uses an ordinary forwarder. Do not substitute `__forceinline`. Every projected function needs a runtime call site or a direct typed Symbol consumer such as a Detour; remove unused wrappers and Symbols rather than turning them into Required startup gates.

### Layouts and field access

Handlers must reach private DWM fields through typed Layout accessors. Add or correct a schema Layout rather than embedding byte arithmetic or padding-based fake layouts in handler code. The rule does not apply to instruction-pattern navigation, COM vtable slots, or application-owned storage.

After `Freeze`, normal `FieldHandle::read/ref/address` access loads the selected offset directly and does address arithmetic. It must not scan cases, consult the registry, allocate, lock, or throw. The checked `offset()` API remains for cold-path diagnostics.

Field access preserves the base object's constness. Only a projected class facade whose established API intentionally exposes a mutable private subobject from a const method may use `mutable_address()` and `mutable_ref()`; handler code must never call them directly to bypass constness.

### Hook calling contracts

An exact function-pointer ABI does not by itself prove that a private DWM function can be safely detoured through an ordinary C++ dispatcher. Whole-program optimization can let direct callers rely on a known callee, or a wrapper around it, to preserve volatile GPRs, XMM lanes, or EFLAGS beyond what the public Windows x64 ABI guarantees.

Audit every hooked function on the exact binary. Enumerate all direct callers and intervening wrappers, identify the values that stay live across the call, follow how they are used downstream, and rule out infeasible paths and value-independent idioms. When a private contract is verified, preserve it with the narrowest version-specific `CustomDispatchDetour` and assembly shim, keeping replacement dispatch, the original call, and the `HookRundown` release inside the preserved region.

`SetMargin` is one example: on the audited builds, the optimized `UpdateMarginsDependentOnStyle` reuses RCX after a short wrapper returns. Both Legacy and MILComp have an RCX-preserving physical dispatcher. Legacy uses it throughout its supported range because preserving RCX is ABI-compatible on earlier builds, but that does not establish the private contract there. Every additional function or binary needs its own evidence.

## Quick symbol discovery

`Scripts/dump_symbols.py` uses DbgHelp to download the PDB paired with an input image and prints its exact `UNDNAME_COMPLETE` names:

```powershell
python Scripts/dump_symbols.py --input "$env:WINDIR\System32\dwmcore.dll" --grep "COcclusionContext::PreSubgraph"
```

The symbol cache defaults to `%TEMP%\symbols`; use `--output PATH` to change it and `--rva` to print image-relative addresses. The output is useful schema input but is not sufficient production evidence.

## Agent-assisted audit

The repository provides the [`$maintain-dwm-offsets` skill](https://github.com/ALTaleX531/OpenGlass/blob/main/.agents/skills/maintain-dwm-offsets/SKILL.md). Connect your coding agent to IDA Pro through [ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) and tell it the architecture, module, exact sample, and audit scope. Treat the connected tool schemas as the API authority, since client-side tool prefixes may differ.

### Explicit database sessions

The MCP API now routes analysis through a `database` session ID returned by `idb_open`. An active IDA window is not an implicit target, and global instance selection no longer routes requests.

1. Call `idb_list({})` and match the exact input path. A discovered GUI entry can have an empty `session_id` and `adopted: false`; it can't be queried until it is adopted.
2. For an existing GUI database, call `idb_open` with its reported `input_path`, `mode: "prefer_gui"`, `run_auto_analysis: false`, `build_caches: false`, and `init_hexrays: false`. If the entry reports an `.i64` path, use that rather than a similarly named DLL. Check the result and keep the returned session ID.
3. Call `server_health` with that `database` ID to verify the input path, module, image base, and readiness. Run `survey_binary` with `detail_level: "minimal"` as your first binary-analysis query, then check its sample hash against the paired PE/PDB evidence.
4. Pass the same verified `database` ID on every later query, and recheck the identity whenever you switch samples, reconnect, or recover from a stale session. Never fall back to an empty ID or to whichever GUI happens to be active.
5. Keep work on different samples serialized. Explicit IDs prevent ambiguous routing but don't change the repository's audit and session-ownership rules.

For a raw PE that needs initial analysis, keep the original untouched and open a disposable working copy with `mode: "force_headless"`, enabling automatic analysis, cache building, and Hex-Rays initialization for that task-owned sample. For an existing IDB, use the analysis it already has; don't silently rerun warmup or modify the database.

### Read-only queries and cleanup

Use narrow function queries, decompilation, disassembly, and cross-references to establish semantics. Check per-item errors and truncation indicators, and follow pagination before claiming that all callers were reviewed. If you need IDAPython, note that `py_eval` keeps locals between calls by default; pass `new_locals: true` for a self-contained audit snippet and import its dependencies explicitly.

During an audit-only request, don't rename, annotate, apply types to, patch, or save an IDB. Leave pre-existing user sessions open, and close only the sessions the task created, with `idb_close({database: session_id, save: false})`, which terminates an owned worker without saving the database.

The repository's [IDA MCP workflow](https://github.com/ALTaleX531/OpenGlass/blob/main/.agents/skills/maintain-dwm-offsets/references/ida-workflow.md) has the full capability map, ownership rules, and private hook-contract audit procedure.

The report must identify the exact PE/PDB sample, the architecture, the selected Layout entry or Symbol binding and its interval, the semantic evidence and independent cross-checks, unresolved items, proposed changes, and the runtime-validation status. For Symbols it must also record the active Required/Optional state, the exact complete name, and the RVA. Successful tool calls alone do not establish compatibility.

## Validation commands

```powershell
python .agents/skills/maintain-dwm-offsets/scripts/validate_projection_layouts.py . --architecture legacy --module udwm --id STABLE_ID --version BUILD.REVISION
python .agents/skills/maintain-dwm-offsets/scripts/validate_projection_symbols.py . --architecture legacy
python Scripts/audit_symbol_resolution.py . --architecture legacy --module udwm --version BUILD.REVISION --image PATH_TO_DLL --symbol-path PATH_TO_SYMBOLS --configuration release
python Scripts/audit_winbindex_revisions.py . --architecture legacy --module udwm --build BUILD --list-only
python -m unittest discover -s .agents/skills/maintain-dwm-offsets/tests -p "test_*.py"
python Scripts/test_audit_symbol_resolution.py
python Scripts/test_projection_codegen.py
```

Pass `--architecture milcomp` for the other architecture, and pick the `udwm` or `dwmcore` module as needed. Supply `--id` and `--module` to query one exact stable ID, or omit `--id` to validate the whole selected inventory. The Layout validator preserves offset expressions, applies exclusive right boundaries, and reports `module_unsupported` outside the top-level range. The Symbol validator checks logical IDs, slot ownership, bindings, non-overlapping binding ranges, requirements, exact complete-name candidates, ABI separation, and consumers. The resolution auditor first verifies the image and PDB GUID and age, reports the binding selected for the requested version, and only then evaluates its exact DbgHelp names.

`audit_winbindex_revisions.py` inventories every indexed x64 revision of one Windows build and, without `--list-only`, checks the downloaded images and their matching PDBs against the projection symbols. This is static symbol-resolution evidence only; it does not establish ABI semantics or runtime support.

## Evidence requirements

Keep three layers of evidence distinct:

1. **Static verification** validates the schema structure and the exact paired PE/PDB resolution.
2. **IDA semantic audit** establishes field meaning, the language-level ABI, and any hook-only private calling contract, using accessors, mutators, constructors, producers and consumers, direct callers, wrappers, and downstream use.
3. **Real-OS validation** exercises injection, rendering, recovery, service lifecycle, and the affected feature on the exact build.

No layer substitutes for another: a unique symbol match alone does not establish semantics, and an IDA result does not prove runtime safety.

Never infer a Layout from a neighboring member, an allocation size, a previous build, or a marketing version, and never infer a function ABI from a short name or the first same-name match. If IDA is unavailable, use another disassembler and follow the semantic anchors recorded in the schema `notes`. Unverified guesses must not enter production descriptors.
