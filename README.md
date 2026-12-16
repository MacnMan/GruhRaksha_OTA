# GruhRaksha OTA

Over-the-air (OTA) firmware updates for the **GruhRaksha gas leak detector**
(ESP32-C3 custom PCB, MQ5 sensor).

Every device in the field reads the files in this repo to decide whether to
update itself. **Anything pushed to `main` reaches all field devices on their
next reboot.**

## Current state (16 Dec 2026)

| File | Content |
|---|---|
| `Firmware_Version` | **`1`**: on purpose, so no device updates (see below) |
| `GasDetector_C3.ino.bin` | Firmware **v3** (Flash Mode DIO) |

**Keep `Firmware_Version` at 1.** Do not raise it while v2 devices are in the field.

## Why: v2 cannot update itself

v2 (released 23 Nov 2026) was built with Flash Mode **QIO**. The field devices
have the **DIO** bootloader from the July production build. In that combination
v2 runs, but it cannot read its own flash memory back correctly:

- **Wi-Fi lost after a power cut:** at start-up v2 reads garbage instead of the
  saved Wi-Fi details, so the settings memory is wiped.
- **No over-the-air update:** v2 downloads and writes the new firmware correctly,
  but its check reads it back wrongly and rejects it
  (`image at 0x10000 has invalid magic byte`, `err=0x1503`). The device then
  restarts and, as above, loses its Wi-Fi.

So if `Firmware_Version` is above 2, every v2 device downloads, fails, restarts
and loses its Wi-Fi each time the customer sets it up. v2 devices can only be
moved to v3 by **cable**.

The v2 rollout was paused on 14 Dec 2026 by setting `Firmware_Version` back to 1.

## Firmware v3

- Wi-Fi details are read back and checked after saving, and a backup copy is
  kept in a second flash area; if the main copy is lost, v3 restores it.
- Built with Flash Mode **DIO**, matching the field bootloader.
- Bench tests (15 Dec 2026): v1 -> v3 over the air **passed** (Wi-Fi kept, MQTT
  connected); v2 -> v3 over the air **failed** for the reason above.

## Files and URLs

| File | Purpose |
|---|---|
| `Firmware_Version` | One whole number, no `.txt` extension, no other text. |
| `GasDetector_C3.ino.bin` | The firmware app binary. |

```
https://raw.githubusercontent.com/MacnMan/GruhRaksha_OTA/main/Firmware_Version
https://raw.githubusercontent.com/MacnMan/GruhRaksha_OTA/main/GasDetector_C3.ino.bin
```

## How a device updates

1. At boot, after Wi-Fi connects, the device reads `Firmware_Version` (once per boot,
   and again after new Wi-Fi details are set).
2. If that number is **greater** than its own version, it downloads
   `GasDetector_C3.ino.bin` into the spare OTA partition and restarts into it.
3. The new firmware marks itself healthy when it reaches the MQTT broker.
4. If the download or the check fails, the device restarts and tries again later.

The firmware has no automatic rollback: a version that crashes at start-up cannot
go back by itself.

## Version history

| Version | Date | Changes |
|---|---|---|
| 1 | 8 Jul 2026 | First field release (MQTT without login). Flash Mode DIO. |
| 2 | 23 Nov 2026 | MQTT broker login. **Built QIO by mistake**: loses Wi-Fi after a power cut and cannot update over the air. Rollout paused 14 Dec 2026. |
| 3 | 14 Dec 2026 | Wi-Fi save check + backup copy. Flash Mode DIO. In this repo, not offered to devices (version stays 1). |

## Building a release

### Arduino IDE settings (Tools menu)

Check **every line** before you export. A new PC, a new IDE or another sketch can
reset them, and the IDE default Flash Mode is **QIO** (the v2 mistake).

| Setting | Value | Why |
|---|---|---|
| Arduino ESP32 core | **2.0.17** | All releases use 2.0.17. Do not change the core without a full bench test. |
| Board | **ESP32C3 Dev Module** | |
| **Flash Mode** | **DIO** ⚠️ never QIO | Must match the field DIO bootloader. OTA never replaces the bootloader. |
| **Partition Scheme** | **Minimal SPIFFS (1.9MB APP with OTA/190KB SPIFFS)** ⚠️ | Must match the field partition table; OTA cannot change it. v3 keeps its settings backup in the SPIFFS area. |
| Flash Size | 4MB (32Mb) | |
| Flash Frequency | 80MHz | |
| CPU Frequency | 160MHz (WiFi) | |
| USB CDC On Boot | **Disabled** | GPIO19 is the buzzer. |
| Core Debug Level | None | |
| Erase All Flash Before Sketch Upload | **Disabled** | Enabled wipes the saved Wi-Fi details and the settings backup. |

