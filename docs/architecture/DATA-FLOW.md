# ePhysicalAI-PCB-Hardware-Designs: Data flow

- Status: Proposed
- Last verified against: master at 61efb07
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Data objects and formats

| Object | Format | Producer | Consumer | Cross-repository contract |
| --- | --- | --- | --- | --- |
| Component library, taxonomy, division catalogs | JSON (`tools/catalog/components.json`: 208 components with `manufacturer`, `mpn`, `value`, `footprint`, `description`, `cost`, `source`; `taxonomy.json`; `divisions/*.json` with `slug`, `part`, `revision`, `status`, BOM lines) | Maintainers | `tools/generate_products.py`, `tools/cad_render.py` | None |
| Product inventory | Canonical JSON with `contract_version` `1.0.0`, `discovery_policy` `artifact-union-v1`, `products[]` of `{product_id, path, division, lifecycle}` (`tools/catalog/product_inventory.json`) | `validate_products.py discover --write` | `validate_products.py validate` | None |
| Product files | `product_datasheet.md`, `bom.csv` (`CANONICAL_BOM_COLUMNS` in `tools/validate_products.py`), `simulation/power_budget_sim.py`, `hardware/pcb/<slug>.kicad_pcb`, `<slug>.net`, `placement_report.md`, `stackup.md`, `fabrication_notes.md`, `hardware/cad/<slug>_board_outline.dxf`, `<slug>_enclosure.scad` | Generators, or hand-authored | Validator; readers | None |
| V3 and V4 case manifests | `validation/golden/cases.json`, `validation/corners/cases.json` conforming to `validation-cases.schema.json`; one product has them (`eRobotics_CAD_Design/robot_components/validation/`) | Maintainers; `cad_dataset.py build` for dataset items | `tools/ecad_validation/cases.py` | **EC03** (schema in `schemas/hardware-validation/v1/`) |
| Per-product V0-V4 documents | `products/<division>__<product>/` with `requirements.json`, `product-manifest.json`, `product-contract.json`, `receipt.json`, `evidence-index.json`, `bundle.json`, `evidence/sha256/`, plus `report.md` and `report.html` (`tools/ecad_validation/evidence.py`, `write_bundle`) | `validate_products.py validate` | `verify-bundle`; target consumer ebuild | **EC03** |
| Repository bundle | `bundle.json` indexing every receipt, with `product-inventory.json`, `summary.json`, `summary.md`, `junit.xml`, `evidence-index.json`; requirements are read from `contracts/hardware-validation/v1/policy-requirements.json` and written per product as `requirements.json` | `validate_products.py validate` | `verify-bundle`; CI artifact | **EC03** (`repository-bundle.schema.json`) |
| Dataset item | `dataset-item.json` (keys include `item_id`, `domain`, `domains`, `hash`, `inputs`, `derived`, `versions`, `units`, `coordinate_system`) with `source/` (`provenance.json`), `design/annotations.json`, `requirements/requirements.json`, `derived/engineering_model.json`, domain models (`*.mjcf.xml`, `*.cir`, `*.v`), `validation/` | `cad_dataset.py build` | `cad_dataset.py check`, `validate` | None (schemas in `schemas/cad-dataset/v1/`, `schemas/engineering-model/v1/`) |
| Engineering-model quantity | `{value, unit, status, source, note}` with status `MEASURED`, `SPECIFIED`, `DERIVED`, `SIMULATED`, `ESTIMATED`, `AI_ASSUMPTION`, `UNKNOWN`, `UNSPECIFIED` or `NOT_AVAILABLE` (`tools/ecad_model/quantity.py`) | `tools/ecad_model/builder.py` and domain adapters | Domain adapters, results | None |
| Dataset run output | `receipt.json` (v1 receipt), evidence, `results.json` (one record per requirement and reference, `engineering-model/v1/validation-results.schema.json`), report | `cad_dataset.py validate` | Readers; CI artifact | Receipt uses the **EC03** schema; scope for non-products not stated by EC03 |
| Original board outputs | KiCad project, `erc.json`, `drc.json`, `build-report.json` (`board`, `kicad`, `erc_violations`, `repair_rounds`, `drc`, `drc_errors`, `drc_warnings`, `outputs`), `fab/` (Gerbers, BOM, placement, STEP), optional `metrics.json`, `LICENSE.txt` per board in `boards/eos/` | `tools/eos_boards/build.py`, `metrics.py` | Readers; [boards/eos/README.md](../../boards/eos/README.md) table | None |
| Dev-board records and mirror | `tools/devboard_cad/records/*.json` (336, `board-record.schema.json`), `mirror-manifest.json` (`tool`, `policy`, `entries`, `excluded`), `repo-cad-index.json`; mirrored files and `ATTRIBUTION.md` under `boards/cad/<vendor>/<board>/` | `tools/devboard_cad/` | `mirror.py check`, `validate_records.py`, `query.py` | None |
| eRadar360 scenario and factory-test reports | JSON under `eRadar360_CAD_Design/simulation/ebuild/results/` and `simulation/factory_test/results/` (`device_id`, `serial_number`, `demo_mode`, `overall_pass`, `tests[]` with `measured`, `spec_min`, `spec_max`, `passed`) | `eradar360_ebuild_sim.py`, `eradar360_factory_test.py` | Readers | None; not typed evidence under ADR-208 (see Gaps) |
| HSI and generated bindings | Not produced | n/a | n/a | **EC04** (target) |
| Target capability record | Not produced | n/a | n/a | **EC02** (target) |

