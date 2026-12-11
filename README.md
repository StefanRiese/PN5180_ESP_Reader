[![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]
[![Build firmware](https://github.com/StefanRiese/PN5180_ESP_Reader/actions/workflows/build.yml/badge.svg)](https://github.com/StefanRiese/PN5180_ESP_Reader/actions/workflows/build.yml)
[![Latest release](https://img.shields.io/github/v/release/StefanRiese/PN5180_ESP_Reader)](https://github.com/StefanRiese/PN5180_ESP_Reader/releases/latest)

This work is licensed under a
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg


## Donations / Spenden
If somebody wants to support me for upcoming projects :)  
- PayPal:  [![donate](https://www.paypalobjects.com/de_DE/DE/i/btn/btn_donate_LG.gif)](https://www.paypal.com/donate/?hosted_button_id=T25NKW8BXJ7J8)
- Amazon Giftcard: https://www.amazon.de/Amazon-Gutschein-per-E-Mail-Amazon/dp/B0054PDOV8 - stefan.riese@me.com

# PN5180 ESP reader
This reader uses a PN5180 RFID reader and a Wemos D1 mini to read RFID tags like ISO 15693.

<img src="./Images/IMG_4033.JPEG" width="50%" height="50%">
<img src="./Images/IMG_4035.JPEG" width="50%" height="50%">
<img src="./Images/IMG_4034.JPEG" width="50%" height="50%">

# Used hardware
- 1 x PN5180 reader (https://www.amazon.de/dp/B0BFGWS7MZ)
- 1 x Wemos D1 mini (https://www.amazon.de/AZDelivery-NodeMCU-ESP8266EX-kompatibel-inklusive/dp/B08BTYHJM1)
- 1 x 10x3mm magnet (https://www.amazon.de/Temporaryt-Neodym-Magnete-Aufbewahrungs-K%C3%BChlschrank/dp/B07DNBXBWQ)
- 4 x M3x6 screw

# Wiring (Wemos D1 mini / ESP8266)
| PN5180 pin | Wemos D1 mini pin | GPIO |
|---|---|---|
| NSS  | D2 | GPIO4  |
| BUSY | D0 | GPIO16 |
| RST  | D1 | GPIO5  |
| MOSI | D7 | GPIO13 |
| MISO | D6 | GPIO12 |
| SCK  | D5 | GPIO14 |
| 3.3V | 3V3 | - |
| 5V   | 5V  | - |
| GND  | GND | - |

The board connects both of the PN5180 module's supply pins (3.3V and 5V).

A WS2812B (NeoPixel) status LED is wired to **D8** (GPIO15) and gives feedback:
green = success, red = failure, white = boot.

# PCB
A carrier board for the PN5180 module and the Wemos D1 mini, with the status
LED on board. The PN5180 module plugs into the 13-pin header and sits over the
copper-free area on the left, so the board doesn't detune its antenna.

<img src="./PCB/PN5180_Wemos_PCB.png" width="50%" height="50%">
<img src="./PCB/PN5180_Wemos_PCB_top.png" width="50%" height="50%">

| Ref | Part | Notes |
|---|---|---|
| U1 | Wemos D1 mini | plugs into two 1x8 sockets |
| PN5180 | 1x13 pin socket, 2.54mm | for the PN5180 module |
| D1 | WS2812B (LCSC C114586) | status LED on D8 |
| D2 | 1N4148W, SOD-123 (LCSC C81598) | in series with the LED's supply, see below |
| C1 | 100nF, 0603 (LCSC C14663) | decoupling for the LED |
| H1–H4 | M3 mounting holes | |

The LED is fed from 5V through D2. That drops its supply to about 4.3V, so
the ESP8266's 3.3V data signal reaches the LED's input threshold
(0.7 × VDD). Powered straight from 5V, it would need at least 3.5V.

Files in [`PCB/`](./PCB):
- `PN5180_Wemos_PCB.kicad_pro` / `.kicad_sch` / `.kicad_pcb`: KiCad project
  (saved in KiCad 6 format, opens in KiCad 6 and newer)
- `PN5180_Wemos_PCB.pdf`: schematic
- `PN5180_Wemos_PCB.step`: 3D model of the assembled board, e.g. for
  designing a housing (the housing top is in [`Housing/Top.stl`](./Housing/Top.stl))
- `jlcpcb/production_files/`: Gerbers, drill files, BOM and placement file
  for ordering from JLCPCB. The BOM has LCSC part numbers for the SMD parts
  (D1, D2, C1); the D1 mini, the pin sockets and the mounting holes are
  fitted by hand.

When ordering assembly, check D2's orientation in JLC's placement preview:
the cathode band must face the LED.

If you re-export the production files with the JLCPCB plugin, delete the
`*-VScore.gbr` file it creates. The plugin exports the User.Comments layer
under that name, and JLC would treat its contents as V-cut lines.

# Setup instructions

1. **Install the Arduino IDE** (1.8.x or 2.x) from https://www.arduino.cc/en/software.
2. **Add ESP8266 board support**: In the Arduino IDE, go to *File > Preferences* and add
   `http://arduino.esp8266.com/stable/package_esp8266com_index.json` to
   *Additional Boards Manager URLs*. Then open *Tools > Board > Boards Manager*,
   search for `esp8266` and install it.
3. **Select the board**: *Tools > Board > ESP8266 Boards > LOLIN(WEMOS) D1 R2 & mini*.
4. **Install required libraries**:
   - `PN5180-Library` (by Andreas Trappmann) — provides `PN5180ISO15693.h`.
     It isn't in the Library Manager: download the ZIP from
     https://github.com/ATrappmann/PN5180-Library (*Code > Download ZIP*) and
     add it via *Sketch > Include Library > Add .ZIP Library*.
   - `Adafruit NeoPixel` — via *Sketch > Include Library > Manage Libraries*.
5. **Wire the hardware** according to the table above.
6. **Open the sketch**: `Firmware/Pn5180Esp/Pn5180Esp.ino`.
7. **Select the correct serial port** under *Tools > Port*, then click **Upload**.
8. **Open the Serial Monitor** (baud rate `115200`) to see boot logs and interact
   with the reader using the following single-character commands:
   - `v` — print firmware/sketch version
   - `i` — read the inventory (UID) of a nearby ISO 15693 tag
   - `u` — attempt to disable privacy mode (unlock) on a nearby tag

On boot, the sketch resets the PN5180, prints its product/firmware/EEPROM
versions, and enables the RF field. If it reports `Initialization failed!?`,
double-check the wiring (especially NSS/BUSY/RST and power) and press the
reset button.

# WiFi + MQTT / Home Assistant sketch

`Firmware/Pn5180Esp_WiFi_MQTT/Pn5180Esp_WiFi_MQTT.ino` is a standalone
variant for ESP8266/ESP32 boards that connects to WiFi, publishes every
scanned tag UID to an MQTT broker, and auto-registers itself in Home
Assistant via MQTT Tag discovery — no host PC needed. It's built on top of
`Pn5180Esp.ino`: the serial commands `v`/`u`/`l`/`i` behave exactly the
same, so any existing serial-based tooling keeps working unchanged.

## Setup

1. Follow steps 1–5 above (board support + libraries + wiring), and also
   install via Library Manager:
   - `PubSubClient` (by Nick O'Leary)
2. **Set up your WiFi/MQTT credentials via `secrets.h`** — this repo is
   public, so credentials are kept out of version control:
   - Copy `Firmware/Pn5180Esp_WiFi_MQTT/secrets.h.example` to
     `Firmware/Pn5180Esp_WiFi_MQTT/secrets.h` (same folder).
   - Edit `secrets.h` and fill in your own values:
     - `WIFI_SSID` / `WIFI_PASSWORD` — your WiFi credentials
     - `MQTT_HOST` / `MQTT_PORT` / `MQTT_USER` / `MQTT_PASSWORD` — your
       MQTT broker (e.g. the Mosquitto add-on in Home Assistant)
     - `LOCATION_NAME` — a short label per device (e.g. `kitchen`); it's
       combined with the chip's unique ID so multiple readers never collide
   - `secrets.h` is listed in `.gitignore` and will never be committed or
     pushed — only `secrets.h.example` (with placeholder values) is
     tracked. The sketch `#include "secrets.h"`, so it won't compile
     until you've created that file.
3. Upload and open the Serial Monitor (`115200` baud) to confirm WiFi and
   MQTT connect successfully.
4. The reader publishes each scanned UID (as plain text) to
   `<location>_<chipid>/tag_scanned`, and publishes an MQTT Discovery
   config (retained) to `homeassistant/tag/<location>_<chipid>/config`,
   so Home Assistant automatically creates a Tag scanner entity for the
   device — no manual YAML required. Availability (`online`/`offline`,
   via LWT) is published to `<location>_<chipid>/status`.
5. In Home Assistant, create an automation with trigger type **Tag
   scanned** for this device, and match on the specific `tag_id` (the
   UID) to react to individual tags.
   When a tag is lifted off the reader and stays away for the
   tag removal timeout (default 2s, see below), an **empty** payload is published to the
   same `tag_scanned` topic, e.g. to stop playback. Home Assistant's Tag
   scanned trigger ignores empty IDs, so use an **MQTT** trigger on that
   topic with `payload: ""` for the stop automation.
6. `<location>_<chipid>/heartbeat` (retained) holds the device's uptime
   in seconds, republished every 30s. Unlike `status` — which only
   changes on connect/disconnect and can't tell "connected but silently
   hung" from "actually working" — a stale or unexpectedly-reset
   heartbeat is visible proof something's wrong. Useful for an HA
   automation like "notify me if no heartbeat update in N minutes."
7. The heartbeat and the firmware version (`<location>_<chipid>/version`,
   e.g. `2.4.0`) both publish their own MQTT Discovery config too, so
   they show up as regular (diagnostic) entities grouped under the same
   device as the Tag scanner — no manual YAML needed for those either.
8. A **Heartbeat LED** switch entity (config category) lets you turn the
   visual LED blip off from Home Assistant if it's distracting — this
   only affects the LED, the watchdog safety mechanism itself always
   stays active regardless. Your choice survives a device reboot: HA
   publishes the on/off command retained, so a fresh reconnect after
   any restart immediately re-applies it.
9. A **Tag removal timeout** number entity (config category, 0.5–30s,
   default 2s) sets how long a tag must be gone before the empty
   "removed" message is sent — and before the same tag re-triggers when
   put back. Also settable by publishing seconds (e.g. `3.5`) retained to
   `<location>_<chipid>/tag_away_timeout/set`; it survives reboots the
   same way as the Heartbeat LED switch.

## Serial commands

Same as the original sketch (Serial Monitor, `115200` baud), plus the `w`
commands:

| Command | Action |
|---|---|
| `v` | Print sketch name and firmware version |
| `i` | Read the inventory (UID) of a nearby ISO 15693 tag |
| `u` | Attempt to disable privacy mode (unlock) on a nearby tag |
| `l` | Not supported, always answers `nok` (kept for compatibility) |
| `w` | Show whether networking is enabled and the WiFi/MQTT connection status |
| `w0` | Switch WiFi and MQTT off (serial-only operation). Publishes `offline` to the status topic first if MQTT is connected |
| `w1` | Switch WiFi and MQTT back on |

`w0`/`w1` are not persisted: WiFi and MQTT are always enabled again after a
reboot.

## LED patterns

| Event | Color | Duration | Notes |
|---|---|---|---|
| Heartbeat (every 2s) | Green | brief, very dim | WiFi + MQTT both up |
| Heartbeat (every 2s) | Amber | brief, very dim | WiFi up, MQTT down |
| Heartbeat (every 2s) | Red | brief, very dim | WiFi down |
| Heartbeat (every 2s) | Blue | brief, very dim | WiFi/MQTT disabled via `w0` |
| Tag recognized & published | Cyan | longer (500ms), normal brightness | A real tag was read and its UID sent |
| Tag recognized, publish failed | Amber | 300ms, normal brightness | Read OK, but MQTT wasn't connected or the publish failed |

The heartbeat is intentionally dim and brief so it doesn't distract or
get confused with an actual tag scan — a tag read flashes noticeably
brighter/longer and in a different color (cyan) so it's unmistakable.
Corrupted/partial reads (e.g. a UID that's implausible, such as being
mostly zero bytes) are filtered out before ever reaching the LED or MQTT,
so a flash only ever means a real tag was seen.

## Watchdog

The PN5180 library's SPI wait loops have no timeout, so a marginal SPI
transaction can occasionally hang the sketch completely (LED goes fully
dark, no heartbeat at all - this is different from a "WiFi down" red
heartbeat, which still blips). To recover automatically from this, the
sketch runs its own watchdog on an independent hardware timer: if the
main loop hasn't checked in for 8 seconds, the board restarts itself.
If you ever see the LED go completely dark for more than ~10 seconds,
that's this watchdog either about to fire or (rarely) not having caught
a truly frozen state - worth a manual power cycle either way.

# Releases

Tagged releases are listed on the
[Releases page](https://github.com/StefanRiese/PN5180_ESP_Reader/releases);
see [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

# Continuous integration

Every push and pull request compiles both sketches for the Wemos D1 mini
via GitHub Actions ([`.github/workflows/build.yml`](.github/workflows/build.yml)),
using placeholder values from `secrets.h.example`. Tool and library
versions are pinned, and the build fails on any compiler warning. CI
applies a one-line cast fix to the PN5180 library to silence its only
warning (`-Wnarrowing` in `readEEprom`), so a local build with the
unpatched library still shows that one warning.
