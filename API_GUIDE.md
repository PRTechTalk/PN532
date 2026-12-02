# PN532 HAL2 API guide

Maintained by **PR TechTalk**. YouTube: [@prtechtalk416](https://www.youtube.com/@prtechtalk416).

This guide documents the reusable PN532 reader library. The PN532 communicates with tags over RF; the host connects to the reader through STM32 HAL2 I2C. NDEF memory operations support MIFARE Classic 1K and ISO14443-4 Type 4 tags. DESFire application/file operations are not implemented.

## Build integration

Copy the `pn532` folder into the STM32CubeMX2 project. The CMake snippet is also provided in [`CMakeLists.txt`](CMakeLists.txt). Add the driver and, with the default configuration, the optional I2C recovery helper to the CMake target:

```cmake
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    pn532/pn532_hal2.c
    pn532/i2c_bus_recovery.c
)
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/pn532
)
```

Initialize the CubeMX2 system and selected I2C peripheral before calling `pn532_init()`. The NUCLEO-C562RE reference setup uses PN532 I2C1 on PB6/SCL and PB7/SDA, address `0x24` (HAL2 uses shifted address `0x48`), and USART2 at 115200 baud for the terminal. These board details are examples; use the generated peripheral and pin mapping for your hardware.

## Configuration and initialization

Set configuration in the user section at the top of `pn532/pn532_hal2.h`, or provide consistent project-wide compiler definitions. Main settings include:

- `PN532_I2C_INSTANCE`: CubeMX2 I2C peripheral number, 1, 2 or 3.
- `PN532_HAL2_ADDRESS_7BIT`: PN532's seven-bit address; default `0x24`.
- `PN532_HAL2_TIMEOUT_MS`: command transmit timeout; default 100 ms.
- `PN532_HAL2_MIFARE_KEY_INITIALIZER`: default six-byte MIFARE Classic key.
- `PN532_HAL2_ENABLE_BUS_RECOVERY`: attempt bus recovery during init if SDA is low; default enabled.
- `PN532_HAL2_STARTUP_DELAY_MS`, `PN532_HAL2_FIRMWARE_RETRIES`, `PN532_HAL2_RETRY_DELAY_MS`: PN532 startup timing.

For I2C2 or I2C3 recovery, define `PN532_I2C_SCL_PORT`, `PN532_I2C_SCL_PIN`, `PN532_I2C_SDA_PORT` and `PN532_I2C_SDA_PIN` to match the generated board configuration. If recovery is disabled, the recovery source file may be omitted.

Declare one reader instance and initialize after platform startup:

```c
#include "main.h"
#include "pn532_hal2.h"
#include <stdio.h>

static pn532_hal2_t nfc = PN532_HAL2_DEVICE_INITIALIZER;

int main(void)
{
    if (mx_system_init() != SYSTEM_OK)
        return -1;

    /* HAL2, I2C and the debug UART are ready now. */
    printf("Initializing PN532...\r\n");
    int result = pn532_init(&nfc);
    if (result != PN532_RESULT_OK)
    {
        printf("PN532 initialization failed: %s (%d)\r\n",
               pn532_result_string((pn532_result_t)result), result);
        while (1) { }
    }

    printf("PN532 initialized; SAM configured.\r\n");
    while (1)
    {
        HAL_Delay(1000U);
    }
}
```

Retarget `printf` to the project debug UART to see these messages. The initializer is `{0}` and works at file scope. `pn532_init()` fills the configuration, runs bus recovery if enabled, retries the firmware query according to the header settings, and configures SAM mode with finite passive-activation retries. It returns `PN532_RESULT_OK` or a typed error. `pn532_sam_configuration()` remains public for applications that need to reconfigure SAM explicitly.

All calls block. Serialize calls using the same reader instance. The driver uses shared static workspaces, so it is not reentrant. `card_detected` is updated only by the detector functions: it becomes one on a successful tag poll and zero when no tag is reported; a communication error retains the previous state.

## Public API

| API | Description |
|---|---|
| `pn532_init(dev)` | Bind the configured HAL2 handle, apply defaults, optionally recover a stuck bus, check firmware and configure SAM. |
| `pn532_read_firmware(dev, version)` | Read IC identifier, firmware version, revision and support flags into a four-byte buffer. Returns `hal_status_t`. |
| `pn532_sam_configuration(dev)` | Configure normal SAM mode and bounded passive activation retries. |
| `pn532_read_uid(dev, uid, uid_length, atqa, sak)` | Read ISO14443A UID, ATQA and SAK. |
| `pn532_read_tag_info(dev, info)` | Read tag details and estimate its type from SAK. |
| `pn532_card_detector_poll(dev, info)` | Poll once, return tag information and update the `card_detected` flag from the same poll. |
| `pn532_card_detector_update(dev)` | Poll once and update only the `card_detected` flag. |
| `pn532_result_string(result)` / `pn532_tag_type_string(type)` | Return English descriptions for result codes and SAK-based type estimates. |
| `pn532_mifare_authenticate(dev, uid, uid_length, block, key_command)` | Authenticate a Classic sector using the configured six-byte key. Use `PN532_MIFARE_KEY_A` or `PN532_MIFARE_KEY_B`. |
| `pn532_mifare_read_block(dev, block, data)` | Read one 16-byte block after sector authentication. |
| `pn532_mifare_write_block(dev, block, data)` | Write a 16-byte data block. Manufacturer block 0 and sector trailers are rejected. |
| `pn532_read_ndef_message(dev, tag, key_command, message, capacity, length)` | Read every raw NDEF message byte from Classic 1K or ISO14443-4 Type 4. |
| `pn532_ndef_message_to_text(raw, length, output, capacity, output_length)` | Decode all well-known Text (`T`) records; output is NUL-terminated UTF-8/ASCII, with records joined by newline. |
| `pn532_ndef_message_to_uri(raw, length, output, capacity, output_length)` | Decode URI (`U`) records and expand NFC URI prefixes. Output is NUL-terminated. |
| `pn532_write_ndef_message(dev, tag, key_command, raw, length)` | Write a complete raw NDEF message and verify it by reading back. |

For ISO14443-4 Type 4 tags, `key_command` has no authentication role and is ignored. For MIFARE Classic, use the matching configured key. `PN532_MIFARE_KEY_A` is `0x60`; `PN532_MIFARE_KEY_B` is `0x61`.

The SAK-derived type is an estimate, not guaranteed product identification. NDEF writing is generic and is not restricted to a particular UID; applications should check tag identity and contents before writing.

## Result codes

Integer-returning functions use `pn532_result_t`:

- `PN532_RESULT_OK` (`0`): success.
- `PN532_RESULT_NO_TAG` (`1`): no ISO14443A target was reported.
- `PN532_RESULT_TIMEOUT` (`-1`): a PN532 or HAL operation timed out.
- `PN532_RESULT_COMMUNICATION` (`-2`): HAL/I2C communication failed.
- `PN532_RESULT_PROTOCOL` (`-3`): malformed frame or unexpected protocol status.
- `PN532_RESULT_AUTHENTICATION` (`-4`): MIFARE Classic authentication was rejected.
- `PN532_RESULT_INVALID_ARGUMENT` (`-5`): invalid pointer, block, UID length or key selector.
- `PN532_RESULT_PROTECTED_BLOCK` (`-6`): a protected Classic block write was requested.
- `PN532_RESULT_TAG_MISMATCH` (`-7`): a UID did not match the caller's expected UID.
- `PN532_RESULT_NDEF_MISMATCH` (`-8`): NDEF/TLV data is inconsistent or unsupported for the requested operation.
- `PN532_RESULT_WRITE_VERIFY` (`-9`): written data did not match readback.
- `PN532_RESULT_NDEF_NOT_FOUND` (`-10`): no NDEF message was found.
- `PN532_RESULT_BUFFER_TOO_SMALL` (`-11`): caller buffer is too small.
- `PN532_RESULT_UNSUPPORTED_TAG` (`-12`): requested operation is unsupported for the detected tag type.
- `PN532_RESULT_NDEF_TEXT_NOT_FOUND` (`-13`): no Text record was found.
- `PN532_RESULT_UNSUPPORTED_ENCODING` (`-14`): Text record encoding is unsupported.
- `PN532_RESULT_NDEF_URI_NOT_FOUND` (`-15`): no URI record was found.

`pn532_read_firmware()` returns HAL2 `hal_status_t` rather than `pn532_result_t`.

## Memory and stack

The library stores large transfer and NDEF workspaces in static memory to avoid large nested stack frames. The NUCLEO-C562RE test build used `STACK_SIZE = 0x1000` (4 KiB). A previous HardFault had Cortex-M33 `CFSR.STKOF` set, indicating stack overflow; the fault call stack passed through Type 4 APDU exchange and HAL2 I2C transmit. This evidence indicated stack exhaustion rather than proving total SRAM exhaustion.

The tested debug ELF reported 37,752 bytes text, 96 bytes data and 25,096 bytes BSS on a device with 128 KiB RAM. These figures are build-specific. Keep large application NDEF buffers in static storage and review available RAM/stack for the target application. Since internal workspaces are shared, calls are blocking and not safe for concurrent/reentrant use.

## Bus recovery

The optional `i2c_bus_recovery` helper runs during `pn532_init()` when enabled and SDA is low. It deinitializes the selected generated I2C instance, pulses SCL up to nine times, generates STOP, and initializes that instance again. Recovery is an electrical bus-recovery measure; it cannot correct wiring faults, missing pull-ups or shorts.

## Build and verification

A CubeMX2 CMake build can be run with:

```sh
cmake --build build/debug_GCC_NUCLEO-C562RE
```

Hardware behavior depends on the PN532 module, tag protocol, wiring and board configuration. See the copy-ready UID, NDEF read/decode and NDEF write examples in [`README.md`](README.md).
