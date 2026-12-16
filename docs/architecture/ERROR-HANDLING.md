# ePhysicalAI-PCB-Hardware-Designs: Error handling

- Status: Proposed
- Last verified against: master at 61efb07
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Error model and codes

The V0-V4 producer has two separate axes per check, defined in `tools/ecad_validation/models.py` and in the [contract document](../hardware-validation-contract-v1.md#verdicts):

| Axis | Values |
| --- | --- |
| Execution status (`ExecutionStatus`) | `completed`, `skipped`, `unavailable`, `timed_out`, `crashed` |
| Verdict (`Verdict`) | `PASS`, `FAIL`, `WARNING`, `NOT_RUN`, `BLOCKED`, `INCONCLUSIVE` |

Every check also carries a reason code. Codes present in the code, grouped by where they arise:

| Source | Reason codes |
| --- | --- |
| `tools/ecad_validation/engine.py` (V0 to V2) | `REQUIRED_INPUT_MISSING`, `DATASHEET_MISSING`, `BOM_MISSING`, `SIMULATION_MODEL_MISSING`, `SIMULATION_TIMED_OUT`, `REQUIRED_CAPABILITY_UNAVAILABLE`, `SOURCE_TREE_DIRTY`, `SOURCE_REVISION_PINNED`, `SOURCE_MUTATED_DURING_VALIDATION`, `VALIDATION_INPUT_UNCHANGED`, `VALIDATION_FAILED`, `CHECK_PASSED` |
| `tools/ecad_validation/cases.py` (V3 and V4) | `GOLDEN_EVIDENCE_MISSING` and `CORNERS_EVIDENCE_MISSING` (built as `<DIRECTORY>_EVIDENCE_MISSING` when a product has no case manifest), `CASE_MANIFEST_INVALID`, `CASE_SCHEMA_INVALID`, `CASE_GATE_MISMATCH`, `CASE_MANIFEST_EMPTY`, `DUPLICATE_CASE_ID`, `CASE_REQUIREMENT_UNKNOWN`, `CASE_DOMAIN_INVALID`, `CASE_INPUTS_MISSING`, `CASE_INPUT_MISSING_OR_UNSAFE`, `CASE_CONFIGURATION_INVALID`, `GOLDEN_EXPECTATION_MISSING`, `GOLDEN_COMPARISON_PASSED`, `GOLDEN_COMPARISON_FAILED`, `GOLDEN_METRICS_INCONCLUSIVE`, `CORNER_LIMITS_MISSING`, `CORNER_LIMITS_PASSED`, `CORNER_LIMITS_FAILED`, `CORNER_METRICS_INCONCLUSIVE`, `TOOL_VERSION_UNAVAILABLE`, `ADAPTER_UNSUPPORTED`, `ADAPTER_EXECUTION_ERROR`, `CASE_INVALID` |
| `tools/ecad_validation/adapters/process.py` | `TOOL_TIMED_OUT`, `TOOL_EXECUTION_ERROR`, `TOOL_EXITED_ZERO`, `TOOL_EXITED_NONZERO`, `TOOL_NOT_INSTALLED` |
| `tools/ecad_validation/adapters/hdl.py` | `TOOL_NOT_INSTALLED`, `VVP_NOT_INSTALLED`, `RTL_INPUT_MISSING`, `RTL_INPUT_TOO_LARGE`, `RTL_ARGUMENTS_REFUSED`, `RTL_COMPILE_FAILED`, `RTL_PROGRAM_MISSING`, `RTL_EXECUTION_ERROR`, `RTL_EXECUTION_TIMED_OUT`, `RTL_TESTBENCH_PASSED`, `RTL_TESTBENCH_FAILED`, `OUTPUT_TRUNCATED`, `VERSION_PROBE_ERROR`, `VERSION_PROBE_EXIT_NONZERO`, `TOOL_UNAVAILABLE` |
| `tools/ecad_validation/adapters/ngspice.py` | `NETLIST_INPUT_MISSING`, `NETLIST_INPUT_TOO_LARGE`, `OUTPUT_TRUNCATED`, `TOOL_NOT_INSTALLED` |
| `tools/ecad_validation/adapters/python_control.py`, `mujoco.py` | `PYTHON_NOT_INSTALLED`, `MUJOCO_NOT_INSTALLED`, `METRICS_JSON_MISSING`, `METRICS_JSON_INVALID`, `MODEL_INPUT_MISSING` |
| `tools/ecad_validation/adapters/capabilities.py`, `kicad.py` | `TOOL_NOT_INSTALLED`, `VERSION_PROBE_TIMED_OUT`, `PCB_INPUT_MISSING` (KiCad case without a board file) |
| `tools/ecad_model/results.py`, `dataset.py` (dataset items) | `MISSING_REQUIRED_INPUT`, `DERIVED_MODEL_NOT_COMMITTED`, `REFERENCE_NOT_APPLICABLE`, `WITHIN_ILLUSTRATIVE_LIMIT` (decision of 2026-09-25 in [MEMORY.md](../../MEMORY.md)) |

Aggregation is fail-closed: `FAIL`, then `BLOCKED` (including a `WARNING` on a required gate), then `INCONCLUSIVE`, then `NOT_RUN`, then `PASS`; an empty set aggregates to `BLOCKED` (`tools/ecad_validation/evidence.py`, `_aggregate_verdict`; `ProductRunResult.overall_verdict` in `models.py`, where a missing gate also gives `BLOCKED`). `tools/ecad_validation/policy.py` lists `FAIL`, `WARNING`, `NOT_RUN`, `BLOCKED` and `INCONCLUSIVE` as `DENYING_VERDICTS`.

Other status vocabularies in the repository:

| Vocabulary | Values | Defined in |
| --- | --- | --- |
| Engineering-model value status | `MEASURED`, `SPECIFIED`, `DERIVED`, `SIMULATED`, `ESTIMATED`, `AI_ASSUMPTION`, `UNKNOWN`, `UNSPECIFIED`, `NOT_AVAILABLE`; the last three carry no value (`NULL_STATUSES`) and make a dependent check `BLOCKED` | `tools/ecad_model/quantity.py`, `tools/ecad_model/results.py` |
| Dataset domain status | `AVAILABLE` (primary domain with a registered adapter), `NOT_APPLICABLE` (adapter exists, not run for the item), `NOT_IMPLEMENTED` (no adapter) | `tools/ecad_model/domains/__init__.py` (`domain_status`) |
| Dev-board format availability | `true` (verified present), `false` (verified absent), `null` (unknown); unknown never matches a query | [docs/devboard-cad-database.md](../devboard-cad-database.md); `tools/devboard_cad/query.py` |
| Legacy validator finding | failure (unbaselined; fails the run), known (matched in `tools/product_baseline.json`; reported, tolerated), skip (check could not run, with reason) | `tools/validate_products.py` (`Result`) |
| Contributor verification states | `PASS`, `FAIL`, `NOT RUN`, `UNKNOWN` | [VERIFY.md](../../VERIFY.md) |

Exception types raised by the tools:

| Exception | Raised by | Meaning and handling |
| --- | --- | --- |
| `ValueError` (provenance) | `tools/ecad_validation/engine.py` (`repository_state`) | `git` unavailable, failed, timed out or returned a non-canonical commit; the run aborts |
| `ValueError` (output) | `tools/ecad_validation/evidence.py` (`write_bundle`), `tools/ecad_model/dataset.py` (`validate`) | Non-empty output directory, inventory digest changed during validation, or a cross-reference check failed; `validate` exits 2 |
| `CatalogError` | `tools/generate_products.py` | Catalog entry invalid; generation stops |
| `CadError` | `tools/cad_render.py` | Board geometry cannot be derived from the catalog entry |
| `UnsupportedFormat`, `ExtractionError` | `tools/ecad_model/importers/base.py` | CAD format not supported, or extraction refused |
| `NetlistRefused`, `HdlRefused` | `tools/ecad_model/spice.py`, `verilog.py` | Source outside the strict grammar; the item is refused rather than guessed |
| `MissingInput`, `ModelIncomplete` | `tools/ecad_model/quantity.py`, `mjcf.py` | A needed value is null (becomes `BLOCKED` `MISSING_REQUIRED_INPUT`), or the structure cannot be modelled (a design error) |
| `ReferenceBlocked` | `tools/ecad_model/requirements.py` | A closed-form reference cannot be computed from the model |
| `DomainNotImplemented` | `tools/ecad_model/domains/__init__.py` | No adapter for the requested domain |
| `ResultsNotWritten` | `tools/ecad_model/dataset.py` | Receipt written but `results.json` could not be built; `validate` exits 3 |
| `GitHubError` | `tools/devboard_cad/harvest_github.py` | Vendor repository query failed |

Process exit codes:

| Command | Exit codes | Source |
| --- | --- | --- |
| `validate_products.py validate` | 0: selection executed and bundle written (evidence mode), or every selected product eligible (gate mode); 1: selection incomplete, or gate mode with any ineligible product; 2: inventory drift, unknown product, or bundle write error (for example a non-empty output directory) | `tools/ecad_validation/cli.py`, `tools/ecad_validation/evidence.py` |
| `validate_products.py verify-bundle` | 0: verified; 1: any digest, size, reference or recomputation mismatch | `tools/ecad_validation/cli.py` |
| `validate_products.py` (legacy) | 0: no unbaselined finding; 1: otherwise | `tools/validate_products.py` docstring |
| `cad_dataset.py validate` | 0: run completed, whatever the verdicts; 3: receipt written but results generation failed; 1: no receipt; 2: usage error | `tools/ecad_model/cli.py` docstring |
| `cad_dataset.py check` | 1 if any recorded hash is wrong or a derived file no longer reproduces | `tools/ecad_model/cli.py` docstring |
| `eos_boards/build.py` | Stops with the failing step's exit code; ERC must report 0 violations; a `via_dangling` or silk finding on a generated line fails the build | [tools/eos_boards/README.md](../../tools/eos_boards/README.md) |
| `eradar360_factory_test.py` | 0: all tests passed; 1: any failed; 2: serial path missing without `--demo`. The codes are the same with and without `--demo`, and in both cases the measurements are simulated | script docstring; `run_test`, `main` |

```mermaid
flowchart TD
  RUN["Check executes"] --> ST{"Execution status"}
  ST -- "completed" --> CMP{"Acceptance criteria met and evidence present?"}
  CMP -- "yes" --> PASS["PASS"]
  CMP -- "violated" --> FAIL["FAIL"]
  CMP -- "output undecidable" --> INC["INCONCLUSIVE"]
  CMP -- "no evidence artifact" --> BLK["BLOCKED"]
  ST -- "unavailable (tool or input missing, required)" --> BLK
  ST -- "skipped (optional)" --> NR["NOT_RUN"]
  ST -- "timed_out or crashed" --> BLK2["Non-pass: FAIL, BLOCKED or INCONCLUSIVE per adapter"]
  PASS --> AGG{"All V0-V4 PASS, execution complete, overall PASS?"}
  FAIL --> AGG
  INC --> AGG
  BLK --> AGG
  NR --> AGG
  BLK2 --> AGG
  AGG -- "yes" --> ELIG["Eligible (consumer recomputes)"]
  AGG -- "no" --> DENY["Not eligible"]
```

The diagram summarises the contract document and the reason codes above; the exact mapping per adapter is in `tools/ecad_validation/cases.py` and the adapter modules.

## Timeouts and retries

| Where | Value | Effect | Source |
| --- | --- | --- | --- |
| External tool process | 180 s default per request | `timed_out`, reason `TOOL_TIMED_OUT` | `tools/ecad_validation/adapters/process.py` |
| Declared V3 and V4 cases | `timeout_seconds` per case, 1 to 3600, default 180 | Out-of-range values are rejected | `tools/ecad_validation/cases.py` |
| Product power simulation | Legacy runner timeout | `INCONCLUSIVE`, reason `SIMULATION_TIMED_OUT` | `tools/ecad_validation/engine.py` |
| Tool version probes, `git` queries | 30 s | Probe: `VERSION_PROBE_TIMED_OUT`; `git`: run aborts with a provenance error | `tools/ecad_validation/adapters/capabilities.py`, `hdl.py` (`PROBE_TIMEOUT_S`), `tools/ecad_validation/engine.py` |
| Dev-board fetches | `--timeout` (default 30 s in `validate_records.py`), `--deadline`, `--min-interval` | Fetch recorded as unverified; availability stays unknown | `tools/devboard_cad/verify.py`, `validate_records.py` |

Size limits work like timeouts: captured output above 4 MiB is cut (the HDL and ngspice adapters report `OUTPUT_TRUNCATED`), collected files above 64 MiB are not copied, and SPICE decks or HDL inputs above 1 MiB are not run (`NETLIST_INPUT_TOO_LARGE`, `RTL_INPUT_TOO_LARGE`).

The validator does not retry a failed or timed-out check. The board builder retries routing up to three Freerouting runs with changed costs and runs up to six DRC repair rounds, keeping the run with the fewest open connections ([tools/eos_boards/README.md](../../tools/eos_boards/README.md)). The scheduled `revalidate` job of `devboard-cad.yml` is advisory (`continue-on-error: true`) because vendor outages are not repository defects (workflow comment).

## Pass, fail and not run

ADR-208 requires that a timeout or a stub is never a pass. Today:

- A timeout maps to `timed_out` and a non-pass verdict (`tools/ecad_validation/adapters/process.py`, `tools/ecad_validation/engine.py`).
- A missing required tool or input maps to `BLOCKED`; an optional check not attempted maps to `NOT_RUN`; neither satisfies eligibility (contract document, "Evidence and reproducibility").
- A product with no V3 or V4 case manifest gets `BLOCKED` with `GOLDEN_EVIDENCE_MISSING` or `CORNERS_EVIDENCE_MISSING`; 124 of 125 products have none (`tools/ecad_validation/cases.py`, `execute_cases`).
- `skipped` and `unavailable` make `execution_complete` false (contract document, "Validation model").
- A historical baseline entry never turns a non-pass into `PASS` (contract document, "Verdicts"; `tools/product_baseline.json`).
- A null-status engineering value makes a dependent dataset check `BLOCKED` (`MISSING_REQUIRED_INPUT`), and a met illustrative limit is `WARNING` (`WITHIN_ILLUSTRATIVE_LIMIT`), never `PASS` (`tools/ecad_model/results.py`, `tools/ecad_model/dataset.py`; [MEMORY.md](../../MEMORY.md)).
- In CI, simulator-dependent tests skip without the tool; the `hdl`, `spice` and `cad-dataset` jobs set `ECAD_REQUIRE_HDL_TOOLS`, `ECAD_REQUIRE_SPICE_TOOLS` and `ECAD_REQUIRE_CAD_TOOLS` so a skip fails the job (`.github/workflows/ci.yml`; asserted by `tests/unit/test_ci_and_runner.py`).
- Evidence mode (`--mode evidence`) and `cad_dataset.py validate` exit 0 when execution completed, even when verdicts are non-pass. A green CI job therefore says "receipts were written", not "products pass". The design states the same: an evidence-mode run or a gate-mode exit code is not authorization (architecture.md §4.1).
- The legacy validator reports a check that could not run as a skip and does not fail the run on it (`tools/validate_products.py`, `Result.ok`); its result is not EC03 evidence.
- The eRadar360 factory-test script returns 0 and writes `overall_pass: true` when every simulated measurement falls inside its limits. The values come from `random.gauss` with and without `--demo`; the report records `demo_mode`, but it has no not-run status, and a run without `--demo` is labelled as a hardware run (`eRadar360_CAD_Design/simulation/factory_test/eradar360_factory_test.py`, `run_test`). This does not meet the ADR-208 rule (see Gaps).

## Recovery and rollback

- The tools write files only. `write_bundle` and `dataset.validate` refuse a non-empty output directory (`tools/ecad_validation/evidence.py`, `tools/ecad_model/dataset.py`), so a rerun never mixes with an earlier bundle.
- Drift is detected rather than repaired silently: `validate` stops on inventory drift (exit 2), `generate_products.py --check` reports catalog drift, `cad_dataset.py check` reports derived-file drift, `mirror.py check` reports mirror drift, and `validate_records.py --revalidate` reports vendor drift.
- `engine.py` hashes inputs before and after a product run and reports `SOURCE_MUTATED_DURING_VALIDATION` if they changed; simulations run from a temporary copy so a run does not dirty the tree ([MEMORY.md](../../MEMORY.md), decision of 2026-08-08).
- There is no rollback mechanism beyond version control; there is no deployed state to roll back.

## Logging

- CLIs print human-readable progress and JSON summaries to stdout and errors to stderr (`tools/ecad_validation/cli.py`).
- Captured tool output is stored with the check, truncated above 4 MiB (`tools/ecad_validation/adapters/process.py`, `MAX_CAPTURE_BYTES`).
- Each run writes `summary.md`, `junit.xml` and per-product `report.md` and `report.html`; the contract document states these presentation files do not override the hash-bound documents.
- Dataset runs write `report.md` that says why results were not written when that happens (`tools/ecad_model/cli.py` docstring).
- The board builder writes router logs to `.build/` and a `build-report.json` per board ([tools/eos_boards/README.md](../../tools/eos_boards/README.md)).

## Current state

- The verdict and execution-status model, fail-closed aggregation and the "never synthesize a pass" rule are implemented and documented for the V0-V4 producer and the dataset pipeline (`tools/ecad_validation/models.py`, `tools/ecad_validation/policy.py`, `tools/ecad_validation/evidence.py`, `tools/ecad_model/results.py`, [docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md)).
- The producer's `eligible_for_ebuild` is defined as "every required gate passed", separately from `execution_complete` (contract document, "Validation model"; `ProductRunResult.eligible_for_ebuild` in `models.py`).
- The codes are local to this repository; they are not mapped to an organisation status and error contract.
- Scripts outside the two pipelines (the eRadar360 scripts) use their own pass flags.

## Target state (v10.2.1)

- Eligibility means execution complete, exactly one result for each of V0 to V4, all `PASS`, overall `PASS`, with required warnings blocking; the producer flag honours `execution_complete` and consumers recompute it (ADR-205 decision 4, EC03, EI03).
- Missing, skipped, unavailable, stale, incomplete or inconclusive results never count as `PASS` (end-to-end flow stage 3 "Do not").
- Required CI jobs use no `continue-on-error` and no `|| true` (EI18).
- Receipt statuses align with the organisation test-receipt vocabulary (EC06) and status and error contract (EC17) where hardware receipts feed stage 5 (ADR-208).
- No script returns success for work it did not do; simulated or demo runs report as not run for the hardware they stand in for (ADR-208; the EI28 acceptance criteria state this for the repositories they list).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| `eligible_for_ebuild` does not account for `execution_complete` by definition | [docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md#validation-model) | EI03 ([#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150)) |
| ruff and mypy run with `continue-on-error: true` | `.github/workflows/ci.yml` job `test` | EI18 ([.github#58](https://github.com/embeddedos-org/.github/issues/58)) |
| Local verdicts and reason codes are not mapped to the organisation test-receipt contract (EC06); EC06 has no schema yet (contract index), so the mapping waits on it. EC17 covers runtime components and does not apply to this offline validator | `tools/ecad_validation/models.py`; contract index EC06, EC17 | EI04 ([EoSim#191](https://github.com/embeddedos-org/EoSim/issues/191)); EI02 ([embeddedos-stack#67](https://github.com/embeddedos-org/embeddedos-stack/issues/67)) |
| The eRadar360 factory-test script reports simulated measurements as passes (exit 0, `overall_pass: true`) with and without `--demo`, and labels a run without `--demo` as a hardware run; two of the three committed reports carry `overall_pass: true`. EI28, which states the not-run rule for component repositories, does not list this repository | `eRadar360_CAD_Design/simulation/factory_test/`; EI28 `owner_repo` in `ecosystem-backlog.yaml` | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) |
