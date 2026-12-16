# ePhysicalAI-PCB-Hardware-Designs: Dependency graph

- Status: Proposed
- Last verified against: master at 61efb07
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Build and runtime dependencies

The repository has no top-level package manifest (`pyproject.toml`, `setup.py`, `package.json`, `CMakeLists.txt` or similar). Dependencies are declared in requirement files and workflow steps. The only package manifests are those of the eRadar360 apps (`eRadar360_CAD_Design/mobile/react_native_app/package.json`, `eRadar360_CAD_Design/mobile/flutter_app/pubspec.yaml`).

### Python and PyPI packages

| Dependency | Version | Where pinned | Used by |
| --- | --- | --- | --- |
| Python | 3.10 or newer; CI matrix 3.10, 3.11, 3.12; `devboard-cad.yml` uses 3.12 | [README](../../README.md) "Quick start"; `.github/workflows/ci.yml` matrix | All tools |
| Python under KiCad | KiCad's bundled interpreter; `tools/eos_boards/fabrication.py` stays Python 3.9 compatible because `pcb_build.py` imports it there (module docstring) | `tools/eos_boards/kicad_env.py` (`python()`) | `tools/eos_boards/pcb_build.py` |
| jsonschema | `>=4.18,<5` (range) | `tools/requirements.txt` | Contract schema validation (`tools/ecad_validation/contract.py`, `tools/ecad_model/schemas.py`) |
| kiutils | `>=1.4.8` (range) | `tools/requirements.txt` | Parsing generated `.kicad_pcb` files |
| ezdxf | `>=1.1` (range) | `tools/requirements.txt` | Parsing DXF outlines (`tools/validate_products.py`) |
| numpy | `>=1.26` (range); `==2.5.3` in the CAD constraint set | `tools/requirements.txt`; `tools/constraints-cad.txt` | Health simulations; CAD dataset |
| cadquery-ocp, cadquery-ocp-proxy | `==8.0.1.0.0` | `tools/requirements-cad.txt`, `tools/constraints-cad.txt` | STEP import (`tools/ecad_model/importers/step_ocp.py`) |
| mujoco | `==3.14.0` | `tools/requirements-cad.txt`, `tools/constraints-cad.txt` | Rigid-body simulation (`tools/ecad_validation/adapters/mujoco.py`; the model is written by `tools/ecad_model/mjcf.py`) |
| Transitive CAD set | 23 exact pins with declared licences, for example `vtk==9.6.2`, `matplotlib==3.11.2`, `absl-py==2.5.0`, `etils==1.14.0`, `glfw==2.10.2`, `pyopengl==3.1.10` | `tools/constraints-cad.txt` | `cad-dataset` CI job |
| pytest, ruff, mypy | Not pinned | `.github/workflows/ci.yml` install step | Tests and lint |
| manim | `==0.18.1`; `edge-tts`, `mutagen` unpinned | `.github/workflows/video-build.yml` | Promotional video |

### External tools (not on PyPI)

| Tool | Version | Where stated | Used by |
| --- | --- | --- | --- |
| Icarus Verilog (`iverilog`, `vvp`) | Installed from apt in CI; version printed per run and recorded in receipts | `.github/workflows/ci.yml` job `hdl`; `tools/requirements.txt` comments | `tools/ecad_validation/adapters/hdl.py` |
| ngspice | Installed from apt in CI; the workflow comment states it is not pinned; version printed and recorded in receipts | `.github/workflows/ci.yml` job `spice` | `tools/ecad_validation/adapters/ngspice.py` |
| KiCad `kicad-cli` and bundled `pcbnew` | KiCad 10 for the board builder; `build-report.json` records the version used (10.0.6 for `boards/eos/eos-learn-rp2350`) | [tools/eos_boards/README.md](../../tools/eos_boards/README.md); `tools/eos_boards/kicad_env.py` (`KICAD_APP`) | Board builder; declared KiCad cases (`tools/ecad_validation/adapters/kicad.py`) |
| Freerouting | 2.4.1 | [tools/eos_boards/README.md](../../tools/eos_boards/README.md) (`FREEROUTING_JAR`) | Board routing |
| Java | 25 or newer | [tools/eos_boards/README.md](../../tools/eos_boards/README.md) (`JAVA`) | Freerouting |
| OpenSCAD | Not pinned; install instructions reference a 2021.01 AppImage | `tools/requirements.txt` comments | `validate --render` |
| libgl1 | apt, CI only | `.github/workflows/ci.yml` job `cad-dataset` | OpenCASCADE wheel |
| pandoc | 3.6.1 (`PANDOC_VERSION`) | `.github/workflows/book-build.yml` | Book PDF |
| ffmpeg, libcairo2-dev, libpango1.0-dev | apt, unpinned | `.github/workflows/video-build.yml` | Promotional video |
| git | Any; must return a 40-character commit | `tools/ecad_validation/engine.py` (`repository_state`) | Receipt provenance |

