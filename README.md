# msp430-usb-serial

Patched copy of the `USBSerial` library from `framework-energiamsp430` so that it can compile on PlatformIO.

Tested with `platform = timsp430`, `framework = arduino` and `msp430-gcc 4.6.3`.

## Install

### PlatformIO


```ini
[env:lpmsp430f5529]
platform = timsp430
board = lpmsp430f5529
framework = arduino
lib_deps =
  https://github.com/InitialChris/msp430-usb-serial.git
```

Do not keep `lib_deps = USBSerial` next to this dependency. Otherwise, the version shipped with the framework is used.

## Quick start

```cpp
#include <USBSerial.h>

USBSerial Serial0(1);          // 1 = CDC interface 0

void setup()
{
  Serial0.begin();
}

void loop()
{
  uint8_t buf[64];

  int n = Serial0.read(buf, sizeof(buf));   // bulk read
  if (n > 0) {
    Serial0.write(buf, (size_t)n);
  }
}
```

## Public Methods

| Member | Notes |
| --- | --- |
| `USBSerial(uint16_t port)` | `1` selects CDC interface 0 |
| `begin()` | starts the XT1 crystal, initialises the USB stack, enables interrupts |
| `end()` / `end(uint8_t disableXTAL)` | tears the stack down; the overload also stops the crystal |
| `available()` | returns 0 or 1 only, not the number of bytes waiting |
| `peek()` | next available byte count as reported by the stack, `-1` when empty |
| `read()` | one byte, `-1` when the buffer is empty |
| `read(uint8_t *buffer, size_t size)` | drains up to `size` bytes already buffered, returns the count |
| `write(uint8_t)` / `write(const uint8_t *, size_t)` | returns the number of bytes queued, `0` on timeout |
| `flush()` | waits until the transmit side is drained, bounded |


## Fixes

| Commit | File | Symptom | Cause |
| --- | --- | --- | --- |
| `fix(types)` | `types.h` | the library does not compile | `VOID` is used as an empty parameter list, valid in C but rejected in C++ |
| `fix(serial)` | `USBSerial.cpp` | the sketch dies the moment USB is plugged in | the static archive drops `UsbIsr.o`, so the USB vector points at the default handler |
| `fix(serial)` | `USBSerial.cpp` | `write()` never returns with no terminal open | a timeout of `0` means "wait forever" in `cdcSendDataWaitTilDone()` |
| `fix(serial)` | `USBSerial.cpp` | `flush()` spins forever while input is unread | the loop polled the receive counter instead of the transmit side |
| `fix(ucl)` | `HAL_UCS.c` | `begin()` hangs on a board with a bad crystal | `XT1_Start()`/`XT2_Start()` waited on `OFIFG` with no exit path |
| `fix(usbcdc)` | `UsbCdc.c` | symbol mismatch when `.c` files are built as C++ | the definitions lacked C linkage |

### Feature: bulk read

`read(uint8_t *buffer, size_t size)` drains a block from the USB buffer in a
single call. It returns how many bytes were copied, or `0` when nothing is
waiting, which makes it possible to pull a frame per iteration instead of a byte
per iteration.


## Licensing

- `USBSerial.cpp` and `USBSerial.h` (formerly NewSoftSerial, ported from Arduino
  to Energia): LGPL-2.1-or-later.
- The `*.c`/`*.h` files carrying a Texas Instruments header, plus
  `USB_config/1CDC_descTool.inf`: BSD-3-Clause, reproduced in
  `LICENSES/BSD-3-Clause-TI.txt`.
- This distribution as a whole: LGPL-2.1-or-later, see [`LICENSE`](LICENSE).

The unmodified upstream state is the tag `upstream-1.10810.210219`; provenance and
SHA-256 checksums in [`UPSTREAM.md`](UPSTREAM.md).

This repository is not affiliated with or supported by Texas Instruments or the
Energia project (see [`NOTICE`](NOTICE)).
