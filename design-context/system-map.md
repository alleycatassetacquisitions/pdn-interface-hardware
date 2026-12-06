# System map (as-built)

> **Status: observation only.** This file is generated from the schematic on disk.
> It describes what is drawn, not what *should* be. See `open-questions.md` before
> treating any detail as a requirement.

- **Root schematic:** `/home/cyonic/projects/alleycat/hardware/pdn-interface-hardware/pdn-interface-hardware.kicad_sch`
- **Generated:** 2026-12-06 14:30 UTC
- **Components:** 68
- **Nets:** 159

## Hierarchy


## Major ICs

| Ref | Part | LCSC | Sheet |
|-----|------|------|-------|
| MOT1 | Vibration Motor | — | / |
| TV2 | SRV05-4-P-T7 | C85364 | / |
| TV3 | SRV05-4-P-T7 | C85364 | / |
| U5 | IS31FL3236A-QFLS2-TR | C246443 | / |
| U7 | IS31FL3236A-QFLS2-TR | C246443 | / |
| U9 | X096-2864KSWPG01-H30 | C18723026 | / |

## Cross-sheet signals


## Power rails (selected)

- **+3V3** (13 nodes) — ICs: U9.VDD_9
- **GND** (42 nodes) — ICs: U5.GND_17, U5.AD_37, U5.GND_39, U5.EPAD_45, U7.GND_17, U7.GND_39, U7.EPAD_45, U9.NC(GND)_1, U9.BS0_10, U9.BS1_11, U9.BS2_12, U9.R/~{W}_16
- **Net-(U9-VCC)** (3 nodes) — ICs: U9.VCC_28
- **VCC** (28 nodes) — ICs: U5.VCC_38, U7.AD_37, U7.VCC_38, U9.VBAT_6

## Placeholders / generics

7 components still use generic or non-LCSC symbols (connectors, switches, passives without C-numbers, etc.).

## Open questions

See `open-questions.md` (11 items, including process reminders).
