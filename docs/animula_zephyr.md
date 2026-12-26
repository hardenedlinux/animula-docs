# Build Animula-ng Firmware for Zephyr RTOS 4.5.1

**NOTE**: This guide is for developers building `animula-ng` firmware and the Alonzo Maker Bootloader from source on GNU/Linux.

All embedded code lives in the **`hardenedlinux/animula-ng`** monorepo (branch `feat/vos-zephyr-alonzo` during Stage 1–5 bring-up):

```text
animula-ng/
├── core/                                  # Pure C11 VM + verifier + GC
├── vos/zephyr/                            # Board-independent Zephyr 4.5.1 VOS
├── bsp/zephyr/boards/animula/animula_alonzo/  # Alonzo HWMv2 board & DTS
├── bootloader/                            # Maker Bootloader (128 KiB)
└── firmware/alonzo/                       # Alonzo application (384 KiB)
```

Both `bootloader/CMakeLists.txt` and `firmware/alonzo/CMakeLists.txt` automatically register `bsp/zephyr` as `BOARD_ROOT`, so no manual `-DBOARD_ROOT` flag is required.

## 1. Set Up Zephyr 4.5.1 and SDK 1.0.1

```bash
mkdir -p ~/Project/zephyr-rtos
cd ~/Project/zephyr-rtos
python3 -m venv .venv
source .venv/bin/activate
pip install west

west init zephyr -m https://github.com/zephyrproject-rtos/zephyr --mr v4.5.1
west update
west zephyr-export
west packages pip --install
```

Download and install Zephyr SDK (`1.0.1` tested on `alexon`):

```bash
export ZEPHYR_BASE=$HOME/Project/zephyr-rtos/zephyr
export ZEPHYR_TOOLCHAIN_VARIANT=zephyr
export ZEPHYR_SDK_INSTALL_DIR=$HOME/zephyr-sdk-1.0.1
```

## 2. Clone `animula-ng`

```bash
git clone --recursive https://github.com/hardenedlinux/animula-ng
cd animula-ng
git checkout feat/vos-zephyr-alonzo
```

## 3. Build Targets

### Maker Bootloader (`0x08000000`, 128 KB slot)

```bash
west build -p always -d /tmp/build-alonzo-bootloader -b animula_alonzo bootloader
```

Output: `/tmp/build-alonzo-bootloader/zephyr/zephyr.bin` (~47 KB Flash, ~87 KB RAM).

### Animula-ng Firmware (`0x08020000`, 384 KB slot, default `GC=mas`)

```bash
west build -p always -d /tmp/build-alonzo-ms -b animula_alonzo firmware/alonzo
```

Output: `/tmp/build-alonzo-ms/zephyr/zephyr.bin` (~92 KB Flash, ~77 KB RAM including 64 KiB static `boom_pool`).

### Animula-ng Firmware with Experimental `OBG-NG` Real-Time GC

```bash
west build -p always -d /tmp/build-alonzo-obg -b animula_alonzo firmware/alonzo -- -DCONFIG_ANIMULA_GC_OBG=y
```

Output: `/tmp/build-alonzo-obg/zephyr/zephyr.bin` (~96 KB Flash, ~78 KB RAM).

## 4. Flash to Hardware

Rename the application `zephyr.bin` to `firmware.bin` and copy it to a FAT32 TF card, or flash via USB DFU (`dfu-util`) / SWD as described in the [Bootloader & Firmware Upgrade Guide](alonzo_firmware_upgrade.md).
