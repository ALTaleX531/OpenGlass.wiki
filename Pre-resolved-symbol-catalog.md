# Pre-resolved symbol catalog

OpenGlass first looks up private DWM symbols in a pre-resolved catalog compiled into each architecture-specific DLL. An exact catalog hit supplies logical-symbol-to-RVA results without loading a Microsoft PDB. Otherwise, OpenGlass loads the paired PDB for `uDWM.dll` or `dwmcore.dll` and matches exact `UNDNAME_COMPLETE` names against the selected projection bindings.

The catalog does not define projection semantics, extend compatibility ranges, replace Layout metadata, or prove that a Windows build is supported. `OpenGlass/ProjectionSchemas/legacy/` and `OpenGlass/ProjectionSchemas/milcomp/` remain the only editable projection inventories.

The catalog stores RVAs, not complete Microsoft PDBs. A record is selected by exact identity, never by a marketing name or a nearby servicing revision, and both modules must still validate before either publishes an address.

## Sources of truth

Three kinds of data play separate roles:

1. **Projection schemas** declare logical Symbols, complete PDB names, typed ABIs, requirements, binding intervals, fallbacks, and Layout cases. They remain human-reviewed source metadata.
2. **Resolution audit reports** establish the exact PE/PDB pair and the complete-name-to-RVA result produced by the selected DbgHelp implementation.
3. **Catalog records** are normalized, derived caches imported from production-candidate resolution reports and validated against the current projection schema.

A catalog record becomes invalid when the active resolution contract changes. That contract covers the stable ID, kind, type, usage, requirement, configuration condition, selected binding interval, ABI compatibility declaration, and the complete names in the binding. Notes and inactive future bindings do not invalidate an older exact record.

Generated C++ is emitted only below `$(IntDir)\Generated\Projection`; it is never copied into the source tree or edited by hand.

## Exact module identity

A runtime catalog hit requires every one of the following to match the loaded module:

- OpenGlass architecture (`legacy` or `milcomp`);
- module (`uDWM.dll` or `dwmcore.dll`);
- PE machine;
- PE `TimeDateStamp`;
- PE `SizeOfImage`;
- RSDS PDB basename;
- CodeView GUID;
- PDB age.

The record's build and revision must also equal the module version passed to `ModuleRegistry::Freeze`, which selects the binding and Layout intervals. Version alone is not sufficient identity. The PE and PDB SHA-256 values are kept as provenance; runtime lookup does not hash the entire system image.

The CodeView readers for loaded modules and on-disk files share one checked implementation, which validates PE headers, data-directory bounds, RSDS record bounds, filename termination, and conflicting CodeView records.

## Resolution lifecycle

Catalog lookup happens only after both projection registries have frozen their current module versions successfully.

For each module:

1. Read the loaded PE identity and look for an exact built-in record.
2. Check the record's version, table bounds, and RVA section classes.
3. Collect `module base + RVA` candidates by generated Symbol position and validate the Required Symbols.
4. If no record matches, try the local PDB cache, then the Microsoft Symbol Server.
5. If an exact record is invalid or incomplete, clear its candidates, report the rejection, and take the same PDB fallback.

After both modules have collected candidates, OpenGlass keeps the existing transaction:

```text
uDWM Reset/Collect/Validate ─┐
                             ├─ CommitModules ─ publish both modules
DwmCore Reset/Collect/Validate ┘
```

Neither catalog collection nor PDB collection writes `m_resolved` or the projected binding storage; `CommitModules` remains the only publication boundary.

## Catalog record rules

Each source record lists every active Required Symbol, plus every active Optional Symbol that resolved uniquely for its version and configuration.

- An active Required Symbol must resolve uniquely and have exactly one stored name/RVA entry.
- An active Optional Symbol with a unique result has one stored entry.
- A missing or ambiguous Optional Symbol is omitted and uses its existing typed runtime fallback.
- Inactive Symbols are omitted.
- Stable IDs are stored in source records, and build generation maps them to the current generated Symbol positions.
- Duplicate IDs, zero or out-of-image stored RVAs, mismatched names, and an omitted active Required Symbol are errors.
- Code targets must resolve into an executable PE section, and data targets must resolve inside the image.

Generated runtime records use a dense `UINT32` RVA array with one position per module Symbol. A zero marks an inactive or unresolved Symbol; runtime validation rejects a zero when the Symbol is active and Required.

Build generation validates the complete source record. At runtime, identity, version, array length and bounds, nonzero RVA section classes, and Required coverage are all checked before a collection is reported as successful, and any rejection clears all candidates.

