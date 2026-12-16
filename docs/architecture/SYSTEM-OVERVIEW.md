# ePhysicalAI-PCB-Hardware-Designs: System overview

- Status: Proposed
- Last verified against: master at 61efb07
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Purpose and scope

ePhysicalAI-PCB-Hardware-Designs is the hardware design and validation repository of EoS. At 61efb07 it holds:

- **Domain product designs**: 18 `e*_CAD_Design/` directories plus `future_designs/`. The committed inventory `tools/catalog/product_inventory.json` lists 125 products: 115 at lifecycle `design` and 10 at `future_concept` (counted with `jq` on that file).
- **EoS original development boards**: 21 board directories under `boards/eos/`, each with a KiCad project, fabrication outputs and a `build-report.json` (for example `boards/eos/eos-learn-rp2350/build-report.json`), generated from Python design files in `tools/eos_boards/boards/`.
- **Third-party dev-board CAD database and mirror**: records and tooling in `tools/devboard_cad/`, mirrored files under `boards/cad/` (see [docs/devboard-cad-database.md](../devboard-cad-database.md)).
- **Validation pipeline**: the V0-V4 hardware validation contract v1 ([docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md)), its schemas in `schemas/hardware-validation/v1/`, and the producer in `tools/ecad_validation/`, reached through `tools/validate_products.py`.
- **CAD dataset and engineering model**: three dataset items in `datasets/cad/` processed by `tools/ecad_model/` through `tools/cad_dataset.py` (see [docs/cad-dataset-engineering-model-v1.md](../cad-dataset-engineering-model-v1.md)).
- **Generators**: `tools/generate_products.py` (datasheets, BOMs, power scripts from `tools/catalog/`) and `tools/cad_render.py` (placed-only PCB, power netlist, DXF outline, OpenSCAD enclosure).
- **Other content**: Verilog modules in `rtl/`, tracked silicon records in `parts/silicon/`, documentation, a book and a project page under `docs/`.
- **Application and script code inside domain trees**: Flutter and React Native companion apps, a TypeScript location service and scenario and factory-test scripts under `eRadar360_CAD_Design/` (`mobile/`, `firmware/`, `simulation/`), and per-product simulation scripts across the domain trees. No workflow builds or tests the apps.
- **Contributor and agent documents**: role files under `.ai/`, a work ledger (`TASKS.md`), verification states (`VERIFY.md`) and a decision log (`MEMORY.md`).

