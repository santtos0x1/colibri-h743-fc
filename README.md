# Colibri H743 Flight Controller

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990389.svg)](https://doi.org/10.5281/zenodo.24990389)

<!-- Add a board render or photo here, e.g. docs/images/board-top.png -->

Open-hardware, 4-layer flight controller for multirotors and other UAVs, built around the **STM32H743VIT6** (Arm Cortex-M7 @ 480 MHz). Designed in **KiCad 9** and prepared for assembly at **JLCPCB**.

> **Status:** hardware design complete (ERC/DRC clean, JLCPCB DFM check passed). The first prototype batch (v1.0) has not been fabricated yet, and the firmware is still in progress. **Not flight-tested.**

<p align="center">
  <img src="docs/images/banner.png" alt="Colibri H743 — 4-layer stackup" width="850">
</p>

## Highlights

- **STM32H743VIT6** (LQFP-100): Cortex-M7 @ 480 MHz, 2 MB Flash, 1 MB RAM, FPU, 8 MHz external crystal
- **Dual redundant IMUs**: 2x TDK IIM-42652-P, each on its own SPI bus with a dedicated interrupt line
- **Onboard barometer**: ST LPS22DF
- **microSD slot** (4-bit interface) for flight logs
- **Integrated 5 V / 3 A BEC** (MP9943GQ-Z) and **3.3 V / 1 A LDO** (AP7361C-33E)
- **USB Type-C** with USBLC6-2SC6 ESD protection
- **6 UART connectors**, 2 I2C buses, 1 SPI expansion port, 4 PWM outputs, 2 analog inputs, SWD
- 4-layer FR-4 stackup with dedicated internal GND and power planes
- **Firmware targets:** ArduPilot (`hwdef`) and PX4 (board support in development)

## Specifications

| Subsystem | Component | Details |
| --- | --- | --- |
| Microcontroller | STM32H743VIT6 (LQFP-100) | Cortex-M7 @ 480 MHz, 2 MB Flash, 1 MB RAM, FPU |
| Clock | 8 MHz crystal (Y1) | 15 pF load capacitors |
| IMU | 2x IIM-42652-P (U4, U5) | SPI, redundant, separate buses and chip selects |
| Barometer | LPS22DF (U6) | Onboard, dedicated chip select (`BAR1_CS`) |
| Storage | microSD (J2) | 4-bit data bus (`DAT0`-`DAT3`, `CMD`, `SD_CLK`) |
| Buck converter | MP9943GQ-Z (QFN-8, 3x3 mm) | Synchronous step-down, 5 V rail, 3 A continuous |
| 3.3 V regulator | AP7361C-33E | 1 A LDO for MCU, `VDDA`, IMUs, barometer and microSD |
| USB | USB Type-C (USB 2.0) | USBLC6-2SC6 TVS on `USB_DP`, `USB_DM` and `USB_VBUS` |
| Reset / boot | `NRST` with 100 nF filtering, BOOT push-button | Bootloader/DFU entry |
| PCB | 4-layer FR-4 | Internal GND and power planes |

## Power Architecture

```
Battery (VIN pads, 4S) -> MP9943GQ-Z buck (~5.35 V) -> D5 (SS34, ~0.35 V drop) -> 5 V rail (BEC, 3 A)
                                                                                      |
                                                                  AP7361C-33E LDO -> 3.3 V rail (1 A)
```

- **BEC 5 V / 3 A** for external peripherals (GPS, RC receiver, telemetry, etc.)
- **3.3 V / 1 A** dedicated to the MCU, IMUs, barometer and microSD
- The buck output is set by the feedback divider `R16 = 44.2 kΩ` and `R17 = 7.68 kΩ` (reference 0.792 V):

  ```
  R17 = R16 / ((VOUT / 0.792 V) - 1)   ->   VOUT ≈ 5.35 V before D5, ≈ 5.0 V on the 5 V rail
  ```

- **Input voltage:** the board is designed for a **4S LiPo** (16.8 V max). The MP9943GQ-Z itself accepts up to 36 V, but the input capacitors are rated for 35 V, so do not exceed the designed battery range until higher voltages have been validated on hardware.

## Connectors and Interfaces

| Connector (schematic) | Signals | Intended use |
| --- | --- | --- |
| `VIN` / `GND` pads | Battery + / - | Main power input (solder pads) |
| `RC_CONN_USART6` | `USART6_RC_TX` / `USART6_RC_RX`, 5 V, GND | RC receiver (CRSF / ELRS / SBUS) |
| `TEL1_CONN_UART4` | `UART4_TEL1_TX` / `UART4_TEL1_RX` | Telemetry radio or companion computer |
| `TEL2_CONN_UART7` | `UART7_TEL2_TX` / `UART7_TEL2_RX` | Second telemetry port, MSP DisplayPort VTX |
| `GPSCOMPASS_CONN_UART8_I2C1` | `UART8_GPS_TX` / `UART8_GPS_RX`, `I2C1_SCL` / `I2C1_SDA` | GPS module and external compass |
| `CONN_USART1` | `USART1_TX` (`PB14`) / `USART1_RX` (`PB15`) | General-purpose serial (ESC telemetry, etc.) |
| `CONN_USART3` | `USART3_TX` / `USART3_RX` | General-purpose serial |
| `I2C4_CONN1` | `I2C4_SCL` / `I2C4_SDA` | External I2C sensors |
| `SPI4_CONN1` | `SPI4_SCK` / `SPI4_MOSI` / `SPI4_MISO` / `SPI4_NSS` | External SPI peripheral |
| `PWM_CONN1` | `TIM1_CH1_PWM1`, `TIM4_CH1_PWM2`, `TIM5_CH4_PWM3`, `TIM5_CH3_PWM4` | 4 motor/servo outputs (DShot / Oneshot / PWM capability to be validated) |
| `ADC3_CONN1` | `ADC3_INP` (`PC3_C`) | Current sensor or analog airspeed, 0-5 V scaled to 3.21 V (`R24`/`R25`, 10 kΩ / 18 kΩ) |
| `SWD_CONN1` | `PA13` (`SWDIO`), `PA14` (`SWCLK`), GND | ST-Link V2/V3 debugging and flashing |
| USB-C (`P1`) | `USB_DP`, `USB_DM`, `USB_VBUS`, CC1/CC2 | Configuration, firmware updates, logs |
| microSD (`J2`) | `DAT0`-`DAT3`, `CMD`, `SD_CLK` | Flight log storage |
| Status LEDs | `LED_STATUS`, `TIM17_CH1_LED`, power LED | Status indication and LED output |

Battery voltage is sensed on `PC2_C` (`BATT_V`, `ADC3`) through a precision (1 %) resistor divider with a 100 nF filter capacitor.

## Design Notes

### Sensor redundancy
Two IIM-42652-P IMUs sit on independent SPI buses, so a failure or noise problem on one sensor does not take down the other. Each IMU has its own chip select and interrupt line.

### Power integrity
A synchronous buck converter handles the battery step-down, and a downstream LDO provides a clean 3.3 V rail for the MCU, its analog domain (`VDDA`) and the noise-sensitive inertial sensors, rejecting switching ripple.

### Signal integrity and protection
The `USBLC6-2SC6` TVS array is placed next to the Type-C receptacle, with `USB_DP` / `USB_DM` passing through it to `USB_DP_MCU` / `USB_DM_MCU`, which avoids stub reflections and protects against hot-plug ESD events.

### Design for assembly (JLCPCB PCBA)
Component selection favors JLCPCB Basic Parts and high-stock Extended Parts (e.g., LCSC `C7519`, `C477821`) to simplify SMT assembly and keep the BOM small.

## Firmware Support

| Autopilot | Status | Notes |
| --- | --- | --- |
| ArduPilot | In progress | Board definition via `hwdef` (v1.0) |
| PX4 | In development | Board support being ported alongside the ArduPilot work |

Both ports are based on the pin assignments in the schematic (`colibri-h743-fc-v1.kicad_sch`), so the hardware is not tied to a single stack. The board is not yet validated with either firmware; see the roadmap below.

## Getting Started

### Open the design
1. Install **KiCad 9.0** or newer.
2. Open the project and then the schematic `colibri-h743-fc-v1.kicad_sch` (A3, Rev V1.0).

### Order the board
1. In KiCad, export the Gerber and drill files, the BOM and the component placement (CPL) file.
2. Upload them to JLCPCB: 4 layers, FR-4, PCB assembly enabled.
3. Check the BOM/CPL matching in the JLCPCB assembly preview before paying.

### Flash and debug
Connect an ST-Link V2/V3 to `SWD_CONN1` (`SWDIO`, `SWCLK`, GND). The USB-C port and the BOOT button allow bootloader (DFU) entry.

## Roadmap

- [x] Core MCU (`STM32H743VIT6`) schematic and decoupling network
- [x] Power stage (`MP9943GQ-Z`, `AP7361C-33E`) and `NRST` reset conditioning
- [x] USB Type-C interface with `USBLC6-2SC6` ESD protection
- [x] `ADC3` analog voltage dividers and RC filtering
- [x] Complete 4-layer PCB routing and differential pair impedance verification
- [x] Zero-error ERC/DRC sign-off and JLCPCB DFM check
- [ ] First prototype batch fabrication (v1.0) and hardware-in-the-loop bring-up
- [ ] Finish ArduPilot `hwdef` for flight controller v1.0
- [ ] PX4 board support (in development)
- [ ] First flight tests

## Safety

This is experimental hardware. Always bench-test with **propellers removed**, use a current-limited supply for first power-up, and verify every voltage rail before connecting sensors or a battery.

## License

Copyright Ruan Santos 2026.

The Colibri H743 hardware (schematics, layout, Gerbers and BOM) is
licensed under the CERN-OHL-S v2 (`https://ohwr.org/cern_ohl_s_v2.txt`).

This project is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY,
INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A
PARTICULAR PURPOSE. Please see the CERN-OHL-S v2 for applicable conditions.

Source Location: `https://github.com/santtos0x1/colibri-h743-fc`

As this is a strongly reciprocal license, distributed modified versions
must retain this notice and publish their sources under the same license.
