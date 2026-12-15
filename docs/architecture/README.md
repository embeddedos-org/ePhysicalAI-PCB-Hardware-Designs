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
| [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md) | The parts under `tools/`, `schemas/`, `boards/` and the design trees, and their interfaces |
| [DATA-FLOW.md](DATA-FLOW.md) | Catalog to product files, inputs to V0-V4 receipts and bundles, vendor CAD to mirror |
| [DEPENDENCY-GRAPH.md](DEPENDENCY-GRAPH.md) | Python packages, external tools, workflow actions and organisation neighbours |
| [EXECUTION-FLOW.md](EXECUTION-FLOW.md) | CLI entry points, sequences and the CI jobs that run them |
| [ERROR-HANDLING.md](ERROR-HANDLING.md) | Verdicts, execution status, exit codes, timeouts and what counts as PASS |
| [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md) | Assets, trust boundaries, controls present and controls required |

## Organisation ADRs

None of these ADRs is ratified by this repository yet: the repository has no `decisions/` directory at 61efb07. Ratification records are a step of the adoption issue [#151](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/151).

| ADR | Relationship | Status in this repository | Local consequence |
| --- | --- | --- | --- |
| [ADR-205](https://github.com/embeddedos-org/.github/blob/master/decisions/ADR-205-separate-draft-evidence-generation-signing-and-field-authority.md) | Ratify (R) | Not ratified; ADR is Proposed | Evidence production runs here without authorization; protected generation is ebuild's gate; consumers recompute eligibility |
| [ADR-206](https://github.com/embeddedos-org/.github/blob/master/decisions/ADR-206-hardware-silicon-and-low-level-homes.md) | Ratify (R) | Not ratified; ADR is Proposed | This repository is the one home for board facts, ECAD and MCAD engines, V0-V4, BOM, HSI, fixtures, geometry and rights; RTL here is validation fixtures only |
| [ADR-208](https://github.com/embeddedos-org/.github/blob/master/decisions/ADR-208-typed-evidence-per-target-operation-and-artifact.md) | Reference (ref) | No reference record | Receipts are typed evidence; a timeout or a stub is never a pass |
| [ADR-209](https://github.com/embeddedos-org/.github/blob/master/decisions/ADR-209-envirosense-first-reference-product.md) | Reference (ref) | No reference record | EnviroSense hardware is entered here or based on an existing product (OD-6) |

## Contracts produced and consumed

| Contract | Role of this repository | Current artifact here |
| --- | --- | --- |
| EC03 Hardware validation and authorization | Producer (consumer: ebuild `HardwareGenerationGate`) | [docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md), `schemas/hardware-validation/v1/`, `contracts/hardware-validation/v1/policy-requirements.json` |
| EC04 Hardware/software interface | Co-producer with epu and eFPGA (consumers: eos HAL and drivers, EoSim) | None found; see [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md#gaps) |
| EC02 Target capability record | One of the target owners (consumers: ebuild, portals) | None in EC02 form; see [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md#gaps) |

The contract index is [contract-index.csv](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/contracts/contract-index.csv). This repository consumes no organisation contract at 61efb07; the repository [README](../../README.md) states that its tooling installs only PyPI packages and depends on no other EoS repository.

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

## Repository-local ADRs

None. No `decisions/` or `docs/adr/` directory exists at 61efb07. Design rationale lives today in module docstrings (for example `tools/validate_products.py`, `tools/cad_render.py`, `tools/devboard_cad/mirror.py`) and in the versioned documents under `docs/`, such as [docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md). EI17 asks for an ADR directory with ratification records.

```mermaid
flowchart LR
  ORG["Organisation design package (.github docs/ecosystem)"] --> ADR["ADR-205, ADR-206 ratify; ADR-208, ADR-209 reference"]
  ORG --> SET["docs/architecture (this set)"]
  ADR -. "target: decisions/ directory (EI17)" .-> LOCAL["Repository-local ADRs (none today)"]
  SET --> CODE["tools/, schemas/, boards/, e*_CAD_Design/"]
  CODE --> EC03["EC03 V0-V4 receipts and bundles"]
  EC03 --> EBUILD["ebuild HardwareGenerationGate"]
```

## How to keep the set current

1. When a change alters a path, a CLI, a schema, a workflow job or a dependency cited here, update the affected file in the same pull request and move "Last verified against" to the new commit.
2. Re-check every cited path with `ls` or `rg` before changing the commit in the header.
3. When a backlog item lands, move its text from "Target state" to "Current state" only with a cited path, test or CI job as evidence.
4. Lint with `npx -y markdownlint-cli2 "docs/architecture/*.md"` using the organisation `.markdownlint.json`.
5. Keep [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md) within rule 4 of the organisation architecture template.

## Organisation design

- Package: <https://github.com/embeddedos-org/.github/tree/master/docs/ecosystem>
- End-to-end flow: <https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/end-to-end-flow.md>
- Adoption issue: <https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/151>
- Backlog issues: [#148](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/148), [#149](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/149), [#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150), [ebuild#557](https://github.com/embeddedos-org/ebuild/issues/557), [EoStudio#149](https://github.com/embeddedos-org/EoStudio/issues/149), [eSec#22](https://github.com/embeddedos-org/eSec/issues/22), [epu#3](https://github.com/embeddedos-org/epu/issues/3), [.github#57](https://github.com/embeddedos-org/.github/issues/57), [ebuild#571](https://github.com/embeddedos-org/ebuild/issues/571), [EoStudio#152](https://github.com/embeddedos-org/EoStudio/issues/152)

## Gap tracking

The gaps in this set that no existing backlog item covered are tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) (one checklist; P1 gaps have their own linked issues). Organisation-level gaps found in the same pass became backlog items EI27 to EI35 in the [ecosystem backlog](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/backlog/ecosystem-backlog.yaml).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| No ratification or reference records for ADR-205, ADR-206, ADR-208, ADR-209, and no ADR directory | No `decisions/` or `docs/adr/` at 61efb07 | EI17; [#151](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/151) |
| Per-file gaps | Listed at the end of each of the other seven files | See each file |
