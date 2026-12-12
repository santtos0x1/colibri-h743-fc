# Colibri H743 Flight Controller

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990389.svg)](https://doi.org/10.5281/zenodo.24990389)

Open-hardware, 4-layer flight controller for multirotors and other UAVs, built around the **STM32H743VIT6** (Arm Cortex-M7 @ 480 MHz). Designed in **KiCad 10** and prepared for assembly at **JLCPCB**.

> **Status:** v2.0 hardware design complete (ERC/DRC clean, 0 errors). The first prototype batch has not been fabricated yet, and the firmware is still in progress. **Not flight-tested.**

<p align="center">
  <img src="docs/images/banner.png" alt="Colibri H743 — 4-layer stackup" width="850">
</p>

## What's new in v2.0

- **CAN bus** connector with an MCP2562-H transceiver (DroneCAN peripherals)
- **4-in-1 ESC connector** (8-pin JST-SH): four motor outputs, current sense (ADC) and ESC telemetry (UART RX)
- **Second buck converter: 9 V BEC** for video transmitters, cameras and similar loads
- **Auxiliary outputs:** 3 auxiliary motor pads and 1 servo pad
- **VBAT protection:** SMAJ26A TVS diode
- **Test pads** for GND, 3.3 V, 5 V and 9 V
- **Status LEDs**
- **All connectors changed to the JST-SH (1.0 mm) standard**

## Highlights

- **STM32H743VIT6** (LQFP-100): Cortex-M7 @ 480 MHz, 2 MB Flash, 1 MB RAM, FPU, 8 MHz external crystal
- **Dual redundant IMUs**: 2x TDK IIM-42652-P, each on its own SPI bus with a dedicated interrupt line
- **Onboard barometer**: ST LPS22DF
- **microSD slot** (4-bit interface) for flight logs
- **CAN interface** (MCP2562-H-MF transceiver)
- **Integrated 5 V and 9 V BECs** (2x MP9943GQ-Z) and **3.3 V / 1 A LDO** (AP7361C-33E)
- **USB Type-C** with USBLC6-2SC6 ESD protection
- **6 UART connectors**, 2 I2C buses, CAN, 4-in-1 ESC connector, 3 auxiliary motor pads, 1 servo pad, SWD
- Battery voltage and current sensing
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
| Buck converters | 2x MP9943GQ-Z (QFN-8, 3x3 mm) | Synchronous step-down: one for the 5 V rail, one for the 9 V rail |
| 3.3 V regulator | AP7361C-33E | 1 A LDO for MCU, `VDDA`, IMUs, barometer and microSD |
| CAN | MCP2562-H-MF (U8) | CAN transceiver, 120 Ω resistor (R28) |
| Input protection | SMAJ26A (D4) | TVS diode on VBAT |
| USB | USB Type-C (USB 2.0) | USBLC6-2SC6 TVS on `USB_DP`, `USB_DM` and `USB_VBUS` |
| Reset / boot | `NRST` with 100 nF filtering, BOOT push-button | Bootloader/DFU entry |
| Connectors | JST-SH 1.0 mm (SMD, side entry) | 3 to 8 pins, depending on the interface |
| PCB | 4-layer FR-4 | Internal GND and power planes |

## Power Architecture

```
VBAT (4S) -> D4 (SMAJ26A TVS)
                |
                +-> MP9943GQ-Z buck (~5.35 V) -> D5 (SS34, ~0.35 V drop) -> 5 V rail (BEC)
                |                                                              |
                |                                          AP7361C-33E LDO -> 3.3 V rail (1 A)
                |
                +-> MP9943GQ-Z buck (~9.1 V) -> 9 V rail (BEC)
```

- **5 V BEC** for external peripherals (GPS, RC receiver, telemetry, etc.)
- **9 V BEC** for video transmitters, cameras and similar loads
- **3.3 V / 1 A** dedicated to the MCU, IMUs, barometer and microSD
- Each buck output is set by its feedback divider (reference 0.792 V):

  ```
  VOUT = 0.792 V x (1 + R_top / R_bottom)

  5 V buck:  R16 = 44.2 kΩ, R17 = 7.68 kΩ  ->  VOUT ≈ 5.35 V before D5, ≈ 5.0 V on the 5 V rail
  9 V buck:  R29 = 44.2 kΩ, R30 = 4.22 kΩ  ->  VOUT ≈ 9.1 V
  ```

- **Input voltage:** the board is designed for a **4S** battery but it also accepts **6S**. The MP9943GQ-Z itself accepts up to 36 V, but the input capacitors are rated for 35 V, so do not exceed the designed battery range until higher voltages have been validated on hardware.
- **VBAT protection:** a SMAJ26A TVS diode (D4) clamps voltage spikes on the battery input.

## Connectors and Interfaces

All connectors are **JST-SH (1.0 mm pitch)**, except for the solder pads.

| Connector (schematic) | Signals | Intended use |
| --- | --- | --- |
| `PWM_CONN1` (8-pin) | `TIM1_CH1_PWM1`, `TIM4_CH1_PWM2`, `TIM5_CH4_PWM3`, `TIM5_CH3_PWM4`, current sense (`ADC3_INP`, `PC3_C`), ESC telemetry RX | **4-in-1 ESC**: 4 motor outputs (DShot / Oneshot / PWM capability to be validated), current sense and ESC telemetry |
| `CAN_CONN1` | `CANH` / `CANL` | CAN bus (DroneCAN peripherals) |
| `RC_CONN_USART6` | `USART6_RC_TX` / `USART6_RC_RX`, 5 V, GND | RC receiver (CRSF / ELRS / SBUS) |
| `TEL1_CONNN_UART4` | `UART4_TEL1_TX` / `UART4_TEL1_RX` | Telemetry radio or companion computer |
| `TEL2_CONN_UART7` | `UART7_TEL2_TX` / `UART7_TEL2_RX` | Second telemetry port, MSP DisplayPort VTX |
| `GPSCOMPASS_CONN_UART8_I2C1` (6-pin) | `UART8_GPS_TX` / `UART8_GPS_RX`, `I2C1_SCL` / `I2C1_SDA` | GPS module and external compass |
| `CONN_USART1` | `USART1_TX` (`PB14`) / `USART1_RX` (`PB15`) | General-purpose serial |
| `CONN_USART3` | `USART3_TX` / `USART3_RX` | General-purpose serial |
| `I2C4_CONN1` | `I2C4_SCL` / `I2C4_SDA` | External I2C sensors |
| `SWD_CONN1` (3-pin) | `PA13` (`SWDIO`), `PA14` (`SWCLK`), GND | ST-Link V2/V3 debugging and flashing |
| `AUX1_PAD1`, `AUX2_PAD1`, `AUX3_PAD1` | Auxiliary motor signals | 3 auxiliary motor outputs (solder pads) |
| `SERVO_PAD1` | Servo signal | 1 servo output (solder pad) |
| `GND_PAD1`-`3`, `3V3_PAD1`, `5V_PAD1`-`2`, `9V_PAD1` | GND, 3.3 V, 5 V, 9 V | Test and measurement pads |
| USB-C (`J1`) | `USB_DP`, `USB_DM`, `USB_VBUS`, CC1/CC2 | Configuration, firmware updates, logs |
| microSD (`J2`) | `DAT0`-`DAT3`, `CMD`, `SD_CLK` | Flight log storage |
| Status LEDs | `LED_STATUS`, `TIM17_CH1_LED`, power LED | Status indication and LED output |

The current sense input is scaled to the 3.3 V range of the ADC through a resistor divider (see the schematic for the values). Battery voltage is sensed on `PC2_C` (`BATT_V`, `ADC3`) through a precision (1 %) resistor divider with a 100 nF filter capacitor.

## Design Notes

### Sensor redundancy
Two IIM-42652-P IMUs sit on independent SPI buses, so a failure or noise problem on one sensor does not take down the other. Each IMU has its own chip select.

### Power integrity
Synchronous buck converters handle the battery step-down for the 5 V and 9 V rails, and a downstream LDO provides a clean 3.3 V rail for the MCU, its analog domain (`VDDA`) and the noise-sensitive inertial sensors, rejecting switching ripple.

### Signal integrity and protection
The `USBLC6-2SC6` TVS array is placed next to the Type-C receptacle, with `USB_DP` / `USB_DM` passing through it to `USB_DP_MCU` / `USB_DM_MCU`, which avoids stub reflections and protects against hot-plug ESD events. The battery input is protected by a SMAJ26A TVS diode.

### Design for assembly (JLCPCB PCBA)
Component selection favors JLCPCB Basic Parts and high-stock Extended Parts (e.g., LCSC `C7519`, `C477821`) to simplify SMT assembly and keep the BOM small.

## Firmware Support

| Autopilot | Status | Notes |
| --- | --- | --- |
| ArduPilot | In progress | Board definition via `hwdef` (v2.0) |
| PX4 | In development | Board support being ported alongside the ArduPilot work |

Both ports are based on the pin assignments in the schematic, so the hardware is not tied to a single stack. The board is not yet validated with either firmware; see the roadmap below.

## Getting Started

### Open the design
1. Install **KiCad 10.0** or newer.
2. Open the KiCad project file (`.kicad_pro`) and then the top-level schematic (A3, Rev V2.0).

### Order the board
1. In KiCad, export the Gerber and drill files, the BOM and the component placement (CPL) file.
2. Upload them to JLCPCB: 4 layers, FR-4, PCB assembly enabled.
3. Check the BOM/CPL matching in the JLCPCB assembly preview before paying.

### Flash and debug
Connect an ST-Link V2/V3 to `SWD_CONN1` (`SWDIO`, `SWCLK`, GND). The USB-C port and the BOOT button allow bootloader (DFU) entry.

## Revisions

| Version | Status | Description |
| --- | --- | --- |
| **v2.0.0** | Design complete | CAN, 4-in-1 ESC connector, 9 V BEC, auxiliary outputs, status LEDs, VBAT TVS, test pads, JST-SH connectors |
| v1.0.1 | Design complete | Component placement revision, VREF/VSSA decoupling |
| v1.0.0 | Design complete | First public release |

Each revision is tagged in Git and archived on Zenodo.

## Roadmap

- [x] Core MCU (`STM32H743VIT6`) schematic and decoupling network
- [x] Power stage (`MP9943GQ-Z`, `AP7361C-33E`) and `NRST` reset conditioning
- [x] USB Type-C interface with `USBLC6-2SC6` ESD protection
- [x] `ADC3` analog voltage dividers and RC filtering
- [x] Complete 4-layer PCB routing and differential pair impedance verification
- [x] v2.0: CAN, 4-in-1 ESC connector, 9 V BEC, auxiliary outputs and VBAT protection
- [x] Zero-error ERC/DRC sign-off (v2.0)
- [ ] First prototype batch fabrication and bring-up
- [ ] Finish ArduPilot `hwdef` for flight controller
- [ ] PX4 board support (Soon)
- [ ] First flight tests

## Safety

This is experimental hardware. Always bench-test with **propellers removed**, use a current-limited supply for first power-up, and verify every voltage rail (including the 9 V rail) before connecting sensors, a video transmitter, a camera or a battery.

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
