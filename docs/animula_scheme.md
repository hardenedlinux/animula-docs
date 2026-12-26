# Animula-Scheme Language Reference & AI Codegen Guide

This document is the canonical specification for **Animula-Scheme** — the
R7RS-small embedded Scheme dialect compiled by **Laco** into deterministic
`.lef` bytecode and verified/executed by **Animula-ng** (pure C11, static
`boom_pool`, Frama-C Eva / CBMC verified).

It is written for **two audiences**:
1. **SpecAwase (`writ`-based ADE SaaS) and AI code generators** emitting
   verified, verifier-clean Scheme targeting Animula-ng.
2. **Embedded engineers** reading, reviewing, or authoring `.scm` programs
   directly.

> **Source of truth**: Primitive numbers, arities, and tier flags match
> `animula-ng/core/prim_table.h` (`AN_PRIM_COUNT = 206`). Library exports
> match `laco/lib/**/*.sld`.

---

## 1. Execution Model & Tiers

Every Animula-Scheme program is compiled ahead-of-time:

```text
program.scm  ──(laco)──▶  program.lef  ──(verifier)──▶  IR  ──(animula-ng VM)
```

There are **two execution tiers**:

| Tier | Target | Compiler Flag | Notes |
| --- | --- | --- | --- |
| `full` | Embedded boards (Alonzo / STM32F411, Zephyr) & Linux host VM | *(default)* | R7RS-small subset + floats + console I/O + higher-order primitives (`map`, `for-each`, `apply`, `call-with-values`, `guard`). |
| `kernel` | Linux kernel active defense (`animula-boom`) | `laco --tier=kernel` | Pure integer/rational deterministic subset. **No** floats, **no** `display`/I/O, **no** higher-order primitives (`map`, `for-each`, `apply`), **no** `guard`/`with-exception-handler`. Overflow raises `AN_E_OVERFLOW`. |

**Hard rule for embedded / Alonzo codegen**: target the **`full`** tier unless
specifically generating policy code for `animula-boom`.

---

## 2. Explicitly Unsupported R7RS Features (Hard Constraints)

AI generators and `writ` backends **MUST NOT** emit any of the following:

| Feature | Status | Reason / Alternative |
| --- | --- | --- |
| `call/cc` / `call-with-current-continuation` | **Unsupported** | By design; use explicit state machines, tail calls, or `guard`. |
| `raise-continuable` (prim 47) | **Unsupported** | Escape-only exceptions (`raise` + `guard` / `with-exception-handler`). |
| `dynamic-wind` (prim 54) | **Unsupported** | Manage setup/teardown explicitly around `guard`. |
| `read-error?` (52), `file-error?` (53) | **Unsupported** | Check `error-object?` and `error-object-message` / `error-object-irritants`. |
| `eval`, `load`, runtime compilation | **Unsupported** | Ahead-of-time compilation only; `.lef` is verified at load time. |
| Bignums / arbitrary-precision ints | **Unsupported** | 32-bit signed exact integers only (planned separately). |
| Complex numbers with non-zero imag part | **Unsupported** | No complex runtime representation yet. |
| `symbol->string`, `string->symbol` | **Unsupported** | Use explicit symbol tags or string literals. |
| `number->string`, `string->number` | **Unsupported** | Format numbers with `display` or fixed lookup tables. |
| String ports (`open-input-string`, etc.) | **Unsupported** | Use `bytevector` / `string-ref` / `read-line`. |
| Threads / mutexes inside the VM | **Unsupported** | The VM is single-threaded; concurrency lives in the host OS/RTOS. |

---

## 3. Value Model, Numbers & Limits

Every runtime value is **8 bytes** on both 32-bit (ARM Cortex-M4F) and 64-bit
hosts. Heap references are **word indices** into the VM heap — never raw
pointers — so every access is bounds-checked.

| Type | Representation & Limits |
| --- | --- |
| Exact integer | 32-bit signed: `-2147483648` .. `2147483647`. |
| Exact rational | Signed 16-bit numerator / 16-bit denominator (sign stored in tag). |
| Inexact real | IEEE-754 single-precision float (`full` tier only; rejected in `kernel`). |
| String literal | Max **4096 bytes** (`AN_MAX_STR`). Literals are **immutable** (point into `.lef`). Mutable strings live on the heap (`make-string`). |
| Bytevector | Immutable literals live in `.lef`; mutable bytevectors live on the heap (`make-bytevector`). |
| Max code / IR | 65535 bytes per segment / 65000 IR instructions (`AN_MAX_CODE` / `AN_MAX_INSNS`). |
| Max single object | `ms`: 16,777,215 words; `obg` (default config): 65,535 words (256 KiB). |
| Max stack | 65000 slots overall; typical embedded config uses `256` slots (`stack_slots`). |
| Max call depth | Configurable (`depth_limit = 64` on Alonzo bring-up). |
| Overflow behavior | `full`: exact arithmetic that overflows widens to inexact float. `kernel`: raises `AN_E_OVERFLOW`. |