## Flow diagram

```mermaid
flowchart LR
  CAT["tools/catalog (components, divisions)"] --> GEN["generate_products.py"]
  CAT --> REN["cad_render.py"]
  GEN --> PF["Product files (datasheet, BOM, power script)"]
  REN --> PCB["Placed-only PCB, power netlist, DXF, SCAD"]
  PF --> DISC["discover: product_inventory.json"]
  PCB --> DISC
  DISC --> RUN["validate: V0-V4 per product"]
  TOOLS["External tools via adapters"] --> RUN
  RUN --> DOCS["Per-product receipt, manifest, contract, evidence index, bundle"]
  DOCS --> RB["Repository bundle, summary, junit.xml"]
  RB --> VB["verify-bundle (recompute digests and verdicts)"]
  RB --> ART["CI artifact ecad-validation-SHA"]
  ART -. "target: pinned bundle (EC03)" .-> GATE["ebuild HardwareGenerationGate"]
  VEND["Vendor CAD sources"] --> REC["devboard_cad records (digests, licences)"]
  REC --> MIR["mirror.py: boards/cad + ATTRIBUTION.md"]
  DSI["datasets/cad item sources"] --> EM["engineering model (status per value)"]
  EM --> DRUN["cad_dataset.py validate"]
  DRUN --> DART["CI artifacts digital, electrical, cad dataset"]
```

## Flow-matrix participation

The baseline [flow matrix](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/baseline/flow-matrix.csv) lists runtime and release flows between zones Z0 to Z6. This repository's code runs only in Z5 (engineering and CI); its board designs determine Z0 hardware on devices built from them. Rows it takes part in:

