# 🧠 eBCI-Lite — Concept Datasheet

> **Status:** Concept (electrode placement + intent decoder TBD)
> **Category:** Health, Accessibility, Dignity
> **EmbeddedOS components:** eos (kernel), eNI (BCI signal pipeline + safety policy), eAI (intent classifier), eIPC (caregiver dashboard)

## Tagline

Affordable 8-channel dry-electrode EEG headband + AAC keyboard.

## Why this exists (donor pitch)

ALS / locked-in / late-stage stroke patients today rely on $15 K+ eye-tracker AAC devices that fail when eye control fails. eBCI-Lite targets a dry EEG headband + open intent decoder with a BOM at or under a $300 design-target ceiling (see "BOM target" — a target, not a costed figure) so a patient can spell words using cortical signals when eyes can no longer move.

## Target users

ALS / locked-in / late-stage stroke / cerebral palsy patients; speech-language pathologists.

## Suggested donor tier

$10 K — equip one neurology clinic with 30 evaluation units. This is a funding ask, not a unit-cost derivation: it does not reconcile with either the $300 BOM target (30 × $300 = $9,000, parts only) or the current placeholder BOM sum (see "BOM target"), and must be re-costed at draft stage before it is quoted as covering 30 units.

## Hardware sketch

- nRF5340 dual-core BLE 5.3 MCU
- ADS1299 8-channel 24-bit EEG front-end (dry electrodes)
- 8× passive dry electrodes (gold-plated spring contacts)
- BNO086 IMU for motion-artefact rejection
- 600 mAh LiPo + USB-C charging
- On-device beep/LED feedback; no display
- Companion tablet app: AAC keyboard with row-column scanning

## EmbeddedOS stack

- eos (kernel)
- eNI (BCI signal pipeline + safety policy)
- eAI (intent classifier)
- eIPC (caregiver dashboard)

## BOM target

Design-target ceiling: **at or under $300** per headband. This is a
target to design against, **not** a costed or quoted figure.

The placeholder BOM at [`bom.csv`](bom.csv) currently sums to **$96.50**.
That reading treats the former single `Cost (USD)` column as a **unit
cost** — in particular E1–E8 as 8 × $4.10 = $32.80 — which `bom.csv` now
states explicitly in the canonical product-BOM schema
(`tools/validate_products.py` `CANONICAL_BOM_COLUMNS`), with separate
`Unit Cost USD` and `Extended Cost USD` columns and the TOTAL figure in
the unit-cost column only (blank quantity/extended, per the validator's
TOTAL convention — it is not double-counted). Adopting the canonical
schema now means graduation needs no re-schema; it does not mean parts
are selected or sourced — footprint, manufacturer/MPN variant, and
source are `TBD` / placeholder where not yet chosen. The
$96.50 is a partial, placeholder-price sum (six lines; no PCB, assembly,
tablet, packaging, test, or compliance costs), so it neither supports
nor refutes the $300 ceiling. Repricing against the ceiling is draft-stage
work; until then no $300, $96.50, or donor-tier figure should be quoted
as the cost of a unit.

> Schematics will be added under `kicad/` when the design graduates from
> concept to draft.

## Standards

Applicable-standards register for the Specify stage. **Concept, not
certified:** eBCI-Lite is a concept design; listing a standard here is
not a claim of compliance, certification, or clinical/diagnostic
capability, and no such claim is made for this product. Edition pins
were read from the publishers' listings on 2026-12-11 (IEC 80601-2-26,
ISO 10993-1, and ISO/TR 24971 rows verified 2026-12-12).

| Standard | Pinned edition | Role for eBCI-Lite |
|---|---|---|
| IEC 60601-1 | IEC 60601-1:2005+AMD1:2012+AMD2:2020 CSV (Ed. 3.2), stability 2030 ([IEC Webstore](https://webstore.iec.ch/en/publication/2612)) | General safety / essential performance parent |
| IEC 60601-1-2 | IEC 60601-1-2:2014+AMD1:2020 CSV (Edition 4.1), stability 2030 ([IEC Webstore](https://webstore.iec.ch/en/publication/67554)) | EMC collateral |
| IEC 62304 | IEC 62304:2006+AMD1:2015 CSV (Ed. 1.1), stability 2028 ([IEC Webstore](https://webstore.iec.ch/en/publication/6792)) | Software life-cycle parent for the eNI/eAI intent decoder |
| IEC 60601-2-26 → IEC 80601-2-26 | IEC 60601-2-26 Ed. 3 (2012) was cancelled and replaced by IEC 80601-2-26:2019+AMD1:2024 CSV (base Edition 1.0, stability 2030) ([IEC Webstore](https://webstore.iec.ch/en/publication/26376)) — do not cite the 60601-2-26 edition as current | Particular requirements for electroencephalographs. **Applicability TBD:** whether this headband + intent decoder is an electroencephalograph as defined there, and for which intended environments, is a draft-stage determination; no applicability or compliance claim is made |
| ISO 10993 | ISO 10993-1:2025 (Edition 6, 2025-11, Published) ([ISO](https://www.iso.org/cms/live/live/en/sites/isoorg/contents/data/standard/08/45/84512.html)); all other ISO 10993 parts **TBD / unpinned** | Biological-evaluation parent for the skin-contact electrodes and headband materials. Which parts/endpoints apply is TBD at draft stage; no biocompatibility claim is made |
| ISO 14971 | ISO 14971:2019 (3rd ed.), with ISO/TR 24971:2020 guidance (2nd ed., informative) ([ISO](https://www.iso.org/standard/24971)) | Risk-management parent |

Deliberately not pinned: ISO 15189 and IEC 61010-2-020 (laboratory /
centrifuge scopes do not cover a headband). FHIR and IEEE 11073 are not
applicable to the headband itself; a caregiver-dashboard export shape,
if specified later, will pin its own editions then.

## Status

This page is a **concept-stage placeholder**. It exists so that donors,
contributors, and curators can browse the design as a real GitHub URL
before any silicon is committed.

To take this design to draft:

1. Open an issue on
   [embeddedos-org/ePhysicalAI-PCB-Hardware-Designs](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs/issues/new)
   titled `[future_designs/eBCI-Lite] graduate to draft`.
2. Stand up `kicad/ebci_lite_schematic.kicad_sch` and start filling in
   the BOM at [`bom.csv`](bom.csv).
3. Cross-reference the eFab manifest if a curated stack profile makes
   sense (e.g. `eai-edge` for designs that lean on ENI + EIPC + eAI).

See the org-wide guide at
[`embeddedos-org/.github/CONTRIBUTING.md`](https://github.com/embeddedos-org/.github/blob/main/CONTRIBUTING.md).
