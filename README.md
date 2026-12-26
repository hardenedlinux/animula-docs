# Animula - A Verified Functional Programming VM for Embedded Systems

<center>
<img src="img/animula.png" alt="Animula logo"/>
</center>

[LambdaChip renamed to Animula](https://www.nalaginrut.com/archives/2022/10/09/lambdachip%20renamed%20to%20animula)

## LICENSE

All documentation in this repository is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License][cc-by-sa].

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png

## What is Animula?

**Animula** (Latin for *"a little soul"*) combines *functional programming*, *formal verification*, and *embedded systems*.

The current mainline implementation is **[animula-ng](https://github.com/hardenedlinux/animula-ng)** — a pure C11, load-time verified Scheme bytecode virtual machine built with:
- **Zero libc heap dependency**: runs on a single static `boom_pool` region (64 KiB on Alonzo / STM32F411 with 128 KiB SRAM).
- **Load-time bytecode verifier**: validates segment bounds, control-flow stack depths, call arities, and tier whitelists before executing a single instruction.
- **Pluggable GC**: stable non-moving mark-sweep (`GC=mas`) by default, plus experimental incremental generational **OBG-NG** (`GC=obg`) for bounded low-latency pauses.
- **Flat, portable VOS layer**: identical `vos/vos.h` API across Linux (`vos/linux/`), Zephyr 4.5.1 (`vos/zephyr/`), Linux kernel active defense (`vos/boom/`), and future targets such as FreeRTOS and seL4.
- **Formal verification**: Frama-C Eva and CBMC harnesses over our pure C core and parsers (third-party RTOS libraries are intentionally excluded).

Programs are written in **Animula-Scheme** (an R7RS-small embedded dialect), compiled ahead-of-time by **[Laco](https://github.com/hardenedlinux/laco)** into deterministic **LEF** bytecode. **SpecAwase** (our `writ`-based ADE SaaS) uses Animula-Scheme as its verified code-generation target.

## What is Functional Programming?

Functional programming reduces software complexity through pure composition and clear state transitions.

<center>
<img src="img/fp.png" alt="The features of functional programming" title="The features of functional programming" width="650"/>
</center>

## What Are Embedded Systems?

Embedded systems are the intelligence inside everyday hardware — sensors, controllers, gateways, and industrial devices.

<center>
<img src="img/embedded_system.jpg" alt="The application of embedded systems" title="The application of embedded systems" width="650"/>
</center>

## Why Scheme?

<center>
<img src="img/scheme_is_better.jpg" alt="The benefit of Scheme" title="The benefit of Scheme" width="800"/>
</center>

Inspired by Erann Gat’s paper *“Point of View: Lisp as an Alternative to Java”* and [LambdaNative](http://www.lambdanative.org/), Animula brings Scheme’s minimal syntax, tail-call optimization, and hygienic macros to constrained microcontrollers — making it ideal both for human developers and for AI-assisted verified synthesis (`writ` / SpecAwase).

## Licensing Details

- **animula-ng (VM, VOS, Zephyr firmware)**: GPL-2.0-or-later (`bootloader/` is LGPL-3.0-or-later)
- **Laco Compiler**: GPLv3+
- **Animula Alonzo Board (Hardware Design)** & **Documentation**: CC BY-SA 4.0

## How to buy Animula powered hardware?

[GizVault Shop](https://gizvault.com/archives/animula-alonzo-revived)

## Documents

- **Language & Compiler**
  - [Animula-Scheme Reference & AI/SpecAwase Guide](docs/animula_scheme.md)
  - [Laco compiler introduction](docs/laco_intro.md)
  - [LEF bytecode format](docs/lef.md)
- **Animula-ng Virtual Machine**
  - [Animula VM introduction](docs/animula_intro.md)
  - [Quick Start on GNU/Linux](docs/quick_start.md)
  - [Build for Zephyr RTOS 4.5.1](docs/animula_zephyr.md)
- **Alonzo Hardware Board**
  - [Alonzo board spec](docs/alonzo_spec.md)
  - [Alonzo quick start](docs/alonzo_quick_start.md)
  - [Peripheral API guide](docs/alonzo_api.md)
  - [Bootloader & firmware upgrade guide (USB DFU / TF / Saruman)](docs/alonzo_firmware_upgrade.md)
- **Saruman Debugger**
  - [Saruman Intro](docs/saruman_intro.md)
  - [Debugging with Saruman](https://github.com/compuphase/Black-Magic-Probe-Book/blob/main/BlackMagicProbe.pdf)
- **Download**
  - [Download legacy firmware & bootloader archives](docs/download.md)