### Code changes for a new version

1. Raise `#define FIRMWARE_VERSION` in `GasDetector_C3.ino`. Devices update only
   when `Firmware_Version` here is **greater** than their own number.
2. Do not change the EEPROM addresses in `MemoryConfig.h` (customers' saved Wi-Fi
   and settings are read from them).
3. Keep `SettingsStore.h` (Wi-Fi save check and backup copy).
4. A release build must use the root URLs of this repo. If the URLs were pointed
   to a test folder for a bench test, put them back first.

### Export and check

Use `GasDetector_C3.ino.bin` from **Sketch -> Export Compiled Binary** (the app
binary, not `merged`, `bootloader` or `partitions`).

| Check | How | Must be |
|---|---|---|
| Flash mode really DIO | Open `GasDetector_C3.ino.map` from the same build folder, search for `dio_qspi` and `qio_qspi` | `dio_qspi` found, `qio_qspi` **not** found |
| Size | File size of `GasDetector_C3.ino.bin` | Less than **1,966,080 bytes** (the OTA slot) |
| Version | Serial log at boot | `Firmware version: <new number>` |
| OTA URL | Serial log at boot | `OTA version URL : https://raw.githubusercontent.com/MacnMan/GruhRaksha_OTA/main/Firmware_Version` |

The `.bin` itself does not show the flash mode (its header is the same for QIO
and DIO builds), so the `.map` check is the only file check.

### Bench test (before anything goes here)

Use a desk device with the **field DIO bootloader** (cable-flashed with the
production bootloader and partition table). A board uploaded from the IDE in QIO
is not a valid test board.

| # | Test | Pass when |
|---|---|---|
| 1 | Previous version -> new version over the air (from a test folder) | Update completes, log shows the new version |
| 2 | Wi-Fi kept after the update | Connects without setting Wi-Fi again |
| 3 | Set new Wi-Fi, then 3 power cuts | Connects after every power cut |
| 4 | MQTT connects and data arrives on the server | |
| 5 | **New version -> next test version over the air** | The new version can install an update itself (v2 could not) |
| 6 | Gas alarm, buzzer, BLE commands (AT+WIFI, AT+BEACON, AT+SCAN) | Same as before |

Remove any test folder from this repo after the bench test.

## Publishing

> ⚠️ While v2 devices are still in the field, keep `Firmware_Version` at **1**
> (see "Why: v2 cannot update itself" above).

When publishing is allowed:

1. Upload `GasDetector_C3.ino.bin` to the repo root **first**.
2. Wait about **10 minutes** (GitHub caches raw files), download it back from the
   raw URL and check that its SHA-256 matches your build.
3. Only then change `Firmware_Version` to the new number.
4. Add the version to the history table above.

Every device that restarts after step 3 updates itself. There is no automatic
rollback: a broken version can only be fixed by a newer version or a cable reflash.

## Cable flashing (ESP32 Flash Download Tool)

SPI mode **DIO**, "DoNotChgBin" ticked, all 4 files:

| File | Address |
|---|---|
| `GasDetector_C3.ino.bootloader.bin` (field DIO bootloader) | `0x0` |
| `GasDetector_C3.ino.partitions.bin` | `0x8000` |
| `boot_app0.bin` | `0xe000` |
| `GasDetector_C3.ino.bin` | `0x10000` |

- `boot_app0.bin` is required: devices updated over the air run from the second
  app slot and would keep booting the old firmware without it.
- Do not click ERASE (it deletes the saved Wi-Fi details).
- After flashing, the boot log shows `len:0x38c` (DIO bootloader) and
  `Firmware version: <N>`.

## Release checklist

- [ ] Core 2.0.17, board ESP32C3 Dev Module
- [ ] **Flash Mode DIO**
- [ ] **Partition Scheme Minimal SPIFFS (1.9MB APP with OTA/190KB SPIFFS)**
- [ ] USB CDC On Boot Disabled, Erase All Flash Disabled
- [ ] `FIRMWARE_VERSION` raised
- [ ] Root OTA URLs in the build
- [ ] `.map` has `dio_qspi`, no `qio_qspi`
- [ ] `.bin` smaller than 1,966,080 bytes
- [ ] Bench tests 1-6 passed on a DIO-bootloader board
- [ ] `.bin` uploaded, waited 10 min, SHA-256 checked
- [ ] `Firmware_Version` changed last (only when publishing is allowed)

## Rules

- Keep this repo **public**. Devices download without a login.
- Do not rename the files or move them out of the repo root.
- Upload the `.bin` first, wait about 10 minutes for the GitHub cache, then change
  `Firmware_Version`.
- The binary must fit the 1.9 MB OTA slot and use the same partition scheme.
- Never release a QIO build.
