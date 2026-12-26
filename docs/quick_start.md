# Getting Started: Build and Run Animula-ng on GNU/Linux

In this tutorial, you'll learn how to:

- Build the **Laco compiler**
- Build **Animula-ng** on GNU/Linux (default `GC=mas` and experimental `GC=obg`)
- Compile and run an **Animula-Scheme** program on your PC

Running `animula-ng` on GNU/Linux is the fastest way to develop and verify `.lef` programs before flashing them to the Alonzo board.

## 1. Install Dependencies

```bash
sudo apt install guile-3.0 guile-3.0-dev build-essential autoconf automake libtool gettext texinfo
```

## 2. Build and Install Laco

```bash
git clone https://github.com/hardenedlinux/laco
cd laco
./configure --prefix=/usr
make -j$(nproc)
sudo make install
```

Verify installation:

```bash
laco --version
```

## 3. Build Animula-ng (Host VM)

```bash
git clone --recursive https://github.com/hardenedlinux/animula-ng
cd animula-ng
make
```

This builds `build/linux/animula-vm` using the default `mark-sweep` collector (`GC=mas`).

To build with the experimental incremental generational collector (**OBG-NG**):

```bash
make GC=obg SUFFIX=-obg build/linux-obg/animula-vm
```

To run the full test suite (corpus, kernel tier, signatures, `boom-um`, and `OBG-NG`):

```bash
make test
```

## 4. Hello World

Save `hello.scm`:

```scheme
(display "hello world\n")
```

Compile it to deterministic `.lef` bytecode:

```bash
laco hello.scm -o hello.lef
```

Run it on `animula-ng`:

```bash
./build/linux/animula-vm hello.lef
# hello world
```

## What's Next?

- Read the [Animula-Scheme Language Reference & AI Guide](animula_scheme.md) for supported R7RS-small forms, primitives, and verifier rules.
- Build and flash Zephyr 4.5.1 firmware for the Alonzo board in [Build for Zephyr RTOS](animula_zephyr.md) and [Alonzo Quick Start](alonzo_quick_start.md).