**Critical rule**: Never mutate string literals or bytevector literals with
`string-set!` / `bytevector-u8-set!`. Always allocate a mutable copy first
with `make-string` / `string-copy` / `make-bytevector` / `bytevector-copy`.

---

## 4. Syntax, Core Forms & Standard Libraries

### 4.1 Core Special Forms (Laco)
```text
quote   quasiquote   unquote   unquote-splicing
lambda  lambda*      define    define*    set!    if    begin
let     letrec       letrec*   delay
define-syntax        let-syntax   letrec-syntax   syntax-rules
```

### 4.2 Derived R7RS Macros
```text
cond   case   and   or   when   unless   let*   do
define-record-type   parameterize   guard   let-values   let*-values
```

### 4.3 Built-in R7RS & Laco Libraries
Programs may use `(import ...)` in library mode or write top-level legacy
scripts directly (legacy mode auto-expands variadic `+ - * / = < > <= >=`).

| Library | Tier | Key Exports |
| --- | --- | --- |
| `(scheme base)` | `full`, `kernel` | Core syntax, numbers, lists, strings, vectors, bytevectors, exceptions, `define-record-type`. |
| `(scheme case-lambda)` | `full`, `kernel` | `case-lambda`. |
| `(scheme char)` | `full`, `kernel` | Character predicates and case conversion. |
| `(scheme cxr)` | `full`, `kernel` | `caar` .. `cddddr`. |
| `(scheme inexact)` | `full` | Floating-point math (`sqrt`, etc.). |
| `(scheme lazy)` | `full`, `kernel` | `delay`, `force`, `make-promise`. |
| `(scheme write)` | `full` | `display`, `write` (currently prints like `display`). |
| `(laco match)` | `full`, `kernel` | Compile-time S-expr pattern matching: `match`, `match-lambda`, `match-let`, `match-let*`. Zero runtime globals, zero extra primitives. |
| `(srfi 1)` | `full`, `kernel` | List library (selectors, folds, search, lset, constructors). |
| `(srfi 2)` | `full`, `kernel` | `and-let*`. |
| `(srfi 26)` | `full`, `kernel` | `cut`, `cute`. |
| `(srfi 133)` | `full`, `kernel` | Vector library. |
| `(boom learn)` | `full`, `kernel` | Host-gated online learning helpers (`define-learn`, prims `128..144`). |
| `(boom model)` | `full`, `kernel` | Host-gated read-only `.sbm` model helpers (prims `145..149`). |

> On Alonzo default builds, `(boom learn)` and `(boom model)` are **not**
> required unless the application explicitly enables them.

---

## 5. Complete Primitive Reference (`core/prim_table.h`)

Column **Tier**: `both` = `full` & `kernel`; `full` = `full` tier only.
Arity is the **exact** primitive arity inside the VM (library wrappers may
support variadic calls via `laco-inline` or Scheme expansion).

### 5.1 Core Arithmetic & Math
| Prim | Arity | Tier | Notes |
| --- | --- | --- | --- |
| `+`, `-`, `*`, `/` | 2 | both | Variadic forms expand at compile time. |
| `modulo`, `remainder` | 2 | both | |
| `floor`, `ceiling`, `truncate`, `round` | 1 | both | |
| `floor/`, `truncate/` | 2 | both | Return 2 values. |
| `floor-quotient`, `floor-remainder` | 2 | both | |
| `truncate-quotient`, `truncate-remainder` | 2 | both | |
| `numerator`, `denominator` | 1 | both | |
| `square`, `exact-integer-sqrt` | 1 | both | |
| `expt` | 2 | both | |
| `exact` | 1 | both | |
| `inexact`, `sqrt`, `rationalize` | 1 | full | |

### 5.2 Comparisons & Numeric Predicates
| Prim | Arity | Tier |
| --- | --- | --- |
| `=`, `<`, `>`, `<=`, `>=` | 2 | both |
| `number?`, `integer?`, `real?`, `rational?`, `complex?` | 1 | both |
| `exact?`, `inexact?`, `exact-integer?` | 1 | both |
| `finite?`, `infinite?`, `nan?` | 1 | both |
| `zero?`, `positive?`, `negative?`, `odd?`, `even?` | 1 | both |

