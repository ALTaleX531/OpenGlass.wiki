# Maintaining DWM projections

OpenGlass models the private `uDWM.dll` and `dwmcore.dll` ABI with generated typed Symbol and Layout handles backed by startup-time module registries. The Legacy and MILComp schemas are independent because common class or symbol names do not imply compatible object layouts or function ABIs.

The editable inventories are:

```text
OpenGlass/ProjectionSchemas/legacy/udwm.json
OpenGlass/ProjectionSchemas/legacy/dwmcore.json
OpenGlass/ProjectionSchemas/milcomp/udwm.json
OpenGlass/ProjectionSchemas/milcomp/dwmcore.json
```

Generated C++ is a build artifact and never a second data source.

## Schema and runtime contract

All four inventories use `schema_version: 3`. Stable IDs are diagnostic labels; exact `symbol_names` values are the sole matching truth. Do not add name-only, substring, decorated-name, or first-match fallback behavior.

### Module ranges and recognized builds

Optional top-level `min_inclusive` and `max_exclusive` values bound the complete module inventory. `ModuleRegistry::Freeze` rejects a version outside that range before symbol collection or hook preparation:

- Legacy explicitly covers `[17763.0, 28000.0)`.
- MILComp starts at `28000.0` and deliberately has no upper bound.

Every schema also has a required `known_builds` list. Startup suppresses the new-Windows-version warning only when both `uDWM.dll` and `dwmcore.dll` recognize their current build. Build recognition controls that warning only: it is independent of the module range, Required projection validation, semantic evidence, and real-OS support.

A Layout case's `until` value is an exclusive right boundary. A final `otherwise: true` carries the last known offset through later versions only within the module range. For MILComp, this open end is a compatibility policy that keeps ordinary servicing revisions usable; it is not proof that an unaudited future binary retained the layout.

### Symbols, bindings, and ABI

Raw Symbols must declare their exact function-pointer ABI. `BYTE*` is allowed only for instruction-pattern navigation with `usage: "code_address"`. If an ABI changes, use disjoint descriptors for the same target rather than combining incompatible complete names.

The only exceptional projected ABI forms are:

- `discard_return`, when the canonical wrapper intentionally ignores an older return value;
- `extra_trailing_argument`, when the canonical wrapper supplies one extra trailing Win64 argument.

Both require an explicit source `type` and are compile-time checked. They do not permit reordered, removed, or incompatible middle arguments.

Both modules resolve as one startup prerequisite: `Reset → Collect → Validate → Commit`. Neither module publishes slots or projected variables unless both validate. A version-inactive or Optional projected function needs an ABI-compatible fallback; otherwise generated code uses the typed FailFast thunk.

Every projected wrapper must be `inline` and contain only an `OPENGLASS_MUSTTAIL return Projection::Invoke<&Target>(...)` dispatch. A wrapper declaration is not a consumer. Every projected function needs a real runtime call site or direct typed Symbol consumer such as a Detour; remove unused wrappers and descriptors instead of making them Required startup gates.

### Layouts and field access

Private DWM fields used by handlers must be represented by typed Layout accessors. Add or correct a schema Layout rather than embedding byte arithmetic or padding-based fake layouts in handler code. Instruction-pattern navigation, COM vtable slots, and application-owned storage are separate concerns.

After `Freeze`, normal `FieldHandle::read/ref/address` access directly loads the selected offset and performs address arithmetic. It must not scan cases, consult the registry, allocate, lock, or throw. The checked `offset()` API remains for cold-path diagnostics.

Field access preserves the base object's constness. `mutable_address()` and `mutable_ref()` are reserved for a projected class facade whose established API intentionally exposes a mutable private subobject from a const method; handler code must not use them directly to bypass constness.

### Hook calling contracts

An exact function-pointer ABI does not by itself prove that a private DWM function is safe to detour through an ordinary C++ dispatcher. Whole-program optimization can let direct callers rely on a known callee or wrapper preserving volatile GPRs, XMM lanes, or EFLAGS beyond the public Windows x64 ABI.

Audit every hooked function on the exact binary: enumerate all direct callers and intervening wrappers, identify values live across the call, follow their downstream semantic use, and eliminate infeasible paths or value-independent idioms. When a private contract is verified, preserve it with the narrowest version-specific `CustomDispatchDetour` and assembly shim. Keep replacement dispatch, the original call, and `HookRundown` release inside the preserved region.

`SetMargin` is the current concrete example. Optimized `UpdateMarginsDependentOnStyle` callers reuse RCX after a short wrapper returns, so affected builds use an RCX-preserving physical dispatcher. This contract must not be generalized to other functions or builds without independent evidence.


## Quick symbol discovery

`Scripts/dump_symbols.py` uses DbgHelp to download the PDB paired with an input image and prints exact `UNDNAME_COMPLETE` names:

```powershell
python Scripts/dump_symbols.py --input "$env:WINDIR\System32\dwmcore.dll" --grep "COcclusionContext::PreSubgraph"
```

Symbols default to `%TEMP%\symbols`. Use `--output PATH` to override the cache and `--rva` to print image-relative addresses. This tool provides schema input, not sufficient production evidence.

## Agent-assisted audit

The repository provides the `$maintain-dwm-offsets` skill under `.agents/skills/maintain-dwm-offsets/`. Connect the coding agent to IDA Pro using [ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp), open the exact binary, allow auto-analysis to finish, and request the architecture, module, sample, and audit scope explicitly.

The report must identify the PE/PDB sample, selected schema interval, active Required/Optional state, semantic evidence, independent cross-checks, unresolved items, proposed descriptor changes, and runtime-validation status.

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

Use `milcomp` explicitly for the other architecture and select the appropriate `udwm` or `dwmcore` module. Supply `--id` and `--module` to query one exact Layout stable ID; omit `--id` to validate the complete selected inventory. The Layout validator preserves offset expressions, applies exclusive right boundaries, and reports `module_unsupported` outside the top-level range. The Symbol validator checks IDs, ownership, ranges, requirements, complete-name candidates, variants, and consumers. The resolution auditor verifies image/PDB GUID and age, reports whether the requested version is inside the module range, and only then evaluates exact DbgHelp names.

`audit_winbindex_revisions.py` inventories every indexed x64 revision of one Windows build and, without `--list-only`, checks the downloaded images and matching PDBs against the projection symbols. This is static symbol-resolution evidence only; it does not establish ABI semantics or runtime support.

## Evidence requirements

Keep three layers distinct:

1. **Static verification** validates schema structure and exact paired PE/PDB resolution.
2. **IDA semantic audit** establishes field meaning, the language-level ABI, and any hook-only private calling contract from accessors, mutators, constructors, producers/consumers, direct callers, wrappers, and downstream use.
3. **Real-OS validation** exercises injection, rendering, recovery, service lifecycle, and the affected feature on the exact build.

No layer substitutes for another. Exact symbol uniqueness does not establish semantics, and an IDA result does not prove runtime safety.

Do not infer a Layout from a neighboring member, allocation size, prior build, or marketing version. Do not infer a function ABI from a short name or first same-name match. If IDA is unavailable, use another disassembler and follow the semantic anchors recorded in schema `notes`; unverified guesses must not enter production descriptors.
