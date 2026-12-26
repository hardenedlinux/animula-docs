# Alonzo Board Quick Start

<center>
<img src="../img/_MG_4241_transparent.png" alt="Animula Alonzo" width="800" />
</center>

Get your **Animula Alonzo** board running **Animula-ng** Scheme bytecode in minutes.

## 1. Install the Laco Compiler

```bash
sudo apt install gettext texinfo guile-3.0 guile-3.0-dev build-essential make automake autoconf libtool git

git clone https://github.com/hardenedlinux/laco.git
cd laco
./configure --prefix=/usr
make -j$(nproc)
sudo make install
```

*(Optionally, test your `.lef` locally on GNU/Linux using `animula-ng` — see [Quick Start on GNU/Linux](quick_start.md).)*

## 2. Write Your First Program

Save `program.scm`:

```scheme
(define (fib-iter n a b)
  (if (= n 0)
      a
      (fib-iter (- n 1) b (+ a b))))

(display "Hello from animula-ng on Alonzo!\n")
(display "fib(10) = ")
(display (fib-iter 10 0 1))
(newline)
```

*(For language rules, supported libraries, and AI/SpecAwase guidance, see [Animula-Scheme Reference](animula_scheme.md).)*

## 3. Compile to `.lef` Bytecode

```bash
laco program.scm -o program.lef
```

## 4. Copy to TF Card and Run

1. Copy **`program.lef`** (exact filename, max 16 KB on default Alonzo config) to the root of a FAT32-formatted TF card.
2. Insert the TF card into Alonzo and power it via USB Type-C.

<center>
<img src="../img/8G-tf-card.jpg" title="TF card" alt="TF card" width="450"/>
</center>

If no `program.lef` is found (or no TF card is inserted), `animula-ng` automatically executes its built-in demo (`demo/hello.scm`).

## 5. Observe Output & LED Heartbeat

- **Serial console**: connect a USB-UART adapter to `J4.3` (`USART1_TX`, `PA9`), `J4.4` (`USART1_RX`, `PA10`), and `J4.2` (`GND`) at **`115200 8N1`**.
  ```text
  animula-ng 0.0.1 on zephyr (animula_alonzo/stm32f411xe), gc=mark-sweep, pool=64 KiB
  animula: running /SD:/program.lef (...)
  Hello from animula-ng on Alonzo!
  fib(10) = 55
  animula: done status=HALT gc=0
  ```
- **LED status**:
  - **Green LED (`PC14`) blinking every 500 ms**: program finished cleanly (`AN_HALT`).
  - **Red LED (`PC13`) blinking every 150 ms**: load or runtime error (check serial output).

*Tip: You can always update or recover the bootloader over USB Type-C using `dfu-util` — see the [Bootloader & Firmware Upgrade Guide](alonzo_firmware_upgrade.md).*
