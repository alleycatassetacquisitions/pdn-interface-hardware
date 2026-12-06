# Open questions

> Generated from the as-built dump. Each item is a *candidate* review task.
> Resolve against datasheets, ERC, and system intent before closing.

## Bom

- [ ] **missing-lcsc-MOT1** — MOT1 (Vibration Motor) has no LCSC part number in schematic fields.
  - Source: `pdn-interface-hardware.kicad_sch:MOT1`

## Connectivity

- [ ] **explicit-nc-pins** — 67 pins are explicitly marked unconnected — verify these are intentional NC, not missing wiring.
  - Source: `netlist`

## Net Naming

- [ ] **auto-net-names** — 70 nets still use KiCad auto-names (Net-(D5-A), Net-(Q2-B), Net-(R45-Pad1), Net-(R46-Pad1), Net-(U5-OUT1), Net-(U5-OUT2), Net-(U5-OUT3), Net-(U5-OUT4) (+62 more)). Review before treating netlist as documentation.
  - Source: `netlist`

## Part Selection

- [ ] **placeholder-J1** — J1 (AudioJack5) uses a generic symbol — confirm LCSC part and footprint before PCB.
  - Source: `pdn-interface-hardware.kicad_sch:J1`
- [ ] **placeholder-J2** — J2 (AudioJack5) uses a generic symbol — confirm LCSC part and footprint before PCB.
  - Source: `pdn-interface-hardware.kicad_sch:J2`
- [ ] **placeholder-SW1** — SW1 (Primary Button) uses a generic symbol — confirm LCSC part and footprint before PCB.
  - Source: `pdn-interface-hardware.kicad_sch:SW1`
- [ ] **placeholder-SW3** — SW3 (Secondary Button) uses a generic symbol — confirm LCSC part and footprint before PCB.
  - Source: `pdn-interface-hardware.kicad_sch:SW3`
- [ ] **placeholder-TP14** — TP14 (TP_CS) uses a generic symbol — confirm LCSC part and footprint before PCB.
  - Source: `pdn-interface-hardware.kicad_sch:TP14`
- [ ] **placeholder-TP16** — TP16 (TP_MOTOR) uses a generic symbol — confirm LCSC part and footprint before PCB.
  - Source: `pdn-interface-hardware.kicad_sch:TP16`
- [ ] **placeholder-TP21** — TP21 (TP_LED_OFF) uses a generic symbol — confirm LCSC part and footprint before PCB.
  - Source: `pdn-interface-hardware.kicad_sch:TP21`

## Process

- [ ] Re-run ERC and resolve errors/warnings
- [ ] Cross-check IC passives against datasheet typical application circuits
- [ ] Promote validated items from `design-rules-draft.yaml` to Konnect only after explicit review
