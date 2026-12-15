# ePhysicalAI-PCB-Hardware-Designs: Error handling

- Status: Proposed
- Last verified against: master at 61efb07
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Error model and codes

The V0-V4 producer has two separate axes per check, defined in `tools/ecad_validation/models.py` and in the [contract document](../hardware-validation-contract-v1.md#verdicts):

| Axis | Values |
| --- | --- |
| Execution status | `completed`, `skipped`, `unavailable`, `timed_out`, `crashed` |
| Verdict | `PASS`, `FAIL`, `WARNING`, `NOT_RUN`, `BLOCKED`, `INCONCLUSIVE` |

Every check also carries a reason code. Examples present in the code: `REQUIRED_INPUT_MISSING`, `DATASHEET_MISSING`, `BOM_MISSING`, `SIMULATION_MODEL_MISSING`, `SIMULATION_TIMED_OUT`, `REQUIRED_CAPABILITY_UNAVAILABLE`, `SOURCE_TREE_DIRTY`, `SOURCE_MUTATED_DURING_VALIDATION` (`tools/ecad_validation/engine.py`); `GOLDEN_EXPECTATION_MISSING`, `GOLDEN_METRICS_INCONCLUSIVE`, `TOOL_VERSION_UNAVAILABLE` (`tools/ecad_validation/cases.py`); `TOOL_TIMED_OUT`, `TOOL_EXECUTION_ERROR` (`tools/ecad_validation/adapters/process.py`); `TOOL_NOT_INSTALLED`, `VVP_NOT_INSTALLED` (`tools/ecad_validation/adapters/hdl.py`); `VERSION_PROBE_TIMED_OUT` (`tools/ecad_validation/adapters/capabilities.py`).

Aggregation is fail-closed: `FAIL`, then `BLOCKED` (including a `WARNING` on a required gate), then `INCONCLUSIVE`, then `NOT_RUN`, then `PASS`; an empty set aggregates to `BLOCKED` (`tools/ecad_validation/evidence.py`, `_aggregate_verdict`). `tools/ecad_validation/policy.py` lists `FAIL`, `WARNING`, `NOT_RUN`, `BLOCKED` and `INCONCLUSIVE` as verdicts that always deny eligibility.

Process exit codes:

| Command | Exit codes | Source |
| --- | --- | --- |
| `validate_products.py validate` | 0: selection executed and bundle written (evidence mode), or every selected product eligible (gate mode); 1: selection incomplete, or gate mode with any ineligible product; 2: inventory drift, unknown product, or bundle write error (for example a non-empty output directory) | `tools/ecad_validation/cli.py`, `tools/ecad_validation/evidence.py` |
| `validate_products.py verify-bundle` | 0: verified; 1: any digest, size, reference or recomputation mismatch | `tools/ecad_validation/cli.py` |
| `validate_products.py` (legacy) | 0: no unbaselined finding; 1: otherwise | `tools/validate_products.py` docstring |
| `cad_dataset.py validate` | 0: run completed, whatever the verdicts; 3: receipt written but results generation failed; 1: no receipt; 2: usage error | `tools/ecad_model/cli.py` docstring |
| `cad_dataset.py check` | 1 if any recorded hash is wrong or a derived file no longer reproduces | `tools/ecad_model/cli.py` docstring |
| `eos_boards/build.py` | Stops with the failing step's exit code; ERC must report 0 violations | [tools/eos_boards/README.md](../../tools/eos_boards/README.md) |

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
| Tool version probes, `git` queries | 30 s | Probe: `VERSION_PROBE_TIMED_OUT`; `git`: run aborts with a provenance error | `tools/ecad_validation/adapters/capabilities.py`, `tools/ecad_validation/engine.py` |

The validator does not retry a failed or timed-out check. The board builder retries routing up to three Freerouting runs with changed costs and runs up to six DRC repair rounds, keeping the run with the fewest open connections ([tools/eos_boards/README.md](../../tools/eos_boards/README.md)).

## Pass, fail and not run

ADR-208 requires that a timeout or a stub is never a pass. Today:

- A timeout maps to `timed_out` and a non-pass verdict (`tools/ecad_validation/adapters/process.py`, `tools/ecad_validation/engine.py`).
- A missing required tool or input maps to `BLOCKED`; an optional check not attempted maps to `NOT_RUN`; neither satisfies eligibility (contract document, "Evidence and reproducibility").
- `skipped` and `unavailable` make `execution_complete` false (contract document, "Validation model").
- A historical baseline entry never turns a non-pass into `PASS` (contract document, "Verdicts"; `tools/product_baseline.json`).
- In CI, simulator-dependent tests skip without the tool; the `hdl`, `spice` and `cad-dataset` jobs set `ECAD_REQUIRE_HDL_TOOLS`, `ECAD_REQUIRE_SPICE_TOOLS` and `ECAD_REQUIRE_CAD_TOOLS` so a skip fails the job (`.github/workflows/ci.yml`; asserted by `tests/unit/test_ci_and_runner.py`).
- Evidence mode (`--mode evidence`) and `cad_dataset.py validate` exit 0 when execution completed, even when verdicts are non-pass. A green CI job therefore says "receipts were written", not "products pass". The design states the same: an evidence-mode run or a gate-mode exit code is not authorization (architecture.md §4.1).

## Recovery and rollback

- The tools write files only. `write_bundle` refuses a non-empty output directory (`tools/ecad_validation/evidence.py`), so a rerun never mixes with an earlier bundle.
- Drift is detected rather than repaired silently: `validate` stops on inventory drift (exit 2), `generate_products.py --check` reports catalog drift, `cad_dataset.py check` reports derived-file drift, and `mirror.py check` reports mirror drift.
- There is no rollback mechanism beyond version control; there is no deployed state to roll back.

## Logging

- CLIs print human-readable progress and JSON summaries to stdout and errors to stderr (`tools/ecad_validation/cli.py`).
- Captured tool output is stored with the check, truncated above 4 MiB (`tools/ecad_validation/adapters/process.py`, `MAX_CAPTURE_BYTES`).
- Each run writes `summary.md`, `junit.xml` and per-product `report.md` and `report.html`; the contract document states these presentation files do not override the hash-bound documents.
- The board builder writes router logs to `.build/` and a `build-report.json` per board ([tools/eos_boards/README.md](../../tools/eos_boards/README.md)).

## Current state

- The verdict and execution-status model, fail-closed aggregation and the "never synthesize a pass" rule are implemented and documented (`tools/ecad_validation/models.py`, `tools/ecad_validation/policy.py`, `tools/ecad_validation/evidence.py`, [docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md)).
- The producer's `eligible_for_ebuild` is defined as "every required gate passed", separately from `execution_complete` (contract document, "Validation model").
- The codes are local to this repository; they are not mapped to an organisation status and error contract.

## Target state (v10.2.1)

- Eligibility means execution complete, exactly one result for each of V0 to V4, all `PASS`, overall `PASS`, with required warnings blocking; the producer flag honours `execution_complete` and consumers recompute it (ADR-205 decision 4, EC03, EI03).
- Missing, skipped, unavailable, stale, incomplete or inconclusive results never count as `PASS` (end-to-end flow stage 3 "Do not").
- Required CI jobs use no `continue-on-error` and no `|| true` (EI18).
- Receipt statuses align with the organisation test-receipt vocabulary (EC06) and status and error contract (EC17) where hardware receipts feed stage 5 (ADR-208).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| `eligible_for_ebuild` does not account for `execution_complete` by definition | [docs/hardware-validation-contract-v1.md](../hardware-validation-contract-v1.md#validation-model) | EI03 ([#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150)) |
| ruff and mypy run with `continue-on-error: true` | `.github/workflows/ci.yml` job `test` | EI18 ([.github#58](https://github.com/embeddedos-org/.github/issues/58)) |
| Local verdicts and reason codes are not mapped to the organisation test-receipt contract (EC06); EC06 has no schema yet (contract index), so the mapping waits on it. EC17 covers runtime components and does not apply to this offline validator | `tools/ecad_validation/models.py`; contract index EC06, EC17 | EI04 ([EoSim#191](https://github.com/embeddedos-org/EoSim/issues/191)); EI02 ([embeddedos-stack#67](https://github.com/embeddedos-org/embeddedos-stack/issues/67)) |
