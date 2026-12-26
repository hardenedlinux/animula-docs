# Animula Alonzo Board Specification

<center>
<img src="../img/_MG_4241_transparent.png" alt="Animula Alonzo" width="800" />
</center>

## Features

The Animula Alonzo board is based on the ARM® Cortex®-M4F **STM32F411CEU6** MCU (UFQFPN48) running **Zephyr RTOS 4.5.1** and **Animula-ng**:

- 24 MHz HSE crystal → PLL → **96 MHz** SYSCLK (48 MHz USB OTG FS)
- **512 KB Flash** (128 KB Maker Bootloader at `0x08000000` + 384 KB Application at `0x08020000`)
- **128 KB SRAM** (64 KB static `boom_pool` reserved for Animula-ng by default)
- **FR8016HA** Bluetooth Low Energy co-processor (QFN32)
- 4 status LEDs: Red (`D2`), Green (`D3`), Blue (`D4`), White (`D5`)
- 3 buttons: `BOOT0` (`SW1`), `NRST` (`SW2`), User Button (`SW3`)
- Micro-SD (TF) card socket with card-detect pin (`J3`)
- USB Type-C (`J2`) supporting power, Li-ion charging (`TP4056`), and STM32 ROM **USB DFU**
- 2.54 mm header (`J4`) exposing console, SWD, GPIOs, I2C, and multiplexed BLE/SWD lines

## Verified Peripheral & Pin Mapping (Zephyr 4.5.1)

Verified against the Alonzo schematic (`alonzo.xml` / `hotfix.txt`) and the board definition at `hardenedlinux/animula-ng` (`bsp/zephyr/boards/animula/animula_alonzo/animula_alonzo.dts`):

| Function | STM32F411 Pin(s) | Notes |
| --- | --- | --- |
| `USART1` TX / RX (console) | `PA9` / `PA10` (`J4.3` / `J4.4`) | Default Zephyr boot/panic console, `115200 8N1`. |
| `USART2` TX / RX (BLE link) | `PA2` / `PA3` (`J4.15` / `J4.16`) | Connected to **FR8016HA `PC6` / `PC7`**. Dual-role: SWD during Maker Bootloader BLE flashing (`PA2=SWCLK`, `PA3=SWDIO`), `UART1` during normal BLE runtime. |
| BLE Power Gate (`ble_en`) | `PB2` (`BOOT1`) | Drives **`Q1` (`DMG2301L` P-Channel MOSFET)** with `R7` 100k pull-down to GND. **`GPIO_ACTIVE_LOW`**: `LOW` = BLE ON (default), `HIGH` = BLE OFF (enables cold power-cycle before SWD attach). |
| `SPI1` CS/SCK/MISO/MOSI (TF) | `PA4` / `PA5` / `PA6` / `PA7` | Micro-SD socket (`J3`). |
| TF Card Detect (`cd-gpios`) | `PB0` | `J3.5` with `R15` pull-down (`GPIO_ACTIVE_HIGH`). |
| `SPI2` CS/SCK/MISO/MOSI | `PB12` / `PB13` / `PB14` / `PB15` | General-purpose SPI header. |
| `I2C1` | `PB8` / `PB9` | **Disabled** in default DTS (routed to `J4.13`/`J4.14` as `TIM4_CH3`/`CH4` without pull-ups). |
| `I2C2` SCL / SDA | `PB10` / `PB3` | External pull-ups (`R19`/`R20`), enabled. |
| `I2C3` SCL / SDA | `PA8` / `PB4` | External pull-ups (`R17`/`R18`), enabled. |
| `USB OTG FS` D- / D+ | `PA11` / `PA12` (`J2` Type-C) | Supports STM32 built-in ROM USB DFU (`0483:df11`). |
| `LED0` (Red `D2`) | `PC13` | `GPIO_ACTIVE_HIGH` (cathode to GND). |
| `LED1` (Green `D3`) | `PC14` | `GPIO_ACTIVE_HIGH`. |
| `LED2` (Blue `D4`) | `PC15` | `GPIO_ACTIVE_HIGH`. |
| `LED3` (White `D5`) | `PA15` | `GPIO_ACTIVE_HIGH`. |
| User Button (`sw0` / `SW3`) | `PA1` | Pull-up `R14`, `GPIO_ACTIVE_LOW`. |
| Charge Enable (`CHG_EN`) | `PB1` | `TP4056` CE pin. |
| SWD (MCU Debug) | `PA13` (`SWDIO`) / `PA14` (`SWCLK`) | Exposed on `J4.5` / `J4.6` (with `J4.1` `+3V0`, `J4.2` `GND`). |

### FR8016HA Wiring Note
The FR8016HA internal ROM maps `UART0` to its `PA2`/`PA3` pins (test points `TP11`/`TP12` on Alonzo, **not** connected to the STM32). The STM32 `USART2` connects to **FR8016HA `PC6`/`PC7`** (pins 25/24), which support `SWCLK`/`SWDIO`, `URXD0`/`UTXD0`, and `URXD1`/`UTXD1`. BLE firmware MUST leave `PC6`/`PC7` as SWD for a short boot window (~300–500 ms) before remuxing them to **`UART1`** (`PORTC6_FUNC_UART1_RXD` / `PORTC7_FUNC_UART1_TXD`).

## Pin Description

<center>
<img src="../img/pins_description_20201231_1250_875.png" alt="pin description" width="900" />
</center>

## Hardware Summary

- **MCU**: [STM32F411CEU6](https://www.st.com/en/microcontrollers-microprocessors/stm32f411.html) — ARM® 32-bit Cortex®-M4F with FPU, up to 100 MHz (configured at 96 MHz), 512 KB Flash, 128 KB SRAM, UFQFPN48
- **BLE Co-Processor**: FreqChip **FR8016HA** (ARM Cortex-M3, QFN32)
- **Battery Charger**: [TP4056](http://www.tp4056.com/d/tp4056.pdf) Li-ion charging controller, 2.0 mm battery socket
- **Storage**: Micro-SD (TF) card socket (`/SD:` FAT32) — auto-loads `/SD:/program.lef`, `/SD:/firmware.bin`, and `/SD:/ble.bin`
