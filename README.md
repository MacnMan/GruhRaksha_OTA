# GruhRaksha OTA

Over-the-air (OTA) firmware updates for the **GruhRaksha gas leak detector**
(ESP32-C3 custom PCB, MQ5 sensor).

Every device in the field reads the files in this repo to decide whether to
update itself. **Anything pushed to `main` reaches all field devices on their
next reboot.**

## Current release: v2 — why the firmware was updated

**Problem:** The MQTT broker `mqtt.macnman.com` was changed to require a
**username and password**. Firmware v1 connects to the broker without any
login, so after the broker change every v1 device in the field was rejected
(MQTT error 5 — *not authorized*). The devices kept detecting gas locally
(LED + buzzer), but **no data, alarms or heartbeats reached the server**, and
the green network LED stayed off.

**Fix in v2:**
- The firmware now sends the broker username and password when it connects.
- The boot log prints the firmware version and the MQTT username in use.
- If the broker rejects the login, the log says so clearly
  ("MQTT login rejected — check broker username/password").

**Why OTA:** About 100 devices were already installed on site. Instead of
re-flashing each one by hand, v2 was published here. v1 checks this repo at
boot even when MQTT fails, so a single power-cycle lets every device download
v2, reboot, and reconnect to the broker.

**Testing before release:** v2 was first published in a separate test repo. A
desk device running v1 (pointed at that test repo) downloaded v2 over OTA,
rebooted, logged in to the broker and confirmed the new firmware healthy. Only
then was v2 published here.

## Files

| File | Purpose |
|---|---|
| `Firmware_Version` | One whole number: the latest firmware version (e.g. `2`). No `.txt` extension, no other text. |
| `GasDetector_C3.ino.bin` | The firmware app binary for that version. |

The firmware uses these exact raw URLs:

```
https://raw.githubusercontent.com/MacnMan/GruhRaksha_OTA/main/Firmware_Version
https://raw.githubusercontent.com/MacnMan/GruhRaksha_OTA/main/GasDetector_C3.ino.bin
```

## How a device updates

1. At boot, after Wi-Fi connects, the device downloads `Firmware_Version`
   (once per boot).
2. If that number is **greater** than its own `FIRMWARE_VERSION`, it downloads
   `GasDetector_C3.ino.bin` into the inactive OTA partition and reboots into it.
3. The new firmware is on trial until it connects to the MQTT broker; then it
   is marked healthy and rollback is cancelled.
4. If the download fails, the device reboots and tries again on the next boot.

A full update takes about 30 seconds on a normal Wi-Fi connection.

## Version history

| Version | Date | Changes |
|---|---|---|
| 1 | — | First field release (MQTT without login). |
| 2 | 2026-11-23 | MQTT broker `mqtt.macnman.com` now requires a username/password; firmware sends the login. Firmware version / MQTT username printed at boot; clear log message when the broker rejects the login. |

## Releasing a new version

1. In `GasDetector_C3.ino`, increase `FIRMWARE_VERSION` by 1.
2. Build in Arduino IDE (Arduino ESP32 core 2.0.17) with:
   - Board: **ESP32C3 Dev Module**
   - USB CDC on Boot: **Disabled** (GPIO19 is the buzzer)
   - Partition Scheme: **Minimal SPIFFS (1.9MB APP with OTA/190KB SPIFFS)**
3. **Sketch → Export Compiled Binary** and take `GasDetector_C3.ino.bin`
   (the app binary — not `merged`, `bootloader` or `partitions`).
4. Test first: put the files in a separate test repo and update one desk device
   whose firmware points to that repo.
5. Upload the new `GasDetector_C3.ino.bin` here **first**, then change
   `Firmware_Version` to the new number.
6. Power-cycle devices (or wait for their next reboot) to pick up the update.

## Rules

- Keep this repo **public**. Devices download without a login; a private repo
  returns 404 and no device can update.
- Do not rename the files or move them out of the repo root.
- Never lower `Firmware_Version`; devices only update to a higher number.
- The binary must fit the 1.9 MB OTA slot and be built with the same partition
  scheme as the devices. A different scheme cannot be changed over the air.
- Do not delete `GasDetector_C3.ino.bin` while `Firmware_Version` is higher than
  the devices' version — they would retry and fail on every boot.
