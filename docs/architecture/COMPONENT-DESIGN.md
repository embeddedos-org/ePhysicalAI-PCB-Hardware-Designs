# ePhysicalAI-PCB-Hardware-Designs: Component design

- Status: Proposed
- Last verified against: master at 61efb07
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Component table

Owner: every path has the same default owners through the `*` rule in [CODEOWNERS](../../CODEOWNERS); no per-component owner or backup is named (open decision OD-7). The "Owner" column therefore reads "CODEOWNERS default" throughout.

| Component | Path | Responsibility | Owner |
| --- | --- | --- | --- |
| Product catalog | `tools/catalog/` (`components.json`, `taxonomy.json`, `divisions/`, `product_inventory.json`) | Component facts defined once; division catalogs; the committed product execution set (125 entries) | CODEOWNERS default |
| Product generator | `tools/generate_products.py` | Renders datasheets, costed BOMs and power-budget scripts from the catalog; `--check` detects drift | CODEOWNERS default |
| CAD renderer | `tools/cad_render.py`, `tools/cad_geometry.py` | Writes a placed-only `.kicad_pcb`, a power-net `.net`, stackup and fabrication notes, a DXF outline and an OpenSCAD enclosure per product | CODEOWNERS default |
| Structural validator | `tools/validate_products.py` (legacy `main`), `tools/product_baseline.json` | Checks product directory shape, BOM schema and arithmetic, datasheet sections and simulation syntax; baselined findings reported as `KNOWN` | CODEOWNERS default |
| V0-V4 contract producer | `tools/ecad_validation/` (`cli.py`, `discovery.py`, `engine.py`, `cases.py`, `contract.py`, `evidence.py`, `hashing.py`, `models.py`, `policy.py`, `reports.py`) | Discovers the inventory, runs V0-V4 per product, writes hash-bound receipts, manifests, evidence indexes and bundles, and re-verifies a bundle | CODEOWNERS default |
| Tool adapters | `tools/ecad_validation/adapters/` (`kicad.py`, `ngspice.py`, `hdl.py`, `mujoco.py`, `python_control.py`, `process.py`, `capabilities.py`, `base.py`) | Run external tools in a workspace with a timeout and map their outcome to an execution status | CODEOWNERS default |
| Hardware validation contract v1 | [docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md), `schemas/hardware-validation/v1/`, `contracts/hardware-validation/v1/policy-requirements.json` | V0-V4 semantics, verdicts, aggregation, canonical JSON and hashing rules; the EC03 artifact | CODEOWNERS default |
| Engineering model and dataset pipeline | `tools/ecad_model/` (`builder.py`, `dataset.py`, `domains/`, `importers/step_ocp.py`, `spice.py`, `verilog.py`, `mjcf.py`, `quantity.py`, `requirements.py`, `results.py`, `cli.py`), `tools/cad_dataset.py`, `schemas/engineering-model/v1/`, `schemas/cad-dataset/v1/`, `datasets/cad/` | Builds an engineering model in which every value states its source and status, then runs V0-V4 per dataset item with the domain's simulator | CODEOWNERS default |
| EoS boards builder | `tools/eos_boards/` (`build.py`, `design.py`, `schematic.py`, `pcb_build.py`, `fabrication.py`, `kicad_env.py`, `kicad_lib.py`, `metrics.py`, `sexpr.py`, `boards/`, `footprints/`, `symbols/`, `reference/`) | Turns a Python board design file into a KiCad schematic and board, routes it with Freerouting, runs ERC, DRC and parity, exports fabrication files into `boards/eos/<board>/` | CODEOWNERS default |
| Dev-board CAD database and mirror | `tools/devboard_cad/` (`validate_records.py`, `verify.py`, `mirror.py`, `query.py`, `discover_github.py`, `harvest_github.py`, `read_licenses.py`, `seed_direct.py`, `records/`), `schemas/devboard-cad/v1/`, `boards/cad/` | Evidence-backed records of published vendor CAD; mirrors only files whose licence allows redistribution, each with `ATTRIBUTION.md` | CODEOWNERS default |
| Product design trees | `e*_CAD_Design/`, `future_designs/` | Per-product datasheet, BOM, power script and generated or placeholder CAD | CODEOWNERS default |
| Verilog modules | `rtl/` (`uart_tx.v`, `uart_rx.v`, `spi_master.v`) | Small HDL modules; `uart_tx.v` and `uart_rx.v` are reused by `datasets/cad/uart_loopback_001` ([datasets/cad/README.md](../../datasets/cad/README.md)) | CODEOWNERS default |
| Silicon records | `parts/silicon/` | Sourced records for tracked silicon parts ([parts/silicon/README.md](../../parts/silicon/README.md)) | CODEOWNERS default |
| Test suite | `tests/` (`unit/`, `functional/`, `simulation/`, `performance/`, `mutation/run_mutations.py`), `run_all_tests.py`, `conftest.py` | pytest suite run by CI | CODEOWNERS default |
| Documentation and site | `docs/` (`book/`, `site/`, `wiki/`, `design/`, `videos/`), `promo/` | Contract and domain documents, book, project page, promotional video sources | CODEOWNERS default |

