# ePhysicalAI-PCB-Hardware-Designs: Data flow

- Status: Proposed
- Last verified against: master at 61efb07
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Data objects and formats

| Object | Format | Producer | Consumer | Cross-repository contract |
| --- | --- | --- | --- | --- |
| Component library, taxonomy, division catalogs | JSON (`tools/catalog/components.json`, `taxonomy.json`, `divisions/`) | Maintainers | `tools/generate_products.py`, `tools/cad_render.py` | None |
| Product inventory | Canonical JSON with `contract_version`, `discovery_policy`, `products[]` (`tools/catalog/product_inventory.json`) | `validate_products.py discover --write` | `validate_products.py validate` | None |
| Product files | `product_datasheet.md`, `bom.csv`, `simulation/power_budget_sim.py`, `hardware/pcb/*.kicad_pcb`, `*.net`, `*_board_outline.dxf`, `*_enclosure.scad` | Generators, or hand-authored | Validator; readers | None |
| Per-product V0-V4 documents | `requirements.json`, `product-manifest.json`, `product-contract.json`, `receipt.json`, `evidence-index.json`, `bundle.json`, plus `report.md` and `report.html` (`tools/ecad_validation/evidence.py`) | `validate_products.py validate` | `verify-bundle`; target consumer ebuild | **EC03** (schemas in `schemas/hardware-validation/v1/`) |
| Repository bundle | `bundle.json` indexing every receipt, with `product-inventory.json`, `summary.json`, `summary.md`, `junit.xml`, `evidence-index.json` | `validate_products.py validate` | `verify-bundle`; CI artifact | **EC03** (`repository-bundle.schema.json`) |
| Dataset item | `dataset-item.json` with `source/`, `design/`, `requirements/`, `derived/`, `validation/` (for example `datasets/cad/uart_loopback_001/`) | `cad_dataset.py build` | `cad_dataset.py check`, `validate` | None (schemas in `schemas/cad-dataset/v1/`, `schemas/engineering-model/v1/`) |
| Original board outputs | KiCad project, `erc.json`, `drc.json`, `build-report.json`, `fab/` (Gerbers, BOM, placement, STEP) per board in `boards/eos/` | `tools/eos_boards/build.py` | Readers; [boards/eos/README.md](../../boards/eos/README.md) table | None |
| Dev-board records and mirror | `tools/devboard_cad/records/*.json`, `mirror-manifest.json`, `repo-cad-index.json`; mirrored files and `ATTRIBUTION.md` under `boards/cad/<vendor>/<board>/` | `tools/devboard_cad/` | `mirror.py check`, `validate_records.py`, `query.py` | None (schema `schemas/devboard-cad/v1/board-record.schema.json`) |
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
```

## Persistence

- **Committed tree**: catalog, generated product files, inventory, dataset items and their derived files, original board outputs, dev-board records and mirrored CAD. `.gitattributes` assigns CAD file types to Git LFS; issue [#142](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/142) reports that `master` stores their contents directly, so a fresh checkout shows modified files. This worktree showed 14 modified CAD and image files immediately after checkout (`git status --short`).
- **CI artifacts**: `.github/workflows/ci.yml` uploads `ecad-validation-<sha>`, `digital-dataset-<sha>`, `electrical-dataset-<sha>` and `cad-dataset-<sha>` with `actions/upload-artifact@v4` and no `retention-days` setting; `.github/workflows/devboard-cad.yml` uploads a drift report. No other evidence store exists.
- **No database or service state.** All tools read and write files.

## Provenance and evidence records produced

Against ADR-205 (evidence production needs no authorization; consumers recompute eligibility) and ADR-208 (typed evidence per target, operation and artifact), the producer records today:

- Source revision per receipt: `repository`, `commit`, `dirty` and `input_sha256` (`schemas/hardware-validation/v1/common.schema.json`, `sourceRevision`). The commit and `dirty` flag come from `git rev-parse HEAD` and `git status --porcelain` (`tools/ecad_validation/engine.py`, `repository_state`); a non-40-character commit ID aborts the run.
- SHA-256, size, media type and provenance for every input and evidence artifact, and canonical JSON serialization for hashed documents (contract document, "Evidence and reproducibility"; `tools/ecad_validation/hashing.py`).
- Tool name, exact version, argument vector and settings for every invoked tool (contract document; adapters in `tools/ecad_validation/adapters/`).
- Exactly one result for each of V0 to V4 per receipt, `execution_complete`, `eligible_for_ebuild` and `overall_verdict` (`schemas/hardware-validation/v1/validation-receipt.schema.json`).
- Repository-level `all_products_executed` and `inventory_sha256` (`schemas/hardware-validation/v1/repository-bundle.schema.json`).
- Dev-board CAD: per-file digests or git blob IDs and licence evidence (`tools/devboard_cad/mirror.py` docstring).

Not produced: a receipt for the original boards in the v1 contract shape (their checks are recorded in `build-report.json`), rights or generation-scope labels, and any signature.

## Current state

- EC03 documents and bundles are produced and re-verified locally and in CI (`ci.yml` job `validation-evidence`, steps "Execute every inventoried product" and "Independently verify emitted bundle").
- The repository-bundle schema carries `all_products_executed`, which the contract document says is coverage, not execution completeness or eligibility.
- The contract document defines `eligible_for_ebuild` as "every required gate passed" and keeps it separate from `execution_complete` ([docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md#validation-model)).
- In the `ecad-validation` artifact of `ci.yml` run 49240274014 (commit 61efb07, downloaded with `gh run download` on 2026-12-15), all 125 receipts record `dirty: true`, `eligible_products` is empty, verdict counts are 102 `BLOCKED` and 23 `FAIL`, and 124 receipts have `execution_complete: false`. A dirty tree makes the V0 check `v0.pinned-clean-source` `BLOCKED` (`tools/ecad_validation/engine.py`). This is an observation of a CI artifact, not a repository path.

## Target state (v10.2.1)

- The EC03 bundle that ebuild pins binds canonical repository identity, full commit, contract version, schema-set and receipt-schema digests, product bundle and receipt digests, product ID and scope (ADR-205 decision 3, EC03).
- The producer's `eligible_for_ebuild` accounts for `execution_complete`; ebuild still recomputes eligibility from pinned bytes (ADR-205 decision 4, EI03).
- Rights and product-scope labels travel with each design and its bundle (EI03, EB:B02b).
- Four stores kept apart: untrusted preview, validation-owned inputs and outputs, protected generation staging, production artifact store (architecture.md §4.1, EI07).
- A named evidence store with retention and owner (EI18, EC06).
- Any change of PCB, model, requirement or engine invalidates affected receipts; a receipt is never reused for another product (architecture.md §4.1 "Binding").
- HSI artifacts for boards (EC04) and capability records (EC02).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| Producer `eligible_for_ebuild` is defined independently of `execution_complete`; EC03 and ADR-205 require it to account for execution completeness | [docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md#validation-model) | EI03 ([#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150)) |
| No rights or generation-scope field in the v1 hardware-validation schemas or product files | `schemas/hardware-validation/v1/` (no rights field; `validation_scope` covers V0-V4 scope only) | EI03 ([#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150)); EB:B02b ([ebuild#557](https://github.com/embeddedos-org/ebuild/issues/557)) |
| Validation evidence persists only as Actions artifacts with default retention; no named evidence store | `.github/workflows/ci.yml` upload steps | EI18 ([.github#58](https://github.com/embeddedos-org/.github/issues/58)) |
| Fresh checkouts show modified LFS-attributed files, so every CI receipt records `dirty: true` and V0 `v0.pinned-clean-source` is `BLOCKED` for every product; no product can reach a gate-mode PASS in CI until this is fixed | `.gitattributes`; `tools/ecad_validation/engine.py`; CI run 49240274014 artifact | [#142](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/142); EI03 |
| No separate preview, validation, staging and production stores; `validate` writes to any `--output` directory | `tools/ecad_validation/cli.py` (`--output`) | EI07 ([EoStudio#149](https://github.com/embeddedos-org/EoStudio/issues/149)) |
| Original boards have build reports but no V0-V4 receipt | `boards/eos/*/build-report.json`; inventory scans only `e*_CAD_Design/` and `future_designs/` ([datasets/cad/README.md](../../datasets/cad/README.md)) | [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) |
