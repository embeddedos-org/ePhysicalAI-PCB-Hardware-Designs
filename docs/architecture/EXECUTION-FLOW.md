# ePhysicalAI-PCB-Hardware-Designs: Execution flow

- Status: Proposed
- Last verified against: master at 61efb07
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Entry points

All entry points are command-line programs run from the repository root. There is no service, daemon, boot path or library API. The eRadar360 apps (`eRadar360_CAD_Design/mobile/`) have their own entry points (`flutter_app/lib/main.dart`, `react_native_app/App.tsx`), which no workflow builds or runs.

| Entry point | Defined in | What it does |
| --- | --- | --- |
| `python3 tools/validate_products.py discover [--write]` | `tools/ecad_validation/cli.py` (`_cmd_discover`) | Derives the product inventory from `e*_CAD_Design/` and `future_designs/`; `--write` updates `tools/catalog/product_inventory.json` |
| `python3 tools/validate_products.py capabilities` | `tools/ecad_validation/cli.py` (`_cmd_capabilities`) | Reports which external tools are available, with version and reason (`detect_capabilities`) |
| `python3 tools/validate_products.py validate (--all \| --product ID) --output DIR [--mode evidence\|gate] [--render]` | `tools/ecad_validation/cli.py` (`_cmd_validate`) | Reconciles the inventory, runs V0-V4, writes the bundle |
| `python3 tools/validate_products.py verify-bundle DIR/bundle.json` | `tools/ecad_validation/cli.py` (`_cmd_verify`) | Re-checks digests, sizes and references and recomputes receipt decisions (`tools/ecad_validation/evidence.py`, `verify_bundle`) |
| `python3 tools/validate_products.py [--run] [--show-known] [division ...]` | `tools/validate_products.py` (`main`) | Legacy structural and arithmetic checks with baseline |
| `python3 tools/cad_dataset.py build \| check \| validate ITEM [--output DIR]` | `tools/ecad_model/cli.py` | Builds derived files, checks they reproduce, runs V0-V4 for a dataset item |
| `python3 tools/generate_products.py [--division D] [--check] [--quiet] [--coverage]` | `tools/generate_products.py` | Renders catalog products; `--check` reports drift without writing; `--coverage` reports taxonomy coverage |
| `python3 tools/eos_boards/build.py BOARD [--out DIR] [--passes N] [--place-only]` | `tools/eos_boards/build.py` | Schematic, placement, routing, finish, DRC and repair rounds, fabrication export |
| `python3 tools/eos_boards/metrics.py BOARD_DIR` | `tools/eos_boards/metrics.py` | Fabrication numbers read from built files, no KiCad needed |
| `python3 tools/devboard_cad/mirror.py index \| build \| check` | `tools/devboard_cad/mirror.py` | List CAD files at pinned commits; copy redistributable files; check mirror completeness, digests and licences |
| `python3 tools/devboard_cad/validate_records.py [--revalidate]` | `tools/devboard_cad/validate_records.py` | Offline record validation; networked re-fetch with drift report |
| `python3 tools/devboard_cad/verify.py verify [RECORDS] [--apply] [--offline]` | `tools/devboard_cad/verify.py` | Fetch and content-check the URLs in records |
| `python3 tools/devboard_cad/query.py list \| with FORMATS \| full-stack \| commercial-reuse \| mechanical \| open-electrical` | `tools/devboard_cad/query.py` | Query the record database (unknown never matches) |
| `python3 eRadar360_CAD_Design/simulation/ebuild/eradar360_ebuild_sim.py --scenarios all` | that file | Five eRadar360 scenarios; writes a JSON report |
| `python3 eRadar360_CAD_Design/simulation/factory_test/eradar360_factory_test.py --demo` | that file | Factory-test report from simulated measurements. `--serial` and `--device-id` are documented for a physical device, but the script never opens the port and simulates the measurements in both modes |
| `python3 run_all_tests.py` | `run_all_tests.py` | Runs `pytest tests -v` and returns its exit status |
| `python3 tests/mutation/run_mutations.py` | that file | Mutation suite for the dataset pipeline; not run by any workflow |

