# ePhysicalAI-PCB-Hardware-Designs: Architecture document set

- Status: Proposed
- Last verified against: master at 61efb07
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

This directory holds the architecture of ePhysicalAI-PCB-Hardware-Designs in the eight-file layout of the organisation [architecture template](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/architecture-template.md). Every file separates **current state** (what `master` holds at commit 61efb07, with repository paths) from **target state (v10.2.1)** (what the organisation design asks, with ADR, contract, backlog or open-decision IDs). Nothing in this set claims that a target-state item is done.

## Role in the ecosystem

| Field | Value | Source |
| --- | --- | --- |
| Role | Hardware facts, ECAD and MCAD engines, V0-V4 validation receipts | [adoption map](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/adoption-map.md) |
| Runtime layer | L1 silicon and physical (board, sensors, power) | [architecture.md §1.2](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/architecture.md#12-stable-runtime-layers); the repository [README](../../README.md) also places itself at layer 1 |
| Flow stage in the architecture overview | "Hardware": draft, validate, generate protected outputs; evidence: V0-V4 receipt bundle | architecture.md stage table (links to §4) |
| End-to-end flow stages | Stage 3 (hardware design and validation, owner), stage 5 (hardware checks), stage 8 (fixtures, assembly data) | [end-to-end-flow.md](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/end-to-end-flow.md) |
| Trust zone of the validation workspace | Z5 (engineering, CI, simulation and offline signing) | end-to-end-flow.md, cross-stage authority table |
| Audited maturity | Alpha (Phase 1 audit, 2026-12-15) | adoption map |
| Architecture variant | Full set; architecture.md §4.1 seeds [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md) | adoption map |

The adoption map's key actions for this repository: drive one product to a gate-mode PASS (0 of 125 pass today, EPHYS-003); add a gate CI job; run `kicad-cli` in CI; lint datasheet claims (EPHYS-001, EI16); make the producer eligibility flag honour `execution_complete`; label rights per design (EI03); add an EnviroSense hardware entry (open decision OD-6).

## Audited maturity

**Alpha** (Phase 1 audit of 2026-12-15, as printed in the [adoption map](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/adoption-map.md)). The repository [README](../../README.md) states that nothing in it is a released, manufactured or certified product; this document set does not change the maturity level.

## Document index

| File | What it answers |
| --- | --- |
| [SYSTEM-OVERVIEW.md](SYSTEM-OVERVIEW.md) | What the repository is, its neighbours, its build targets |
| [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md) | The 26 subsystems, each with path, responsibility, interface, structure, dependencies and tests |
| [DATA-FLOW.md](DATA-FLOW.md) | Catalog to product files, inputs to V0-V4 receipts and bundles, vendor CAD to mirror; flow-matrix participation |
| [DEPENDENCY-GRAPH.md](DEPENDENCY-GRAPH.md) | Python packages, external tools, workflow actions, vendored material and organisation neighbours |
| [EXECUTION-FLOW.md](EXECUTION-FLOW.md) | CLI entry points, sequences, CI jobs and commands; place in the build DAG, update loop and qualification lanes |
| [ERROR-HANDLING.md](ERROR-HANDLING.md) | Verdicts, execution status, reason codes, exception types, exit codes, timeouts and what counts as PASS |
| [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md) | Assets, trust boundaries and zones, forbidden flows, controls present and controls required |

### Subsystem coverage

Coverage audit of `git ls-files` at 61efb07 (6,832 tracked files). Vendored or mirrored material (`boards/cad/`, the reference footprints in `tools/eos_boards/footprints/EoS_RPi_Reference.pretty/`) is named in [DEPENDENCY-GRAPH.md](DEPENDENCY-GRAPH.md#vendored-and-mirrored-material). Status "described" means the subsystem has its own subsection; the first pass of this set described 22 of these 26 subsystems (S16, S17, S25 and S26 were missing).

| Subsystem | Path | Where described | Status |
| --- | --- | --- | --- |
| S1 Product catalog | `tools/catalog/` | [COMPONENT-DESIGN S1](COMPONENT-DESIGN.md#s1-product-catalog); [DATA-FLOW](DATA-FLOW.md#data-objects-and-formats) | Described |
| S2 Product generator | `tools/generate_products.py` | [COMPONENT-DESIGN S2](COMPONENT-DESIGN.md#s2-product-generator) | Described |
| S3 CAD renderer | `tools/cad_render.py`, `tools/cad_geometry.py` | [COMPONENT-DESIGN S3](COMPONENT-DESIGN.md#s3-cad-renderer) | Described |
| S4 Legacy structural validator | `tools/validate_products.py`, `tools/product_baseline.json` | [COMPONENT-DESIGN S4](COMPONENT-DESIGN.md#s4-legacy-structural-validator) | Described |
| S5 V0-V4 contract producer | `tools/ecad_validation/` | [COMPONENT-DESIGN S5](COMPONENT-DESIGN.md#s5-v0-v4-contract-producer); [EXECUTION-FLOW](EXECUTION-FLOW.md#main-sequences); [ERROR-HANDLING](ERROR-HANDLING.md#error-model-and-codes) | Described |
| S6 Tool adapters | `tools/ecad_validation/adapters/` | [COMPONENT-DESIGN S6](COMPONENT-DESIGN.md#s6-tool-adapters) | Described |
| S7 Hardware validation contract v1 | `docs/hardware-validation-contract-v1.md`, `schemas/hardware-validation/v1/`, `contracts/` | [COMPONENT-DESIGN S7](COMPONENT-DESIGN.md#s7-hardware-validation-contract-v1-and-schemas); [DATA-FLOW](DATA-FLOW.md#provenance-and-evidence-records-produced) | Described |
| S8 Engineering model and dataset pipeline | `tools/ecad_model/`, `tools/cad_dataset.py`, `schemas/engineering-model/v1/`, `schemas/cad-dataset/v1/` | [COMPONENT-DESIGN S8](COMPONENT-DESIGN.md#s8-engineering-model-and-dataset-pipeline) | Described |
| S9 CAD dataset items | `datasets/cad/` | [COMPONENT-DESIGN S9](COMPONENT-DESIGN.md#s9-cad-dataset-items) | Described |
| S10 EoS boards builder | `tools/eos_boards/` | [COMPONENT-DESIGN S10](COMPONENT-DESIGN.md#s10-eos-boards-builder); [EXECUTION-FLOW](EXECUTION-FLOW.md#main-sequences) | Described |
| S11 EoS original boards | `boards/eos/` | [COMPONENT-DESIGN S11](COMPONENT-DESIGN.md#s11-eos-original-boards) | Described |
| S12 Dev-board CAD database tooling | `tools/devboard_cad/`, `schemas/devboard-cad/v1/` | [COMPONENT-DESIGN S12](COMPONENT-DESIGN.md#s12-dev-board-cad-database-tooling) | Described |
| S13 Mirrored vendor CAD and boards catalog | `boards/cad/`, `boards/README.md` | [COMPONENT-DESIGN S13](COMPONENT-DESIGN.md#s13-mirrored-vendor-cad-and-boards-catalog) | Described |
| S14 Catalog-generated domain trees | six `e*_CAD_Design/` divisions | [COMPONENT-DESIGN S14](COMPONENT-DESIGN.md#s14-catalog-generated-domain-trees) | Described |
| S15 Hand-authored domain trees | twelve `e*_CAD_Design/` divisions | [COMPONENT-DESIGN S15](COMPONENT-DESIGN.md#s15-hand-authored-domain-trees) | Described |
| S16 eRadar360 application and simulation code | `eRadar360_CAD_Design/{mobile,firmware,tests,simulation}/` | [COMPONENT-DESIGN S16](COMPONENT-DESIGN.md#s16-eradar360-application-and-simulation-code) | Described; no home in the organisation design (gap) |
| S17 Domain simulation scripts | `e*_CAD_Design/**/simulation/`, `e*_CAD_Design/ebuild_simulation/` | [COMPONENT-DESIGN S17](COMPONENT-DESIGN.md#s17-domain-simulation-scripts) | Described |
| S18 Future concepts | `future_designs/` | [COMPONENT-DESIGN S18](COMPONENT-DESIGN.md#s18-future-concepts) | Described |
| S19 Verilog modules | `rtl/` | [COMPONENT-DESIGN S19](COMPONENT-DESIGN.md#s19-verilog-modules) | Described |
| S20 Silicon records | `parts/silicon/` | [COMPONENT-DESIGN S20](COMPONENT-DESIGN.md#s20-silicon-records) | Described |
| S21 Test suite | `tests/`, `run_all_tests.py`, `conftest.py` | [COMPONENT-DESIGN S21](COMPONENT-DESIGN.md#s21-test-suite); [ERROR-HANDLING](ERROR-HANDLING.md#pass-fail-and-not-run) | Described |
| S22 Contract, domain and plan documents | `docs/*.md`, `docs/design/`, `ECAD_MULTI_DOMAIN_DATASET_PLAN.md` | [COMPONENT-DESIGN S22](COMPONENT-DESIGN.md#s22-contract-domain-and-plan-documents); [reconciliation below](#repository-local-adrs-and-design-documents) | Described |
| S23 Publication | `docs/book/`, `docs/site/`, `docs/wiki/`, `docs/videos/`, `docs/screenshots/`, `promo/`, `docs/manifest.json` | [COMPONENT-DESIGN S23](COMPONENT-DESIGN.md#s23-publication) | Described |
| S24 CI workflows | `.github/workflows/`, `.github/dependabot.yml`, `.github/PULL_REQUEST_TEMPLATE.md` | [COMPONENT-DESIGN S24](COMPONENT-DESIGN.md#s24-ci-workflows); [EXECUTION-FLOW](EXECUTION-FLOW.md#build-test-and-release-flow) | Described |
| S25 Agent scaffold documents | `.ai/`, `AGENTS.md`, `CLAUDE.md`, `ORCHESTRATION.md`, `MODES.md`, `HANDOFF.md`, `TASKS.md`, `VERIFY.md`, `QUALITY.md`, `TESTING.md`, `MEMORY.md`, `llms*.txt` | [COMPONENT-DESIGN S25](COMPONENT-DESIGN.md#s25-agent-scaffold-documents) | Described |
| S26 Governance documents | `README.md`, `SECURITY*.md`, `CONTRIBUTING.md`, `CODEOWNERS`, `LICENSE`, `CITATION.cff`, `CHANGELOG.md`, `codecov.yml` | [COMPONENT-DESIGN S26](COMPONENT-DESIGN.md#s26-governance-documents) | Described |

## Design-flow traceability

How this repository maps onto the v10.2.1 design flow material. "Implemented" needs a cited path; "partial" names what exists and what is missing; "not implemented" means the design gives this repository the responsibility and nothing here carries it; "not applicable" gives the reason. The capability register's owner names are matched through [crosswalk.md](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/crosswalk.md) (eCAD-Hardware-Products and eHardware-Designs-Products are this repository). Register ID L10 (eFactory) is written "register L10" so that it is not read as runtime layer L10.

### Component catalog clusters

| Cluster | Role here | Status | Evidence or reason |
| --- | --- | --- | --- |
| Silicon/RTL/IP/analog/PDK | Implementation home for "board, analog" | Partial | Board designs: `boards/eos/`, `tools/eos_boards/`; analog at board level only: `datasets/cad/servo_supply_001` (ngspice). No PVT, extracted or mismatch verification; RTL here is `rtl/` (ADR-206 limits it to validation fixtures) |
| Interconnect/clock/reset/DMA | Implementation home with eos | Not implemented | No register specification, master-ID map, clock or reset domain artifact in the tree. Diagram 09 places interconnect with epu and eFPGA, so the design package disagrees with itself (gap) |
| Board, memory, storage | Implementation home with eos ("BOM/geometry/calibration -> capability profile") | Partial | BOM and geometry: `boards/eos/*/fab/`, product `bom.csv`, `tools/eos_boards/design.py` (`revision`, `rails`); no capability profile (EC02), no memory map or flash-media record, no calibration record |
| Simulation/HIL | Implementation home with EoSim ("models/fixtures/test vectors -> scope-labeled evidence") | Partial | Models and vectors with typed receipts: `tools/ecad_model/`, `datasets/cad/`, `tools/ecad_validation/`; no fixture or HIL artifact; the eRadar360 factory-test reports record simulated values as passes and are not labelled not run (S16) |
| Domain packages | Not named by the catalog (the cluster lists eos-health, eos-aero and later domains); ADR-206's ratification table asks eos-health and eos-aero to register their hardware here | Partial | `eosHealth_CAD_Design/` holds four inventoried products; no link to an eos-health package record |
| Service family L (hardware) | Named with epu, eFPGA, eos, EoSim | Partial | As the rows above |

### Capability register entries

| Register ID | Requirement (owner as printed) | Status | Evidence or reason |
| --- | --- | --- | --- |
| HW01 | Hardware identity/BOM/errata (this repository) | Partial | BOMs with MPN and source: `tools/catalog/components.json`, `boards/eos/*/fab/*-bom.csv`; revision on silkscreen: `tools/eos_boards/design.py` (`revision`); errata cited in prose only (for example `boards/eos/eos-tm4c1294-board/README.md`); silicon records without schema: `parts/silicon/`; no compatible-profile record |
| HW03 | HSI/reg map versioning (this repository + contract home) | Not implemented | No HSI artifact (`rg` for HSI); EI13 |
| HW04 | Clock/reset/power domains (this repository + eos) | Partial | Power rails with source, nominal and tolerance per board: `tools/eos_boards/design.py` (`Rail`); no clock or reset domain record, no fault tests |
| HW05 | Interconnect access control (this repository + eos) | Not implemented | No interconnect artifact; see the catalog row above |
| HW07 | Memory hierarchy and map (eos/this repository) | Not implemented | No memory map; eos descriptors hold memory maps ([boards/README.md](../../boards/README.md)) |
| HW09 | Flash cell/media taxonomy (this repository/eos) | Not implemented | No media record per board |
| HW13 | Wear/retention budgeting (eos + this repository) | Not implemented | No budget artifact |
| HW16 | Authorized flashing paths (eFirmware/this repository) | Not implemented | Board READMEs describe programming connectors in bring-up text only; programming owner is EI21 |
| HW17 | Factory identity and debug lifecycle (eSec/this repository) | Not implemented | No factory identity or debug-lifecycle artifact; EI10 |
| HW21 | PCB SI/PI/thermal/EMC (this repository) | Partial | Stack-ups from fab impedance tables and `impedance_controlled` flag: `tools/eos_boards/fabrication.py`; one product SI script: `eosHealth_CAD_Design/HEALTH-LAB/simulation/signal_integrity_sim.py`; no PI, thermal or EMC evidence |
| HW22 | Independent control/protection (eos/this repository) | Not implemented | No protection or common-cause analysis artifact |
| HW27 | Analog/mixed signal verification (this repository, research) | Partial | Board-level SPICE: `datasets/cad/servo_supply_001`, `tools/ecad_model/domains/electrical.py`; no PVT or extracted analysis |
| HW30 | Board test, fixture and factory trace (this repository/EoSim) | Partial | Bench data (test pads, rails, bring-up tests): `tools/eos_boards/design.py` (`bench_pad`, `BringUp`); no fixture definition, calibrated-instrument record or factory trace |
| V1007 | Platform and HSI capability admission (eos/this repository/contract home) | Not implemented | No board capability record (EC02) or HSI |
| V1017 | Heterogeneous contention and timing (eos/this repository/eAI) | Not applicable today | Needs a target with shared DMA, cache or accelerator under load; no such target is selected (OD-6) |
| V1021 | Independent protection and common-cause analysis (this repository/eos/domain lead) | Not implemented | As HW22 |
| V1022 | Factory/repair/retirement traceability (this repository/eSec) | Not implemented | No factory or repair record; EI10 |
| V1035 | Heterogeneous research capability taxonomy (eAI/this repository) | Partial | Research board `boards/eos/eos-epu-up5k/` (iCE40UP5K) and `parts/silicon/`; no taxonomy record |
| C11 | Secure provisioning (eSec; this repository manufacturing process) | Not implemented | No manufacturing-process artifact; EI10 |
| K04 | Asset management (eFleet registry; this repository inventory metadata) | Partial | Product inventory `tools/catalog/product_inventory.json`; board build reports; eFleet is deferred |
| register L10 | eFactory manufacturing provisioning (this repository manufacturing; eSec; ebuild) | Not implemented | No manufacturing tree; target tree in the hardware-engineering reference |
| HW23 to HW25 | RTL lint, formal, coverage (hardware research/verification) | Not applicable | ADR-206 assigns processor RTL verification to epu; `rtl/` is fixtures |

None of the register IDs above is referenced by any item in `ecosystem-backlog.yaml` (searched for each ID); this is recorded as a gap.

### Flow-matrix flows

Details with authority and negative acceptance are in [DATA-FLOW.md](DATA-FLOW.md#flow-matrix-participation) and [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md#forbidden-flows-to-deny).

| Flow | Role here | Status | Evidence or reason |
| --- | --- | --- | --- |
| flow F24 (Z5 CI to Z5 independent signer, candidate/evidence) | Produces candidate evidence | Partial | CI uploads V0-V4 bundles (`.github/workflows/ci.yml` job `validation-evidence`); no reviewed release intake or independent signer |
| flow F25 (signer to Z6 artifact service) | None | Not applicable | This repository signs and publishes no artifact for devices |
| flow F27 (Z4 factory role to Z1 enrolment, controlled fixture) | Supplies the fixture definition | Not implemented | No fixture definition in the tree; EI10 |
| flow F03 (Z0 protection to output stage, independent hardware path) | Board designs carry the independent hardware path | Not implemented | No protection path or analysis in any board design record (HW22, V1021) |
| flow F31 (forbidden: Z5 coding agent or CI identity to production signing key) | Must deny | Partial | No signing key or signing step in the tree, so no CI or agent identity can reach one today; the negative acceptance (a self-sign or self-approve attempt is rejected) has no test. The required control is in [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md#forbidden-flows-to-deny) |
| flow F28 to flow F30, flow F32 to flow F34 (forbidden runtime flows) | Must deny on devices built from these boards | Not applicable to repository code | No code here runs in Z0 to Z4 or Z6; board designs bear on them only through flow F03 |
| flow F01, F02, F04 to F23, F26 | None | Not applicable | Runtime flows between Z0 to Z4 and Z6 |

### Ecosystem diagrams

| Diagram | Node | Status | Evidence or reason |
| --- | --- | --- | --- |
| `diagrams/00-end-to-end-flow.mmd` | `S3` hardware-owned V0-V4 workspace | Partial | `tools/ecad_validation/`; no defined workspace stores (EI07) |
| `diagrams/00-end-to-end-flow.mmd` | `V04` exactly one PASS for each of V0-V4 and execution complete | Partial | Computed per product (`tools/ecad_validation/models.py`); 0 of 125 pass (EPHYS-003) |
| `diagrams/00-end-to-end-flow.mmd` | `S5` verification, `S8` factory, `FAC` fixture check | Partial (S5); not implemented (S8, FAC) | Typed receipts exist; no fixture data |
| `diagrams/01-ecosystem.mmd` | `HW` and `EVID` | Partial | Receipts exist; HIL does not |
| `diagrams/02-ownership-and-dependencies.mmd` | `HW` (this repository + epu + eFPGA) to `BUILD` | Partial | No dependency from ebuild on a pinned bundle yet (EB:B02b) |
| `diagrams/03-adoption-journeys.mmd` | `RIGHTS`, `VIEW`, `VAL` | Partial | `VAL` exists; no machine-readable rights label (EI03) |
| `diagrams/04-hardware-authorization.mmd` | `CHECK`, `RECEIPT` | Partial | Hash-bound bundles (`tools/ecad_validation/evidence.py`); no immutable store |
| `diagrams/05-build-dag.mmd` | `HSI` pinned HSI and board bindings | Not implemented | EC04 |
| `diagrams/05-build-dag.mmd` | `HGG` verified bundle, `CAD` approved hardware and enclosure exports | Partial (producer side); not implemented (`CAD`) | Bundles exist; exports in `boards/eos/*/fab/` are not gate-approved (EB:B08, EB:B09) |
| `diagrams/07-update-feedback.mmd` | `TEST` build and evidence in allowlisted workflows | Partial | `ci.yml` is allowlisted; seven workflows are not (#146) |
| `diagrams/08-qualification-lanes.mmd` | `E0` (claims EI16), `R03`, `B2B`, `B3`, `B4`, `X` | Not implemented, except `X` partial | No rights labels, no gate job; research board `boards/eos/eos-epu-up5k/` |
| `diagrams/09-storage-and-silicon.mmd` | `HSI` reviewed hardware/software interface EC04 | Not implemented | EI13 |
| `baseline/diagrams/02-hardware.mmd` | `PRO` independent protection, `OUT` power stage | Not implemented | No board record of these blocks |
| `baseline/diagrams/07-engineering.mmd` | `S` source, `V` review and CI, `H` physical board HIL, `F` FPGA verification | Partial (`S`, `V`, `F` board design); not implemented (`H`) | `.github/workflows/ci.yml`; `boards/eos/eos-epu-up5k/`; no HIL |
| `diagrams/06-runtime.mmd`, `baseline/diagrams/01`, `03` to `06`, `08` | None | Not applicable | Runtime, storage software, daemons, update and gate sequences owned elsewhere |

### End-to-end flow stages

| Stage | Role here | Status | Evidence or reason |
| --- | --- | --- | --- |
| Stage 2 (engineering plan) | Not an owner (owners: ebuild, embeddedos-stack); supplies the input "pinned V0-V4 bundle reference when hardware-derived outputs are requested" | Partial | Bundles are produced (`tools/ecad_validation/evidence.py`) but none is eligible and no plan pins one; inventory in `tools/catalog/product_inventory.json`; no rights labels (EI03) |
| Stage 3 | Owner (registry, ECAD and MCAD, V0-V4, rights) | Partial | S1 to S8; evidence mode only in CI |
| Stage 5 | Hardware checks | Partial | Typed receipts; dataset jobs in `ci.yml` |
| Stage 7 | Component release | Not implemented | No checksums, SBOM, provenance or EC07 manifest (EI27) |
| Stage 8 | Fixtures and assembly data | Partial | Placement and BOM files per original board (`boards/eos/*/fab/`); no fixture specification |
| Stages 1, 4, 6, 9 to 12 | None | Not applicable | Owned by EoStudio, ebuild, embeddedos-stack and runtime repositories |

### Contracts

| Contract | Role here | Status | Evidence or reason |
| --- | --- | --- | --- |
| EC03 | Producer | Partial | `schemas/hardware-validation/v1/`, `tools/ecad_validation/`; eligibility flag and rights fields outstanding (EI03) |
| EC04 | Co-producer | Not implemented | No HSI (EI13) |
| EC02 | Target owner | Not implemented | No capability record (EI02) |
| EC07 | Producer (each producer repository) | Not implemented | No component manifest (EI27) |
| EC06 | Possible producer of hardware test receipts | Not applicable today | EC06 has no schema; producers named are EoSim and domain owners |
| EC09 | None named (producers eFirmware and eBoot; consumers the device owner and factory or bench operator) | Not applicable | The contract index does not name this repository; the fixture definitions that a factory operator would use come from HW30 and stage 8 (EI10), not from EC09 |

## Organisation ADRs

None of these ADRs is ratified by this repository yet: the repository has no `decisions/` directory at 61efb07. Ratification records are a step of the adoption issue [#151](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/151).

| ADR | Relationship | Status in this repository | Local consequence |
| --- | --- | --- | --- |
| [ADR-205](https://github.com/embeddedos-org/.github/blob/master/decisions/ADR-205-separate-draft-evidence-generation-signing-and-field-authority.md) | Ratify (R) | Not ratified; ADR is Proposed | Evidence production runs here without authorization; protected generation is ebuild's gate; consumers recompute eligibility |
| [ADR-206](https://github.com/embeddedos-org/.github/blob/master/decisions/ADR-206-hardware-silicon-and-low-level-homes.md) | Ratify (R) | Not ratified; ADR is Proposed | This repository is the one home for board facts, ECAD and MCAD engines, V0-V4, BOM, HSI, fixtures, geometry and rights; RTL here is validation fixtures only; ratification record names a board ID scheme and a pinned `kicad-cli` |
| [ADR-207](https://github.com/embeddedos-org/.github/blob/master/decisions/ADR-207-runtime-domains-trust-zones-and-local-control-authority.md) | Not listed for this repository | Applies through the Z5 placement | Zones and forbidden flows in [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md#trust-boundaries-and-zones) |
| [ADR-208](https://github.com/embeddedos-org/.github/blob/master/decisions/ADR-208-typed-evidence-per-target-operation-and-artifact.md) | Reference (ref) | No reference record | Receipts are typed evidence; a timeout or a stub is never a pass |
| [ADR-209](https://github.com/embeddedos-org/.github/blob/master/decisions/ADR-209-envirosense-first-reference-product.md) | Reference (ref) | No reference record | EnviroSense hardware is entered here or based on an existing product (OD-6) |

## Contracts produced and consumed

| Contract | Role of this repository | Current artifact here |
| --- | --- | --- |
| EC03 Hardware validation and authorization | Producer (consumer: ebuild `HardwareGenerationGate`) | [docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md), `schemas/hardware-validation/v1/`, `contracts/hardware-validation/v1/policy-requirements.json` |
| EC04 Hardware/software interface | Co-producer with epu and eFPGA (consumers: eos HAL and drivers, EoSim) | None found; see [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md#gaps) |
| EC02 Target capability record | One of the target owners (consumers: ebuild, portals) | None in EC02 form; see [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md#gaps) |
| EC07 Component release | Each producer repository | None; see [EXECUTION-FLOW.md](EXECUTION-FLOW.md#gaps) |

The contract index is [contract-index.csv](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/contracts/contract-index.csv). This repository consumes no organisation contract at 61efb07; the repository [README](../../README.md) states that its tooling installs only PyPI packages and depends on no other EoS repository. The CAD dataset pipeline writes v1 receipts for dataset items that are not products (`tools/ecad_model/dataset.py`, `validate`); EC03 does not say whether such receipts are in its scope (gap in [DATA-FLOW.md](DATA-FLOW.md#gaps)).

## Backlog items owned

| Item | Title | Ownership | Issue |
| --- | --- | --- | --- |
| EB:B02b | Hardware-scope admission and rights | Co-owner with ebuild | [embeddedos-org/ebuild#557](https://github.com/embeddedos-org/ebuild/issues/557) |
| EB:B08 | AutoSchematic and project documents | Primary | [#148](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/148) |
| EB:B09 | Parametric enclosure and 3D print export | Primary | [#149](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/149) |
| EI03 | Hardware rights and generation-scope admission | Primary | [#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150) |
| EI07 | PhysicalAI-CAD draft/validation/generation boundary | Co-owner | [embeddedos-org/EoStudio#149](https://github.com/embeddedos-org/EoStudio/issues/149) |
| EI10 | Separated build/maintenance/factory/runtime authorities | Co-owner | [embeddedos-org/eSec#22](https://github.com/embeddedos-org/eSec/issues/22) |
| EI13 | Silicon and accelerator research interface | Co-owner | [embeddedos-org/epu#3](https://github.com/embeddedos-org/epu/issues/3) |
| EI16 | Claims and evidence cleanup | Co-owner | [embeddedos-org/.github#57](https://github.com/embeddedos-org/.github/issues/57) |
| EI17 | Architecture doc set wave 1 | Co-owner | [embeddedos-org/ebuild#571](https://github.com/embeddedos-org/ebuild/issues/571) |
| EI25 | EoStudio desktop PhysicalAI-CAD workspace | Co-owner | [embeddedos-org/EoStudio#152](https://github.com/embeddedos-org/EoStudio/issues/152) |
| EI27 | Component release-lane conformance | Co-owner | [embeddedos-org/.github#60](https://github.com/embeddedos-org/.github/issues/60) |
| EI34 | Board-ID derivation for board descriptors | Primary | [#152](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/152) |

## Repository-local ADRs and design documents

No `decisions/` or `docs/adr/` directory exists at 61efb07. Design rationale lives in module docstrings, in the decision log [MEMORY.md](../../MEMORY.md) (date, decision, reason, rejected alternative) and in the documents below. EI17 asks for an ADR directory with ratification records.

| Document | Kind | Reconciliation with this set |
| --- | --- | --- |
| [docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md) | Normative contract (EC03 producer side) | Agrees; this set cites it. Its definition of `eligible_for_ebuild` as overall `PASS`, independent of `execution_complete`, conflicts with EC03 and ADR-205 decision 4 (tracked by EI03, [#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150)) |
| [docs/cad-dataset-engineering-model-v1.md](../cad-dataset-engineering-model-v1.md) | Normative specification of S8 | Agrees |
| [docs/electrical-domain-v1.md](../electrical-domain-v1.md), [docs/digital-domain-v1.md](../digital-domain-v1.md) | Domain specifications | Agree |
| [docs/devboard-cad-database.md](../devboard-cad-database.md) | Database specification of S12 | Agrees |
| [docs/design/electrical-domain-design.md](../design/electrical-domain-design.md), [docs/design/digital-domain-design.md](../design/digital-domain-design.md) | Pre-code design records ("kept as the record of what was decided and why, not as a description of the code") | Superseded by the domain specifications and the code, as their status notes say; kept as history |
| [ECAD_MULTI_DOMAIN_DATASET_PLAN.md](../../ECAD_MULTI_DOMAIN_DATASET_PLAN.md) | Plan for issue #27 (nine domains, training-data format as specification only) | Partly superseded by S8 for the implemented domains; its training-data section has no counterpart in the organisation design (no catalog cluster or register entry for engineering datasets) |
| [MEMORY.md](../../MEMORY.md) | Decision log | Agrees; the format is not an ADR directory (EI17) |
| [tools/eos_boards/README.md](../../tools/eos_boards/README.md), [datasets/cad/README.md](../../datasets/cad/README.md), [parts/silicon/README.md](../../parts/silicon/README.md), [future_designs/README.md](../../future_designs/README.md) | Subsystem documentation | Agree |
| [boards/README.md](../../boards/README.md) | Boards catalog | Conflict with ADR-206 decision 1 (eos descriptors named as the single source of truth); tracked by [#153](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/153) and EI34 |
| [boards/eos/README.md](../../boards/eos/README.md) | Original boards and licence | Agrees; rights in prose (EI03) |
| `eHealth365_CAD_Design/app_architecture/`, `eHealth365_CAD_Design/docs/data_architecture.md`, `ePAM_CAD_Design/app_architecture/mobile_app.md`, `eosHealth_CAD_Design/HEALTH-BAND-Neuro/docs/HEALTH_BAND_Neuro_Standalone_Architecture.md` | Product design notes, including mobile-app and cloud data notes | Not reconciled item by item; the application and cloud parts have no home in the organisation design (same gap as S16) |
| `eRadar360_CAD_Design/regulatory/`, `eRadar360_CAD_Design/SIMULATION_AND_COMPLIANCE_REPORT.md` | Product regulatory checklists and report | Subject to EI16; this set makes no compliance claim from them |
| Fifteen per-division `docs/regulatory_path.md` files; product specifications (`eConsumer_CAD_Design/personal_devices/ewatch-pro-spec.md`, `eDefense_CAD_Design/c4isr/ec4i-7000-spec.md`, `eSmartCity_CAD_Design/urban_infrastructure/eenvstation-spec.md`, `eTransport_CAD_Design/maritime_systems/enav-ecdis-spec.md`, `future_designs/eEdu-Kit/eedu-kit-spec.md`, `future_designs/eFarm/efarm-spec.md`); product design notes (`eHealth365_CAD_Design/docs/`, `eHealth365_CAD_Design/3d_models/`, `ePAM_CAD_Design/power_architecture/`, `ePAM_CAD_Design/docs/infrastructure.md`, `eRadar360_CAD_Design/hardware/*.md`, `eRadar360_CAD_Design/docs/SENSOR_COVERAGE_MATRIX.md`) | Product-level plans and notes | Not reconciled item by item; they describe single products and conflict with no part of this set. Their regulatory and maturity statements are subject to EI16 (EPHYS-001), and this set takes no claim from them |
| [VERIFY.md](../../VERIFY.md) | Verification states | Agrees with ADR-208 (a `NOT RUN` or `UNKNOWN` check is not a pass) |

```mermaid
flowchart LR
  ORG["Organisation design package (.github docs/ecosystem)"] --> ADR["ADR-205, ADR-206 ratify; ADR-208, ADR-209 reference"]
  ORG --> SET["docs/architecture (this set)"]
  ADR -. "target: decisions/ directory (EI17)" .-> LOCAL["Repository-local ADRs (none today; MEMORY.md decision log)"]
  SET --> CODE["tools/, schemas/, boards/, e*_CAD_Design/"]
  CODE --> EC03["EC03 V0-V4 receipts and bundles"]
  EC03 --> EBUILD["ebuild HardwareGenerationGate"]
  REG["Capability register HW, V10xx entries"] -. "no backlog item (gap)" .-> CODE
```

## How to keep the set current

1. When a change alters a path, a CLI, a schema, a workflow job or a dependency cited here, update the affected file in the same pull request and move "Last verified against" to the new commit.
2. Re-check every cited path with `ls` or `rg` before changing the commit in the header.
3. When a backlog item lands, move its text from "Target state" to "Current state" only with a cited path, test or CI job as evidence.
4. When a subsystem is added or removed, update the coverage table above and its subsection in [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md).
5. When the organisation design changes a register entry, flow or diagram that names this repository, update the traceability tables above.
6. Lint with `npx -y markdownlint-cli2 "docs/architecture/*.md"` using the organisation `.markdownlint.json`.
7. Keep [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md) within rule 4 of the organisation architecture template.

## Organisation design

- Package: <https://github.com/embeddedos-org/.github/tree/master/docs/ecosystem>
- End-to-end flow: <https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/end-to-end-flow.md>
- Adoption issue: <https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/151>
- Backlog issues: [#148](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/148), [#149](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/149), [#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150), [#152](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/152), [ebuild#557](https://github.com/embeddedos-org/ebuild/issues/557), [EoStudio#149](https://github.com/embeddedos-org/EoStudio/issues/149), [eSec#22](https://github.com/embeddedos-org/eSec/issues/22), [epu#3](https://github.com/embeddedos-org/epu/issues/3), [.github#57](https://github.com/embeddedos-org/.github/issues/57), [.github#60](https://github.com/embeddedos-org/.github/issues/60), [ebuild#571](https://github.com/embeddedos-org/ebuild/issues/571), [EoStudio#152](https://github.com/embeddedos-org/EoStudio/issues/152)

## Gap tracking

The gaps of the first pass that no existing backlog item covered are tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) (one checklist; P1 gaps have their own linked issues). Organisation-level gaps found in the same pass became backlog items EI27 to EI35 in the [ecosystem backlog](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/backlog/ecosystem-backlog.yaml). Gaps found in the second pass (2026-12-16, design-flow traceability) are in the "Second pass" section of [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154); those whose fix belongs in the organisation design are tracked there by EI36 to EI40 in the [ecosystem backlog](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/backlog/ecosystem-backlog.yaml) or by open decisions OD-13 to OD-16 ([open decisions](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/open-decisions.md)).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| No ratification or reference records for ADR-205, ADR-206, ADR-208, ADR-209, and no ADR directory | No `decisions/` or `docs/adr/` at 61efb07 | EI17; [#151](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/151) |
| Twenty-one capability register entries name this repository as owner or co-owner and are allocated to no backlog item; thirteen have no implementation here and one is not applicable today | [Capability register entries](#capability-register-entries); no match for any of the IDs in `ecosystem-backlog.yaml` | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) |
| The component catalog places "Interconnect/clock/reset/DMA" (and register HW05) in this repository with eos, while diagram 09 and the hardware-engineering reference place interconnect and registers with epu and eFPGA | component-catalog.md row; `diagrams/09-storage-and-silicon.mmd` node `IP`; hardware-engineering-reference.md §11 annex update | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) |
| The organisation design places no home for the application code and cloud-data design notes held in domain trees | [COMPONENT-DESIGN S16](COMPONENT-DESIGN.md#s16-eradar360-application-and-simulation-code) | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) |
| The training-data and engineering-dataset purpose of S8 and S9 has no catalog cluster or register entry | [ECAD_MULTI_DOMAIN_DATASET_PLAN.md](../../ECAD_MULTI_DOMAIN_DATASET_PLAN.md) §15; component-catalog.md | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) (recorded with the dataset-receipt scope gap in [DATA-FLOW.md](DATA-FLOW.md#gaps)) |
| Per-file gaps | Listed at the end of each of the other seven files | See each file |
