# GruhRaksha OTA

Over-the-air (OTA) firmware updates for the **GruhRaksha gas leak detector**
(ESP32-C3 custom PCB, MQ5 sensor).

Every device in the field reads the files in this repo to decide whether to
update itself. **Anything pushed to `main` reaches all field devices on their
next reboot.**

## Current state (15 Dec 2026)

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

Arduino IDE, Arduino ESP32 core 2.0.17:
- Board: **ESP32C3 Dev Module**
- Flash Mode: **DIO** (never QIO)
- USB CDC on Boot: **Disabled** (GPIO19 is the buzzer)
- Partition Scheme: **Minimal SPIFFS (1.9MB APP with OTA/190KB SPIFFS)**

Use `GasDetector_C3.ino.bin` from **Sketch -> Export Compiled Binary** (the app
binary, not `merged`, `bootloader` or `partitions`). Test on a desk device with the
field DIO bootloader before anything goes here.

## Rules

- Keep this repo **public**. Devices download without a login.
- Do not rename the files or move them out of the repo root.
- Upload the `.bin` first, wait about 10 minutes for the GitHub cache, then change
  `Firmware_Version`.
- The binary must fit the 1.9 MB OTA slot and use the same partition scheme.
