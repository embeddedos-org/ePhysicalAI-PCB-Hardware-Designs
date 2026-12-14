# 🧠 eBCI-Lite — Business / Donor Plan (concept)

> **Status:** Concept (electrode placement + intent decoder TBD)
> **Donor tier:** $10 K — equip one neurology clinic with 30 evaluation
> units. This is a funding ask, not a unit-cost derivation: it does not
> reconcile with either the $300 BOM target (30 × $300 = $9,000, parts
> only) or the current placeholder BOM sum ($96.50, partial), and must be
> re-costed at draft stage before it is quoted as covering 30 units
> (same caveat as `product_datasheet.md`).

## What a donor funds

ALS / locked-in / late-stage stroke patients today rely on $15 K+ eye-tracker AAC devices that fail when eye control fails. eBCI-Lite targets a dry EEG headband + open intent decoder with a BOM at or under a $300 design-target ceiling (a target, not a costed figure — see `product_datasheet.md` "BOM target") so a patient can spell words using cortical signals when eyes can no longer move.

## Cost outline (placeholder)

| Line | Estimate |
|---|---|
| BOM (qty 1) | ≤$300 design-target ceiling (not costed; placeholder partial BOM in `bom.csv` sums to $96.50) |
| BOM (qty 1k) | ~$190 — unverified volume assumption; no supplier quote or volume pricing has been sourced, so do not quote it as a unit cost |
| Clinical validation study | ~$200 K (one-time, partnered) |
| Regulatory (Class II AAC) | ~$80 K |

## Regulatory path

FDA Class II (Augmentative and Alternative Communication); CE MDR; IRB for any patient study.

## Go-to-market / distribution

Pilot at 3 academic medical centres; donor-funded loaner pool while regulatory clears.

## EmbeddedOS components leveraged

- eos (kernel)
- eNI (BCI signal pipeline + safety policy)
- eAI (intent classifier)
- eIPC (caregiver dashboard)

> All numbers are **concept-stage estimates**: the $300 figure is a
> design-target ceiling, the ~$190 @1k figure is an unverified volume
> assumption, and the $10 K / 30-unit donor tier is a funding ask that
> does not reconcile with either — none should be quoted as the cost of
> a unit until repricing at draft stage (see `product_datasheet.md`).
> They will be sharpened when this design graduates from `future_designs/` to its own top-level
> directory under [`ePhysicalAI-PCB-Hardware-Designs`](https://github.com/embeddedos-org/ePhysicalAI-PCB-Hardware-Designs).