| Flow | Source to destination | Required authority or constraint (as printed) | Negative acceptance (as printed) | Role here | Mechanism today |
| --- | --- | --- | --- | --- | --- |
| flow F24 | Z5 CI to Z5 independent signer (candidate/evidence) | source digest, tests, role separation | unapproved candidate rejected; no key export | Produces candidate evidence | V0-V4 bundles bound to the source commit and input digests (`tools/ecad_validation/evidence.py`); uploaded as Actions artifacts. No reviewed release intake and no signer receive them |
| flow F27 | Z4 factory role to Z1 enrolment (controlled fixture) | device identity, approved lifecycle state, audit | duplicate/unauthorized enrollment | Supplies the controlled fixture definition (ADR-206 decision 1, stage 8) | None; no fixture specification in the tree (EI10) |
| flow F03 | Z0 protection to Z0 output stage (independent hardware path as required) | function-specific protection and override | common-cause and stop/fallback test | Board designs carry the independent path where a product requires one | None recorded; no protection or common-cause analysis in any board design (register HW22, V1021) |
| flow F31 (forbidden) | Z5 coding agent or CI identity to Z5 production signing key | DENY | attempt self-sign/self-approve rejected | Must deny | No signing key or signing step exists in the repository; see [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md#forbidden-flows-to-deny) |

flow F25 (signer to Z6 artifact service) and flow F19 to flow F21 (artifact, install and result paths) are not applicable: this repository publishes no device artifact. The remaining runtime flows (flow F01, F02, F04 to F18, F22, F23, F26) and the forbidden runtime flows flow F28 to flow F30 and flow F32 to flow F34 involve no code in this repository.

## Persistence

- **Committed tree**: catalog, generated product files, inventory, dataset items and their derived files, original board outputs, dev-board records and mirrored CAD, and the eRadar360 report JSON files. `.gitattributes` assigns CAD file types to Git LFS; issue [#142](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/142) reports that `master` stores their contents directly, so a fresh checkout shows modified files. This worktree showed 14 modified CAD and image files immediately after checkout (`git status --short`).
- **CI artifacts**: `.github/workflows/ci.yml` uploads `ecad-validation-<sha>`, `digital-dataset-<sha>`, `electrical-dataset-<sha>` and `cad-dataset-<sha>` with `actions/upload-artifact@v4` and no `retention-days` setting; `.github/workflows/devboard-cad.yml` uploads a drift report. No other evidence store exists.
- **Local caches**: `tools/devboard_cad/verify.py` keeps a fetch cache (`default_cache_dir`); the board builder writes router logs to `.build/` ([tools/eos_boards/README.md](../../tools/eos_boards/README.md)). Neither is committed.
- **No database or service state.** All tools read and write files.

## Provenance and evidence records produced

Against ADR-205 (evidence production needs no authorization; consumers recompute eligibility) and ADR-208 (typed evidence per target, operation and artifact), the producer records today:

- Source revision per receipt: `repository`, `commit`, `dirty` and `input_sha256` (`schemas/hardware-validation/v1/common.schema.json`, `sourceRevision`; `ProductRunResult.to_receipt` in `tools/ecad_validation/models.py`). The commit and `dirty` flag come from `git rev-parse HEAD` and `git status --porcelain` (`tools/ecad_validation/engine.py`, `repository_state`); a non-40-character commit ID aborts the run.
- SHA-256, size, media type and provenance for every input and evidence artifact, and canonical JSON serialization for hashed documents (contract document, "Evidence and reproducibility"; `tools/ecad_validation/hashing.py`).
- Tool name, exact version, argument vector and settings for every invoked tool (contract document; adapters in `tools/ecad_validation/adapters/`).
- Exactly one result for each of V0 to V4 per receipt, `execution_complete`, `eligible_for_ebuild` and `overall_verdict` (`schemas/hardware-validation/v1/validation-receipt.schema.json`).
- Repository-level `all_products_executed` and `inventory_sha256` (`schemas/hardware-validation/v1/repository-bundle.schema.json`).
- Dataset items: a source provenance record with licence and origin that `build` requires (`source/provenance.json`; decision of 2026-09-25 in [MEMORY.md](../../MEMORY.md)), a hash of every file (`dataset-item.json`), the run environment and pinned-dependency digest (`tools/ecad_model/results.py`, `run_environment`), and per-value status and source (`tools/ecad_model/quantity.py`). An illustrative limit that is met is recorded `WARNING`, never `PASS`, so a dataset receipt with invented limits cannot read as eligible (decision of 2026-09-25).
- Dev-board CAD: per-file digests or git blob IDs and licence evidence (`tools/devboard_cad/mirror.py` docstring).

Not produced: a receipt for the original boards in the v1 contract shape (their checks are recorded in `build-report.json`), rights or generation-scope labels, and any signature.

## Current state

- EC03 documents and bundles are produced and re-verified locally and in CI (`ci.yml` job `validation-evidence`, steps "Execute every inventoried product" and "Independently verify emitted bundle").
- The repository-bundle schema carries `all_products_executed`, which the contract document says is coverage, not execution completeness or eligibility.
- The contract document defines `eligible_for_ebuild` as "every required gate passed" and keeps it separate from `execution_complete` ([docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md#validation-model)).
- In the `ecad-validation` artifact of `ci.yml` run 49240274014 (commit 61efb07, downloaded with `gh run download` on 2026-12-15), all 125 receipts record `dirty: true`, `eligible_products` is empty, verdict counts are 102 `BLOCKED` and 23 `FAIL`, and 124 receipts have `execution_complete: false`. A dirty tree makes the V0 check `v0.pinned-clean-source` `BLOCKED` (`tools/ecad_validation/engine.py`). This is an observation of a CI artifact, not a repository path; the counts were re-checked against the same artifact on 2026-12-16 (`summary.json` and the 125 per-product `receipt.json` files).
- The flow-matrix rows above have no mechanism here beyond the evidence side of flow F24.

## Target state (v10.2.1)

- The EC03 bundle that ebuild pins binds canonical repository identity, full commit, contract version, schema-set and receipt-schema digests, product bundle and receipt digests, product ID and scope (ADR-205 decision 3, EC03).
- The producer's `eligible_for_ebuild` accounts for `execution_complete`; ebuild still recomputes eligibility from pinned bytes (ADR-205 decision 4, EI03).
- Rights and product-scope labels travel with each design and its bundle (EI03, EB:B02b).
- Four stores kept apart: untrusted preview, validation-owned inputs and outputs, protected generation staging, production artifact store (architecture.md §4.1, EI07).
- A named evidence store with retention and owner (EI18, EC06).
- Any change of PCB, model, requirement or engine invalidates affected receipts; a receipt is never reused for another product (architecture.md §4.1 "Binding").
- HSI artifacts for boards (EC04), capability records (EC02) and a board ID per board (EI34).
- Fixture definitions for flow F27 under the separated factory authority (EI10).
- Evidence handed to the release lane under flow F24: reviewed intake, role separation, no key export (end-to-end flow stage 7).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| Producer `eligible_for_ebuild` is defined independently of `execution_complete`; EC03 and ADR-205 require it to account for execution completeness | [docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md#validation-model) | EI03 ([#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150)) |
| No rights or generation-scope field in the v1 hardware-validation schemas or product files | `schemas/hardware-validation/v1/` (no rights field; `validation_scope` covers V0-V4 scope only) | EI03 ([#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150)); EB:B02b ([ebuild#557](https://github.com/embeddedos-org/ebuild/issues/557)) |
| Validation evidence persists only as Actions artifacts with default retention; no named evidence store | `.github/workflows/ci.yml` upload steps | EI18 ([.github#58](https://github.com/embeddedos-org/.github/issues/58)) |
| Fresh checkouts show modified LFS-attributed files, so every CI receipt records `dirty: true` and V0 `v0.pinned-clean-source` is `BLOCKED` for every product; no product can reach a gate-mode PASS in CI until this is fixed | `.gitattributes`; `tools/ecad_validation/engine.py`; CI run 49240274014 artifact | [#142](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/142); EI03 |
| No separate preview, validation, staging and production stores; `validate` writes to any `--output` directory | `tools/ecad_validation/cli.py` (`--output`) | EI07 ([EoStudio#149](https://github.com/embeddedos-org/EoStudio/issues/149)) |
| Original boards have build reports but no V0-V4 receipt | `boards/eos/*/build-report.json`; inventory scans only `e*_CAD_Design/` and `future_designs/` ([datasets/cad/README.md](../../datasets/cad/README.md)) | [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) |
| Dataset items write v1 receipts (with an `eligible_for_ebuild` field) for things that are not products; EC03 and the end-to-end flow do not state whether non-product receipts are in scope for the gate, and the repository's only guard is a recording rule (illustrative limits become `WARNING`) | `tools/ecad_model/dataset.py` (`validate`); [MEMORY.md](../../MEMORY.md) decision of 2026-09-25; contract index EC03 row | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) |
| No fixture definition for flow F27 and no protection-path record for flow F03 | Flow-matrix participation table above | EI10 ([eSec#22](https://github.com/embeddedos-org/eSec/issues/22)) for flow F27; flow F03 is part of the register-allocation gap in the [README](README.md#gaps) (tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154)) |
| The eRadar360 factory-test script writes simulated measurements with `overall_pass` with and without `--demo` (the `demo` flag is never read by the checks), and two of the three committed reports carry `overall_pass: true`; this is not typed evidence under ADR-208 (a simulated run must report as not run for hardware) | `eRadar360_CAD_Design/simulation/factory_test/eradar360_factory_test.py`; `eRadar360_CAD_Design/simulation/factory_test/results/` | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) (EI28 lists no task for this repository) |
