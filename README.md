# PN532 HAL2 Driver

Maintained by **PR TechTalk**. Follow the channel on [YouTube](https://www.youtube.com/@prtechtalk416).

Reusable PN532 driver for STM32 projects using the STM32 HAL2 I2C API. The repository contains the driver, an optional board-level I2C recovery helper, and integration documentation. It does not include STM32 HAL2, CMSIS, or CubeMX2-generated peripheral files.

## Features

- PN532 firmware and SAM setup
- ISO14443A tag detection with UID, ATQA and SAK information, plus a card detector flag
- MIFARE Classic authentication, protected block access, and raw NDEF read/write for Classic 1K
- ISO14443-4 Type 4 NDEF read/write over ISO-DEP APDUs
- NDEF Text and URI record decoding from raw message bytes
- NDEF write readback verification
- Configurable I2C instance, address, timeout and six-byte MIFARE key
- Optional recovery for an I2C bus whose SDA line is held low

The Type 4 NDEF path was verified with an ST M24SR64-Y. SAK-based tag family labels are estimates; identifying a tag as ISO14443-4 does not prove that it is an M24SR or that every Type 4 tag is compatible. DESFire application/file operations are not implemented.

## Requirements

- STM32 HAL2 with I2C enabled
- CubeMX2-generated I2C handle and initialization functions matching `PN532_I2C_INSTANCE`
- `stm32_hal.h` and the generated I2C header on the include path
- For the optional recovery helper, HAL2 GPIO and matching SCL/SDA pin definitions

The example configuration defaults to I2C1, PB6/SCL and PB7/SDA, and PN532 7-bit address `0x24`. The driver shifts the address for HAL2 I2C calls.

## Memory and stack sizing

The NUCLEO-C562RE M24SR test build reserves 4 KiB of stack (`STACK_SIZE = 0x1000`) and moves large PN532 and NDEF work buffers to static storage. A Cortex-M33 fault captured during the nested Type 4 write path had `CFSR.STKOF` set, confirming stack overflow; the fault call stack passed through Type 4 APDU exchange and HAL I2C transmit. The working project configuration uses the larger stack reservation and static workspaces.

The tested ELF reported 37,752 bytes text, 96 bytes data and 25,096 bytes BSS. The device linker script provides 128 KiB of RAM. These figures describe the tested debug build only; review stack use and RAM headroom for your own application, buffers and interrupt paths. The linker script remains application-specific.

## Integration

Add the driver to your CMake target:

```cmake
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    pn532/pn532_hal2.c
)
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/pn532
)
```

To recover a stuck bus at startup, also add `pn532/i2c_bus_recovery.c` and call `i2c_bus_recover_if_sda_low()` before I2C communication. The helper is board-specific and optional; it is not part of the PN532 protocol driver.

Configure the reader in `pn532/pn532_hal2.h` or through project-wide compiler definitions. Initialize CubeMX2 peripherals before using `PN532_HAL2_DEVICE_INITIALIZER`.

## Documentation and validation

See [`API_GUIDE.md`](API_GUIDE.md) for APIs, configuration, result codes and memory notes. Hardware validation on NUCLEO-C562RE and M24SR64-Y read an NDEF message containing the URI `http://www.st.com/st25-demo` and Text record `PR TechTalk #6`; the demo preserved the URI while writing counter `#7`, then verified the complete NDEF readback. The test only auto-updates the configured M24SR UID when its recognized contents match the expected URI and text pattern.
