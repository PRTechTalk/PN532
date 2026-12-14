# PN532 NFC reader for STM32 HAL2 | PR TechTalk

[PR TechTalk](https://prtechtalk.com) · [YouTube](https://www.youtube.com/@PRTechTalk) · [GitHub profile](https://github.com/PRTechTalk)

A reusable PN532 reader library for STM32 projects using STM32 HAL2 and CubeMX2 generated peripherals. The library owns PN532 commands, framing, tag activation, MIFARE Classic access, NDEF memory operations and NDEF record decoding. Application code configures the reader once, then calls the small public API.

This library controls a PN532 reader. Its I2C connection is the host-to-reader transport; tag operations are performed by the PN532 over RF.

## Start with a working example

- [STM32C562 NFC reader project](https://github.com/PRTechTalk/STM32/tree/main/C562_NFC_cmake) — wiring and firmware for a NUCLEO-C562RE and an Elechouse PN532 V3 module over I²C.
- [STM32C562 setup on YouTube](https://youtu.be/1n8oKX5A_04) — set up CubeMX2 and CMake and run a blink example. This video covers the board setup only. For PN532 wiring and reader configuration, use the project above.
- [API guide](./API_GUIDE.md) — reference for integrating the driver into your own application.

## Add to an STM32CubeMX2 CMake project

Copy the `pn532` folder into your project. The ready-to-copy CMake snippet is also available in [`CMakeLists.txt`](CMakeLists.txt). Add these files to the CMake target:

```cmake
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    pn532/pn532_hal2.c
    pn532/i2c_bus_recovery.c
)
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/pn532
)
```

Enable and initialize the desired I2C peripheral in CubeMX2. `mx_system_init()` should run before `pn532_init()`. The library configuration is at the top of [`pn532/pn532_hal2.h`](pn532/pn532_hal2.h); application files do not need to define the PN532 address, I2C selection, timeout or default MIFARE key.

## Configure the library

The defaults in `pn532_hal2.h` are:

- `PN532_I2C_INSTANCE`: CubeMX2 peripheral number, default `1`.
- `PN532_HAL2_ADDRESS_7BIT`: PN532's 7-bit I2C address, default `0x24`.
- `PN532_HAL2_TIMEOUT_MS`: command transmit timeout, default `100` ms.
- `PN532_HAL2_MIFARE_KEY_INITIALIZER`: default six-byte key `FF FF FF FF FF FF`.
- `PN532_HAL2_ENABLE_BUS_RECOVERY`: attempt selected-bus recovery when SDA is held low, default enabled.
- Startup delay and firmware retry settings for `pn532_init()`.

Change these defaults in the header or set project-wide CMake definitions. I2C2 and I2C3 recovery also needs the four `PN532_I2C_*` pin definitions documented in the header.

## Common startup code

Declare one reader instance and initialize it after CubeMX2 platform setup. `pn532_init()` binds the configured I2C handle, applies the defaults, optionally recovers a stuck bus, checks PN532 firmware and configures SAM mode with finite passive-activation retries. The example prints startup status to the debug UART with `printf`; configure the application's normal `printf` retarget to that UART.

```c
#include "main.h"
#include "pn532_hal2.h"
#include <stdio.h>

static pn532_hal2_t nfc = PN532_HAL2_DEVICE_INITIALIZER;

int main(void)
{
    if (mx_system_init() != SYSTEM_OK)
        return -1;

    printf("Initializing PN532...\r\n");
    int result = pn532_init(&nfc);
    if (result != PN532_RESULT_OK)
    {
        printf("PN532 initialization failed: %s (%d)\r\n",
               pn532_result_string((pn532_result_t)result), result);
        while (1) { }
    }
    printf("PN532 initialized; SAM configured.\r\n");

    /* Call one of the examples below from the application loop. */
    while (1)
    {
        HAL_Delay(1000U);
    }
}
```

All calls are blocking. Keep each output buffer alive for the duration of the call and serialize operations on a reader instance. The device initializer is `{0}` so it can also be used for a file-scope instance; `pn532_init()` fills the configuration at runtime.

## Example 1: read only the UID

This is the smallest polling loop. The detector API returns the tag details and updates `nfc.card_detected` from the same poll.

```c
static void uid_only_example(void)
{
    pn532_tag_info_t tag;

    while (1)
    {
        int result = pn532_card_detector_poll(&nfc, &tag);

        if (result == PN532_RESULT_OK)
        {
            /* tag.uid contains tag.uid_length bytes. */
            for (uint8_t i = 0U; i < tag.uid_length; i++)
                printf("%02X%s", tag.uid[i], (i + 1U < tag.uid_length) ? " " : "\r\n");
        }
        else if (result != PN532_RESULT_NO_TAG)
        {
            printf("PN532 error: %s\r\n", pn532_result_string((pn532_result_t)result));
        }

        HAL_Delay(250U);
    }
}
```

To print a UID only once per placement, remember the previous UID or use the `card_detected` state to detect tag insertion and removal transitions.

## Example 2: read raw NDEF and decode Text/URI records

The raw API returns the complete NDEF message, including all records. Use the decoder APIs separately to extract readable Text or URI records. Static buffers keep large NDEF data off a small MCU stack.

```c
static uint8_t ndef_raw[PN532_TYPE4_NDEF_CAPACITY];
static char ndef_text[PN532_TYPE4_NDEF_CAPACITY + 1U];
static char ndef_uri[PN532_TYPE4_NDEF_CAPACITY + 1U];

static void read_ndef_example(void)
{
    pn532_tag_info_t tag;
    uint16_t raw_length = 0U;
    uint16_t text_length = 0U;
    uint16_t uri_length = 0U;

    int result = pn532_card_detector_poll(&nfc, &tag);
    if (result != PN532_RESULT_OK)
        return;

    result = pn532_read_ndef_message(&nfc, &tag, PN532_MIFARE_KEY_B,
                                    ndef_raw, sizeof(ndef_raw), &raw_length);
    if (result != PN532_RESULT_OK)
    {
        printf("NDEF read failed: %s\r\n", pn532_result_string((pn532_result_t)result));
        return;
    }

    /* ndef_raw[0..raw_length-1] holds all raw NDEF message bytes. */
    result = pn532_ndef_message_to_text(ndef_raw, raw_length,
                                       ndef_text, sizeof(ndef_text), &text_length);
    if (result == PN532_RESULT_OK)
        printf("Text: %s\r\n", ndef_text);

    result = pn532_ndef_message_to_uri(ndef_raw, raw_length,
                                       ndef_uri, sizeof(ndef_uri), &uri_length);
    if (result == PN532_RESULT_OK)
        printf("URI: %s\r\n", ndef_uri);
}
```

The `key_command` is used for MIFARE Classic authentication. Type 4 tags do not use that key; pass `PN532_MIFARE_KEY_B` for a uniform call site. SAK-based tag family is an estimate, not guaranteed product identification.

## Example 3: read and write a complete NDEF message

The following NDEF Text record contains `PR TechTalk` in English. The byte array is a complete raw NDEF message, not a C string. Before writing in a real application, verify the UID or other expected tag identity so the operation cannot change an unintended card.

```c
static const uint8_t replacement_ndef[] = {
    0xD1U, 0x01U, 0x0EU, 0x54U, 0x02U, 0x65U, 0x6EU,
    0x50U, 0x52U, 0x20U, 0x54U, 0x65U, 0x63U, 0x68U, 0x54U, 0x61U, 0x6CU, 0x6BU
};

static void read_and_write_ndef_example(void)
{
    pn532_tag_info_t tag;
    uint16_t raw_length = 0U;

    if (pn532_card_detector_poll(&nfc, &tag) != PN532_RESULT_OK)
        return;

    /* Read current contents before deciding whether a write is appropriate. */
    int result = pn532_read_ndef_message(&nfc, &tag, PN532_MIFARE_KEY_B,
                                         ndef_raw, sizeof(ndef_raw), &raw_length);
    if (result != PN532_RESULT_OK)
        return;

    /* Add an application-specific UID/content check here before writing. */
    result = pn532_write_ndef_message(&nfc, &tag, PN532_MIFARE_KEY_B,
                                      replacement_ndef, sizeof(replacement_ndef));
    if (result != PN532_RESULT_OK)
    {
        printf("NDEF write failed: %s\r\n", pn532_result_string((pn532_result_t)result));
        return;
    }

    /* Read the tag again to confirm the final message. */
    result = pn532_card_detector_poll(&nfc, &tag);
    if (result == PN532_RESULT_OK)
        result = pn532_read_ndef_message(&nfc, &tag, PN532_MIFARE_KEY_B,
                                         ndef_raw, sizeof(ndef_raw), &raw_length);
    if (result == PN532_RESULT_OK && raw_length == sizeof(replacement_ndef) &&
        memcmp(ndef_raw, replacement_ndef, sizeof(replacement_ndef)) == 0)
        printf("NDEF write and readback verified.\r\n");
}
```

Keep the tag on the antenna throughout each read or write. The writer supports MIFARE Classic 1K and ISO14443-4 Type 4 tags exposed by the PN532. MIFARE writes authenticate sectors using the configured six-byte key; manufacturer block 0 and sector trailers are protected by the block-write API. NDEF write checks capacity and verifies written data.

## Public API summary

- `pn532_init()` — configure and initialize the reader.
- `pn532_read_uid()` — read UID, ATQA and SAK into separate output arguments.
- `pn532_read_tag_info()` — read UID and tag information structure.
- `pn532_card_detector_poll()` — read tag details and update `card_detected` in one poll.
- `pn532_card_detector_update()` — update only the detector flag.
- `pn532_read_ndef_message()` — read the complete raw NDEF message.
- `pn532_ndef_message_to_text()` / `pn532_ndef_message_to_uri()` — decode Text/URI records from raw NDEF bytes.
- `pn532_write_ndef_message()` — write a complete raw NDEF message.
- `pn532_mifare_authenticate()`, `pn532_mifare_read_block()`, `pn532_mifare_write_block()` — MIFARE Classic block-level access.