KiCad, Freerouting, Java and OpenSCAD are not installed by any workflow at 61efb07.

### eRadar360 application dependencies

| Dependency | Version | Where pinned | Built by a workflow |
| --- | --- | --- | --- |
| expo | `~51.0.0` | `eRadar360_CAD_Design/mobile/react_native_app/package.json` | No |
| react, react-native | `18.2.0`, `0.74.0` | same file | No |
| `@react-navigation/*`, axios, nativewind, tailwindcss and others | caret or tilde ranges | same file; no lockfile is tracked | No |
| Flutter packages | per `pubspec.yaml` (app version `1.0.0+1`) | `eRadar360_CAD_Design/mobile/flutter_app/pubspec.yaml` | No |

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

Documentation workflows install their own toolchains; they do not affect validation evidence.

## Vendored and mirrored material

| Material | Path | Origin and licence | How it is kept |
| --- | --- | --- | --- |
| Mirrored vendor CAD | `boards/cad/<vendor>/<board>/` (254 boards, nine vendors) | Each manufacturer's licence, named in `ATTRIBUTION.md` | `tools/devboard_cad/mirror.py build` and `check`; digests in `tools/devboard_cad/mirror-manifest.json` |
| Raspberry Pi reference footprints and copper | `tools/eos_boards/footprints/EoS_RPi_Reference.pretty/`, `tools/eos_boards/reference/rp2350a_minimal_r4_core.json` | Raspberry Pi RP2350A Minimal Design R4, MIT (`tools/eos_boards/footprints/EoS_RPi_Reference.LICENSE.txt`) | Copied once; the licence file names the source archive |
| Extracted pin and layout facts | `tools/eos_boards/reference/cm4_pins.json`, `cm5_carrier.json`, `pocketbeagle_headers.json` | Published datasheets and reference designs; each JSON records `source`, `url` and `source_sha256` | Regenerated by `extract_cm4.py`, `extract_cm5.py`, `extract_pocketbeagle.py`, `extract_rpi_minimal.py` |
| Board-specific connector footprints | `tools/eos_boards/footprints/EoS_Connectors.pretty/` | All-rights-reserved with its board (`tools/eos_boards/footprints/EoS_Connectors.NOTICE.txt`) | Part of that board's design |
| KiCad standard libraries | Read from the local KiCad install (`tools/eos_boards/kicad_env.py`, `symbols()`, `footprints()`) | KiCad library licence | Not vendored; symbols used are embedded in each schematic (`tools/eos_boards/kicad_lib.py`) |
| UART RTL copy | `datasets/cad/uart_loopback_001/source/uart_tx.v`, `uart_rx.v` | Copied unmodified from `rtl/`, bound by hash | `cad_dataset.py check` |

## Organisation repositories consumed and consuming

| Repository | Direction | Through | State at 61efb07 |
| --- | --- | --- | --- |
| embeddedos-org/.github | Consumed | Reusable workflow `linked-issue-policy.yml` (`.github/workflows/linked-issue.yml`); organisation design package | Present |
| ebuild | Consumer | EC03 bundle to `HardwareGenerationGate` and `HardwareReceiptVerifier` (contract index) | Not wired: nothing in this repository publishes a pinned bundle for ebuild, and the end-to-end flow records that the gate has no consuming entry points yet (EB:B02a) |
| EoStudio | Consumer and producer | Drafts into the validation workspace (EI07, EI25) | Target only |
| eos | Consumer | EC04 HSI; board descriptors derived from board facts here (ADR-206, EI34) | Target only; [boards/README.md](../../boards/README.md) reads from eos descriptors instead |
| EoSim | Consumer | EC04; board descriptors (EI34); HIL with this repository (register HW30, catalog "Simulation/HIL") | Target only; the division `ebuild_simulation/README.md` files say results feed EoSim, but no code sends them |
| eBoot | Consumer | Board descriptors carry the board ID (ADR-206, EI34) | Target only |
| embeddedos-stack | Consumer | EnviroSense profile hardware (EI08); efab placement (OD-5) | Target only |
| epu, eFPGA | Research inputs | EI13 (X1 to X4); `boards/eos/eos-epu-up5k` is a board for EPU research | Target only |
| eSec, eFirmware | Co-owners | EI10 separated authorities (fixtures and assembly data for stage 8); register C11, HW16, HW17, V1022 | Target only |
| eos-health | Consumer | Domain hardware registered here (ADR-206 ratification table) | `eosHealth_CAD_Design/` exists; no reference from an eos-health record |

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
  subgraph VEND["Vendored and mirrored"]
    RPI["Raspberry Pi reference footprints (MIT)"]
    MIRV["boards/cad vendor CAD"]
  end
  VAL["tools/ecad_validation"] --> JS
  VAL --> KU
  VAL --> EZ
  VAL --> IV
  VAL --> NG
  VAL --> KC
  VAL --> OS
  MOD["tools/ecad_model"] --> OCP
  MOD --> VAL
  VAL --> MJ
  MOD --> NP
  BLD["tools/eos_boards"] --> KC
  BLD --> FR
  BLD --> RPI
  DEVT["tools/devboard_cad"] --> MIRV
  WF["linked-issue.yml"] --> GH[".github linked-issue-policy (SHA)"]
  VAL -. "EC03 (target)" .-> EB["ebuild"]
  REPO["this repository"] -. "EC04 and board ID (target)" .-> EOS["eos, EoSim, eBoot"]
