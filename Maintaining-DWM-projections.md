# Maintaining DWM projections

OpenGlass models the private `uDWM.dll` and `dwmcore.dll` ABI with generated, typed Symbol and Layout handles backed by module registries that are built at startup. The Legacy and MILComp schemas are independent, because shared class or symbol names do not imply compatible object layouts or function ABIs.

The editable inventories are:

```text
OpenGlass/ProjectionSchemas/legacy/udwm.json
OpenGlass/ProjectionSchemas/legacy/dwmcore.json
OpenGlass/ProjectionSchemas/milcomp/udwm.json
OpenGlass/ProjectionSchemas/milcomp/dwmcore.json
```

Generated C++ is a build artifact, never a second data source. See [Projection source organization](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/ProjectionSchemas/README.md).

CPU platform is separate from the Legacy/MILComp backend. Tools accept `--platform` (default x64). Each descriptor owns platform groups under `cases`/`bindings`, with `ranges` in each group. Null or omitted platform means common, and the selected CPU group replaces it entirely. The loader validates selected ranges/ABI and reports the descriptor location. Catalogs select a whole platform/backend override when present, otherwise the common backend directory. See [CPU target selection](https://github.com/ALTaleX531/OpenGlass/blob/main/tools/README.md#cpu-target-selection).

For a CPU-only Symbol or Layout, omit its common group and guard its C++ facade and references with the matching CPU condition. Without a matching group the descriptor is absent, including its slot and Required prerequisite. Version gaps in a selected group never use common ranges.

## Core projection design principles

1. **Resolve metadata at startup.** After `Freeze` and commit, field access loads the selected offset and calculates an address, and projected calls go through the selected typed slot. Rendering code must not scan cases, allocate, lock, or do registry or symbol work to get at metadata.
2. **Declare each contract once.** Shared consumers use generated typed handles, and incompatible function ABIs stay separate logical Symbols instead of being hidden behind casts.
3. **Keep version differences explicit.** Stable IDs, non-overlapping bindings, bounded Layout cases, fallbacks, and evidence notes belong in the independent architecture schemas.

## Schema and runtime contract

All four inventories use `schema_version: 5`. Stable IDs identify logical Symbols, but matching is decided solely by the exact `symbol_names` in the selected binding. Do not add name-only, substring, decorated-name, or first-match fallbacks.

### Module ranges and recognized builds

The optional top-level `min_inclusive` and `max_exclusive` values bound a module's whole inventory, and `ModuleRegistry::Freeze` rejects any version outside that range before symbol collection or hook preparation:

- Legacy covers `[17763.0, 28000.0)`.
- MILComp starts at `28000.0` and deliberately has no upper bound.

Every schema also has a required `known_builds` list. Startup skips the new-Windows-version warning only when both `uDWM.dll` and `dwmcore.dll` recognize their current build. An unrecognized build can continue once the user accepts the warning, but it must still pass projection validation. Recognition proves neither semantics nor real-OS support.

A Layout case's `until` value is an exclusive right boundary. A final `otherwise: true` case carries the last known offset through later versions within the module range, but it does not prove that an unaudited binary kept that layout.

### Symbols, bindings, and ABI

Each selected logical Symbol owns one typed slot, mapped to non-overlapping version ranges and exact symbol names. Incompatible ABIs require separate logical Symbols. Both modules resolve as a single startup prerequisite: `Reset → Collect → Validate → Commit`, publishing slots and projected variables only if both modules validate. Optional projected functions must explicitly declare an ABI-compatible fallback or schema validation rejects them. A version-inactive projected function uses its declared fallback, or defaults to the typed FailFast thunk if none was declared. See [Projection source organization](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/ProjectionSchemas/README.md) for schema representation and [Runtime access and ABI](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/ProjectionSchemas/README.md#runtime-access-and-abi) for detailed musttail, fallback, and ABI rules.

### Layouts and field access

Handlers must reach private DWM fields through typed Layout accessors rather than embedded byte arithmetic or dummy structures. After `Freeze`, accessors load the selected offset directly and perform address arithmetic without locks or allocations. Field access preserves base constness, and direct calls to mutable accessors are prohibited in handler code. See [Runtime access and ABI](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/ProjectionSchemas/README.md#runtime-access-and-abi) for detailed constness rules.

See [Projection source organization](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/ProjectionSchemas/README.md) for opaque storage, array records, and ownership constraints.

### Hook calling contracts

An exact function pointer ABI does not prove that a private DWM function can be safely detoured through an ordinary C++ dispatcher. Due to whole-program optimization, callers may rely on callees preserving volatile registers beyond the public x64 ABI. Only a verified feasible downstream dependency on the exact binary warrants a narrow, version-specific custom dispatch shim, rather than a hypothetical protective dispatcher. See [Audit optimized hook contracts](https://github.com/ALTaleX531/OpenGlass/blob/main/.agents/skills/maintain-dwm-offsets/references/ida-workflow.md#audit-optimized-hook-contracts) for the audit methodology.

## Quick symbol discovery

`tools.dump_symbols` uses DbgHelp to download the PDB paired with an input image and prints its exact `UNDNAME_COMPLETE` names:

```powershell
python -m tools.dump_symbols --input "$env:WINDIR\System32\dwmcore.dll" --grep "COcclusionContext::PreSubgraph"
```

The symbol cache defaults to `%TEMP%\symbols`. Use `--output PATH` to change it and `--rva` to print image-relative addresses. The output is useful schema input but is not sufficient production evidence.

## Agent-assisted audit

The repository provides the [`$maintain-dwm-offsets` skill](https://github.com/ALTaleX531/OpenGlass/blob/main/.agents/skills/maintain-dwm-offsets/SKILL.md) and [IDA MCP workflow](https://github.com/ALTaleX531/OpenGlass/blob/main/.agents/skills/maintain-dwm-offsets/references/ida-workflow.md). Audits must operate on verified explicit database sessions and remain strictly read-only: never alter or save user IDBs, and never close preexisting user sessions.

## Validation commands

```powershell
python -m tools.validate_projection_layouts . --architecture legacy --module udwm --id STABLE_ID --version BUILD.REVISION
python -m tools.validate_projection_symbols . --architecture legacy
python -m tools.audit_symbol_resolution . --architecture legacy --module udwm --version BUILD.REVISION --image PATH_TO_DLL --symbol-path PATH_TO_SYMBOLS --configuration release
python -m tools.audit_winbindex_revisions . --architecture legacy --module udwm --build BUILD --list-only
```

Pass `--architecture milcomp` for the other architecture, and pick the `udwm` or `dwmcore` module as needed. Replace placeholder words such as `STABLE_ID`, `BUILD.REVISION`, `BUILD`, and `PATH_TO_*` with actual target values rather than running them unchanged. Supply `--id` and `--module` to query one exact stable ID, or omit `--id` to validate the whole selected inventory. The Layout validator reports integer byte offsets, applies exclusive right boundaries, and reports `module_unsupported` outside the top-level range. The Symbol validator checks logical IDs, slot ownership, bindings, non-overlapping binding ranges, requirements, exact complete-name candidates, ABI separation, and consumers. The resolution auditor first verifies the image and PDB GUID and age, reports the binding selected for the requested version, and only then evaluates its exact DbgHelp names.

`tools.audit_winbindex_revisions` inventories revisions for the selected CPU and Windows build. Without `--list-only`, its default HTTP Range/PDB path checks identity and exact symbol resolution, and only explicit `--binary-audit` downloads complete images for version, RVA-bound and section checks. This is static evidence, not ABI semantics or runtime support.

## Validation limits

<span id="evidence-requirements"></span>

Three distinct levels of checking establish different properties:

1. **Static verification** validates schemas/catalogs and CodeView-paired PDB resolution, while explicit binary audits additionally verify complete-PE evidence.
2. **IDA semantic audit** establishes field meaning, the language-level ABI, and any hook-only private calling contract, using accessors, mutators, constructors, producers and consumers, direct callers, wrappers, and downstream use.
3. **Real-OS validation** exercises injection, rendering, recovery, service lifecycle, and the affected feature on the exact build.

No layer substitutes for another: a unique symbol match alone does not establish semantics, and an IDA result does not prove runtime safety.

Never infer a Layout from a neighboring member, an allocation size, a previous build, or a marketing version, and never infer a function ABI from a short name or the first same-name match. If IDA is unavailable, use another disassembler and follow the semantic anchors recorded in the schema `notes`. Unverified guesses must not enter production descriptors.
