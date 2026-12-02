# Pre-resolved symbol catalog

Users should normally expect OpenGlass to download matching symbol files (PDBs) during setup or after Windows updates. Because Windows updates often arrive faster than catalog releases, built-in catalogs are only an optimization. An exact catalog match skips PDB loading and downloading for that module. Otherwise, OpenGlass resolves matching PDBs, reuses matching files in the runtime cache, and downloads missing files from Microsoft Symbol Server. Offline systems must cache matching PDBs in advance if the catalog misses.

The catalog includes uDWM.dll and dwmcore.dll 10.0.20348.2582 for Windows Server 2022. Other revisions use matching PDBs when no catalog identity matches. See the [symbol download guidance](Troubleshooting-and-crash-dumps#symbols-do-not-repair-crashes).

As of 2026-12-02, Microsoft Symbol Server returns HTTP 404 for uDWM.dll and dwmcore.dll 10.0.28000.1896 PDBs, with no catalog record for either revision. See [known availability limits](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/SymbolCatalogs/README.md#known-availability-limits) for developer details.

Catalog evidence verifies exact name and RVA resolution only, and does not guarantee private ABI compatibility or runtime operating-system support.

## Runtime identity and publication

Runtime lookup identifies modules using the module name, PDB GUID, and DBI age. Staged addresses are not published immediately. Both modules must pass the shared two-module validation gate, which validates then publishes addresses and slots together. If either module fails validation, startup remains inert without partial hook installation.

<span id="source-and-directory-selection"></span>
<span id="collection-and-replay"></span>
<span id="verification"></span>

For schema specifications, directory organization, and collection/verification commands (`tools.maintain_symbol_catalog`), see the authoritative [SymbolCatalogs README](https://github.com/ALTaleX531/OpenGlass/blob/main/OpenGlass/SymbolCatalogs/README.md). For CPU target selection and platform overrides, see [CPU target selection](https://github.com/ALTaleX531/OpenGlass/blob/main/tools/README.md#cpu-target-selection). For verification guarantees and binary audits, see [validation ownership](https://github.com/ALTaleX531/OpenGlass/blob/main/tools/README.md#validation-ownership).
