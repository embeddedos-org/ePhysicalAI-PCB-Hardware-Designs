# ePhysicalAI-PCB-Hardware-Designs: Component design

- Status: Proposed
- Last verified against: master at 61efb07
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Component table

Owner: every path has the same default owners through the `*` rule in [CODEOWNERS](../../CODEOWNERS); no per-component owner or backup is named (open decision OD-7). The "Owner" column therefore reads "CODEOWNERS default" throughout. The "Section" column links to the subsystem subsection below; the subsystem coverage table in the [README](README.md#subsystem-coverage) lists the same rows with their status.

| Component | Path | Responsibility | Owner | Section |
| --- | --- | --- | --- | --- |
| Product catalog | `tools/catalog/` (`components.json`, `taxonomy.json`, `divisions/`, `product_inventory.json`) | Component facts defined once; division catalogs for six divisions; the committed product execution set (125 entries) | CODEOWNERS default | [S1](#s1-product-catalog) |
| Product generator | `tools/generate_products.py` | Renders datasheets, costed BOMs and power-budget scripts from the catalog; `--check` detects drift | CODEOWNERS default | [S2](#s2-product-generator) |
| CAD renderer | `tools/cad_render.py`, `tools/cad_geometry.py` | Writes a placed-only `.kicad_pcb`, a power-net `.net`, `placement_report.md`, `stackup.md`, `fabrication_notes.md`, a DXF outline and an OpenSCAD enclosure per catalog product | CODEOWNERS default | [S3](#s3-cad-renderer) |
| Structural validator | `tools/validate_products.py` (legacy `main`), `tools/product_baseline.json` | Checks product directory shape, BOM schema and arithmetic, datasheet sections and simulation syntax; baselined findings reported as `KNOWN` | CODEOWNERS default | [S4](#s4-legacy-structural-validator) |
| V0-V4 contract producer | `tools/ecad_validation/` (`cli.py`, `discovery.py`, `engine.py`, `cases.py`, `contract.py`, `evidence.py`, `hashing.py`, `models.py`, `policy.py`, `reports.py`) | Discovers the inventory, runs V0-V4 per product, writes hash-bound receipts, manifests, evidence indexes and bundles, and re-verifies a bundle | CODEOWNERS default | [S5](#s5-v0-v4-contract-producer) |
| Tool adapters | `tools/ecad_validation/adapters/` (`kicad.py`, `ngspice.py`, `hdl.py`, `mujoco.py`, `python_control.py`, `process.py`, `capabilities.py`, `base.py`) | Run external tools in a workspace with a timeout and map their outcome to an execution status | CODEOWNERS default | [S6](#s6-tool-adapters) |
| Hardware validation contract v1 | [docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md), `schemas/hardware-validation/v1/`, `contracts/hardware-validation/v1/policy-requirements.json` | V0-V4 semantics, verdicts, aggregation, canonical JSON and hashing rules; the EC03 artifact | CODEOWNERS default | [S7](#s7-hardware-validation-contract-v1-and-schemas) |
| Engineering model and dataset pipeline | `tools/ecad_model/`, `tools/cad_dataset.py`, `schemas/engineering-model/v1/`, `schemas/cad-dataset/v1/` | Builds an engineering model in which every value states its source and status, then runs V0-V4 per dataset item with the domain's simulator | CODEOWNERS default | [S8](#s8-engineering-model-and-dataset-pipeline) |
| CAD dataset items | `datasets/cad/` | Three reference items (mechanical, electrical, digital) with sources, derived files and requirements | CODEOWNERS default | [S9](#s9-cad-dataset-items) |
| EoS boards builder | `tools/eos_boards/` | Turns a Python board design file into a KiCad schematic and board, routes it with Freerouting, runs ERC, DRC and parity, exports fabrication files | CODEOWNERS default | [S10](#s10-eos-boards-builder) |
| EoS original boards | `boards/eos/` | 21 built boards: KiCad project, `erc.json`, `drc.json`, `build-report.json`, `fab/` outputs, README with build results | CODEOWNERS default | [S11](#s11-eos-original-boards) |
| Dev-board CAD database tooling | `tools/devboard_cad/`, `schemas/devboard-cad/v1/` | Evidence-backed records of published vendor CAD (336 records); verification, licence reading, mirroring | CODEOWNERS default | [S12](#s12-dev-board-cad-database-tooling) |
| Mirrored vendor CAD and boards catalog | `boards/cad/`, [boards/README.md](../../boards/README.md) | 254 mirrored vendor boards with `ATTRIBUTION.md`; the boards catalog page | CODEOWNERS default | [S13](#s13-mirrored-vendor-cad-and-boards-catalog) |
| Catalog-generated domain trees | Six `e*_CAD_Design/` divisions listed in `tools/catalog/divisions/` | Generated product files per catalog product, plus hand-authored products the catalog leaves as written | CODEOWNERS default | [S14](#s14-catalog-generated-domain-trees) |
| Hand-authored domain trees | The other twelve `e*_CAD_Design/` divisions | Per-product datasheet, BOM, power script and hand-made CAD; design notes | CODEOWNERS default | [S15](#s15-hand-authored-domain-trees) |
| eRadar360 application and simulation code | `eRadar360_CAD_Design/mobile/`, `firmware/`, `tests/`, `simulation/` | Flutter and React Native app sources, a TypeScript location service, scenario and factory-test scripts with committed results | CODEOWNERS default | [S16](#s16-eradar360-application-and-simulation-code) |
| Domain simulation scripts | `e*_CAD_Design/**/simulation/*.py`, `e*_CAD_Design/ebuild_simulation/` | Per-product power and signal scripts; per-division simulation READMEs; `eos_stack_sim.py` | CODEOWNERS default | [S17](#s17-domain-simulation-scripts) |
| Future concepts | `future_designs/` | Ten concept products (lifecycle `future_concept`) | CODEOWNERS default | [S18](#s18-future-concepts) |
| Verilog modules | `rtl/` (`uart_tx.v`, `uart_rx.v`, `spi_master.v`) | Small HDL modules; `uart_tx.v` and `uart_rx.v` are reused by `datasets/cad/uart_loopback_001` | CODEOWNERS default | [S19](#s19-verilog-modules) |
| Silicon records | `parts/silicon/` | Sourced records for three tracked silicon parts | CODEOWNERS default | [S20](#s20-silicon-records) |
| Test suite | `tests/`, `run_all_tests.py`, `conftest.py`, `tests/mutation/run_mutations.py` | pytest suite run by CI; mutation suite run by hand | CODEOWNERS default | [S21](#s21-test-suite) |
| Contract, domain and plan documents | `docs/*.md`, `docs/design/`, [ECAD_MULTI_DOMAIN_DATASET_PLAN.md](../../ECAD_MULTI_DOMAIN_DATASET_PLAN.md) | Versioned contracts, domain specifications and pre-code design records | CODEOWNERS default | [S22](#s22-contract-domain-and-plan-documents) |
| Publication | `docs/book/`, `docs/site/`, `docs/wiki/`, `docs/videos/`, `docs/screenshots/`, `promo/`, `docs/manifest.json` | Book, project page, wiki pages, promotional video sources | CODEOWNERS default | [S23](#s23-publication) |
| CI workflows | `.github/workflows/`, `.github/dependabot.yml` | Ten workflow files; Dependabot for Actions | CODEOWNERS default | [S24](#s24-ci-workflows) |
| Agent scaffold documents | `.ai/`, [AGENTS.md](../../AGENTS.md), [CLAUDE.md](../../CLAUDE.md), `ORCHESTRATION.md`, `MODES.md`, `HANDOFF.md`, `TASKS.md`, `VERIFY.md`, `QUALITY.md`, `TESTING.md`, `MEMORY.md`, `llms.txt`, `llms-full.txt` | Role prompts, work ledger, verification states and the decision log for contributors and agents | CODEOWNERS default | [S25](#s25-agent-scaffold-documents) |
| Governance documents | [README.md](../../README.md), [SECURITY.md](../../SECURITY.md), [SECURITY-STANDARDS.md](../../SECURITY-STANDARDS.md), [CONTRIBUTING.md](../../CONTRIBUTING.md), [CODEOWNERS](../../CODEOWNERS), [LICENSE](../../LICENSE), [CITATION.cff](../../CITATION.cff), [CHANGELOG.md](../../CHANGELOG.md), `codecov.yml` | Repository status, policies, licence and metadata | CODEOWNERS default | [S26](#s26-governance-documents) |

## Public interfaces

| Interface | Form | Defined in |
| --- | --- | --- |
| `validate_products.py discover \| capabilities \| validate \| verify-bundle` | CLI subcommands, dispatched to `ecad_validation.cli` | `tools/validate_products.py` (`__main__` block), `tools/ecad_validation/cli.py` (`build_parser`) |
| `validate_products.py [--run] [--show-known] [division ...]` | Legacy structural CLI | `tools/validate_products.py` |
| `cad_dataset.py build \| check \| validate ITEM [--output DIR]` | CLI over dataset items | `tools/cad_dataset.py`, `tools/ecad_model/cli.py` |
| `generate_products.py [--division D] [--check] [--quiet] [--coverage]` | Generator CLI | `tools/generate_products.py` |
| `eos_boards/build.py BOARD [--out DIR] [--passes N] [--place-only]` | Board builder CLI | `tools/eos_boards/build.py`, [tools/eos_boards/README.md](../../tools/eos_boards/README.md) |
| `eos_boards/metrics.py BOARD_DIR` | Fabrication metrics from built files, no KiCad needed | `tools/eos_boards/metrics.py` |
| `devboard_cad/mirror.py index \| build \| check`, `validate_records.py [--revalidate]`, `verify.py verify`, `query.py list \| with \| full-stack \| commercial-reuse \| mechanical \| open-electrical` | Database and mirror CLIs | `tools/devboard_cad/` |
| Hardware validation v1 documents (product contract, requirements, manifest, validation cases, receipt, evidence index, bundle, repository bundle) | JSON Schema, `$id` under `https://embeddedos.org/schemas/hardware-validation/v1/` | `schemas/hardware-validation/v1/*.schema.json` |
| Engineering model, CAD dataset and dev-board record documents | JSON Schema, `$id` under `https://embeddedos.org/schemas/{engineering-model,cad-dataset,devboard-cad}/v1/` | `schemas/engineering-model/v1/`, `schemas/cad-dataset/v1/`, `schemas/devboard-cad/v1/` |
| Board design file | Python module defining a `Board` (parts, nets, placement, `rails`, `bringup`, `revision`) | `tools/eos_boards/design.py`, `tools/eos_boards/boards/*.py` |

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
  APP["eRadar360 mobile and firmware sources"] -.- TREES
```

The dotted edge marks the eRadar360 application sources, which live inside a domain tree but take part in no tool chain above (no workflow builds or tests them; see [S16](#s16-eradar360-application-and-simulation-code)).

## Subsystem detail

Each subsection gives the path, responsibility, public interface, internal structure, dependencies and existing tests, read from the code at 61efb07.

### S1. Product catalog

- **Path**: `tools/catalog/`.
- **Responsibility**: define each component once and each catalog product once, so that datasheet, BOM, board file and enclosure come from the same entry (decision of 2026-08-08 in [MEMORY.md](../../MEMORY.md)).
- **Public interface**: JSON files. `components.json` holds 208 components keyed by ID, each with `manufacturer`, `mpn`, `value`, `footprint`, `description`, `cost` and `source` (counted with `python3`/`json` on the file). `divisions/<division>.json` holds products with `slug`, `taxonomy`, `title`, `part`, `revision`, `status`, `readme`, `overview` and BOM lines. `taxonomy.json` maps taxonomy names to divisions. `product_inventory.json` has `contract_version` (`1.0.0`), `discovery_policy` (`artifact-union-v1`) and `products[]`.
- **Internal structure**: six division catalogs (`eAerospace_CAD_Design`, `eCybersecurity_CAD_Design`, `eDefense_CAD_Design`, `eEdgeAI_CAD_Design`, `eFrontier_CAD_Design`, `eSmartCity_CAD_Design`); a division file's `_comment` names hand-authored directories it leaves as written (for example `divisions/eSmartCity_CAD_Design.json`).
- **Dependencies**: none at runtime; read by S2, S3 and S4.
- **Tests**: `tests/unit/test_product_data.py`.

### S2. Product generator

- **Path**: `tools/generate_products.py`.
- **Responsibility**: render product directories from the catalog; refuse filler and keep BOM arithmetic right by construction (module docstring).
- **Public interface**: `main(argv)` with `--division`, `--check`, `--quiet`, `--coverage`; functions `load_components`, `render_bom`, `render_datasheet`, `render_power_sim`, `generate_product`, `generate_division_docs`, `update_division_readme`, `load_division_catalogs`, `report_coverage`; error type `CatalogError`.
- **Internal structure**: `generate_product` builds a map from relative path to content (`product_datasheet.md`, `bom.csv`, `simulation/power_budget_sim.py`, and the S3 outputs) and writes each through `write_if_changed`, which in `--check` mode reports instead of writing.
- **Dependencies**: S1, S3; Python standard library only.
- **Tests**: `tests/unit/test_product_data.py`; `tests/unit/test_kicad_no_comment_lines.py` guards the generated KiCad files.

### S3. CAD renderer

- **Path**: `tools/cad_render.py`, `tools/cad_geometry.py`.
- **Responsibility**: emit CAD artefacts from a catalog entry; deterministic identifiers hashed from the slug so `--check` stays meaningful (module docstring, "Determinism").
- **Public interface**: `board_geometry`, `render_kicad_pcb`, `render_netlist`, `render_placement_report`, `render_stackup`, `render_fabrication_notes`, `render_dxf_outline`, `render_enclosure_scad`; error type `CadError`. `cad_geometry.py`: `package_model`, `expand_references`, `expand_display_reference`, `place_components`.
- **Internal structure**: `cad_geometry.py` expands designator ranges (for example `C1-C180`), sizes packages from `EXACT_PACKAGES`, `FAMILY_PITCH` and `GENERIC_PACKAGES` with a 0.25 mm courtyard margin, and places parts; `cad_render.py` writes the files. The `.kicad_pcb` is placed but not routed and carries no pads; the `.net` carries component records and power nets only (module docstring, "What these files are").
- **Dependencies**: S1; consumed by S2.
- **Tests**: `tests/unit/test_product_data.py`, `tests/unit/test_kicad_no_comment_lines.py`; files are parsed by S4 with `kiutils` and `ezdxf`.

### S4. Legacy structural validator

- **Path**: `tools/validate_products.py` (`main`), `tools/product_baseline.json`.
- **Responsibility**: check product shape and data consistency independently of the generator (decision of 2026-08-08 in [MEMORY.md](../../MEMORY.md)).
- **Public interface**: `validate_products.py [--run] [--show-known] [division ...]`; functions `validate_bom`, `validate_datasheet`, `validate_simulation`, `validate_cad`, `validate_product`, `validate_division`, `discover_divisions`, `load_baseline`.
- **Internal structure**: constants `CANONICAL_BOM_COLUMNS`, `REQUIRED_PRODUCT_FILES` (`product_datasheet.md`, `bom.csv`), `REQUIRED_PRODUCT_DIRS` (`hardware/cad`, `hardware/pcb`, `simulation`), `NON_PRODUCT_DIRS` (`docs`, `ebuild_simulation`, `3d_models`, `app_architecture`), line and total cost tolerances (`LINE_TOLERANCE_USD = 0.011`, `TOTAL_TOLERANCE_USD = 0.02`). Simulations run from a temporary copy. The same file's `__main__` block routes the four contract subcommands to S5.
- **Dependencies**: `kiutils`, `ezdxf`, optional OpenSCAD (`tools/requirements.txt`).
- **Tests**: `tests/unit/test_product_data.py`, `tests/unit/test_ci_and_runner.py`.

### S5. V0-V4 contract producer

- **Path**: `tools/ecad_validation/`.
- **Responsibility**: produce EC03 evidence for every inventoried product: exactly one result per gate V0 to V4, bound to the source commit and input digests.
- **Public interface**: CLI in `cli.py` (`build_parser`, `main`, handlers `_cmd_discover`, `_cmd_capabilities`, `_cmd_validate`, `_cmd_verify`); library calls `discover_candidate_products`, `reconcile_inventory`, `validate_repository`, `validate_product`, `write_bundle`, `verify_bundle`; types `ExecutionStatus`, `Verdict`, `GateLevel`, `Domain`, `Layer`, `CheckResult`, `GateResult`, `ProductRunResult`, `RepositoryRunResult` (`models.py`).
- **Internal structure**: `discovery.py` derives stable IDs `<division>:<product>` and `future_designs:<product>`; `engine.py` runs V0 checks (`v0.required-artifacts`, `v0.canonical-bom`, `v0.datasheet-contract`, `v0.pinned-clean-source`, `v0.validation-input-immutability`), V1 (`v1.simulation-execution`), V2 (`v2.cad-invariants`) and calls `cases.execute_cases` for V3 (`validation/golden/cases.json`) and V4 (`validation/corners/cases.json`). Of the 125 inventoried products only `eRobotics_CAD_Design/robot_components` has V3 and V4 case manifests (`git ls-files` for `*/validation/*/cases.json` outside `datasets/`); every other product gets a `BLOCKED` V3 and V4 result. `policy.py` fixes `CONTRACT_VERSION = "1.0.0"`, `REQUIRED_GATES` and `DENYING_VERDICTS`. `models.py` computes `overall_verdict`, `execution_complete` and `eligible_for_ebuild` (overall `PASS`). `hashing.py` provides `canonical_json_bytes`, `sha256_json`, `sha256_file`, `hash_tree`. `reports.py` writes `report.md`, `report.html`, `junit.xml` and `summary.md`.
- **Dependencies**: `jsonschema` (`contract.py`), S6, S7, `git` (provenance).
- **Tests**: `tests/unit/test_validation_contract.py`, `test_validation_cases.py`, `test_validation_schemas.py`, `tests/functional/test_functional_e2e.py`, `tests/simulation/test_emulation_simulation.py`, `tests/performance/test_performance_benchmarks.py`.

```mermaid
flowchart LR
  CLI["cli.py build_parser"] --> DISC["discovery.py reconcile_inventory"]
  CLI --> ENGR["engine.py validate_repository"]
  ENGR --> RS["repository_state: git rev-parse, git status"]
  ENGR --> V0["V0: required artifacts, BOM, datasheet, clean source, immutability"]
  ENGR --> V1["V1: simulation execution"]
  ENGR --> V2["V2: CAD invariants"]
  ENGR --> V34["cases.py: V3 golden, V4 corners"]
  V34 --> ADPS["adapters (S6)"]
  ENGR --> MOD["models.py ProductRunResult"]
  MOD --> EVI["evidence.py write_bundle"]
  EVI --> CON["contract.py validate_document (jsonschema)"]
  EVI --> REP["reports.py"]
  CLI --> VB["evidence.py verify_bundle"]
```

### S6. Tool adapters

- **Path**: `tools/ecad_validation/adapters/`.
- **Responsibility**: run one external tool per check and map its result to an execution status and verdict without ever treating a missing tool as success (`capabilities.py` docstring).
- **Public interface**: abstract `Adapter` with `capability()` and `run(AdapterRequest) -> AdapterResult` (`base.py`); `detect_capabilities()`; concrete `KiCadAdapter`, `NgspiceAdapter`, `HDLAdapter`, `PythonControlAdapter`, `MujocoAdapter`; `run_process(ProcessRequest) -> ProcessResult` and `relative_input_path` (`process.py`).
- **Internal structure**: `process.py` copies declared inputs into a per-run workspace, runs an argument vector with a scrubbed environment, an empty stdin and a timeout, caps captured output (`MAX_CAPTURE_BYTES`, 4 MiB) and collected files (`MAX_COLLECT_BYTES`, 64 MiB). `ngspice.py` runs `ngspice -b <deck>` and reads `.meas` results (deck limit `MAX_DECK_BYTES`, 1 MiB); `hdl.py` runs `iverilog -g2012` then `vvp` in separate workspaces (input limit `MAX_INPUT_BYTES`, 1 MiB; version probe `PROBE_TIMEOUT_S = 30`).
- **Dependencies**: Icarus Verilog, ngspice, KiCad `kicad-cli`, MuJoCo, Python.
- **Tests**: `tests/unit/test_validation_adapters.py`, `test_hdl_adapter.py`, `test_ngspice_adapter.py`, `test_digital_icarus.py`, `test_electrical_spice.py`.

### S7. Hardware validation contract v1 and schemas

- **Path**: [docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md), `schemas/hardware-validation/v1/` (nine schemas), `contracts/hardware-validation/v1/policy-requirements.json`.
- **Responsibility**: the EC03 producer contract: what was checked, against which inputs, by which tools, with what evidence; "a reporting contract, not a claim that a product was fabricated, is safe, is production-ready, or satisfies a regulatory regime" (contract document, introduction).
- **Public interface**: schemas `common`, `product-contract`, `product-manifest`, `requirements`, `validation-cases`, `validation-receipt`, `evidence-index`, `bundle`, `repository-bundle`; the policy catalog `ecad-hardware-validation-policy-v1` with requirements such as `POLICY:V0-SCHEMA` and `POLICY:V1-SANITY`.
- **Internal structure**: each instance sets `contract_version` `1.0.0`; a new field needs a new versioned schema (decision of 2026-09-25 in [MEMORY.md](../../MEMORY.md)).
- **Dependencies**: consumed by S5 and S8; target consumer ebuild `HardwareGenerationGate` (contract index row EC03).
- **Tests**: `tests/unit/test_validation_schemas.py`.

### S8. Engineering model and dataset pipeline

- **Path**: `tools/ecad_model/` (19 files, 9,242 lines counted with `wc -l`), `tools/cad_dataset.py`, `schemas/engineering-model/v1/` (eight schemas), `schemas/cad-dataset/v1/` (three schemas).
- **Responsibility**: turn a dataset item's source artefacts into an engineering model where every value carries a status and source, derive domain models, run the domain simulator and let the V0-V4 contract decide ([docs/cad-dataset-engineering-model-v1.md](../cad-dataset-engineering-model-v1.md)).
- **Public interface**: CLI `build`, `check`, `validate` (`cli.py` `build_parser`); `dataset.build`, `dataset.check`, `dataset.validate`, `dataset.regenerate_results`; `DomainAdapter` protocol (`domains/base.py`) and registry `REGISTRY` with `MechanicalAdapter`, `ElectricalAdapter`, `DigitalAdapter` (`domains/__init__.py`); `CADImporter` and `importer_for` (`importers/`); `build_engineering_model` (`builder.py`); `compile_cases` (`requirements.py`); `build_results` (`results.py`); `build_mjcf` (`mjcf.py`); `parse_netlist`, `read_deck` (`spice.py`); `parse_source`, `elaborate`, `read_harness` (`verilog.py`).
- **Internal structure**: value statuses `MEASURED`, `SPECIFIED`, `DERIVED`, `SIMULATED`, `ESTIMATED`, `AI_ASSUMPTION`, `UNKNOWN`, `UNSPECIFIED`, `NOT_AVAILABLE` (`quantity.py`, `Status`); nine named domains of which three have adapters (`DOMAINS` and `REGISTRY` in `domains/__init__.py`); STEP import through OpenCASCADE in a child process (`importers/step_ocp.py`); strict SPICE and Verilog grammars (`spice.py`, `verilog.py`).
- **Dependencies**: S5 (`cases`, `process`), S7, `cadquery-ocp`, `mujoco`, `numpy` (`tools/requirements-cad.txt`), ngspice, Icarus Verilog.
- **Tests**: `tests/unit/test_cad_dataset.py`, `test_engineering_model.py`, `test_domain_adapter.py`, `test_electrical_domain.py`, `test_digital_domain.py`, `test_spice_netlist.py`, `test_verilog_source.py`, `test_intent_tracking.py`; `tests/mutation/run_mutations.py` (not run by CI).

```mermaid
flowchart LR
  SRC["source/: STEP, SPICE netlist or Verilog"] --> IMP["importers or strict readers (spice.py, verilog.py)"]
  ANN["design/annotations.json"] --> BLDR["builder.py build_engineering_model"]
  IMP --> BLDR
  BLDR --> EM["derived/engineering_model.json (status per value)"]
  REQ["requirements/requirements.json"] --> CMP["requirements.py compile_cases"]
  EM --> DOM["domains: mechanical, electrical, digital"]
  DOM --> DER["derived: MJCF, ngspice deck, harness"]
  CMP --> CASESV["validation/golden and corners cases.json"]
  DER --> RUN["dataset.validate: V0-V4 via ecad_validation"]
  CASESV --> RUN
  RUN --> OUT["receipt.json, evidence, results.json, report"]
```

### S9. CAD dataset items

- **Path**: `datasets/cad/` with `robotic_joint_001`, `servo_supply_001`, `uart_loopback_001` ([datasets/cad/README.md](../../datasets/cad/README.md)).
- **Responsibility**: reference items for the pipeline; "Items are not products", so discovery does not scan them.
- **Public interface**: per item `dataset-item.json`, `source/` (with `provenance.json`), `design/annotations.json`, `requirements/requirements.json`, `derived/`, `validation/golden/cases.json`, `validation/corners/cases.json`.
- **Internal structure**: one primary domain per item (mechanical, electrical, digital); `uart_loopback_001` copies `rtl/uart_tx.v` and `rtl/uart_rx.v` unmodified, bound by hash.
- **Dependencies**: S8; `rtl/`.
- **Tests**: run by the `hdl`, `spice` and `cad-dataset` jobs of `.github/workflows/ci.yml` (`cad_dataset.py check` and `validate`).

### S10. EoS boards builder

- **Path**: `tools/eos_boards/` (`build.py`, `design.py`, `schematic.py`, `pcb_build.py`, `fabrication.py`, `kicad_env.py`, `kicad_lib.py`, `metrics.py`, `sexpr.py`, `boards/`, `symbols/`, `footprints/`, `reference/`).
- **Responsibility**: build an original board end to end from one design file, so that schematic and board cannot disagree ([tools/eos_boards/README.md](../../tools/eos_boards/README.md)).
- **Public interface**: `build.py BOARD [--out DIR] [--passes N] [--place-only]`; `pcb_build.py place|finish` (run under KiCad's Python); `metrics.py`; design-file types `Part`, `Rail`, `BringUp`, `BringUpTest`, `Board` and helpers `bench_pad`, `rail_link` (`design.py`).
- **Internal structure**: steps schematic (ERC must report 0), placement, routing with Freerouting, finish (pours and stitching), DRC with schematic parity and repair rounds, fabrication export, `build-report.json`. `fabrication.py` holds stack-ups sourced from fab impedance tables, fiducial selection and silk fitting; `sexpr.py` reads and writes KiCad S-expressions; `symbols/` holds five generated symbol libraries (`EoS_Connectors`, `EoS_FPGA`, `EoS_MCU`, `EoS_Parts`, `EoS_Sensors`); `footprints/` holds `EoS_Connectors.pretty`, `EoS_Packages.pretty` and `EoS_RPi_Reference.pretty`; `reference/` holds pin and layout data extracted from published reference designs (`extract_cm4.py`, `extract_cm5.py`, `extract_pocketbeagle.py`, `extract_rpi_minimal.py`). A `Board` carries `name`, `revision` (default `A`), `rails`, `bringup`, `temperature_range` and `pin_labels`, which feed the README bring-up data.
- **Dependencies**: KiCad 10, Freerouting 2.4.1, Java 25 or newer (README); not installed in CI.
- **Tests**: `tests/unit/test_eos_boards.py` (2,693 lines); `tests/unit/eos_esd_flow_kicad.py` and `eos_pcb_build_kicad.py` run under KiCad's interpreter when present.

```mermaid
flowchart TB
  DF["boards/NAME.py: Board, Part, Rail, BringUp"] --> SCHW["schematic.py write"]
  SCHW --> ERC{"kicad-cli sch erc: 0 violations?"}
  ERC -- "no" --> STOP["build stops"]
  ERC -- "yes" --> PLACE["pcb_build.py place: outline, rules, planes, fan-out, DSN"]
  PLACE --> ROUTE["Freerouting 2.4.1"]
  ROUTE --> FIN["pcb_build.py finish: pours, stitching"]
  FIN --> DRC{"kicad-cli pcb drc --schematic-parity clean?"}
  DRC -- "no, repair rounds left" --> FIN
  DRC -- "yes" --> FAB["fabrication export: Gerbers, BOM, placement, STEP"]
  FAB --> REPORT["boards/eos/BOARD: build-report.json, README, LICENSE.txt"]
```

### S11. EoS original boards

- **Path**: `boards/eos/` (21 boards; [boards/eos/README.md](../../boards/eos/README.md)).
- **Responsibility**: committed outputs of S10, one directory per board.
- **Public interface**: per board `README.md`, `LICENSE.txt`, `build-report.json` (keys `board`, `kicad`, `erc_violations`, `repair_rounds`, `drc`, `drc_errors`, `drc_warnings`, `outputs`; for example `boards/eos/eos-learn-rp2350/build-report.json` records KiCad `10.0.6`), `erc.json`, `drc.json`, `hardware/` (KiCad project), `fab/` (BOM, placement, STEP, `gerbers/`), `images/`, and for some boards `metrics.json` (for example `boards/eos/eos-epu-up5k/metrics.json`).
- **Internal structure**: `eos-epu-up5k` is an iCE40UP5K board for EPU research (issue #78 closed); the others are MCU and module carrier boards.
- **Dependencies**: S10; all-rights-reserved terms per board.
- **Tests**: `tests/unit/test_eos_boards.py` reads committed outputs. [boards/eos/README.md](../../boards/eos/README.md) states that no original board has been manufactured or bench tested.

### S12. Dev-board CAD database tooling

- **Path**: `tools/devboard_cad/` (`records/` with 336 JSON records, `verify.py`, `mirror.py`, `query.py`, `validate_records.py`, `read_licenses.py`, `discover_github.py`, `harvest_github.py`, `seed_direct.py`, `vendors.json`, `direct_sources.json`, `licence_statements.json`, `licence-notices.json`, `mirror-manifest.json`, `repo-cad-index.json`), `schemas/devboard-cad/v1/board-record.schema.json`.
- **Responsibility**: one record per exact board and revision with tri-state availability per format; mirror only licence-permitted files whose bytes match the verified bytes ([docs/devboard-cad-database.md](../devboard-cad-database.md); `mirror.py` docstring).
- **Public interface**: record fields `board_id`, `manufacturer`, `family`, `board`, `part_number`, `revision`, `mcu_soc`, `hardware_revision`, `fpga`, `cpu_architecture`, `product_status`, `files`, `licenses`, `sources`, `record_status`, `notes`; CLIs listed under [Public interfaces](#public-interfaces); error type `GitHubError` (`harvest_github.py`).
- **Internal structure**: `verify.py` (`Fetcher`, `classify`, `detect_format`, `parse_step_header`, `parse_dxf_geometry`) earns each availability state; `read_licenses.py` reads licence files and statements; `mirror.py` (`select`, `redistributable`, `covered`, `identify`, `unpack`) builds `boards/cad/`.
- **Dependencies**: network access to vendor sources for `verify`, `revalidate`, `harvest`; offline for `validate_records.py` and `mirror.py check`.
- **Tests**: `tests/unit/test_devboard_database.py`, `test_devboard_verify.py`, `test_devboard_mirror.py`; workflow `.github/workflows/devboard-cad.yml`.

```mermaid
flowchart LR
  VEN["vendors.json, direct_sources.json"] --> DISC2["discover_github.py, harvest_github.py, seed_direct.py"]
  DISC2 --> RECS["records/*.json (board-record schema)"]
  RECS --> VERI["verify.py: fetch, content-check, tri-state"]
  VERI --> RECS
  LIC["read_licenses.py, licence_statements.json"] --> RECS
  RECS --> MIRR["mirror.py build: licence first, digest match"]
  MIRR --> MAN["mirror-manifest.json, repo-cad-index.json"]
  MIRR --> BCAD["boards/cad/VENDOR/BOARD + ATTRIBUTION.md"]
  RECS --> Q["query.py"]
  RECS --> VAL2["validate_records.py (offline gate)"]
```

### S13. Mirrored vendor CAD and boards catalog

- **Path**: `boards/cad/` (254 vendor/board directories across nine vendors, 4,276 tracked files, counted with `git ls-files`), [boards/README.md](../../boards/README.md).
- **Responsibility**: redistributable vendor CAD kept with each manufacturer's licence and attribution; the catalog page lists boards with EoS descriptors held in eos.
- **Public interface**: `boards/cad/<vendor>/<board>/ATTRIBUTION.md` and the vendor's files in the vendor's folder layout.
- **Internal structure**: largest vendor sets are sparkfun (2,574 files), beagleboard (641), adafruit (479) and m5stack (353).
- **Dependencies**: S12 (`mirror.py check` in CI). The catalog page names eos `boards/*.yaml` descriptors as "the single source of truth", which is tracked as [#153](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/153).
- **Tests**: `tests/unit/test_devboard_mirror.py`.

### S14. Catalog-generated domain trees

- **Path**: `eAerospace_CAD_Design/`, `eCybersecurity_CAD_Design/`, `eDefense_CAD_Design/`, `eEdgeAI_CAD_Design/`, `eFrontier_CAD_Design/`, `eSmartCity_CAD_Design/`.
- **Responsibility**: hold the generated product files for each catalog product (S2, S3) and the hand-authored products the division catalog leaves as written.
- **Public interface**: per product `product_datasheet.md`, `bom.csv`, `simulation/power_budget_sim.py`, `hardware/pcb/<slug>.kicad_pcb`, `<slug>.net`, `placement_report.md`, `stackup.md`, `fabrication_notes.md`, `hardware/cad/<slug>_board_outline.dxf`, `<slug>_enclosure.scad`; division `README.md`, `docs/`, `ebuild_simulation/README.md`.
- **Internal structure**: 79 of the 125 inventoried products are in these six divisions (19, 17, 15, 13, 8 and 7, counted from `tools/catalog/product_inventory.json`).
- **Dependencies**: S1 to S3; validated by S4 and S5.
- **Tests**: `tests/unit/test_product_data.py` (generator drift); S5 evidence run in CI.

### S15. Hand-authored domain trees

- **Path**: `eConsumer_CAD_Design/`, `eElectronics_CAD_Design/`, `eEnergy_CAD_Design/`, `eHealth365_CAD_Design/`, `eIndustrial_CAD_Design/`, `eMedical_CAD_Design/`, `eMining_CAD_Design/`, `eosHealth_CAD_Design/`, `ePAM_CAD_Design/`, `eRadar360_CAD_Design/`, `eRobotics_CAD_Design/`, `eTransport_CAD_Design/`.
- **Responsibility**: per-product designs written by hand; 36 inventoried products.
- **Public interface**: same file names as S14 where present; several trees add `.kicad_sch` schematics (for example `eHealth365_CAD_Design/smart_ring_pro/ring_schematic.kicad_sch`, `eosHealth_CAD_Design/HEALTH-LAB/hardware/pcb/health-lab.kicad_sch`), design notes (`eHealth365_CAD_Design/docs/`, `ePAM_CAD_Design/power_architecture/`), mobile-app design notes (`eHealth365_CAD_Design/app_architecture/`, `ePAM_CAD_Design/app_architecture/mobile_app.md`) and regulatory checklists (`eRadar360_CAD_Design/regulatory/`).
- **Internal structure**: `eRobotics_CAD_Design/robot_components/validation/` is the only product with `requirements.yaml` and V3 and V4 case manifests.
- **Dependencies**: validated by S4 and S5. The datasheet claims in these trees are subject to EI16 (EPHYS-001).
- **Tests**: S5 evidence run in CI.

### S16. eRadar360 application and simulation code

- **Path**: `eRadar360_CAD_Design/mobile/flutter_app/`, `eRadar360_CAD_Design/mobile/react_native_app/`, `eRadar360_CAD_Design/firmware/gps_integration.ts`, `eRadar360_CAD_Design/tests/*.test.ts`, `eRadar360_CAD_Design/simulation/ebuild/eradar360_ebuild_sim.py`, `eRadar360_CAD_Design/simulation/factory_test/eradar360_factory_test.py`.
- **Responsibility**: companion-app sources for the eRadar360 product (Flutter `lib/main.dart` and feature screens; React Native `App.tsx`, `src/screens/`, `src/services/api.ts`), a location service, a five-scenario simulation and a factory-test script.
- **Public interface**: `pubspec.yaml` (version `1.0.0+1`), `package.json` (`expo ~51.0.0`, `react-native 0.74.0`, scripts `start`, `test`, `lint`, `type-check`); `eradar360_ebuild_sim.py --scenarios all | --scenario NAME`; `eradar360_factory_test.py --demo | --serial PORT --device-id ID` with exit codes 0, 1 and 2 (script docstring).
- **Internal structure**: every factory-test check calls `run_test`, which draws the measurement with `random.gauss` (`random.seed(42)`); the `demo` argument is passed to each check but never read, and the script opens no serial port. Without `--demo` it only checks that the `--serial` path exists, then prints "PRODUCTION (hardware)" and records `demo_mode: false` for the same simulated values. The JSON report carries `demo_mode` and `overall_pass`; three reports are committed under `simulation/factory_test/results/` (all `demo_mode: true`, two with `overall_pass: true`), and three scenario reports under `simulation/ebuild/results/`. The scenario script imports only the standard library; it does not call ebuild.
- **Dependencies**: Flutter SDK, Node.js and Expo for the apps (none installed by any workflow); Python for the scripts. `conftest.py` excludes the factory-test script from pytest collection.
- **Tests**: the `*.test.ts` and `__tests__/` files and `flutter_app/test/` exist; no workflow runs them (no `npm`, `jest` or `flutter` step in `.github/workflows/`). The design places none of this code (see [Gaps](#gaps)).

### S17. Domain simulation scripts

- **Path**: `e*_CAD_Design/**/simulation/*.py` (for example `eosHealth_CAD_Design/HEALTH-RING/simulation/ppg_biosensor_sim.py`, `eosHealth_CAD_Design/HEALTH-LAB/simulation/signal_integrity_sim.py`, `eRobotics_CAD_Design/robot_components/simulation/power_budget_metrics.py`), `e*_CAD_Design/ebuild_simulation/README.md` (15 divisions), `eosHealth_CAD_Design/ebuild_simulation/eos_stack_sim.py`.
- **Responsibility**: per-product power and signal scripts that V1 executes; division READMEs describing planned simulation.
- **Public interface**: each script runs as `python3 <script>`; V1 runs the product's power script from a temporary copy (S4, S5).
- **Internal structure**: generated power scripts carry `BUS_V`, `DCDC_EFFICIENCY` and `BATTERY_MAH` constants (`tools/generate_products.py`, `render_power_sim`); `power_budget_metrics.py` emits the metrics the eRobotics V3 and V4 cases compare. The division READMEs (for example `eAerospace_CAD_Design/ebuild_simulation/README.md`) state that simulation results feed EoSim; no code or workflow in the repository sends results to EoSim.
- **Dependencies**: Python, `numpy` for some scripts.
- **Tests**: executed through V1 in the CI evidence run.

### S18. Future concepts

- **Path**: `future_designs/` (ten products, [future_designs/README.md](../../future_designs/README.md)).
- **Responsibility**: concept products at lifecycle `future_concept` in the inventory; each has `product_datasheet.md` and `business_plan.md`, two have a spec (`eEdu-Kit/eedu-kit-spec.md`, `eFarm/efarm-spec.md`).
- **Public interface**: inventory IDs `future_designs:<name>`.
- **Dependencies**: S5 discovery.
- **Tests**: S5 evidence run.

### S19. Verilog modules

- **Path**: `rtl/uart_tx.v`, `rtl/uart_rx.v`, `rtl/spi_master.v`.
- **Responsibility**: small HDL modules; the UART pair is the source copied into `datasets/cad/uart_loopback_001`.
- **Public interface**: Verilog module ports.
- **Dependencies**: Icarus Verilog through S6 and S8.
- **Tests**: `tests/test_rtl_models.py` tests Python behavioural models, not the HDL; the HDL is simulated through `uart_loopback_001` in the `hdl` CI job.

### S20. Silicon records

- **Path**: `parts/silicon/` (`amd_xqrvc1902.json`, `espressif_esp32_s31.json`, `nordic_nrf54lc10a.json`, [parts/silicon/README.md](../../parts/silicon/README.md)).
- **Responsibility**: sourced facts for tracked silicon; "no procurement implied, no CAD availability claimed" (README).
- **Public interface**: record fields listed in the README (`part_id`, `manufacturer`, `part`, `family`, `category`, `status`, `package`, `key_specs`, `compatibility`, `qualification`, `datasheet`, `sources`, `added`, `notes`).
- **Dependencies**: none; no schema under `schemas/` and no test reads these files (`rg parts/silicon` finds only documentation and one dev-board source list).
- **Tests**: none.

### S21. Test suite

- **Path**: `tests/` (`unit/` 27 files, `functional/`, `simulation/`, `performance/`, `mutation/run_mutations.py`, `test_rtl_models.py`), `run_all_tests.py`, `conftest.py`.
- **Responsibility**: the pytest suite every CI job runs; `run_all_tests.py` runs `python -m pytest tests -v` and returns its status.
- **Internal structure**: simulator-dependent tests skip without the tool unless `ECAD_REQUIRE_HDL_TOOLS`, `ECAD_REQUIRE_SPICE_TOOLS` or `ECAD_REQUIRE_CAD_TOOLS` is set (asserted by `tests/unit/test_ci_and_runner.py`); `tests/mutation/run_mutations.py` applies targeted edits and requires every mutant to be killed, and no workflow runs it.
- **Dependencies**: `pytest` (unpinned, `.github/workflows/ci.yml`).

### S22. Contract, domain and plan documents

- **Path**: [docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md), [docs/cad-dataset-engineering-model-v1.md](../cad-dataset-engineering-model-v1.md), [docs/electrical-domain-v1.md](../electrical-domain-v1.md), [docs/digital-domain-v1.md](../digital-domain-v1.md), [docs/devboard-cad-database.md](../devboard-cad-database.md), [docs/design/electrical-domain-design.md](../design/electrical-domain-design.md), [docs/design/digital-domain-design.md](../design/digital-domain-design.md), [ECAD_MULTI_DOMAIN_DATASET_PLAN.md](../../ECAD_MULTI_DOMAIN_DATASET_PLAN.md).
- **Responsibility**: normative contracts (S7), domain specifications (S8) and pre-code design records. Each is reconciled with this set in the [README](README.md#repository-local-adrs-and-design-documents).
- **Public interface and structure**: Markdown only; the versioned documents carry `-v1` in their names and are cited by the code and schemas they specify; the two `docs/design/` records carry status notes saying they record decisions and do not describe the code.
- **Dependencies**: none; read by contributors and by the schemas and tools in S5, S7, S8 and S12.

### S23. Publication

- **Path**: `docs/book/` (`book.md` and build assets), `docs/site/`, `docs/wiki/` (six pages), `docs/videos/`, `docs/screenshots/`, `promo/` (`promo_scene.py`, `generate_audio.py`), `docs/manifest.json`.
- **Responsibility**: book PDF (`.github/workflows/book-build.yml`), project page (`deploy-pages.yml`), promotional video (`video-build.yml`).
- **Internal structure**: `docs/manifest.json` is an organisation build-chain manifest (`name` "EmbeddedOS Foundation", `version` `1.2.0`, `license` `Apache-2.0`).
- **Dependencies**: pandoc 3.6.1 (`book-build.yml` `PANDOC_VERSION`), manim 0.18.1 (`video-build.yml`).

### S24. CI workflows

- **Path**: `.github/workflows/` (ten files), `.github/dependabot.yml`, `.github/PULL_REQUEST_TEMPLATE.md`. Jobs and commands are in [EXECUTION-FLOW.md](EXECUTION-FLOW.md#build-test-and-release-flow).
- **Responsibility**: run the test suite, the evidence-mode V0-V4 run and the three dataset runs (`ci.yml`), check dev-board records and the mirror (`devboard-cad.yml`), build the book, video and project page, create GitHub releases, and apply repository hygiene (CodeQL on workflow files, Scorecard, linked-issue policy, auto-assign).
- **Public interface**: workflow triggers (push, pull request, `v*` tags, schedules, `workflow_dispatch`) and the uploaded artifacts `ecad-validation-<sha>`, `digital-dataset-<sha>`, `electrical-dataset-<sha>` and `cad-dataset-<sha>`.
- **Internal structure**: three of the ten files (`ci.yml`, `codeql.yml`, `scorecard.yml`) have names on the organisation allowlist; the other seven do not (#146). `ci.yml` has six jobs (`test`, `validation-evidence`, `hdl`, `spice`, `cad-dataset`, `release`).
- **Dependencies**: GitHub-hosted runners; actions referenced by major-version tag (for example `actions/checkout@v4`, `actions/setup-python@v5`, `actions/upload-artifact@v4`, `softprops/action-gh-release@v2`, `ossf/scorecard-action@v2.6.0`) and the organisation `linked-issue-policy.yml` reusable workflow referenced by commit SHA. `.github/dependabot.yml` enables weekly updates for the `github-actions` ecosystem only.
- **Tests**: `tests/unit/test_ci_and_runner.py` asserts properties of `ci.yml` (for example the `ECAD_REQUIRE_*` variables).

### S25. Agent scaffold documents

- **Path**: `.ai/` (ten role files such as `.ai/architect.md`), [AGENTS.md](../../AGENTS.md), [CLAUDE.md](../../CLAUDE.md), [ORCHESTRATION.md](../../ORCHESTRATION.md), [MODES.md](../../MODES.md), [HANDOFF.md](../../HANDOFF.md), [TASKS.md](../../TASKS.md), [VERIFY.md](../../VERIFY.md), [QUALITY.md](../../QUALITY.md), [TESTING.md](../../TESTING.md), [MEMORY.md](../../MEMORY.md), `llms.txt`, `llms-full.txt`.
- **Responsibility**: contributor and agent working rules (the `.ai/` role files carry the header `generated: eos-ai-scaffold`). `VERIFY.md` defines the states `PASS`, `FAIL`, `NOT RUN`, `UNKNOWN`; `MEMORY.md` is the repository's decision log (date, decision, reason, rejected alternative).
- **Public interface and structure**: Markdown and text files read by people and coding agents; `.ai/` holds ten role prompts (`architect`, `backend`, `docs`, `frontend`, `performance`, `planner`, `release`, `reviewer`, `security`, `testing`).
- **Dependencies**: none; no tool or workflow reads them.

### S26. Governance documents

- **Path**: [README.md](../../README.md), [SECURITY.md](../../SECURITY.md), [SECURITY-STANDARDS.md](../../SECURITY-STANDARDS.md), [CONTRIBUTING.md](../../CONTRIBUTING.md), [CODE_OF_CONDUCT.md](../../CODE_OF_CONDUCT.md), [CODEOWNERS](../../CODEOWNERS), [LICENSE](../../LICENSE) (MIT), [CITATION.cff](../../CITATION.cff) (`version: "3.0.0"`, `license: MIT`), [CHANGELOG.md](../../CHANGELOG.md) (latest released section `3.0.1`), `codecov.yml` (project and patch target 100 %), `.coveragerc`.
- **Responsibility**: status, disclosure channel, engineering standard, contribution rules, ownership and licence.
- **Public interface and structure**: Markdown and metadata files; `CODEOWNERS` has a single `*` rule naming four owners; `codecov.yml` and `.coveragerc` configure coverage, which no workflow measures.
- **Dependencies**: none. The licence and version strings here disagree with `docs/manifest.json` and the GitHub releases (see [DEPENDENCY-GRAPH.md](DEPENDENCY-GRAPH.md)).

## Extension points

- **New validation tool adapter**: implement the `Adapter` interface in `tools/ecad_validation/adapters/base.py` and run external processes through `tools/ecad_validation/adapters/process.py`.
- **New engineering domain**: implement the `DomainAdapter` protocol in `tools/ecad_model/domains/base.py` (inputs, `extract()`, `write_models()`, `case_target()`, `reference_value()`, `metrics()`, sanity and invariant checks) and register it in `REGISTRY` (`tools/ecad_model/domains/__init__.py`). Verdicts stay with the shared case engine.
- **New CAD importer**: `CADImporter` in `tools/ecad_model/importers/base.py`, selected by `importer_for`.
- **New product**: add it to a division catalog in `tools/catalog/divisions/`, regenerate, then `validate_products.py discover --write` to update the inventory.
- **New V3 or V4 cases for a product**: add `validation/golden/cases.json` and `validation/corners/cases.json` that conform to `schemas/hardware-validation/v1/validation-cases.schema.json` and cite requirement IDs from `contracts/hardware-validation/v1/policy-requirements.json` (see `eRobotics_CAD_Design/robot_components/validation/`).
- **New original board**: add a design file under `tools/eos_boards/boards/` and build it.
- **New dev-board record**: add a record under `tools/devboard_cad/records/` that conforms to `schemas/devboard-cad/v1/board-record.schema.json`.
- **Known deviations**: `tools/product_baseline.json` attributes historical findings; the contract forbids using a baseline entry to turn a non-pass into `PASS`.

## Current state

- The validator, adapters, contract and schemas exist with tests (for example `tests/unit/test_validation_contract.py`, `tests/unit/test_validation_adapters.py`, `tests/unit/test_validation_schemas.py`).
- Two validation front ends share one entry file: the legacy structural validator and the V0-V4 contract CLI (`tools/validate_products.py`, `__main__` block).
- One of 125 inventoried products declares V3 and V4 cases (`eRobotics_CAD_Design/robot_components/validation/`).
- The engineering-model pipeline validates three domains of nine (`REGISTRY` in `tools/ecad_model/domains/__init__.py`).
- The board builder depends on a local KiCad 10 installation (`tools/eos_boards/kicad_env.py`); its output and check counts are committed per board.
- Board design files carry a revision letter, supply rails and bring-up data (`tools/eos_boards/design.py`), but no machine-readable board ID that eos, EoSim or eBoot descriptors could reference.
- No component produces a hardware/software interface (HSI) artifact or generated bindings: `rg` for HSI finds only notes on the STM32 internal oscillator (also called HSI) in `boards/eos/eos-stm32-64/README.md` and `tools/eos_boards/boards/eos_stm32_64.py`.
- No component produces an EC02 target capability record.
- `rtl/` is described in the repository [README](../../README.md) as "small Verilog modules"; it is not labelled as validation fixtures.
- Application sources (S16) and silicon records (S20) have no test in CI.

## Target state (v10.2.1)

- AutoSchematic (EB:B08): canonical circuit graph and approved component registry, SVG and KiCad candidate, BOM and project datasheet, pin-net parity on re-import, required ERC, re-run in CI with a pinned `kicad-cli`.
- Parametric enclosure (EB:B09): uses actual PCB geometry; STEP, STL and 3MF with mesh, clearance and mounting checks.
- Rights labels per design and generation-scope metadata (EI03), checked by ebuild before protected generation (EB:B02b).
- A hardware-owned validation workspace separate from preview, protected staging and production stores (architecture.md §4.1, EI07); EoStudio drafts enter it (EI25).
- HSI artifacts (EC04): register revision, reset, side effects, privilege, bus, IRQ and DMA, timing, units and errata, consumed by eos and EoSim.
- Target capability records for boards this repository owns (EC02), and board IDs that eos, EoSim and eBoot descriptors carry (ADR-206, EI34).
- RTL limited to validation fixtures (ADR-206); epu owns cores and eFPGA owns the fabric.
- Factory fixture specifications and assembly data for stage 8 (ADR-206 decision 1, EI10); the hardware-engineering reference proposes `manufacturing/{fixture-specs,provisioning-procedures,qualification}` as a target tree.
- efab placement decided (OD-5); whatever the outcome, efab output is advisory and never V0-V4 evidence (ADR-206).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| Generated product PCBs are placed but unrouted, have no pads, and netlists carry power nets only; no canonical circuit graph or AutoSchematic | `tools/cad_render.py` docstring | EB:B08 ([#148](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/148)); EI07 |
| Enclosures are OpenSCAD sources sized from the catalog outline; no STEP, STL or 3MF export from PCB geometry and no mesh or clearance checks | `tools/cad_render.py` (`render_enclosure_scad`) | EB:B09 ([#149](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/149)) |
| No HSI artifact or generated bindings (EC04) | `rg` for HSI; no schema for it under `schemas/` | EI13 ([epu#3](https://github.com/embeddedos-org/epu/issues/3)) |
| No EC02 target capability record for owned boards; `build-report.json` is a build report, not a capability record | `boards/eos/*/build-report.json`; contract index EC02 (draft) | EI02 ([embeddedos-stack#67](https://github.com/embeddedos-org/embeddedos-stack/issues/67)) |
| No board ID in board design files for derived descriptors | `tools/eos_boards/design.py` (`Board` has `name` and `revision` only) | EI34 ([#152](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/152)) |
| `rtl/` not labelled as validation fixtures, as ADR-206 requires; `spi_master.v` is used by no dataset item (`tests/test_rtl_models.py` tests a Python behavioural model of it, not the HDL) | [README](../../README.md) "Other content"; [datasets/cad/README.md](../../datasets/cad/README.md) | EI13 ([epu#3](https://github.com/embeddedos-org/epu/issues/3)), acceptance criterion "Hardware-repository RTL is validation fixtures" |
| efab toolkit placement undecided; this repository is option B | open decision OD-5 | EI01 ([embeddedos-stack#66](https://github.com/embeddedos-org/embeddedos-stack/issues/66)); OD-5 |
| No per-component owner or backup | [CODEOWNERS](../../CODEOWNERS) has one `*` rule | OD-7 |
| Capability register entries owned or co-owned by this repository (HW01, HW03, HW04, HW05, HW07, HW09, HW13, HW16, HW17, HW21, HW22, HW27, HW30, V1007, V1017, V1021, V1022, V1035, C11, K04, register L10 eFactory) are allocated to no backlog item, and most have no component here (no SI/PI/thermal/EMC evidence, no memory-map or flash-media record, no protection or common-cause analysis, no fixture definition) | [README traceability table](README.md#design-flow-traceability); `ecosystem-backlog.yaml` has no reference to these IDs | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) |
| eRadar360 mobile apps and TypeScript service have no home in the organisation design and no CI job | S16 paths; no `npm`, `jest` or `flutter` step in `.github/workflows/` | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) |
| Silicon records have no schema or validator, so hardware identity facts (HW01) are not machine-checked | S20; no schema under `schemas/` for `parts/silicon/` | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) (part of the register-allocation gap above) |
