# Alonzo Board Bootloader and Firmware Upgrade Guide

Alonzo boards are designed so firmware upgrades and recovery are safe and brick-proof. Even standard-edition boards without a Saruman debugger can be recovered and upgraded over **USB Type-C** using the STM32 ROM **USB DFU** bootloader.

## Flash Memory Layout

| Region | Address Range | Size | Purpose |
| --- | --- | --- | --- |
| Maker Bootloader | `0x08000000` – `0x0801FFFF` | 128 KB | Self-updates `/SD:/firmware.bin` and `/SD:/ble.bin` (with `/SD:/FR8010H.FLM`) |
| Application (`animula-ng`) | `0x08020000` – `0x0807FFFF` | 384 KB | `CONFIG_FLASH_LOAD_OFFSET=0x20000` |

## Version Compatibility

Laco compiler and Animula VM versions follow `major.middle.minor`. Keep `major.middle` aligned between `laco` and your VM firmware.

---

## 1. Upgrade Animula VM Firmware (TF Card)

1. Copy **`firmware.bin`** (exact filename) to the root of a FAT32-formatted TF card.
2. Insert the TF card into Alonzo and power on.
3. The **Red LED (`PC13`)** blinks while flashing. Do not disconnect power until the **Green LED (`PC14`)** turns on.
4. Once finished, `firmware.bin` is automatically removed from the TF card and the VM starts (running `/SD:/program.lef` if present, or the built-in demo).

If power is interrupted mid-flash, simply power on again with `firmware.bin` still on the card — the Maker Bootloader lives in its own protected 128 KB region.

### Optional: Automatic BLE Firmware Update (Maker Bootloader)

Place both **`/SD:/ble.bin`** and **`/SD:/FR8010H.FLM`** on the TF card root. On boot, the Maker Bootloader updates `firmware.bin` first, then cold power-cycles the FR8016HA via `PB2` (`Q1` DMG2301L), bit-bangs SWD over `PA2`/`PA3` ↔ `PC6`/`PC7`, flashes and verifies the image via XIP readback, restores `USART2`, and removes both files on success.

---

## 2. Upgrade the Bootloader

### Option A: USB DFU (No Debugger Required — Works on Every Alonzo Board)

Every STM32F411CEU6 ships with an unerasable USB DFU bootloader in mask ROM (ST AN2606). On Alonzo:
- `SW1` pulls `BOOT0` high (`+3V0`),
- `PB2` (`BOOT1`) is pulled low by `R7` (100k),
- `SW2` triggers `NRST`,
- USB Type-C (`J2`) connects directly to `PA11`/`PA12` (`USB OTG FS`).

Steps:
1. Connect Alonzo to your computer with a USB Type-C cable.
2. Hold **`SW1` (`BOOT0`)**, tap **`SW2` (`NRST`)**, then release **`SW1`**.
3. Verify DFU enumeration:
   ```bash
   dfu-util -l
   # Look for: Found DFU: [0483:df11] ... (Internal Flash)
   ```
4. Flash the Maker Bootloader (at `0x08000000`):
   ```bash
   sudo dfu-util -a 0 -s 0x08000000:leave -D bootloader.bin
   ```
   *(Or flash an application directly to `0x08020000` with `-s 0x08020000:leave -D firmware.bin`.)*

On Windows, install the WinUSB driver via Zadig or use ST's STM32CubeProgrammer GUI in USB DFU mode.

### Option B: Saruman Debugger (Complete Pack) or Standard SWD Probe

Any standard SWD probe (Saruman, ST-Link, DAP-Link, J-Link) connects to `J4`:
- `J4.1` (`+3V0`), `J4.2` (`GND`), `J4.5` (`SWDIO` / `PA13`), `J4.6` (`SWCLK` / `PA14`).

<center>
<img src="../img/saruman_coin.png" title="Saruman debugger" alt="Saruman debugger" width="800"/>
</center>

<center>
<img src="../img/10-pin-ribbon.jpg" title="10-pin ribbon" alt="10-pin ribbon" width="450"/>
</center>

<center>
<img src="../img/debug_conn.jpg" title="Debug connect" alt="Debug connect" width="450"/>
</center>

**Note**: Power the Alonzo board via USB Type-C when using Saruman.

```bash
ls /dev/ttyACM*
sudo apt install gdb-multiarch
gdb-multiarch
(gdb) target extended-remote /dev/ttyACM0
(gdb) file bootloader.elf
(gdb) monitor swdp_scan
(gdb) attach 1
(gdb) load
```

After flashing, disconnect power, insert a TF card containing `firmware.bin`, and power back on to verify the Maker Bootloader update cycle.