## Main sequences

V0-V4 product validation (`validate`):

```mermaid
sequenceDiagram
  participant U as Maintainer or CI
  participant CLI as ecad_validation cli.py
  participant DIS as discovery.py
  participant ENG as engine.py
  participant ADP as adapters (process.py)
  participant EVI as evidence.py
  U->>CLI: validate --all --output DIR --mode evidence
  CLI->>DIS: load_inventory and reconcile_inventory
  alt inventory drift
    DIS-->>CLI: drift findings
    CLI-->>U: exit 2
  end
  CLI->>ENG: validate_repository(entries)
  ENG->>ENG: repository_state: commit and dirty flag
  loop each product
    ENG->>ENG: V0 schema, V1 sanity, V2 invariants
    ENG->>ADP: V3 golden and V4 corner cases
    ADP-->>ENG: execution status, outputs, tool version
  end
  ENG-->>CLI: RepositoryRunResult
  CLI->>EVI: write_bundle(root, DIR, result)
  EVI-->>CLI: bundle.json path
  CLI-->>U: summary JSON, exit 0, 1 or 2
```

CAD dataset item (`cad_dataset.py validate`), from `tools/ecad_model/dataset.py` and [docs/cad-dataset-engineering-model-v1.md](../cad-dataset-engineering-model-v1.md):

```mermaid
sequenceDiagram
  participant U as Maintainer or CI
  participant DS as dataset.py
  participant DOM as domain adapter (REGISTRY)
  participant CAS as ecad_validation cases.py
  participant SIM as simulator (MuJoCo, ngspice or Icarus)
  U->>DS: validate ITEM --output DIR
  DS->>DS: repository_state, input hash_tree, integrity and reproducibility checks
  DS->>DOM: extract and write_models (primary domain only)
  DOM-->>DS: engineering model, derived files
  DS->>CAS: V3 golden and V4 corner cases
  CAS->>SIM: run through process.py
  SIM-->>CAS: metrics or execution status
  CAS-->>DS: check results
  DS->>DS: write receipt.json and evidence index
  DS->>DS: build_results: results.json and report
  DS-->>U: exit 0 (run completed), 3 (results failed), 1 (no receipt)
```

EoS original board build (`tools/eos_boards/build.py`), as described in [tools/eos_boards/README.md](../../tools/eos_boards/README.md):

```mermaid
sequenceDiagram
  participant M as Maintainer (local machine)
  participant B as build.py
  participant K as kicad-cli and pcbnew (KiCad 10)
  participant F as Freerouting 2.4.1
  M->>B: build.py BOARD
  B->>K: write schematic, sch erc must report 0 violations
  B->>B: pcb_build.py place: footprints, outline, rules, DSN
  B->>F: route DSN (up to three runs)
  F-->>B: routes
  B->>B: pcb_build.py finish: pours, stitching
  loop up to six repair rounds
    B->>K: pcb drc --schematic-parity
    K-->>B: violations and unconnected items
    B->>B: ripup or repair
  end
  B-->>M: boards/eos/BOARD with build-report.json
```

## Build, test and release flow

| Workflow | Trigger | Jobs and effect | On the organisation allowlist |
| --- | --- | --- | --- |
| `ci.yml` | push to `master` and `develop`, `v*` tags, pull requests to `master` | `test`, `validation-evidence`, `hdl`, `spice`, `cad-dataset`, `release` (details below) | Yes |
| `codeql.yml` | push and pull request to `master`, `main`, `develop`; weekly | CodeQL analysis of workflow files | Yes |
| `scorecard.yml` | weekly, push to default branch, dispatch | OpenSSF Scorecard with SARIF upload | Yes |
| `devboard-cad.yml` | path-filtered push and pull request, weekly, dispatch | `validate` (offline, blocking): `validate_records.py`, `mirror.py check`, three dev-board test files; `revalidate` (scheduled or dispatch, `continue-on-error: true`): vendor URL re-fetch and drift report | No |
| `book-build.yml` | `docs/book/**` changes, tags, releases, dispatch | Book PDF with pandoc 3.6.1; updates the `dev-latest` pre-release on push to `master` | No |
| `video-build.yml` | `promo/**` changes, releases, dispatch | Promotional video with manim 0.18.1 and ffmpeg; attaches it to a published release | No |
| `deploy-pages.yml` | `docs/site/**` on `master`, dispatch | GitHub Pages deployment | No |
| `sync-release-branch.yml` | semantic-version tags | Moves the `release` branch to the tagged commit | No |
| `linked-issue.yml` | pull request events | Calls the organisation `linked-issue-policy.yml` reusable workflow | No |
| `auto-assign.yml` | pull request opened | Assigns the pull request | No |