## Public interfaces

| Interface | Form | Defined in |
| --- | --- | --- |
| `validate_products.py discover \| capabilities \| validate \| verify-bundle` | CLI subcommands, dispatched to `ecad_validation.cli` | `tools/validate_products.py` (`__main__` block), `tools/ecad_validation/cli.py` |
| `validate_products.py [--run] [--show-known] [division ...]` | Legacy structural CLI | `tools/validate_products.py` |
| `cad_dataset.py build \| check \| validate` | CLI over dataset items | `tools/cad_dataset.py`, `tools/ecad_model/cli.py` |
| `generate_products.py [--division] [--check]` | Generator CLI | `tools/generate_products.py` |
| `eos_boards/build.py <board> [--place-only]` | Board builder CLI | `tools/eos_boards/build.py`, [tools/eos_boards/README.md](../../tools/eos_boards/README.md) |
| `devboard_cad/mirror.py check`, `validate_records.py [--revalidate]` | Database and mirror CLIs | `tools/devboard_cad/` |
| Hardware validation v1 documents (product contract, requirements, manifest, validation cases, receipt, evidence index, bundle, repository bundle) | JSON Schema, `$id` under `https://embeddedos.org/schemas/hardware-validation/v1/` | `schemas/hardware-validation/v1/*.schema.json` |
| Engineering model, CAD dataset and dev-board record documents | JSON Schema | `schemas/engineering-model/v1/`, `schemas/cad-dataset/v1/`, `schemas/devboard-cad/v1/` |

The validator's Python modules are imported by the tests (for example `tests/unit/test_validation_contract.py`); no packaging metadata (`pyproject.toml`, `setup.py`) exists, so there is no installable library interface.

## Component diagram

```mermaid
flowchart TB
  CAT["tools/catalog"] --> GEN["generate_products.py"]
  CAT --> REN["cad_render.py + cad_geometry.py"]
  GEN --> TREES["e*_CAD_Design and future_designs"]
  REN --> TREES
  TREES --> INV["product_inventory.json (discover)"]
  INV --> ENG["ecad_validation engine"]
  TREES --> ENG
  SCH["schemas/hardware-validation/v1"] --> CON["ecad_validation contract.py"]
  ENG --> CASES["cases.py"]
  CASES --> ADP["adapters: kicad, ngspice, hdl, mujoco, python_control"]
  ADP --> PROC["adapters/process.py (workspace, timeout)"]
  ENG --> CON
  CON --> EVI["evidence.py: receipts, indexes, bundles"]
  EVI --> VER["verify-bundle"]
  DS["datasets/cad"] --> MOD["ecad_model (domains, importers)"]
  MOD --> CASES
  RTL["rtl/"] --> DS
  BD["tools/eos_boards/boards (design files)"] --> BLD["eos_boards build.py"]
  BLD --> EOSB["boards/eos (KiCad, Gerbers, build-report.json)"]
  REC["tools/devboard_cad/records"] --> MIR["devboard_cad mirror.py"]
  MIR --> CADM["boards/cad (mirrored vendor CAD)"]
```

## Extension points

