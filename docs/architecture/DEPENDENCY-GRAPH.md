# ePhysicalAI-PCB-Hardware-Designs: Dependency graph

- Status: Proposed
- Last verified against: master at 61efb07
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Build and runtime dependencies

The repository has no package manifest (`pyproject.toml`, `setup.py`, `package.json`, `CMakeLists.txt` or similar). Dependencies are declared in requirement files and workflow steps.

### Python and PyPI packages

| Dependency | Version | Where pinned | Used by |
| --- | --- | --- | --- |
| Python | 3.10 or newer; CI matrix 3.10, 3.11, 3.12 | [README](../../README.md) "Quick start"; `.github/workflows/ci.yml` matrix | All tools |
| jsonschema | `>=4.18,<5` (range) | `tools/requirements.txt` | Contract schema validation (`tools/ecad_validation/contract.py`) |
| kiutils | `>=1.4.8` (range) | `tools/requirements.txt` | Parsing generated `.kicad_pcb` files |
| ezdxf | `>=1.1` (range) | `tools/requirements.txt` | Parsing DXF outlines |
| numpy | `>=1.26` (range); `==2.5.3` in the CAD constraint set | `tools/requirements.txt`; `tools/constraints-cad.txt` | Health simulations; CAD dataset |
| cadquery-ocp | `==8.0.1.0.0` | `tools/requirements-cad.txt`, `tools/constraints-cad.txt` | STEP import (`tools/ecad_model/importers/step_ocp.py`) |
| mujoco | `==3.14.0` | `tools/requirements-cad.txt`, `tools/constraints-cad.txt` | Rigid-body simulation (`tools/ecad_validation/adapters/mujoco.py`; the model is written by `tools/ecad_model/mjcf.py`) |
| Transitive CAD set (vtk, matplotlib, absl-py, etils and others) | Exact versions with declared licences | `tools/constraints-cad.txt` | `cad-dataset` CI job |
| pytest, ruff, mypy | Not pinned | `.github/workflows/ci.yml` install step | Tests and lint |

### External tools (not on PyPI)

| Tool | Version | Where stated | Used by |
| --- | --- | --- | --- |
| Icarus Verilog (`iverilog`, `vvp`) | Installed from apt in CI; version printed per run and recorded in receipts | `.github/workflows/ci.yml` job `hdl`; `tools/requirements.txt` comments | `tools/ecad_validation/adapters/hdl.py` |
| ngspice | Installed from apt in CI; the workflow comment states it is not pinned; version printed and recorded in receipts | `.github/workflows/ci.yml` job `spice` | `tools/ecad_validation/adapters/ngspice.py` |
| KiCad `kicad-cli` and bundled `pcbnew` | KiCad 10 for the board builder; `build-report.json` records the version used (10.0.6 for `boards/eos/eos-learn-rp2350`) | [tools/eos_boards/README.md](../../tools/eos_boards/README.md); `tools/eos_boards/kicad_env.py` | Board builder; declared KiCad cases (`tools/ecad_validation/adapters/kicad.py`) |
| Freerouting | 2.4.1 | [tools/eos_boards/README.md](../../tools/eos_boards/README.md) | Board routing |
| Java | 25 or newer | [tools/eos_boards/README.md](../../tools/eos_boards/README.md) | Freerouting |
| OpenSCAD | Not pinned; install instructions reference a 2021.01 AppImage | `tools/requirements.txt` comments | `validate --render` |
| libgl1 | apt, CI only | `.github/workflows/ci.yml` job `cad-dataset` | OpenCASCADE wheel |

KiCad, Freerouting, Java and OpenSCAD are not installed by any workflow at 61efb07.

### Workflow actions

| Action | Reference | Workflow files |
| --- | --- | --- |
| `actions/checkout` | `@v4` | all workflows except `linked-issue.yml` and `auto-assign.yml` |
| `actions/setup-python` | `@v5` | `ci.yml`, `devboard-cad.yml`, `video-build.yml` |
| `actions/upload-artifact`, `actions/download-artifact` | `@v4` | `ci.yml`, `devboard-cad.yml`, `book-build.yml`, `video-build.yml` |
| `softprops/action-gh-release` | `@v2` | `ci.yml`, `book-build.yml`, `video-build.yml` |
| `github/codeql-action` | `@v3` | `codeql.yml`, `scorecard.yml` |
| `ossf/scorecard-action` | `@v2.6.0` | `scorecard.yml` |
| `actions/configure-pages`, `actions/upload-pages-artifact`, `actions/deploy-pages` | `@v4`, `@v3`, `@v4` | `deploy-pages.yml` |
| `embeddedos-org/.github` `linked-issue-policy.yml` | commit `9c70a24` | `linked-issue.yml` |

Documentation workflows install their own toolchains (pandoc and a LaTeX template in `book-build.yml`; ffmpeg and manim in `video-build.yml`); they do not affect validation evidence.

## Organisation repositories consumed and consuming

