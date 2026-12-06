# Colibri H743 Flight Controller

Hardware design for the **Colibri H743**, a custom 4-layer Unmanned Aerial Vehicle (UAV) flight controller built around the **STM32H743VIT6** microcontroller.

## Key Hardware Specifications

| Subsystem | Component / Specification | Engineering Details | 
| ----- | ----- | ----- | 
| **Microcontroller** | **STM32H743VIT6** (LQFP-100) | ARM Cortex-M7 @ $480\text{ MHz}$, $2\text{ MB}$ Flash, $1\text{ MB}$ RAM, FPU | 
| **PCB Stackup** | **4-Layer FR-4** | Dedicated internal `GND` and power planes for low-impedance return paths and EMI mitigation | 
| **Primary Power Stage** | **MP9943GQ-Z** (QFN-8 $3\times 3\text{ mm}$) | High-efficiency synchronous step-down converter (up to $36\text{ V}$ input, $3\text{ A}$ continuous output) | 
| **3.3 V LDO Regulation** | **AP7361C-33E** (SOT-223 / U-DFN) | $1\text{ A}$ low-dropout linear regulator providing a low-noise $3.3\text{ V}$ rail for MCU logic, `VDDA`, and IMU sensors | 
| **USB Interface** | **USB Type-C (16-Pin USB 2.0)** | - | 
| **ESD & Transient Protection** | **USBLC6-2SC6** (SOT-23-6) | Low-capacitance TVS diode array clamping `USB_DP`, `USB_DM`, and `USB_VBUS` with dedicated $100\text{ nF}$ decoupling | 
| **Reset Architecture** | Hardware `NRST` | External pull-up conditioning with $100\text{ nF}$ RC noise filtering | 
| **Analog Sensing (`ADC3`)** | `PC2_C` / `PC3_C` (`ADC3_INP`) | Precision resistor divider networks ($1\%$ tolerance) with $100\text{ nF}$ anti-aliasing / sample-and-hold capacitors for `VBAT` and $0\text{--}5\text{ V}$ current/airspeed inputs | 

## Board Connections & Interfaces

| Interface / Header | MCU Pins / Bus | Voltage / Logic Level | Typical UAV Peripheral | 
| ----- | ----- | ----- | ----- | 
| **Battery Input (`VBAT`)** | `MP9943GQ-Z` Input / `PC2_C` (`ADC3`) | LiPo Input (up to $36\text{ V}$ max) | Main battery power & scaled voltage telemetry (`BATT_V`) | 
| **Debug / Programming (`SWD`)** | `PA13` (`SWDIO`), `PA14` (`SWCLK`) | $3.3\text{ V}$ | ST-Link V2/V3 real-time debugging and bare-metal flashing | 
| **UART1** | `PB14` (`USART1_TX`), `PB15` (`USART1_RX`) | $3.3\text{ V}$ TTL | RC Receiver (CRSF / ELRS / SBUS) or primary telemetry radio | 
| **Additional UARTs** | `USART2`, `USART3`, `UART4`, `UART7`, `UART8` | $3.3\text{ V}$ TTL | GPS module, MSP DisplayPort VTX, ESC telemetry, and companion computer | 
| **Onboard IMU (`SPI`)** | High-speed `SPI` bus + `EXTI` interrupt | $3.3\text{ V}$ | Primary inertial measurement unit (gyroscope & accelerometer) | 
| **Magnetometer & Barometer (`I2C`)** | `I2C1` / `I2C2` (`SCL`, `SDA`) | $3.3\text{ V}$ (with pull-ups) | External GPS compass and onboard/external barometric altitude sensor | 
| **Motor & Servo Outputs (`PWM`)** | Hardware `TIM` PWM channels | $3.3\text{ V}$ / $5\text{ V}$ pull-up | ESC motor signals (DShot / Oneshot / PWM) and airframe servos | 
| **Current / Airspeed (`ADC3`)** | `PC3_C` (`ADC3_INP`) | $0\text{--}5\text{ V}$ input (scaled to $3.21\text{ V}$) | External current sensor or analog Pitot airspeed sensor | 

## Engineering & Design Highlights

### 1. Power Integrity

* **Wide-Input Step-Down & Low-Noise LDO Post-Regulation:** Built around the `MP9943GQ-Z` synchronous buck converter to efficiently step down LiPo battery voltages, paired downstream with the **AP7361C-33E** ($1\text{ A}$ low-dropout regulator) to reject switching ripple and deliver a clean, stable $3.3\text{ V}$ rail for the `STM32H743VIT6`, its analog domain (`VDDA`), and noise-sensitive inertial sensors.

### 2. Signal Integrity & Field Protection

* **USB 2.0 ESD Immunity:** Field hot-plugging events are mitigated by placing a `USBLC6-2SC6` TVS array directly in series with the differential data lines (`USB_DP` / `USB_DM` $\rightarrow$ `USB_DP_MCU` / `USB_DM_MCU`) right next to the Type-C receptacle, avoiding stub reflections.

### 3. Design for Assembly (JLCPCB PCBA)

* Component selection prioritizes **JLCPCB Basic Parts** and high-stock **Extended Parts** (e.g., LCSC `C7519`, `C477821`) to streamline single-sided/double-sided SMT assembly and minimize BOM overhead.

## Roadmap

* \[x\] Core MCU (`STM32H743VIT6`) schematic and decoupling network

* \[x\] Power stage (`MP9943GQ-Z`, `AP7361C-33E`) and `NRST` reset conditioning

* \[x\] 16-pin USB Type-C interface with `USBLC6-2SC6` ESD protection

* \[x\] `ADC3` analog voltage dividers and RC filtering

* \[x\] Complete 4-layer PCB routing and differential pair impedance verification

* \[x\] Zero-error ERC/DRC sign-off and JLCPCB DFM check

* \[ \] First prototype batch fabrication (`v1.0`) and hardware-in-the-loop bring-up

* \[ \] Finish flight controller v1.0 'hwdef' firmware
