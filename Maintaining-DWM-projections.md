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
```

Use `milcomp` explicitly for the other architecture and select the appropriate `udwm` or `dwmcore` module. Omit `--id` only when validating an entire Layout inventory rather than querying one stable ID. The Layout validator preserves offset expressions as source text and applies exclusive right boundaries. The Symbol validator checks IDs, ownership, ranges, requirements, complete-name candidates, variants, and consumers. The resolution auditor verifies image/PDB GUID and age before accepting exact DbgHelp names.

`audit_winbindex_revisions.py` inventories every indexed x64 revision of one Windows build and, without `--list-only`, checks the downloaded images and matching PDBs against the projection symbols. This is static symbol-resolution evidence only; it does not establish ABI semantics or runtime support.

## Evidence requirements

Keep three layers distinct:

1. **Static verification** validates schema structure and exact paired PE/PDB resolution.
2. **IDA semantic audit** establishes field meaning and callable ABI from accessors, mutators, constructors, producers/consumers, and call chains.
3. **Real-OS validation** exercises injection, rendering, recovery, service lifecycle, and the affected feature on the exact build.

No layer substitutes for another. Exact symbol uniqueness does not establish semantics, and an IDA result does not prove runtime safety.

Do not infer a Layout from a neighboring member, allocation size, prior build, or marketing version. Do not infer a function ABI from a short name or first same-name match. If IDA is unavailable, use another disassembler and follow the semantic anchors recorded in schema `notes`; unverified guesses must not enter production descriptors.