| Repository | Direction | Through | State at 61efb07 |
| --- | --- | --- | --- |
| embeddedos-org/.github | Consumed | Reusable workflow `linked-issue-policy.yml` (`.github/workflows/linked-issue.yml`); organisation design package | Present |
| ebuild | Consumer | EC03 bundle to `HardwareGenerationGate` and `HardwareReceiptVerifier` (contract index) | Not wired: nothing in this repository publishes a pinned bundle for ebuild, and the end-to-end flow records that the gate has no consuming entry points yet (EB:B02a) |
| EoStudio | Consumer and producer | Drafts into the validation workspace (EI07, EI25) | Target only |
| eos | Consumer | EC04 HSI; board descriptors derived from board facts here (ADR-206) | Target only; [boards/README.md](../../boards/README.md) reads from eos descriptors instead |
| EoSim | Consumer | EC04 | Target only |
| embeddedos-stack | Consumer | EnviroSense profile hardware (EI08); efab placement (OD-5) | Target only |
| epu, eFPGA | Research inputs | EI13 (X1 to X4) | Target only |
| eSec, eFirmware | Co-owners | EI10 separated authorities (fixtures and assembly data for stage 8) | Target only |

The repository [README](../../README.md) states that the Python tooling depends on no other EoS repository; no import or workflow step contradicts that.

## Dependency diagram

```mermaid
graph LR
  subgraph PY["PyPI"]
    JS["jsonschema (range)"]
    KU["kiutils (range)"]
    EZ["ezdxf (range)"]
    NP["numpy"]
    OCP["cadquery-ocp ==8.0.1.0.0"]
    MJ["mujoco ==3.14.0"]
  end
  subgraph EXT["External tools"]
    IV["Icarus Verilog (apt)"]
    NG["ngspice (apt)"]
    KC["KiCad 10 (local)"]
    FR["Freerouting 2.4.1 (local)"]
    OS["OpenSCAD (local)"]
  end
  VAL["tools/ecad_validation"] --> JS
  VAL --> KU
  VAL --> EZ
  VAL --> IV
  VAL --> NG
  VAL --> KC
  VAL --> OS
  MOD["tools/ecad_model"] --> OCP
  VAL --> MJ
  MOD --> NP
  BLD["tools/eos_boards"] --> KC
  BLD --> FR
  WF["linked-issue.yml"] --> GH[".github linked-issue-policy (SHA)"]
  VAL -. "EC03 (target)" .-> EB["ebuild"]
  REPO["this repository"] -. "EC04 (target)" .-> EOS["eos and EoSim"]
```

## Licence notes

- Repository code and generic libraries: MIT ([LICENSE](../../LICENSE)).
- `boards/eos/` designs, their design files in `tools/eos_boards/boards/` and the module-carrier footprint library are all-rights-reserved; the terms and the exact file list are in [boards/eos/README.md](../../boards/eos/README.md#licence) and each board's `LICENSE.txt`.
- Mirrored vendor CAD under `boards/cad/` keeps each manufacturer's licence, named in each board's `ATTRIBUTION.md`; only files whose licence allows redistribution are mirrored (`tools/devboard_cad/mirror.py`).
- `tools/requirements-cad.txt` notes that the OpenCASCADE kernel bundled by `cadquery-ocp` is licensed separately upstream and should be reviewed before redistributing wheels; `tools/constraints-cad.txt` records declared licences and states that this is a record, not a legal review.
- No SBOM is produced by any workflow at 61efb07.

## Current state

- Validation-relevant Python packages are range-constrained in `tools/requirements.txt`; the CAD set is exactly pinned in `tools/constraints-cad.txt`.
- External simulators in CI come from apt without a version pin; receipts record the version actually used (`tools/requirements.txt` comments; `ci.yml`).
- KiCad is used only on the board builder's machine; its version is recorded in each `build-report.json`.
- Dependabot is configured for GitHub Actions only; the pip entry is commented out (`.github/dependabot.yml`).

## Target state (v10.2.1)

- Exact tool identity for every target and operation (ADR-208; EC02 minimum semantics: host and tool digest, tool licence).
- A pinned `kicad-cli` in CI for ERC, DRC and parity (EB:B08).
- Release outputs with checksums, SBOM and provenance through the organisation's reusable SBOM workflow (end-to-end flow stage 7).
- A pinned EC03 bundle reference consumed by ebuild (EC03, EB:B02a, EB:B02b).
- HSI artifacts consumed by eos and EoSim (EC04); no separate HAL or driver repository (ADR-206).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| No `kicad-cli` in CI; board ERC, DRC and parity evidence is produced only on a local machine | No KiCad install in `.github/workflows/`; [tools/eos_boards/README.md](../../tools/eos_boards/README.md) | EB:B08 ([#148](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/148)) |
| No SBOM for the Python tooling or release outputs | No SBOM step in `.github/workflows/` | [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) (part of the release-lane gap in [EXECUTION-FLOW.md](EXECUTION-FLOW.md#gaps)) |
| Nothing publishes a pinned EC03 bundle for ebuild to consume | `ci.yml` uploads an Actions artifact only | EB:B02b ([ebuild#557](https://github.com/embeddedos-org/ebuild/issues/557)); EI03 ([#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150)) |