## Failure semantics

A catalog lookup has three distinct outcomes:

- `NotFound`: no exact identity record; use the PDB path without warning.
- `Collected`: the complete record was accepted and candidates were collected.
- `Rejected`: an exact record existed but failed validation; clear all partial candidates, record a diagnostic, and use the PDB path.

A rejection before hook preparation is not a DWM FailFast condition. If every fallback also fails, OpenGlass stays inert before any hooks are installed and uses the existing retry/cancel reporting path.

A catalog hit for only one module never allows partial readiness: if the other module cannot validate, `CommitModules` publishes neither.

## Catalog production

`OpenGlass/SymbolCatalogs/inventory/udwm.json` and `dwmcore.json` freeze the exact x64 Winbindex candidates for the build families assigned to each architecture. Refresh the inventory separately from evidence collection, so that changing network data cannot alter the target corpus during a collection run:

```powershell
python Scripts/maintain_symbol_catalog.py inventory . --output-root OpenGlass/SymbolCatalogs/inventory
python Scripts/maintain_symbol_catalog.py collect . --cache PATH_TO_CACHE --dbghelp "C:\Program Files (x86)\Windows Kits\10\Debuggers\x64\dbghelp.dll" --missing-output missing-images.json
python Scripts/maintain_symbol_catalog.py verify .
python Scripts/maintain_symbol_catalog.py verify . --cache PATH_TO_CACHE --dbghelp "C:\Program Files (x86)\Windows Kits\10\Debuggers\x64\dbghelp.dll"
```

`collect` requires an explicit Windows Debugging Tools DbgHelp and keeps one resolver version and SHA-256 per architecture catalog. To change that identity, pass `--replace-resolver`, which clears the affected architecture's shards so they can be recollected in full.

The collector downloads each frozen PE through its Microsoft symbol-server image key and rejects any returned file whose SHA-256 differs from the inventory. Such timestamp/`SizeOfImage` key collisions are committed in `inventory/symbol-server-collisions.json`. For the PDB, it tries the GUID/age-keyed `.pdb` object and then the compressed `.pd_` form, accepting either only after CodeView identity validation. Cases where the paired PDB is deterministically unavailable, or where Symbol/RVA validation rejects the image, are committed in `inventory/catalog-exclusions.json`. Full details of transient failures go to `--missing-output`, and failed candidates are never added to runtime shards.

Static `verify` ties both classification reports to the frozen inventory and requires every candidate to appear exactly once in the runtime catalog, the collision report, or the exclusion report. With `--cache` and `--dbghelp`, it also replays every committed catalog record from the expected cache layout and requires the normalized evidence to match byte for byte.

Each architecture's `index.json` lists every module/build shard and its DbgHelp identity. Shards contain the complete matched names, RVAs, PE/PDB identities, and the active resolution contract for each image, while the schema supplies each Symbol's address class. Records stay independent even when their RVA maps match: neither source nor generated records use cross-revision references or delta encoding.

Collection accepts only paired PE/PDB production candidates for which the requested and image versions agree, every active Required Symbol resolves uniquely, and each stored RVA has the expected PE section class. Optional Symbols are stored only when they resolve uniquely; missing or ambiguous ones are omitted and use their typed runtime fallback. Output strips machine-local paths, is sorted deterministically, is written atomically, and leaves unchanged timestamps alone.

Commit the frozen inventory, the classification reports, both architecture indexes, and every listed shard. Never commit caches, `--missing-output` reports, downloaded PE/PDB files, or generated C++.

## Updates

The catalog ships inside each architecture-specific OpenGlass DLL, including ordinary local Release builds. There is no separate download and no writable runtime database: new records arrive with an updated DLL, and unknown identities use the PDB path. Adding an image to the catalog does not widen a projection interval or establish runtime support.

## Verification

Permanent coverage must include:

- exact identity hit and one-bit GUID mismatch;
- same file version with a different PE/PDB identity;
- architecture and module isolation;
- missing Required and missing Optional Symbols;
- duplicate source IDs and malformed runtime array lengths or bounds;
- missing Required RVAs, overflowing or out-of-image RVAs, and wrong-section targets;
- all-or-nothing collection when a late entry is invalid;
- catalog rejection followed by PDB fallback;
- one module resolved while the other fails validation;
- deterministic import and code generation;
- stale resolution-contract rejection;
- both Legacy and MILComp Release builds.

Static validation does not replace real-OS validation of the injection and rendering path. Never install the service or inject into DWM just to validate catalog generation or unit-level runtime behavior.