- **New validation tool adapter**: implement the `Adapter` interface in `tools/ecad_validation/adapters/base.py` and run external processes through `tools/ecad_validation/adapters/process.py`.
- **New engineering domain**: implement the domain interface described in `tools/ecad_model/domains/base.py` (inputs, `extract()`, `write_models()`, `case_target()`, `reference_value()`, `metrics()`, sanity and invariant checks). Verdicts stay with the shared case engine.
- **New CAD importer**: `tools/ecad_model/importers/base.py`.
- **New product**: add it to a division catalog in `tools/catalog/divisions/`, regenerate, then `validate_products.py discover --write` to update the inventory.
- **New original board**: add a design file under `tools/eos_boards/boards/` and build it.
- **New dev-board record**: add a record under `tools/devboard_cad/records/` that conforms to `schemas/devboard-cad/v1/board-record.schema.json`.
- **Known deviations**: `tools/product_baseline.json` attributes historical findings; the contract forbids using a baseline entry to turn a non-pass into `PASS`.

## Current state

- The validator, adapters, contract and schemas exist with tests (for example `tests/unit/test_validation_contract.py`, `tests/unit/test_validation_adapters.py`, `tests/unit/test_validation_schemas.py`).
- Two validation front ends share one entry file: the legacy structural validator and the V0-V4 contract CLI (`tools/validate_products.py`, `__main__` block).
- The board builder depends on a local KiCad 10 installation (`tools/eos_boards/kicad_env.py`); its output and check counts are committed per board.
- No component produces a hardware/software interface (HSI) artifact or generated bindings: `rg` for HSI returns only an oscillator note in `boards/eos/eos-stm32-64/README.md`.
- No component produces an EC02 target capability record.
- `rtl/` is described in the repository [README](../../README.md) as "small Verilog modules"; it is not labelled as validation fixtures.

## Target state (v10.2.1)

- AutoSchematic (EB:B08): canonical circuit graph and approved component registry, SVG and KiCad candidate, BOM and project datasheet, pin-net parity on re-import, required ERC, re-run in CI with a pinned `kicad-cli`.
- Parametric enclosure (EB:B09): uses actual PCB geometry; STEP, STL and 3MF with mesh, clearance and mounting checks.
- Rights labels per design and generation-scope metadata (EI03), checked by ebuild before protected generation (EB:B02b).
- A hardware-owned validation workspace separate from preview, protected staging and production stores (architecture.md §4.1, EI07); EoStudio drafts enter it (EI25).
- HSI artifacts (EC04): register revision, reset, side effects, privilege, bus, IRQ and DMA, timing, units and errata, consumed by eos and EoSim.
- Target capability records for boards this repository owns (EC02), and board IDs that eos, EoSim and eBoot descriptors carry (ADR-206).
- RTL limited to validation fixtures (ADR-206); epu owns cores and eFPGA owns the fabric.
- efab placement decided (OD-5); whatever the outcome, efab output is advisory and never V0-V4 evidence (ADR-206).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| Generated product PCBs are placed but unrouted, have no pads, and netlists carry power nets only; no canonical circuit graph or AutoSchematic | `tools/cad_render.py` docstring | EB:B08 ([#148](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/148)); EI07 |
| Enclosures are OpenSCAD sources sized from the catalog outline; no STEP, STL or 3MF export from PCB geometry and no mesh or clearance checks | `tools/cad_render.py` (`<slug>_enclosure.scad`) | EB:B09 ([#149](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/149)) |
| No HSI artifact or generated bindings (EC04) | `rg` for HSI; no schema for it under `schemas/` | EI13 ([epu#3](https://github.com/embeddedos-org/epu/issues/3)) |
| No EC02 target capability record for owned boards; `build-report.json` is a build report, not a capability record | `boards/eos/*/build-report.json`; contract index EC02 (draft) | EI02 ([embeddedos-stack#67](https://github.com/embeddedos-org/embeddedos-stack/issues/67)) |
| `rtl/` not labelled as validation fixtures, as ADR-206 requires; `spi_master.v` is used by no dataset item (`tests/test_rtl_models.py` tests a Python behavioural model of it, not the HDL) | [README](../../README.md) "Other content"; [datasets/cad/README.md](../../datasets/cad/README.md) | EI13 ([epu#3](https://github.com/embeddedos-org/epu/issues/3)), acceptance criterion "Hardware-repository RTL is validation fixtures" |
| efab toolkit placement undecided; this repository is option B | open decision OD-5 | EI01 ([embeddedos-stack#66](https://github.com/embeddedos-org/embeddedos-stack/issues/66)); OD-5 |
| No per-component owner or backup | [CODEOWNERS](../../CODEOWNERS) has one `*` rule | OD-7 |
