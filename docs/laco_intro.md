# What is the Laco Compiler?

**Laco** (Lambda Combination compiler) compiles **Animula-Scheme** (an R7RS-small embedded dialect) ahead-of-time into compact, deterministic **LEF** bytecode for **[Animula-ng](animula_intro.md)**.

Its middle-end transforms source programs through **CPS (Continuation-Passing Style)** and LIR optimization passes — performing dead-code elimination, constant folding (with 32-bit integer / 16-bit rational overflow guards), closure conversion, and pattern-match decision-tree compilation — before emitting stack-balanced `.lef` bytecode.

## Architecture

<center>
<img src="../img/laco_arch_intro.png" alt="Laco architecture" width="800" />
</center>

1. **Front-end**: R7RS-small parser, hygienic `syntax-rules` macro expander, and library loader (`(scheme base)`, `(laco match)`, `(srfi 1)`, etc.).
2. **Middle-end**: CPS conversion, delta reduction, constant propagation, escape analysis, closure conversion/lifting, and LIR lowering.
3. **Back-end**: SASM optimizer (including pop-slide tail-block merging for `(laco match)` and compile-time kernel-tier primitive validation) and deterministic `.lef` assembler.

## Usage & CLI Options

```bash
laco [options] filename
```

| Option | Description |
| --- | --- |
| `-o, --output=file` | Output path (default: `<input>.lef`). |
| `-t, --output-type=type` | Inspect an intermediate stage: `ast`, `cps`, `lir`, `opt`, or `sasm`. |
| `--tier=kernel` | Compile for the `animula-boom` kernel tier (strips `display`/I/O, rejects floats and disallowed primitives at compile time). |
| `-L, --library-path=dir` | Add an extra R7RS library search directory (repeatable; also honors `LACO_LIBRARY_PATH`). |
| `-v, --version` | Print Laco version. |
| `--help` | Show CLI help. |

## Inspecting Optimized CPS

Given `a.scm`:

```scheme
(define (add x y) (+ x y))

(add 1 2)
```

Run `laco -t opt a.scm`:

```scheme
(module
  (define add
    (lambda (#{#kont-93}# x94 y95)
      ((local #{#kont-93}# 0)
       (+ (local x94 1) (local y95 2)))))
  ((global add) return 1 2))
```

Use `-t cps` for raw CPS or `-t sasm` for the final stack-machine assembly.

## Deterministic Output

Laco iterates top-level bindings in sorted symbol-name order, so repeated builds of the same source produce **byte-identical `.lef` files** across runs.