`ci.yml` jobs and the commands they run (`.github/workflows/ci.yml`):

| Job | Runner | Commands | Notes |
| --- | --- | --- | --- |
| `test` | 3 OS (`ubuntu-22.04`, `macos-latest`, `windows-2022`) x Python 3.10, 3.11, 3.12 | `pip install -r tools/requirements.txt pytest mypy ruff`; `ruff check . --select=E,F,W --ignore=E501`; `mypy . --ignore-missing-imports --no-strict-optional`; `python run_all_tests.py --tb=short` | ruff and mypy steps have `continue-on-error: true` |
| `validation-evidence` | `ubuntu-22.04`, Python 3.12 | `validate_products.py validate --all --output validation-output --mode evidence`; `validate_products.py verify-bundle validation-output/bundle.json`; upload `ecad-validation-<sha>` | Evidence mode exits 0 whatever the verdicts |
| `hdl` | `ubuntu-22.04`, `ECAD_REQUIRE_HDL_TOOLS=1` | `apt-get install iverilog`; `run_all_tests.py`; `cad_dataset.py check datasets/cad/uart_loopback_001`; `cad_dataset.py validate ...`; upload `digital-dataset-<sha>` | A skipped HDL test fails the job |
| `spice` | `ubuntu-22.04`, `ECAD_REQUIRE_SPICE_TOOLS=1` | `apt-get install ngspice`; `run_all_tests.py`; `cad_dataset.py check datasets/cad/servo_supply_001`; `validate`; upload `electrical-dataset-<sha>` | ngspice version printed, not pinned |
| `cad-dataset` | `ubuntu-22.04`, `ECAD_REQUIRE_CAD_TOOLS=1` | `apt-get install libgl1`; `pip install -r tools/requirements.txt -r tools/requirements-cad.txt` with `tools/constraints-cad.txt`; `run_all_tests.py`; `cad_dataset.py check datasets/cad/robotic_joint_001`; `validate`; upload `cad-dataset-<sha>` | Exact CAD pins |
| `release` | `ubuntu-22.04`, on `refs/tags/v*` after `test` and `validation-evidence` | `softprops/action-gh-release@v2` with `generate_release_notes: true`; `permissions: contents: write` | No checksums, SBOM or provenance |

The allowlist is `ci.yml`, `pr-policy.yml`, `codeql.yml`, `scorecard.yml`, `scheduled.yml`, `release.yml` and `docs.yml` (architecture.md §6.1, "CI rules for releases"). The latest `ci.yml` run on `master` for commit 61efb07 concluded `success` (observed with `gh run list` on 2026-12-15 during the first pass; an external observation, not a repository path).

```mermaid
flowchart LR
  PR["Pull request to master"] --> CI["ci.yml: test, validation-evidence, hdl, spice, cad-dataset"]
  PUSH["Push to master"] --> CI
  TAG["Tag v*"] --> CI
  CI -- "test and validation-evidence green" --> REL["ci.yml release job: GitHub release"]
  TAG --> SYNC["sync-release-branch.yml"]
  RELEV["Release published"] --> VID["video-build.yml attaches video"]
  PUSH --> BOOK["book-build.yml: dev-latest pre-release"]
  CI --> ART["Actions artifacts: V0-V4 evidence"]
  PR --> DEV["devboard-cad.yml validate (path-filtered)"]
```

