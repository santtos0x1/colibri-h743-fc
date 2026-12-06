# Colibri H743 Flight Controller

## Features

- **MCU:** STM32H743VIT6 (ARM Cortex-M7 @ 480 MHz, 2 MB Flash, LQFP100)
- **IMUs:** 2x IIM-42652 (redundant, physically separated on independent SPI buses: `SPI1` and `SPI3`)
- **Barometer:** LPS22DF (`SPI1`)
- **Storage:** Onboard MicroSD slot (`SDMMC1`, 4-bit native mode) for Blackbox logging
- **UARTs:** 6x UART (`UART4`, `USART3`, `USART1`, `USART6`, `UART7`, `UART8`)
- **I2C:** 2x I2C (`I2C1`, `I2C4`)
- **External SPI:** 1x SPI expansion (`SPI4` on `PE11`–`PE14`)
- **PWM Outputs:** 5x PWM/DShot outputs (`TIM1`, `TIM4`, `TIM5`, `TIM17`)
- **Analog Sensing:** 2x 16-bit ADC channels (`ADC3` on `PC2_C` for VBAT and `PC3_C` for Current)
- **Power:** Dedicated **12V BEC** (VTX connector on `USART1`) + 5V rail for logic and peripherals
- **USB & Debug:** USB Type-C (`USB_OTG_FS` with `PA9` VBUS sensing), `SWD` header (`PA13`/`PA14`), `BOOT0` DFU button, and Status LED (`PD0`)

---

## UART Mapping

| Peripheral | Pins (TX / RX) | ArduPilot Port | Power Rail | Default Function |
| :--- | :--- | :--- | :--- | :--- |
| **USB** | `PA12` / `PA11` | `SERIAL0` | 5V (USB) | MAVLink / Console |
| **UART4** | `PA0` / `PA1` | `SERIAL1` | 5V | Telemetry 1 (`TELEM1`) |
| **USART3** | `PB10` / `PB11` | `SERIAL2` | 5V | Generic / Spare |
| **USART1** | `PB14` / `PB15` | `SERIAL3` | **12V** | VTX (MSP DisplayPort / RunCam WiFiLink) / Companion |
| **USART6** | `PC6` / `PC7` | `SERIAL4` | 5V | RC Input (`CRSF` / ExpressLRS / SBUS) |
| **UART7** | `PE8` / `PE7` | `SERIAL5` | 5V | Telemetry 2 (`TELEM2`) / ESC Telemetry |
| **UART8** | `PE1` / `PE0` | `SERIAL6` | 5V | GPS |

---

## RC Input

Default RC input is on **USART6** (`PC6`/`PC7`), configured for **CRSF (ExpressLRS)**. CRSF is non-inverted, full-duplex, and provides bi-directional telemetry back to the transmitter over the same connection.

## VTX Support (12V Rail)

The VTX connector uses **USART1** (`PB14`/`PB15`, 3.3V logic) and supports digital HD systems (such as **RunCam WiFiLink**) via MSP DisplayPort. Its power pin is supplied by a dedicated **12V BEC** — **do not connect 5V-only peripherals to this power pad**.

## PWM Output

| Output | Pin | Timer | Default Function |
| :--- | :--- | :--- | :--- |
| **PWM 1** | `PA8` | `TIM1_CH1` | Motor 1 (DShot / PWM) |
| **PWM 2** | `PB6` | `TIM4_CH1` | Motor 2 (DShot / PWM) |
| **PWM 3** | `PA2` | `TIM5_CH3` | Motor 3 (DShot / PWM) |
| **PWM 4** | `PA3` | `TIM5_CH4` | Motor 4 (DShot / PWM) |
| **PWM 5** | `PB7` | `TIM17_CH1N` | Auxiliary PWM / Beeper / LED |

> **Note:** `PWM 1` (`TIM1`), `PWM 2` (`TIM4`), and `PWM 5` (`TIM17`) run on independent timers, while `PWM 3` and `PWM 4` share `TIM5` (both channels must use the same output protocol/rate).

## Compass & I2C

The Colibri H743 does not have a built-in compass. Connect an external I2C magnetometer (or airspeed sensor) to **I2C1** (`PB8` SCL / `PB9` SDA) or **I2C4** (`PD12` SCL / `PD13` SDA).

## Storage

Onboard MicroSD slot (**SDMMC1**, 4-bit native bus on `PC8`–`PC12` and `PD2`) for high-rate Blackbox logging.

## Firmware

- **ArduPilot Target:** `ColibriH743` (`APJ_BOARD_ID: 10210`)
- **Bootloader:** `AP_Bootloader` (flashed via STM32 ROM DFU using the `BOOT0` button or via `SWD`)

## Physical

- **Mounting:** 30.5 x 30.5 mm, 3.2 mm holes (M3)
- **Dimensions:** 40 x 40 mm
