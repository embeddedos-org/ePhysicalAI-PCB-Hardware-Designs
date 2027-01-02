# ePhysicalAI-PCB-Hardware-Designs: Security architecture

- Status: Proposed
- Last verified against: master at 61efb07
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

This file is seeded from [architecture.md §4.1](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/architecture.md#41-separate-design-validation-generation-and-production) (separate design, validation, generation and production), as the adoption map directs. It describes assets, trust boundaries, controls that exist and controls the design requires. Open security findings are tracked through private security advisories (backlog item EI15); this document does not describe them.

## Assets

| Asset | Where | Property that matters |
| --- | --- | --- |
| Original board designs and their design files | `boards/eos/`, `tools/eos_boards/boards/` | Integrity; rights (all-rights-reserved, see [boards/eos/README.md](../../boards/eos/README.md#licence)) |
| Mirrored vendor CAD | `boards/cad/` with `ATTRIBUTION.md` per board | Integrity against recorded digests; licence obligations |
| Catalog and product design data | `tools/catalog/`, `e*_CAD_Design/`, `future_designs/` | Integrity; honest labelling of claims (EI16) |
| Hardware validation contract and schemas | [docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md), `schemas/hardware-validation/v1/`, `contracts/hardware-validation/v1/` | Integrity; stable meaning for consumers (EC03) |
| Validation receipts and bundles | Output of `tools/validate_products.py validate`; CI artifacts | Integrity and binding to exact inputs; they feed ebuild's authorization decision (ADR-205) |
| Workflow definitions and release objects | `.github/workflows/`; GitHub releases | Integrity of what is published |
| Maintainer toolchains for board builds | Local KiCad 10, Freerouting and Java ([tools/eos_boards/README.md](../../tools/eos_boards/README.md)) | Integrity of committed board outputs |

## Trust boundaries and zones

Under ADR-207 the hardware validation workspace sits in zone Z5 (engineering, CI, simulation and offline signing), per the cross-stage authority table of the end-to-end flow. Factory use of fixtures and assembly data happens in Z4 under a separate authority; identity, keys and audit are Z1 and are not held here.

```mermaid
flowchart LR
  subgraph UNTRUSTED["Untrusted inputs"]
    PRC["Pull request content"]
    DRAFT["Drafts (EoStudio, target)"]
    VEND["Vendor CAD sources"]
  end
  subgraph Z5["Z5: hardware validation workspace (this repository and its CI)"]
    REV["Review and CI (CODEOWNERS, ci.yml)"]
    VAL["Validator and adapters"]
    TOOLS["External tools in per-run workspaces"]
    MIR["Dev-board mirror (licence and digest checks)"]
    BUN["Hash-bound receipts and bundles"]
  end
  subgraph CONS["Consumers"]
    GATE["ebuild HardwareGenerationGate (recomputes eligibility)"]
    REL["Release signer (outside this repository)"]
    FAC["Factory role Z4 (separate approval)"]
  end
  PRC --> REV
  DRAFT -. "target (EI07)" .-> VAL
  VEND --> MIR
  REV --> VAL
  VAL --> TOOLS
  TOOLS --> VAL
  VAL --> BUN
  BUN -- "EC03" --> GATE
  GATE -. "candidate outputs" .-> REL
  REL -. "signed release" .-> FAC
```

Boundaries:

1. **Contributor to repository**: pull requests are reviewed under [CODEOWNERS](../../CODEOWNERS) and tested by `.github/workflows/ci.yml`.
2. **Vendor sources to mirror**: only licence-permitted files whose bytes match recorded digests enter `boards/cad/` (`tools/devboard_cad/mirror.py`).
3. **Validator to external tools**: tools run as separate processes in a workspace with declared inputs and a timeout (`tools/ecad_validation/adapters/process.py`).
4. **Producer to consumer**: this repository produces evidence; ebuild decides authorization (ADR-205). Evidence production needs no authorization, and an evidence bundle is not an authorization.
5. **Local maintainer machine to repository**: board outputs built locally are committed with their `build-report.json`.

### Zones this repository runs in or feeds

ADR-207 defines zones Z0 to Z6 ([glossary](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/glossary.md)). `diagrams/04-hardware-authorization.mmd` shows the engineering side (draft, validation workspace, gate, signing, factory approval); `diagrams/06-runtime.mmd` shows the runtime zones of a device and gateway.

| Zone | Relation to this repository | Basis |
| --- | --- | --- |
| Z5 engineering, CI, simulation and offline signing | All repository code and CI run here: the hardware validation workspace (diagram 04 node `CHECK`) and its receipts (node `RECEIPT`) | end-to-end-flow.md cross-stage authority table, row "Hardware validation workspace" |
| Z5 isolated release signing | Receives candidate evidence (flow F24); not held here | end-to-end-flow.md, row "Release signing" |
| Z4 factory sub-role | Uses fixtures and assembly data this repository is to define (stage 8, flow F27) | ADR-206 decision 1; end-to-end-flow.md stage 8 |
| Z1 identity, policy, keys and audit | Enrolment target of flow F27; nothing held here | end-to-end-flow.md, row "Identity enrolment" |
| Z0 device controller and protection | Hardware of devices built from board designs here, including any independent protection path (flow F03; diagram 06 node `LIM`) | ADR-207 decision 2; register HW22, V1021 |
| Z2, Z3, Z6 | None | No repository code runs on gateways, workers or fleet services |

The eRadar360 app sources (`eRadar360_CAD_Design/mobile/`) would run on phones, which ADR-207 places in no zone; no workflow builds them.

## Identities, keys and signing

- This repository holds no signing keys and produces no signatures. Receipts and bundles are bound by SHA-256 digests and canonical JSON (`tools/ecad_validation/hashing.py`, contract document "Evidence and reproducibility").
- Per ADR-205 and architecture.md §4.1: a hash proves identity and integrity, not producer authority. Release also checks authenticated source, approved review and rights. A generator authorization is not a release signature, factory permission or device activation.
- GitHub releases are created by the `release` job in `.github/workflows/ci.yml` with the workflow token (`permissions: contents: write` on that job, tag pushes only).
- Signing, when it exists, happens in an allowlisted `release.yml` on tag push and never in a pull-request run; signing identities are not available to pull-request CI (ADR-205 decision 8).

## Supply-chain controls

- Exact pins with declared licences for the CAD dependency set (`tools/constraints-cad.txt`, `tools/requirements-cad.txt`).
- Tool versions recorded in every receipt (contract document; adapters).
- Dependabot updates for GitHub Actions (`.github/dependabot.yml`).
- The organisation linked-issue reusable workflow is referenced by commit SHA (`.github/workflows/linked-issue.yml`).
- OpenSSF Scorecard (`.github/workflows/scorecard.yml`) and CodeQL analysis of workflow files (`.github/workflows/codeql.yml`).
- Third-party CAD enters only through the licence-first, digest-checked mirror, with a CI check (`.github/workflows/devboard-cad.yml`, `mirror.py check`).

## Controls present today

| Control | Path |
| --- | --- |
| Private vulnerability disclosure channel and response targets | [SECURITY.md](../../SECURITY.md) |
| Secure engineering standard for changes | [SECURITY-STANDARDS.md](../../SECURITY-STANDARDS.md) |
| Default reviewers for every path | [CODEOWNERS](../../CODEOWNERS) |
| Linked-issue policy on pull requests | `.github/workflows/linked-issue.yml` |
| Declared `permissions` blocks in workflow files | `.github/workflows/` (for example `codeql.yml`, `scorecard.yml`, `linked-issue.yml`) |
| Hash-bound evidence, unknown-field rejection, independent bundle re-verification | `tools/ecad_validation/hashing.py`, `tools/ecad_validation/evidence.py` (`verify_bundle`), `schemas/hardware-validation/v1/common.schema.json` |
| Clean pinned source required at V0 (`v0.pinned-clean-source`) | `tools/ecad_validation/engine.py` |
| Fail-closed verdict aggregation; baselines never waive | `tools/ecad_validation/policy.py`, `tools/ecad_validation/evidence.py`, contract document |
| External tools run with argument vectors, per-run workspaces, timeouts and output caps | `tools/ecad_validation/adapters/process.py` |
| Repository-relative evidence paths only | Contract document "Evidence and reproducibility"; `tools/ecad_validation/adapters/process.py` (`relative_input_path`) |
| Licence-first, digest-checked vendor CAD mirror with attribution | `tools/devboard_cad/mirror.py`, `boards/cad/*/*/ATTRIBUTION.md` |
| Rights notice for original boards | [boards/eos/README.md](../../boards/eos/README.md#licence), `boards/eos/*/LICENSE.txt` |

Whether repository settings enforce code-owner review or branch protection is not verified here; those settings are not in the repository.

## Forbidden flows to deny

The baseline [flow matrix](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/baseline/flow-matrix.csv) lists seven forbidden flows. Each row below states what the design requires of this repository as a control; none of these rows describes a weakness.

| Flow | Forbidden path (as printed) | Applies here because | Required control | Control present today |
| --- | --- | --- | --- | --- |
| flow F31 | Z5 coding agent/CI identity to Z5 production signing key; negative acceptance "attempt self-sign/self-approve rejected" | Repository CI and contributor agents run in Z5 | Pull-request CI and agent identities never hold or reach a production signing key; signing lanes run only in allowlisted workflows and signing identities are not available to pull-request CI (ADR-205 decisions 8 and 9; architecture.md §6.1) | No signing key or signing step exists in `.github/workflows/`; the `release` job of `ci.yml` has `contents: write` only and runs only on `v*` tags |
| flow F28 | Z3 any to Z0 output/driver; "direct access negative test" | Board designs define the Z0 output stage of future devices | Board facts and HSI (EC04) make the controller the single output owner; no design artefact here grants a Z3 path to outputs (ADR-207 decision 2) | Not applicable to repository code; no HSI exists yet |
| flow F32 | Z6 cloud/fleet to Z0 actuator; "remote command bypass fails" | As flow F28 | As flow F28; any independent protection path (flow F03) is recorded per board where a product requires it (register HW22, V1021) | Not applicable to repository code |
| flow F34 | MQTT any topic to Z0 raw actuation; "broker ACK/retained command not permission" | As flow F28 | As flow F28 | Not applicable to repository code |
| flow F29 | Z3 any to Z1 key export/audit delete | Factory fixtures defined here must not export device keys (flow F27 is the only permitted factory path) | Fixture definitions carry no key material and no export step; enrolment keys stay with the Z1 authority (ADR-205 decision 1; EI10) | No fixture definitions exist |
| flow F30 | Z2 ordinary/Z3 any to Z4 activation/slot write | Programming paths described in board bring-up text | Programming instructions and fixtures route through the single programming owner with target-ID readback, a pinned artifact digest and operator confirmation (ADR-205 decision 6; EI10, EI21, EC09) | Bring-up text only (for example `boards/eos/eos-learn-rp2350/README.md`) |
| flow F33 | Z3 model worker to arbitrary network/device node | None | Not applicable | No model worker in this repository |

## Controls the design requires

These are design requirements, phrased generically. They come from ADR-205, ADR-207 and the backlog.

- **Consumer recomputation and binding**: the gate binds canonical repository identity, full commit, contract version, schema-set and receipt-schema digests, product bundle and receipt digests, product ID and scope, and re-verifies on materialization and before promotion (ADR-205 decisions 3 and 4; EB:B02a).
- **Rights as a hard gate**: every design carries a rights label; designs not marked redistributable are view-only and never offered as remixable templates; proprietary PDK, IP and board files stay in restricted stores (ADR-205 decision 5; architecture.md §4.1 "Rights"; EI03; EB:B02b).
- **Four separate stores**: untrusted preview, validation-owned inputs and outputs, protected generation staging, production artifact store (architecture.md §4.1; EI07).
- **Separated authorities**: drafting, evidence, protected generation, release signing, manufacturing and field installation are distinct; no autonomous agent invokes an irreversible operation; factory steps check target identity, fixture, maintenance mode, operator and exact artifact (ADR-205 decisions 1 and 9; EI10).
- **Trust zones**: the validation workspace stays in Z5; factory use in Z4; keys and identity in Z1 (ADR-207). The forbidden flows above are denied as stated in their rows.
- **CI governance**: only allowlisted workflow files, the workflow guard, and pull-request CI after an approving review; signing only in `release.yml` on tag push (architecture.md §6.1; ADR-205 decision 8).
- **Release evidence**: checksums, SBOM and provenance through the reusable SBOM workflow (end-to-end flow stage 7).
- **Profile admission**: a component enters a profile only after it passes the G0 admission checks (diagram 08 node `E0`).

```mermaid
flowchart TD
  DRAFT["Untrusted draft or existing source"] --> CHECK["Hardware owner: validation workspace (this repository)"]
  CHECK --> RECEIPT["Immutable bundle, exact V0-V4 results and evidence"]
  RECEIPT --> GATE{"EB:B02a HardwareGenerationGate: requested ID matches pinned bundle, digests match, all required PASS?"}
  GATE -->|"No"| DENY["Deny: no protected callback, output or cache restore"]
  GATE -->|"Yes"| RIGHT{"EB:B02b: rights, scope and execution permission valid per EI03?"}
  RIGHT -->|"No"| DENY
  RIGHT -->|"Yes"| STAGE["Authorized isolated candidate generation"]
  STAGE --> SIGN{"Independent product release policy passes?"}
  SIGN -->|"No"| LAB["Candidate only"]
  SIGN -->|"Yes"| PKG["Signed release manifest; separate factory approval"]
```

The diagram above is **target** state, adapted from architecture.md §4.1. Only the first two boxes are implemented in this repository today.

## Current state

- The repository is a Z5 evidence producer with hash-bound receipts and an independent verifier; it holds no keys and signs nothing (paths above).
- Rights are documented in prose for `boards/eos/` and enforced by licence records for `boards/cad/`; no machine-readable rights label exists per product design (`schemas/hardware-validation/v1/`).
- No preview, staging or production store is defined; outputs go to any `--output` directory (`tools/ecad_validation/cli.py`).
- Of the forbidden flows, only flow F31 bears on repository code, and no signing key or signing step exists to deny; the others bear on board designs and fixtures that do not yet carry the records the design asks for (HSI, protection path, fixture definitions).

## Target state (v10.2.1)

- Ratify ADR-205 and ADR-206 and reference ADR-208 and ADR-209 in a local `decisions/` directory (EI17, issue #151).
- Machine-readable rights and generation-scope labels per design, consumed by ebuild (EI03, EB:B02b).
- A defined hardware validation workspace with the four separate stores (EI07).
- Fixtures and assembly data handed to the factory role only under the separated authority model (EI10).
- Workflows consolidated onto the allowlist with guard and approval gate, and a release lane with checksums, SBOM and provenance.

## Gaps

These are design-flow gaps, not security findings.

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| No machine-readable rights label per design | `schemas/hardware-validation/v1/`; [boards/eos/README.md](../../boards/eos/README.md#licence) is prose | EI03 ([#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150)) |
| No defined separation of preview, validation, staging and production stores | `tools/ecad_validation/cli.py` (`--output`) | EI07 ([EoStudio#149](https://github.com/embeddedos-org/EoStudio/issues/149)) |
| Workflow files not yet consolidated onto the organisation allowlist | `.github/workflows/` (ten files) | [#146](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/146) |
| No release lane producing checksums, SBOM or provenance | `.github/workflows/ci.yml` job `release` | [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) |
| ADR-205 and ADR-206 not ratified locally | No `decisions/` directory | EI17 ([ebuild#571](https://github.com/embeddedos-org/ebuild/issues/571)); [#151](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/151) |
| Board designs carry no record of the Z0 independent protection path (flow F03) that the forbidden flows F28, F32 and F34 rely on at device level | Forbidden-flows table above; register HW22, V1021 | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) (part of the register-allocation gap in the [README](README.md#gaps)) |
| The eRadar360 phone apps would run in no ADR-207 zone, and the design places them nowhere | `eRadar360_CAD_Design/mobile/` | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) (app-placement gap in [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md#gaps)) |
