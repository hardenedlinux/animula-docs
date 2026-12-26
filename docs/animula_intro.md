# Animula Virtual Machine Introduction

**Animula-ng** is a compact, load-time verified Scheme bytecode virtual machine written in pure C11 for embedded microcontrollers and constrained execution environments.

It runs above a flat, board-independent **VOS (Virtual OS)** interface (`vos/vos.h`), with sibling backends for:
- **Zephyr RTOS 4.5.1** (`vos/zephyr/`) — primary embedded runtime (e.g., Animula Alonzo / STM32F411).
- **GNU/Linux** (`vos/linux/`) — host testing, CI, and rapid prototyping.
- **Linux kernel security tier** (`vos/boom/` and `vos/boom-um/`) — separate `animula-boom` active-defense project sharing the same core.

## The Idea Behind Animula

Animula was inspired by [PICOBIT: A Compact Scheme System for Microcontrollers](http://www.iro.umontreal.ca/~feeley/papers/StAmourFeeleyIFL09.pdf), with its compiler ([Laco](laco_intro.md)) and runtime influenced by [GNU Guile](https://www.gnu.org/software/guile/) and [GCC](https://gcc.gnu.org/).

### Why Scheme?
- **Minimal syntax & uniform AST**: ideal for both human engineers and automated synthesis (**SpecAwase** / `writ`).
- **Standardized core**: R7RS-small subset ([Animula-Scheme reference](animula_scheme.md)).
- **Proper tail calls & closures**: expressive state machines without unbounded stack growth.
- **Rich resources**: classic CS literature such as [SICP](https://mitpress.mit.edu/sites/default/files/sicp/full-text/book/book.html).

## Execution Pipeline

```text
program.scm  ──(laco)──▶  program.lef  ──(core/verify.c)──▶  32-bit IR  ──(core/interp.c)
```

For example, a simple program `my.scm`:

```scheme
(display "hello world\n")
```

Compiled with `laco -t sasm my.scm`:

```scheme
(lef
  (memory
    (gen-intern-symbol-table)
    (main-entry))
  (program
    (label ____principio)
    (push-string-object "hello world\n")
    (prim-call 6 #t)
    (label-end ____principio)
    (halt))
  (clean))
```

In binary `.lef` form (`laco my.scm`), this entire program is only **43 bytes**:

```bash
hexdump -C my.lef
00000000  4c 45 46 00 00 01 00 00  00 08 00 00 00 11 00 00  |LEF.............|
00000010  00 00 00 00 00 00 00 00  00 00 e2 08 68 65 6c 6c  |............hell|
00000020  6f 20 77 6f 72 6c 64 0a  00 c6 ff                 |o world....|
0000002b
```

## Key Architecture Features of `animula-ng`

- **8-byte uniform tagged values**: heap references are word indices (never raw pointers), so bytecode semantics stay identical on 32-bit Cortex-M4F and 64-bit hosts.
- **Load-time verifier (`core/verify.c`)**: decodes every segment linearly, verifies balanced stack depth at every CFG join, checks call arities, computes per-function max stack, and enforces tier whitelists.
- **Static memory pool (`boom_pool`)**: zero libc `malloc`/`free` on MCU targets; all VM stack, loaded `.lef` buffers, and GC heap fit inside one fixed static buffer (64 KiB on Alonzo).
- **Two GC backends**:
  - `GC=mas` (default): classic non-moving mark-sweep collector with fixed mark stack (no recursion).
  - `GC=obg` (experimental): **OBG-NG** incremental generational object-cache collector for bounded low-latency pauses.
- **Formal verification**: core modules and parsers are continuously checked with **Frama-C Eva** and **CBMC** (zero alarms on our own C code).
- **Strict coding discipline**: no recursion, no function pointers in `core/`, bounded loops, fixed-width integers, no `errno`, no aborts.
