# Constraints — pdn-interface-hardware (OLED, LEDs, buttons, jacks, motor)

Split on 2026-12-06 from `constraints.md` in pdn-kit-research (then named pdn-kit-hardware; tag `pre-split-2026-12-05`). System rules that cover both boards (the DF40 expansion API, stack height, antenna) live in `pdn-kit-research/constraints.md`.

## LED current (firmware-enforced)

- REXT = 3.3k gives a hardware maximum of 23 mA per channel. **Firmware must cap each channel at about 10 mA average or less.** Use SL = IMAX/2 (11.5 mA) with PWM ≤ about 87%, or SL = IMAX/3 (7.7 mA).
- Set the SL bits and PWM **before** driving `LED_OFF` (SDB) high. `LED_OFF` has a 100k pull-down, so the drivers stay off until then.

## Link UART (J1)

- J1 carries the ESP32's UART0 (J1T/J1R1 = U0TXD/U0RXD, on the core board) through the connector. The 470 Ω series resistors are on this board; link baud about 2 Mbaud or less (decisions 2026-12-02).
- Keeping the line quiet at boot (eFuse `UART_PRINT_CONTROL`, ESP-IDF console) is core-board firmware — see `pdn-core-hardware/constraints.md`.

## Board-to-board connector — carrier side (CN1, DF40C-50DP plug)

- **The spec is `pdn-kit-research/design-log/expansion-api.md`;** the pinout is locked in `pdn-kit-research/design.yaml` → `interconnect.pinout`. The same pin number carries the same net on CN1 (this board, plug) and CN2 (core board, receptacle).
- **Net names at the connector are the API names** (I2C_*, SPI_*, UART*_*, G0–G10, ADC0, BOARD_ID, INT_N). This board maps them to its functions (DC, BT_PRIM, J1R2, …).
- **Function-specific parts go on this board:** series resistors, ESD, pull-ups/downs for this board's devices. BOARD_ID: 10k to GND (carrier ID 5, rev A).
- CN1 pads 51–54 → GND. SPARE_1–3 (31, 38, 39): no-connect flags.
- **Placement:** CN1 on the **bottom** side (KiCad default flip), at the same XY and rotation as CN2 in the stacked frame, so pad k sits over pad k — verify on a STEP stack-up or with pad coordinates against the core board.
- **1.5 mm gap:** combined facing-side part height ≤ ~1.3 mm wherever the boards overlap.
- **DF40 footprints:** the 50-pos footprints in `global` were corrected to Hirose's land pattern. Don't re-fetch over them without re-applying the fix.

## Review gates

- Re-run `dump-design-context` after schematic edits; ERC on saved schematics before review.
- After any connector edit, check CN1 against the contract and against the core board's CN2.

## Schematic cleanup (non-blocking)

- **VSYS symbols:** the system rail is **`VCC`**; there is no `VSYS` net. This board still places legacy **`global:VSYS`** power symbols with **Value = `VCC`** (they tie into `VCC`). Optional cosmetic: swap them to **`global:VCC`**.