```

## Licence notes

- Repository code and generic libraries: MIT ([LICENSE](../../LICENSE); [CITATION.cff](../../CITATION.cff) `license: MIT`).
- `boards/eos/` designs, their design files in `tools/eos_boards/boards/` and the module-carrier footprint library are all-rights-reserved; the terms and the exact file list are in [boards/eos/README.md](../../boards/eos/README.md#licence) and each board's `LICENSE.txt`.
- Mirrored vendor CAD under `boards/cad/` keeps each manufacturer's licence, named in each board's `ATTRIBUTION.md`; only files whose licence allows redistribution are mirrored (`tools/devboard_cad/mirror.py`).
- `tools/requirements-cad.txt` notes that the OpenCASCADE kernel bundled by `cadquery-ocp` is licensed separately upstream and should be reviewed before redistributing wheels; `tools/constraints-cad.txt` records declared licences and states that this is a record, not a legal review.
- `docs/manifest.json` declares `"license": "Apache-2.0"` and `"version": "1.2.0"`, while [LICENSE](../../LICENSE) is MIT, [CITATION.cff](../../CITATION.cff) says version `3.0.0`, the newest released section of [CHANGELOG.md](../../CHANGELOG.md) is `3.0.1`, and the latest GitHub release is `v1.9.0` (`gh release list`, observed 2026-12-16). There is no single version source.
- No SBOM is produced by any workflow at 61efb07.

## Current state

- Validation-relevant Python packages are range-constrained in `tools/requirements.txt`; the CAD set is exactly pinned in `tools/constraints-cad.txt`.
- External simulators in CI come from apt without a version pin; receipts record the version actually used (`tools/requirements.txt` comments; `ci.yml`).
- KiCad is used only on the board builder's machine; its version is recorded in each `build-report.json`.
- Dependabot is configured for GitHub Actions only; the pip entry is commented out (`.github/dependabot.yml`).
- The eRadar360 app dependencies are declared with ranges and no tracked lockfile; nothing builds them.

## Target state (v10.2.1)

- Exact tool identity for every target and operation (ADR-208; EC02 minimum semantics: host and tool digest, tool licence).
- A pinned `kicad-cli` in CI for ERC, DRC and parity (EB:B08; ADR-206 ratification consequence).
- Release outputs with checksums, SBOM, provenance and an EC07 manifest through the organisation's reusable SBOM workflow (end-to-end flow stage 7, EI27).
- A pinned EC03 bundle reference consumed by ebuild (EC03, EB:B02a, EB:B02b).
- HSI artifacts consumed by eos and EoSim (EC04) and a board ID that eos, EoSim and eBoot descriptors carry (EI34); no separate HAL or driver repository (ADR-206).
- One version source and licence statements that agree, with hardware licence statements matching EI03 rights labels (EI35 acceptance criteria).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| No `kicad-cli` in CI; board ERC, DRC and parity evidence is produced only on a local machine | No KiCad install in `.github/workflows/`; [tools/eos_boards/README.md](../../tools/eos_boards/README.md) | EB:B08 ([#148](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/148)) |
| No SBOM for the Python tooling or release outputs | No SBOM step in `.github/workflows/` | [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154); EI27 ([.github#60](https://github.com/embeddedos-org/.github/issues/60)) |
| Nothing publishes a pinned EC03 bundle for ebuild to consume | `ci.yml` uploads an Actions artifact only | EB:B02b ([ebuild#557](https://github.com/embeddedos-org/ebuild/issues/557)); EI03 ([#150](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/150)) |
| Licence and version metadata disagree (`docs/manifest.json` Apache-2.0 and 1.2.0; LICENSE MIT; CITATION.cff 3.0.0; CHANGELOG 3.0.1; release v1.9.0), and EI35, which covers this, does not list this repository | `docs/manifest.json`, [LICENSE](../../LICENSE), [CITATION.cff](../../CITATION.cff), [CHANGELOG.md](../../CHANGELOG.md); EI35 `owner_repo` | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) |
| eRadar360 app dependencies are unpinned ranges with no lockfile and no build; they sit outside every organisation home | `eRadar360_CAD_Design/mobile/react_native_app/package.json` | tracked in [ePhysicalAI-PCB-Hardware-Designs#154](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/154) (part of the app-placement gap in [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md#gaps)) |