### 5.3 Equivalence & Type Predicates
| Prim | Arity | Tier |
| --- | --- | --- |
| `not` | 1 | both |
| `eq?`, `eqv?`, `equal?` | 2 | both |
| `null?`, `pair?`, `list?`, `vector?`, `bytevector?` | 1 | both |
| `string?`, `char?`, `keyword?`, `symbol?`, `boolean?` | 1 | both |
| `procedure?`, `primitive?`, `error-object?` | 1 | both |

### 5.4 Pairs, Lists, Vectors, Strings, Chars, Bytevectors
| Prim | Arity | Tier | Notes |
| --- | --- | --- | --- |
| `cons` | 2 | both | |
| `car`, `cdr` | 1 | both | |
| `set-car!`, `set-cdr!` | 2 | both | Triggers OBG-NG write barrier. |
| `list-ref`, `append` | 2 | both | |
| `list-set!` | 3 | both | |
| `list->string` | 1 | both | |
| `make-vector` | 2 | both | `(make-vector len fill)` |
| `vector-ref`, `vector-length` | 2 / 1 | both | |
| `vector-set!` | 3 | both | |
| `char->integer`, `integer->char` | 1 | both | |
| `%make-string` | 2 | both | Exposed via `make-string`. |
| `string` | 1 | both | |
| `string-length`, `string-ref`, `string-set!` | 1 / 2 / 3 | both | |
| `string=?` | 2 | both | |
| `substring` | 3 | both | |
| `%string-append`, `%string-copy`, `%string-copy!`, `%string-fill!` | 2/3/5/4 | both | Use R7RS wrappers. |
| `%make-bytevector` | 2 | both | Exposed via `make-bytevector`. |
| `bytevector-length`, `bytevector-u8-ref`, `bytevector-u8-set!` | 1 / 2 / 3 | both | |
| `%bytevector-copy`, `%bytevector-copy!`, `bytevector-append` | 3/5/2 | both | Use R7RS wrappers. |

### 5.5 Control, Higher-Order & Exceptions
| Prim | Arity | Tier | Notes |
| --- | --- | --- | --- |
| `apply`, `map`, `for-each` | 2 | full | Implemented with VM resume frames (no C recursion). |
| `%values` | 2 | both | Multi-value return helper. |
| `call-with-values` | 2 | full | |
| `with-exception-handler`, `%guard` | 2 | full | Escape-only; no continuable raise. |
| `raise` | 1 | both | In `kernel`, aborts invocation. |
| `%error` | 2 | both | Exposed via `error`. |
| `error-object-message`, `error-object-irritants` | 1 | both | |

### 5.6 Console, Timing & Host VOS Primitives (`full` tier)

Status reflects `animula-ng` branch `feat/vos-zephyr-alonzo`:

| Prim | ID | Arity | Status in `animula-ng` | Behavior |
| --- | --- | --- | --- | --- |
| `display` | 6 | 1 | **Wired** | Prints object via `os_write`. |
| `usleep` | 26 | 1 | **Wired** | Sleeps `us` microseconds via `os_sleep_us` (returns `AN_VOS_OK` / status). |
| `get-board-id` | 30 | 0 | **Wired** | Returns board string via `os_board_id` (e.g. `"animula_alonzo"`). |
| `read-char` | 34 | 0 | **Wired** | Reads 1 byte from `os_read` (returns char or `#f`/error status). |
| `read-string` | 35 | 1 | **Wired** | Reads up to `n` bytes via `os_read`. |
| `read-line` | 36 | 0 | **Wired** | Reads a line up to `256` bytes (`AN_READ_LINE_MAX`). |

### 5.7 Hardware Peripheral Primitives (`full` tier — Stage 2 Wiring)

Reserved in `core/prim_table.h` (numbering stable; C dispatch wiring in
`core/prim.c` is scheduled for Stage 2 of the Alonzo roadmap):

| Prim | ID | Arity | Purpose |
| --- | --- | --- | --- |
| `device-configure!` | 27 | 1 | Configure a GPIO pin symbol. |
| `gpio-set!` | 28 | 2 | Set GPIO logical level (`#t` / `#f`). |
| `gpio-toggle!` | 29 | 1 | Toggle GPIO logical level. |
| `gpio-get` | 106 | 1 | Read GPIO logical level. |
| `i2c-read-byte!` | 38 | 3 | Read 1 byte from `(dev addr reg)`. |
| `i2c-write-byte!` | 39 | 4 | Write 1 byte to `(dev addr reg val)`. |
| `i2c-read-list!` | 43 | 3 | Read register bytes as a list. |
| `i2c-write-list!` | 44 | 3 | Write register bytes from a list. |
| `i2c-read-bytevector!` | 70 | 3 | Read bytes into a bytevector. |
| `i2c-write-bytevector!` | 79 | 3 | Write bytes from a bytevector. |
| `spi-transceive!` | 42 | 4 | Full-duplex SPI transaction. |
| `vm-reset!` | 107 | 0 | Soft-reset the VM / reload program. |

