# ePhysicalAI-PCB-Hardware-Designs: Execution flow

- Status: Proposed
- Last verified against: master at 61efb07
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Entry points

All entry points are command-line Python scripts run from the repository root. There is no service, daemon, boot path or library API.

| Entry point | Defined in | What it does |
| --- | --- | --- |
| `python3 tools/validate_products.py discover [--write]` | `tools/ecad_validation/cli.py` (`_cmd_discover`) | Derives the product inventory from `e*_CAD_Design/` and `future_designs/`; `--write` updates `tools/catalog/product_inventory.json` |
| `python3 tools/validate_products.py capabilities` | `tools/ecad_validation/cli.py` (`_cmd_capabilities`) | Reports which external tools are available, with version and reason |
| `python3 tools/validate_products.py validate (--all \| --product ID) --output DIR [--mode evidence\|gate] [--render]` | `tools/ecad_validation/cli.py` (`_cmd_validate`) | Reconciles the inventory, runs V0-V4, writes the bundle |
| `python3 tools/validate_products.py verify-bundle DIR/bundle.json` | `tools/ecad_validation/cli.py` (`_cmd_verify`) | Re-checks digests, sizes and references and recomputes receipt decisions (`tools/ecad_validation/evidence.py`, `verify_bundle`) |
| `python3 tools/validate_products.py [--run] [--show-known] [division ...]` | `tools/validate_products.py` (`main`) | Legacy structural and arithmetic checks with baseline |
| `python3 tools/cad_dataset.py build \| check \| validate ITEM [--output DIR]` | `tools/ecad_model/cli.py` | Builds derived files, checks they reproduce, runs V0-V4 for a dataset item |
| `python3 tools/generate_products.py [--division D] [--check]` | `tools/generate_products.py` | Renders catalog products; `--check` reports drift without writing |
| `python3 tools/eos_boards/build.py BOARD [--place-only]` | `tools/eos_boards/build.py` | Schematic, placement, routing, finish, DRC and repair rounds, fabrication export |
| `python3 tools/devboard_cad/mirror.py check`, `validate_records.py [--revalidate]` | `tools/devboard_cad/` | Mirror integrity and licence check; record validation and vendor re-fetch |
| `python3 run_all_tests.py` | `run_all_tests.py` | Runs `pytest tests -v` and returns its exit status |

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
| `ci.yml` | push to `master` and `develop`, `v*` tags, pull requests to `master` | `test` (3 OS x 3 Python; ruff and mypy marked `continue-on-error: true`; full pytest), `validation-evidence` (full inventory, evidence mode, `verify-bundle`, artifact upload), `hdl`, `spice`, `cad-dataset` (tool installed, skip is a failure, dataset `check` and `validate`), `release` (on `v*` tags after `test` and `validation-evidence`; GitHub release with generated notes) | Yes |
| `codeql.yml` | push, pull request, weekly | CodeQL analysis of workflow files | Yes |
| `scorecard.yml` | weekly, push to default branch, dispatch | OpenSSF Scorecard with SARIF upload | Yes |
| `devboard-cad.yml` | path-filtered push and pull request, weekly, dispatch | Offline record validation and mirror check; vendor URL re-fetch and drift report | No |
| `book-build.yml` | `docs/book/**` changes, tags, releases, dispatch | Book PDF; updates the `dev-latest` pre-release on push to `master` | No |
| `video-build.yml` | `promo/**` changes, releases, dispatch | Promotional video; attaches it to a published release | No |
| `deploy-pages.yml` | `docs/site/**` on `master`, dispatch | GitHub Pages deployment | No |
| `sync-release-branch.yml` | semantic-version tags | Moves the `release` branch to the tagged commit | No |
| `linked-issue.yml` | pull request events | Calls the organisation `linked-issue-policy.yml` reusable workflow | No |
| `auto-assign.yml` | pull request opened | Assigns the pull request | No |

The allowlist is `ci.yml`, `pr-policy.yml`, `codeql.yml`, `scorecard.yml`, `scheduled.yml`, `release.yml` and `docs.yml` (architecture.md §6.1, "CI rules for releases"). The latest `ci.yml` run on `master` for commit 61efb07 concluded `success` (observed with `gh run list` on 2026-12-15; this is an external observation, not a repository path).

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
```

## Place in the end-to-end flow

| Stage | Role of this repository | Current state |
| --- | --- | --- |
| Stage 3: Hardware design and validation | Owner of the registry, ECAD and MCAD generation, V0-V4 receipts and rights | Contract and producer exist; CI runs evidence mode only; no product eligible (EPHYS-003) |
| Stage 5: Verification | Hardware checks feed typed evidence (EC03 hardware receipts, ADR-208) | Receipts produced; simulators installed in dedicated CI jobs where a skip fails the job |
| Stage 8: Factory and provisioning | Fixtures and assembly data | Placement CSVs and Gerbers exist for original boards (for example `boards/eos/eos-learn-rp2350/fab/`); no fixture definitions or work-order data |

## Current state

- All entry points are local CLIs; CI runs the test suite, the evidence-mode inventory run and three dataset runs (`.github/workflows/ci.yml`).
- No CI job runs `validate --mode gate`, KiCad, the board builder or `generate_products.py --check` as a step; generator rendering is exercised by `tests/unit/test_product_data.py`.
- Releases are created by the `release` job in `ci.yml`; `book-build.yml` and `video-build.yml` also write release assets.
- Ten workflow files exist; seven are outside the organisation allowlist.

## Target state (v10.2.1)

- `ci.yml` gains a required gate job: `validate --mode gate --product <id>` for the selected product, with ERC, DRC and parity re-run from source by a pinned `kicad-cli` (end-to-end flow stage 3; architecture.md §12 `ci.yml:validate-gate`, proposed; EI03, EB:B08).
- Only allowlisted workflow files, the workflow guard, and pull-request CI after an approving review (architecture.md §6.1).
- One tag-triggered `release.yml` with a tag-equals-version check, a dry run, publishing only from a green run, checksums, SBOM and provenance; signing only on tag push, never in a pull-request run (end-to-end flow stage 7, ADR-205 decision 8).
- Datasheet claim lint before a product enters G0 (EI16).
- Stage 8 fixtures and assembly data under the separated factory authority (EI10, EC09 consumer side).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| No gate-mode job; the CI validation run uses `--mode evidence` | `.github/workflows/ci.yml` job `validation-evidence` | EI03 ([#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150)) |
| Seven workflow files outside the allowlist (`auto-assign.yml`, `book-build.yml`, `deploy-pages.yml`, `devboard-cad.yml`, `linked-issue.yml`, `sync-release-branch.yml`, `video-build.yml`) | `.github/workflows/` | [#146](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/146) |
| Release objects are created by three workflows; no `release.yml` with tag-equals-version check, checksums, SBOM or provenance | `ci.yml` job `release`; `book-build.yml`; `video-build.yml` | [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) |
| ruff and mypy steps are non-blocking | `.github/workflows/ci.yml` (`continue-on-error: true`) | EI18 ([.github#58](https://github.com/embeddedos-org/.github/issues/58)) |
| No datasheet claim lint step | No such step in `.github/workflows/` | EI16 ([.github#57](https://github.com/embeddedos-org/.github/issues/57)) |
| No factory fixture or assembly-data definitions for stage 8 | No fixture files or schema in the tree | EI10 ([eSec#22](https://github.com/embeddedos-org/eSec/issues/22)) |
