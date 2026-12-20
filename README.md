# MINTS-AI Dream V4

Dream V4 is a carrier board for the MINTS-AI environmental sensing nodes, built around the **Orange Pi Zero 3W** (Allwinner A733). It plugs onto the 40-pin header and connects particulate, CO₂, methane and climate sensors, plus four analog inputs, on one 80 × 80 mm two-layer board.

![Dream V4 in the KiCad PCB editor](images/pcb-editor.png)

| Top | Bottom |
| --- | --- |
| ![3D render, top](images/board-3d-top.png) | ![3D render, bottom](images/board-3d-bottom.png) |

*Parts without a 3D model in the project, such as the power switch, RGB LED and ADCs, appear as bare pads in the renders.*

## What's new in V4

Compared with the Orange Pi version of Dream V3:

### Added

- **Three more particulate sensor ports.** V3 had one Würth 5-pin connector. V4 has four (J3, J12, J13, J14), labelled for two SPS30 and two IPS-7100 sensors. They are split across two hardware I²C buses, so two sensors with the same fixed address can be used together.
- **Four keyed analog inputs on the back.** A 2×2 block of JST PH connectors (J10, J15, J16, J17) replaces V3's single 3-pin header, which carried three signals and no power or ground. Each connector now has its own signal, supply and ground: two at 3.3 V and two at 5 V.
- **A second ADS1115 ADC (U4).** It provides the fourth analog channel. Its ADDR pin is tied to SCL, giving address `0x4B`, so it cannot clash with the first ADC at `0x48` (or `0x49` with JP2 closed).
- **Dividers on the 5 V analog inputs.** 10 kΩ / 15 kΩ dividers scale 5 V down to 3 V for the 3.3 V ADCs.

### Changed

- **New host board.** The pinout was remapped to the Orange Pi Zero 3W:

  | Function | V3 | V4 |
  | --- | --- | --- |
  | Qwiic (J8) and BME280 #1 | TWI1, pins 3 / 5 | TWI0, pins 3 / 5 |
  | ADS1115 | TWI0, pins 22 / 15 | TWI0, pins 3 / 5 |
  | BME280 #2 | TWI2, pins 27 / 28 | TWI1, pins 38 / 40 |
  | COZIR CO₂ (J5) | UART4, pins 7 / 16 | UART7, pins 16 / 18 |
  | Serial (J6) | UART5, pins 11 / 13 | UART2, pins 11 / 13 |
  | SPI (J7) | SPI1 | SPI3, same pins |
  | 5 V I²C (J4) | Labelled TWI3, pins 29 / 31 | Software I²C, same pins |

- **Taller stacking header.** J1 is now the extra-tall Adafruit 1979 2×20 header. Its pins pass through the board, so the GPIO stays accessible from the other side.
- **Cleaner routing and labels.** The board was rerouted around the new connectors, with silkscreen labels for each sensor port, bus and voltage.

### Fixed

- V3 had two incomplete connections: the +3.3 V rail was split into two sections, and the ground on header pin 30 was not connected. Both are routed in V4, and KiCad reports no unconnected pads.

### Removed

- Two Qwiic connectors (J2 and J9).

## Connectors

| Ref | Use | Interface | Supply |
| --- | --- | --- | --- |
| J12, J14 | SPS30 [1], IPS-7100 [1] | I²C1 | 5 V |
| J13, J3 | SPS30 [2], IPS-7100 [2] | I²C0 | 5 V |
| J8 | Qwiic | I²C0 | 3.3 V |
| J4 | Level-shifted I²C | Software I²C | 5 V |
| J5 | COZIR CO₂ sensor | UART7 | 3.3 V |
| J6 | Serial | UART2 | 5 V |
| J7 | OPC-N3 | SPI3 | 5 V |
| J10, J15 | Analog A1, A2 | ADS1115 `0x48` | 3.3 V |
| J16 | Analog A3 | ADS1115 `0x48` | 5 V |
| J17 | Analog A4 | ADS1115 `0x4B` | 5 V |
| J11 | USB-C power input | – | 5 V |

Also on the board: two BME280 climate sensors, a TGS2611 methane sensor and a WS2812B RGB LED.

> **Check voltages before connecting a sensor.** The four particulate ports supply 5 V, but their SDA and SCL lines go straight to 3.3 V GPIO. J4 and J6 use the Qwiic connector shape but supply 5 V, so do not plug standard 3.3 V Qwiic modules into them.

Multiply A3 and A4 readings by 5/3 to undo the divider. The full pin mapping is in [`Zero3W_pinout.md`](Zero3W_pinout.md).

## Status

**Review the design before ordering boards.** The project notes record that this revision had not been powered or tested with sensors when they were written.

| KiCad 10.0.8 check | Result |
| --- | --- |
| Unconnected pads | 0 |
| Board rule errors | 0 (52 warnings) |
| Schematic-to-board mismatches | 18 |
| Schematic rule errors | 4, all "power input not driven" (110 warnings) |

The main open item is **Q3, the USB power MOSFET**, carried over from V3. Its schematic pin numbers do not match its footprint, and the circuit may allow current to flow back into the USB-C port. U1 and R14 also have pin-number mismatches.

## Files

| Path | Contents |
| --- | --- |
| `Dream_V4_Zero3W.kicad_pro` | KiCad project (open this) |
| `Dream_V4_Zero3W.kicad_sch`, `.kicad_pcb` | Schematic and board layout |
| `Dream_V4_Zero3W.step`, `.stl` | 3D models of the board |
| `Zero3W_pinout.md` | Pin mapping and design notes |
| `Zero3W_DRC.rpt`, `Zero3W_ERC.rpt` | Rule-check reports from 1 December 2026, before the final layout edit |
| `Zero3W_top.png`, `Zero3W_bottom.png` | Older renders from before the final layout edit |
| `models/`, `*.pretty/`, `*.kicad_sym` | Project 3D models, footprints and symbols |

J12 and J14 moved in the final layout edit, so use the images above for their positions rather than the older renders or the position column in `Zero3W_pinout.md`.

Open the project in **KiCad 10**. Some footprints come from the [SparkFun KiCad libraries](https://github.com/sparkfun/SparkFun-KiCad-Libraries). The board opens without them, but KiCad will show missing-library warnings.

## Credits

Dream is a MINTS-AI team project by Lakitha Wijeratne, John Phelan, Leonardo Murillo, Dheeraj Somashekar and Rittik Patra. For V4, Dheeraj Somashekar added the SPS30 and IPS-7100 ports, stacking header and analog input block, and Rittik Patra made the initial Orange Pi Zero 3W port.

Earlier versions: [Dream V2](https://github.com/Dheerajsom/MINTS_DREAM_V2) and the [MINTS PCB repository](https://github.com/mi3nts/PCBMints2025), which includes V3.

## License

[MIT](LICENSE)
