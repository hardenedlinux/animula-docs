# Alonzo Peripheral API Guide

> **Implementation status (`animula-ng` `feat/vos-zephyr-alonzo`)**:
> Console/timing primitives (`display`, `usleep`, `get-board-id`, `read-char`,
> `read-string`, `read-line`) are wired in Stage 1. The hardware peripheral
> primitive IDs below (`device-configure!`, `gpio-*`, `i2c-*`, `spi-transceive!`,
> `vm-reset!`) are reserved in `core/prim_table.h`; their C dispatch wiring in
> `animula-ng` is scheduled for **Stage 2** of the Alonzo roadmap.

## Pin Description

<center>
<img src="../img/pins_description_20201231_1250_875.png" alt="pin description" width="900" />
</center>

## GPIO

```scheme
(device-configure! gpio-name)
(gpio-set! gpio-name value)
(gpio-toggle! gpio-name)
(gpio-get gpio-name)
```

<center>
<img src="../img/gpio_pin.png" alt="GPIO pin description" width="600" />
</center>

### Pin Naming Rule

A `gpio-name` is a **symbol** named `'dev_gpio_p<port><pin>` (or a predefined
LED alias such as `'dev_led0`). On Alonzo (verified from `alonzo.xml`):
- `LED0` (Red `D2`): `PC13` (`GPIO_ACTIVE_HIGH`)
- `LED1` (Green `D3`): `PC14` (`GPIO_ACTIVE_HIGH`)
- `LED2` (Blue `D4`): `PC15` (`GPIO_ACTIVE_HIGH`)
- `LED3` (White `D5`): `PA15` (`GPIO_ACTIVE_HIGH`)

<center>
<img src="../img/led_pin_schematic.png" alt="LED pins description" width="200" />
</center>

Available header GPIO symbols on Alonzo:

```scheme
'dev_gpio_pa8  'dev_gpio_pa9  'dev_gpio_pa10
'dev_gpio_pb3  'dev_gpio_pb4  'dev_gpio_pb5  'dev_gpio_pb6  'dev_gpio_pb7
'dev_gpio_pb8  'dev_gpio_pb9  'dev_gpio_pb10
'dev_gpio_pb12 'dev_gpio_pb13 'dev_gpio_pb14 'dev_gpio_pb15
```

*(Note: `PA2`/`PA3` are dedicated to the FR8016HA BLE link / SWD; do not reconfigure them as general GPIOs.)*

### GPIO Signatures

- `(device-configure! gpio-name)` — configure a GPIO symbol before first use. Do not reconfigure predefined LED pins.
- `(gpio-set! gpio-name value)` — `value` is a boolean (`#t` / `#f`).
- `(gpio-toggle! gpio-name)` — toggle output state.
- `(gpio-get gpio-name)` — read input state (boolean).

### GPIO Blink Example

```scheme
(define (loop x)
  (usleep 200000)
  (gpio-toggle! 'dev_gpio_pb5)
  (gpio-toggle! 'dev_led0)
  (if (<= x 0)
      0
      (loop (- x 1))))

(display "--------------start-----------\n")
(device-configure! 'dev_gpio_pb5)
(loop 10)
```

## I²C

I²C is a synchronous two-wire serial bus (`SCL` + `SDA`) arbitrated in hardware so multiple slave devices can share one controller.

<center>
<img src="../img/i2c.png" alt="I2C pins description" width="300" />
</center>

Enabled I²C buses on Alonzo (with external pull-ups):
- `'dev_i2c2` — `SCL: PB10`, `SDA: PB3`
- `'dev_i2c3` — `SCL: PA8`, `SDA: PB4`

*(`I2C1` on `PB8`/`PB9` is disabled by default because those pins have no external pull-ups.)*

### I²C Signatures

```scheme
(i2c-read-byte! dev-name i2c-address i2c-register)
(i2c-write-byte! dev-name i2c-address i2c-register value)
(i2c-read-list! dev-name i2c-address i2c-register)
(i2c-write-list! dev-name i2c-address values)
(i2c-read-bytevector! dev-name i2c-address i2c-register)
(i2c-write-bytevector! dev-name i2c-address bv)
```

Slave addresses and register layouts come from your peripheral IC's datasheet (for example, the HMC5883L compass):

<center>
<img src="../img/HMC5883L_Compass_reg.png" alt="HMC5883L Compass registers" width="800" />
</center>

### I²C Example (MMA8451Q Accelerometer)

```scheme
(define (convert-to-int16 a b)
  (let ((c (+ (* 256 a) b)))
    (if (> c 32767)
        (- c 65536)
        c)))

(define (mma8451-check!)
  (let ((ret (i2c-read-byte! 'dev_i2c2 #x1D #x0D)))
    (and ret (= ret #x1A))))

(define (mma8451-activate!)
  (i2c-write-byte! 'dev_i2c2 #x1D #x2A 1)
  (let ((ret (i2c-read-byte! 'dev_i2c2 #x1D #x2A)))
    (and ret (= ret 1))))

(define (mma8451-read-all!)
  (let ((r1 (i2c-read-byte! 'dev_i2c2 #x1D 1))
        (r2 (i2c-read-byte! 'dev_i2c2 #x1D 2))
        (r3 (i2c-read-byte! 'dev_i2c2 #x1D 3))
        (r4 (i2c-read-byte! 'dev_i2c2 #x1D 4))
        (r5 (i2c-read-byte! 'dev_i2c2 #x1D 5))
        (r6 (i2c-read-byte! 'dev_i2c2 #x1D 6)))
    (display "x = ") (display (convert-to-int16 r1 r2))
    (display ", y = ") (display (convert-to-int16 r3 r4))
    (display ", z = ") (display (convert-to-int16 r5 r6))
    (newline)))

(define (loop x)
  (usleep 333333)
  (mma8451-read-all!)
  (if (<= x 0) 0 (loop (- x 1))))

(if (mma8451-check!)
    (begin
      (display "MMA8451Q connection OK!\n")
      (mma8451-activate!)
      (loop 90))
    (display "Connection FAIL!\n"))
```