The 26 subsystems and where each is described are listed in the [README coverage table](README.md#subsystem-coverage).

The repository [README](../../README.md) states that nothing in it is a released, manufactured or certified product, and [boards/eos/README.md](../../boards/eos/README.md) states that no original board has been manufactured or bench tested. This document does not claim otherwise.

## Out of scope

- Protected downstream generation and its authorization: ebuild `HardwareGenerationGate` (ADR-205, EC03).
- Processor cores and RTL as a product (epu) and the configurable fabric (eFPGA) (ADR-206).
- HAL and drivers: `eos/hal` and `eos/drivers` (ADR-206).
- Release signing, factory programming and device enrolment (ADR-205, EI10).
- Draft editing user interfaces: EoStudio PhysicalAI-CAD (EI07, EI25).
- Fabrication, safety or regulatory approval. The contract document states that a receipt is not such an approval.

## Context diagram

```mermaid
flowchart LR
  subgraph EXT["Outside the ecosystem"]
    VEND["Board vendors (published CAD and licences)"]
    TOOLS["External tools: KiCad, Freerouting, ngspice, Icarus Verilog, OpenSCAD"]
    PYPI["PyPI packages"]
  end
  subgraph REPO["ePhysicalAI-PCB-Hardware-Designs"]
    CAT["Catalog and product designs"]
    VAL["V0-V4 validator (tools/ecad_validation)"]
    BRD["EoS boards builder (tools/eos_boards)"]
    DEV["Dev-board CAD database and mirror"]
  end
  subgraph ORG["EoS organisation"]
    EB["ebuild (HardwareGenerationGate)"]
    STU["EoStudio (draft editor, proposed)"]
    EOS["eos (board descriptors, HAL)"]
    SIM["EoSim (simulation)"]
    STK["embeddedos-stack (profiles, efab)"]
    SIL["epu and eFPGA (silicon research)"]
  end
  VEND --> DEV
  TOOLS --> VAL
  TOOLS --> BRD
  PYPI --> VAL
  CAT --> VAL
  VAL -- "EC03 receipts and bundles (target consumer)" --> EB
  STU -. "drafts (target, EI07)" .-> VAL
  REPO -. "EC04 HSI (target)" .-> EOS
  REPO -. "EC04 HSI (target)" .-> SIM
  SIL -. "research inputs (EI13)" .-> REPO
  STK -. "efab placement (OD-5)" .-> REPO
```

Dashed edges are target state. At 61efb07 no workflow or code in this repository calls another EoS repository; [boards/README.md](../../boards/README.md) links to board descriptors held in eos.

## Deployment or build targets

This repository ships no firmware image or runtime service. Its outputs are files:

| Target | Produced by | Where |
| --- | --- | --- |
| Product datasheets, BOMs, power scripts | `tools/generate_products.py` | committed under `e*_CAD_Design/**` |
| Placed-only product PCB, power netlist, DXF outline, OpenSCAD enclosure | `tools/cad_render.py` | `e*_CAD_Design/**/hardware/` (67 tracked `.kicad_pcb` files under the domain trees, counted with `git ls-files`) |
| Original board KiCad project, Gerbers, STEP, BOM, build report | `tools/eos_boards/build.py` (needs KiCad 10, Freerouting 2.4.1, Java 25+, per [tools/eos_boards/README.md](../../tools/eos_boards/README.md)) | `boards/eos/<board>/` |
| V0-V4 evidence bundle | `tools/validate_products.py validate` | any `--output` directory; CI uploads it as an Actions artifact |
| Dataset receipts | `tools/cad_dataset.py validate` | any `--output` directory; CI uploads it |
| Project page and book | `docs/site/`, `docs/book/` | GitHub Pages and release assets through `deploy-pages.yml` and `book-build.yml` |

## Current state

- The V0-V4 contract, schemas and producer exist (`docs/hardware-validation-contract-v1.md`, `schemas/hardware-validation/v1/`, `tools/ecad_validation/`).
- CI runs the full inventory in evidence mode only (`.github/workflows/ci.yml`, job `validation-evidence`, `--mode evidence`). The adoption map records 0 of 125 products passing (EPHYS-003). This document did not re-run the inventory locally; the CI evidence artifact for 61efb07 shows 0 `PASS`, 102 `BLOCKED` and 23 `FAIL`, with every receipt recording a dirty source tree (see [DATA-FLOW.md](DATA-FLOW.md#current-state)).
- Generated product PCBs are placed but not routed and have no pads, and the netlists carry power nets only (`tools/cad_render.py` module docstring; repository [README](../../README.md#generated-product-cad)).
- The 21 original boards are routed and checked with KiCad ERC, DRC and schematic parity on the builder's machine; the counts are recorded in each `build-report.json`. No CI job installs KiCad (no `kicad` install step in `.github/workflows/`).
- EnviroSense does not appear in `tools/catalog/product_inventory.json` or anywhere else in the tree (`rg -i envirosense` returns no match).
- The 21 `boards/eos` designs are all-rights-reserved under the terms in [boards/eos/README.md](../../boards/eos/README.md#licence); mirrored boards keep vendor licences; the rest is MIT ([LICENSE](../../LICENSE)).

## Target state (v10.2.1)

- One product reaches a gate-mode PASS and CI runs `validate --mode gate --product <id>` as a required check (architecture.md §4.1; EI03; EI08 acceptance).
- ERC, DRC and parity re-run from source in CI with a pinned `kicad-cli` (EB:B08).
- Datasheets are linted for unsupported regulatory and maturity claims before a product enters G0 (EPHYS-001, EI16).
- Every design carries a rights label; all-rights-reserved designs are view-only (EI03, EB:B02b).
- The producer's eligibility flag accounts for `execution_complete`; consumers still recompute eligibility (ADR-205, EI03).
- AutoSchematic from a canonical circuit graph (EB:B08) and a parametric enclosure from real PCB geometry (EB:B09).
- A hardware-owned validation workspace that keeps preview, validation, protected staging and production stores separate (architecture.md §4.1, EI07).
- EnviroSense hardware entered here or based on an existing product (OD-6, ADR-209, EI08).
- Board facts here are the source from which eos, EoSim and eBoot board descriptors are derived (ADR-206). Each board gets a stable board ID (EI34).
- Register entries owned here (HW01, HW03, HW04, HW05, HW07, HW09, HW13, HW16, HW17, HW21, HW22, HW27, HW30, V1007, V1017, V1021, V1022, V1035, C11, K04, register L10) gain backlog items and implementations; see the [README traceability table](README.md#capability-register-entries).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| No product at gate-mode PASS; CI validation runs evidence mode only | `.github/workflows/ci.yml` job `validation-evidence`; adoption map (EPHYS-003) | EI03 ([#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150)) |
| Some product datasheets carry regulatory and maturity statements without evidence in the repository; no lint checks them | Adoption map (EPHYS-001); no claim-lint step in `.github/workflows/` | EI16 ([.github#57](https://github.com/embeddedos-org/.github/issues/57)) |
| GitHub release titles still read "Production Ready" (v1.4.0) and "Production Release" (v1.0.0), which the repository README contradicts ("Nothing in it is a released, manufactured or certified product") | `gh release list` on 2026-12-15; [README](../../README.md) "Status" | EI16 ([.github#57](https://github.com/embeddedos-org/.github/issues/57)) |
| EnviroSense not in the hardware inventory | `tools/catalog/product_inventory.json`; no `rg` match in the tree | EI08 ([embeddedos-stack#68](https://github.com/embeddedos-org/embeddedos-stack/issues/68)); OD-6 |
| ADR-206 makes board facts here the source for eos, EoSim and eBoot descriptors; this repository instead names the eos descriptors as the single source of truth and publishes no board ID for them to carry | [boards/README.md](../../boards/README.md), section "Boards with EoS descriptors today" | [#153](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/153) (from checklist [#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154)); EI34 ([#152](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/152)) |
| eRadar360 app sources sit in a hardware repository with no home in the organisation design and no CI | `eRadar360_CAD_Design/mobile/`; no app step in `.github/workflows/` | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) |
| Most capability register entries owned here have no implementation and no backlog item | [README traceability table](README.md#capability-register-entries) | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) |