---

## 6. Verifier, Tail Calls & Memory Discipline (Critical for AI / `writ`)

1. **Proper Tail Calls (TCO)**: Always write long-running embedded loops as
   tail-recursive functions or named `let`s. Non-tail recursion hits
   `depth_limit` (`AN_E_DEPTH`, default `64` on Alonzo).
2. **Avoid non-escaping closures that read parent locals in tight tail loops**:
   `laco` currently accesses parent locals of non-escaping closures via a
   static link (keeping the parent frame alive across tail calls). Pass state
   explicitly as loop parameters instead.
3. **Budget embedded RAM explicitly**: On Alonzo (STM32F411, 128 KiB SRAM),
   `CONFIG_ANIMULA_POOL_KB=64` holds the loaded `.lef` (when read from TF),
   VM stack, and GC heap (`32 KiB` default). Prefer:
   - Tail-recursive loops with scalar/small-tuple state;
   - Reusing pre-allocated `bytevector` / `vector` buffers over allocating
     fresh lists every tick;
   - Bounded message/line lengths (`<= 256` bytes).
4. **GC choice**:
   - Classic non-moving mark-sweep (`GC=mas`, default stable collector).
   - Experimental incremental generational **OBG-NG** (`GC=obg`,
     `CONFIG_ANIMULA_GC_OBG=y`) for bounded low-latency pauses.
   - Code written for Animula-Scheme needs zero GC annotations; avoid
     unbounded retention of old closures or growing global lists.
5. **Deterministic `.lef` compilation**: `laco` emits byte-identical `.lef`
   files across runs (top-level symbols sorted deterministically). Keep
   source free of unused imports to minimize bytecode size.
6. **Check load-time verification**: Every `.lef` is rejected if:
   - stack depths disagree at a control-flow join,
   - a call consumes a different arity than its prelude declared,
   - a `full`-only primitive or float appears in `--tier=kernel`,
   - a signature is missing when `sig_enforce` is enabled (disabled by
     default on Alonzo).

---

## 7. Canonical Verified Patterns

### 7.1 Tail-Recursive Loop (No Stack Growth)
```scheme
(define (fib-iter n a b)
  (if (= n 0)
      a
      (fib-iter (- n 1) b (+ a b))))

(display "fib(10) = ")
(display (fib-iter 10 0 1))
(newline)
```

### 7.2 Protocol / State Machine with `(laco match)`
```scheme
(import (scheme base) (scheme write) (laco match))

(define (step state event)
  (match (cons state event)
    (('idle . 'start)   'running)
    (('running . 'stop) 'idle)
    (('running . ('err code)) (begin (display code) (newline) 'fault))
    (('fault . 'reset)  'idle)
    (_                  state)))

(display (step (step 'idle 'start) 'stop))
(newline)
```

### 7.3 Fixed-Size Bytevector Frame Decode (Zero Heap Churn)
```scheme
(import (scheme base) (scheme write))

(define (frame-valid? bv)
  (and (>= (bytevector-length bv) 4)
       (= (bytevector-u8-ref bv 0) #xAA)
       (= (bytevector-u8-ref bv 1) #x55)))

(display (frame-valid? #u8(#xAA #x55 1 2)))
(newline)
```

### 7.4 Escape-Only Error Handling (`guard`)
```scheme
(import (scheme base) (scheme write))

(define (safe-div a b)
  (guard (err
          ((error-object? err) -1)
          (else -2))
    (if (= b 0)
        (error "divide by zero")
        (quotient a b))))

(display (safe-div 10 0))
(newline)
```

---

## 8. AI / `writ` Codegen Checklist

**DO**:
- Emit R7RS-small forms listed in Section 4 and primitives from Section 5.
- Write loops with tail recursion / named `let` and explicit accumulator args.
- Bound every buffer, list length, and loop iteration count.
- Compile with `laco -o out.lef in.scm` (add `--tier=kernel` only for `animula-boom`).
- Test on the host VM (`build/linux/animula-vm` and `build/linux-obg/animula-vm`) before flashing to hardware.

**DO NOT**:
- Do NOT emit `call/cc`, `dynamic-wind`, `raise-continuable`, `eval`, or string ports.
- Do NOT rely on `symbol->string`, `string->symbol`, `number->string`, or `string->number`.
- Do NOT assume bignums; keep exact integers within signed 32-bit range.
- Do NOT mutate literal strings or literal bytevectors.
- Do NOT emit `display`, `usleep`, floats, `map`, `for-each`, or `apply` under `--tier=kernel`.
