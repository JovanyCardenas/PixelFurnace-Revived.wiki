
# Gameband Hardware & USB Protocol

This page documents the hardware communication and configuration structures used by PixelFurnace Studio.

The project was developed through reverse engineering of the discontinued Gameband software and testing with original hardware.

**Documentation status:** Work in progress.

Some fields are understood through the current implementation, while others require further validation against the original software and other Gameband revival projects.

## Hardware Overview

The original Minecraft Gameband includes a monochrome LED display and a USB interface.

| Property | Value |
|---|---|
| USB Vendor ID | `0x2A90` |
| USB Product ID | `0x0021` |
| Display resolution | 20 × 7 pixels |
| Configuration base address | `0x1800` |
| Configuration size | 4096 bytes |
| Configuration words | 2048 |
| Word format | 16-bit little-endian |
| HID block size | 16 words |

PixelFurnace Studio uses the `hidapi` Python library to communicate with the hardware.

## HID Commands

The following commands are used by the current implementation.

| Command | Function | Expected reply |
|---|---|---|
| `0x02` | Set real-time clock | `0x03` |
| `0x04` | Prepare configuration region | `0x05` |
| `0x06` | Write configuration block | `0x07` |
| `0x08` | Read configuration block | `0x09` |
| `0x0A` | Commit configuration | `0x0B` |

### Reading Configuration

The application reads configuration memory in blocks of 16 words.

The configuration begins at address `0x1800`.

A complete read retrieves 128 blocks, producing 2048 words.

### Writing Configuration

The application uses a guarded sequence:

1. Read the existing configuration.
2. Validate the data.
3. Create a backup.
4. Prepare the target memory region.
5. Write the configuration in blocks.
6. Read each block back for verification.
7. Commit the configuration.
8. Read and validate the final result.

**Warning:** Writing configuration data carries hardware risk. Changes to undocumented fields should be tested carefully.

## Configuration Structure

The configuration begins with a 12-word global header, followed by screen records.

### Global Header

| Word | Suspected purpose | Status |
|---|---|---|
| 0 | Current / pre-transition UTC offset | Implemented |
| 1 | Alternate / post-transition UTC offset | Implemented |
| 2–5 | Timezone transition timestamp | Implemented |
| 6 | Display orientation | Under investigation |
| 7 | Transition frame duration | Community reference |
| 8 | Screen count | Implemented |
| 9 | Active screen data length | Implemented |
| 10–11 | Configuration checksums | Implemented |

The interpretation of words 6 and 7 is informed by community research and should be independently validated.

### Important: Orientation Field

Earlier clock synchronization code wrote `1` to header word 6 when a future DST transition was found.

Community research suggests word 6 may represent display orientation.

The v1.1 bug-fix implementation preserves this word rather than overwriting it.

## Screen Record Format

Each screen record begins with a six-word header followed by its payload.

| Word | Purpose |
|---|---|
| 0 | Screen type |
| 1 | Pause mode |
| 2 | Pause duration |
| 3 | Frame duration / timing |
| 4 | Animation type |
| 5 | Payload length |

The screen records are stored sequentially.

### Known Screen Types

| Type | Interpretation |
|---|---|
| 0–1 | Built-in Time |
| 2–3 | Built-in Date |
| 16–31 | Text / Pixel Scroll |
| 32–47 | Legacy Animation |

These ranges reflect the application's current handling and may include variants requiring additional research.

## Pixel Encoding

The display is seven pixels tall.

For scrolling screen payloads, each 16-bit word stores two columns of seven pixels.

- Bits 0–6 represent the first column.
- Bits 7–13 represent the second column.
- Bits 14–15 are not used by the current pixel encoder.

This allows a scrolling design to be represented as packed column data.

## Configuration Validation

PixelFurnace Studio validates the configuration before editing or writing.

Validation includes:

- Configuration length
- Screen count
- Active data length
- Screen record boundaries
- Checksum verification

The current checksum implementation processes the low byte and lower six bits of the high byte of each active configuration word using two modulo-255 accumulators.

The checksum values are stored in global header words 10 and 11.

## Timezone and DST Handling

The current implementation stores UTC offsets as signed 14-bit quarter-hour values.

The transition timestamp is stored byte-by-byte in header words 2–5.

Version 1.1 improves detection of upcoming timezone transitions by checking the operating system's local timezone offset at future timestamps.

Further hardware validation is recommended for DST boundaries and unusual timezones.

## Related Community Research

Additional Gameband revival research is available through:

- [OpenGameband](https://github.com/OpenGameband)
- [GBSandbox](https://github.com/OpenGameband/GBSandbox)
- [Oxidefurnace](https://github.com/OpenGameband/Oxidefurnace)
- [Gameband Wiki](https://github.com/OpenGameband/gameband_wiki)

These projects may contain additional discoveries or alternative implementations.

## Contributing Research

If you discover additional information about the Gameband protocol, consider sharing:

- The configuration field or command being investigated
- The original and modified values
- Relevant read-only configuration dumps
- Hardware behavior observed during testing
- Steps needed to reproduce the results

Avoid publishing private data or proprietary software files without permission.

The goal is to build reliable, community-accessible documentation of the original Gameband hardware.