Not run by any workflow: `validate --mode gate`, KiCad, the board builder, `generate_products.py --check` as a step (generator rendering is exercised by `tests/unit/test_product_data.py`), `tests/mutation/run_mutations.py`, the eRadar360 app tests, and coverage measurement (`codecov.yml` sets a 100 % target; no workflow uploads coverage).

## Place in the end-to-end flow

| Stage | Role of this repository | Current state |
| --- | --- | --- |
| Stage 2: Engineering plan | Not an owner; supplies the pinned V0-V4 bundle reference that a plan uses when hardware-derived outputs are requested | Bundles produced but none eligible and none pinned by a plan; inventory committed (`tools/catalog/product_inventory.json`); no rights labels (EI03) |
| Stage 3: Hardware design and validation | Owner of the registry, ECAD and MCAD generation, V0-V4 receipts and rights | Contract and producer exist; CI runs evidence mode only; no product eligible (EPHYS-003) |
| Stage 5: Verification | Hardware checks feed typed evidence (EC03 hardware receipts, ADR-208) | Receipts produced; simulators installed in dedicated CI jobs where a skip fails the job |
| Stage 7: Release | Component release of this repository (EC07) | GitHub releases from three workflows; no release lane (EI27) |
| Stage 8: Factory and provisioning | Fixtures and assembly data | Placement CSVs and Gerbers exist for original boards (for example `boards/eos/eos-learn-rp2350/fab/`); no fixture definitions or work-order data |

### Build DAG (diagram 05)

`diagrams/05-build-dag.mmd` puts hardware on two paths: `RES` resolves to `HSI` ("Pinned HSI and board bindings"), which feeds `FW` (firmware native build) and `HGG` ("Verified V0-V4 bundle + HardwareGenerationGate"), which feeds `CAD` ("Approved hardware + enclosure exports") and then `VERIFY`.

```mermaid
flowchart LR
  RES["RES: resolve project, target, lock"] --> HSI["HSI: pinned HSI and board bindings (not produced here)"]
  HSI --> FW["FW: firmware build (eos, ebuild)"]
  HSI --> HGG["HGG: verified V0-V4 bundle (producer here) + gate (ebuild)"]
  HGG --> CAD["CAD: approved hardware and enclosure exports (EB:B08, EB:B09)"]
  CAD --> VERIFY["VERIFY: test suites and manifests"]
  BUNDLE["tools/ecad_validation bundle (exists)"] -.-> HGG
  BOARDS["boards/eos fab outputs (not gate-approved)"] -.-> CAD
```

This repository is the producer behind `HSI` (with epu and eFPGA, EC04) and behind the bundle half of `HGG`. Today `HSI` has no producer, so the `FW` and `HGG` edges from it carry nothing; the bundle exists but no ebuild entry point consumes it (EB:B02a, EB:B02b); `boards/eos/*/fab/` outputs exist but were not generated behind the gate.

### Update and feedback loop (diagram 07)

In `diagrams/07-update-feedback.mmd` this repository appears at `TEST` ("Build, affected tests and evidence in allowlisted workflows"): a hardware change enters through an issue and a revised plan, and its evidence must come from allowlisted workflows. `ci.yml` qualifies; `devboard-cad.yml` and the other six workflows do not (#146). Receipt invalidation on change (architecture.md §4.1 "Binding") is the hardware form of this loop; today a change produces a new bundle in a new output directory, and nothing marks an older bundle stale. The device-side nodes (`STAGE`, `COMP`, `TRIAL`, `COMMIT`, `REC`) are not applicable.

### Qualification lanes (diagram 08)

| Lane node in `diagrams/08-qualification-lanes.mmd` | What it needs from this repository | State |
| --- | --- | --- |
| `E0` (G0: inventory, contracts, ownership, claims EI16) | Inventory, claim lint, one product at gate-mode PASS (architecture.md G0 row) | Inventory exists; no claim lint; 0 products pass |
| `R03` (EI03 hardware rights and scope) | Rights label per design | Not started (#150) |
| `B2B` (EB:B02b) | Bundle with rights and scope fields | Bundle without rights fields |
| `B3` (EB:B08 schematic evidence) | AutoSchematic with ERC and parity in CI | Not started (#148) |
| `B4` (EB:B09 and EB:B10) | Enclosure from PCB geometry | Not started (#149) |
| `E1` (G1-G2 real device, boot, storage, control) | Board facts, HSI, protection record for the reference product | Not started; EnviroSense not in the inventory (OD-6) |
| `X` (X1-X4 research) | Validation fixtures only (RTL) and research boards | `rtl/`; `boards/eos/eos-epu-up5k/` (design only) |

## Current state

- All entry points are local CLIs; CI runs the test suite, the evidence-mode inventory run and three dataset runs (`.github/workflows/ci.yml`), plus the dev-board record and mirror checks (`.github/workflows/devboard-cad.yml`).
- No CI job runs `validate --mode gate`, KiCad, the board builder, `generate_products.py --check`, the mutation suite or the eRadar360 app tests.
- Releases are created by the `release` job in `ci.yml`; `book-build.yml` and `video-build.yml` also write release assets.
- Ten workflow files exist; seven are outside the organisation allowlist.
- In the build DAG this repository produces the bundle behind `HGG`; it produces nothing behind `HSI` or an approved `CAD` export.

## Target state (v10.2.1)

- `ci.yml` gains a required gate job: `validate --mode gate --product <id>` for the selected product, with ERC, DRC and parity re-run from source by a pinned `kicad-cli` (end-to-end flow stage 3; architecture.md §12 `ci.yml:validate-gate`, proposed; EI03, EB:B08).
- Only allowlisted workflow files, the workflow guard, and pull-request CI after an approving review (architecture.md §6.1).
- One tag-triggered `release.yml` with a tag-equals-version check, a dry run, publishing only from a green run, checksums, SBOM, provenance and an EC07 manifest; signing only on tag push, never in a pull-request run (end-to-end flow stage 7, ADR-205 decision 8, EI27).
- Datasheet claim lint before a product enters G0 (EI16).
- HSI and board bindings produced for the build DAG `HSI` node (EC04, EI13) and a board ID per board (EI34).
- Stage 8 fixtures and assembly data under the separated factory authority (EI10, EC09 consumer side).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| No gate-mode job; the CI validation run uses `--mode evidence` | `.github/workflows/ci.yml` job `validation-evidence` | EI03 ([#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150)) |
| Seven workflow files outside the allowlist (`auto-assign.yml`, `book-build.yml`, `deploy-pages.yml`, `devboard-cad.yml`, `linked-issue.yml`, `sync-release-branch.yml`, `video-build.yml`) | `.github/workflows/` | [#146](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/146) |
| Release objects are created by three workflows; no `release.yml` with tag-equals-version check, checksums, SBOM or provenance | `ci.yml` job `release`; `book-build.yml`; `video-build.yml` | [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154); EI27 ([.github#60](https://github.com/embeddedos-org/.github/issues/60)) |
| ruff and mypy steps are non-blocking | `.github/workflows/ci.yml` (`continue-on-error: true`) | EI18 ([.github#58](https://github.com/embeddedos-org/.github/issues/58)) |
| No datasheet claim lint step | No such step in `.github/workflows/` | EI16 ([.github#57](https://github.com/embeddedos-org/.github/issues/57)) |
| No factory fixture or assembly-data definitions for stage 8 | No fixture files or schema in the tree | EI10 ([eSec#22](https://github.com/embeddedos-org/eSec/issues/22)) |
| Nothing produces the build-DAG `HSI` node | No HSI artifact | EI13 ([epu#3](https://github.com/embeddedos-org/epu/issues/3)) |
| No stale marking of earlier bundles when inputs change (diagram 07 loop) | `tools/ecad_validation/evidence.py` writes a new bundle per run only | EI07 ([EoStudio#149](https://github.com/embeddedos-org/EoStudio/issues/149)) (validation workspace) |
| `codecov.yml` sets a 100 % project and patch target that no workflow measures, and the eRadar360 app tests and mutation suite never run in CI | `codecov.yml`; no coverage or app-test step in `.github/workflows/` | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) (EI28 lists no task for this repository) |
