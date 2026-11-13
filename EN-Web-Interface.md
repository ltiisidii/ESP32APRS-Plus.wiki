**English** | [Español](ES-Interfaz-Web)

# Web Interface

The station is configured and monitored from a web browser on a computer or a phone. The interface is a
small offline application: plain HTML, CSS and JavaScript stored gzip-compressed in the firmware
(`web/`, packed by `tools/embed_web.py`). It loads no fonts, scripts or frameworks from the Internet.
The pages talk to the firmware through a JSON API (`src/webapi.cpp`).

![Dashboard](https://raw.githubusercontent.com/ltiisidii/ESP32APRS_Audio/master/docs/images/ui-dashboard.png)

## Access

- Address: `http://192.168.4.1` on the station's own access point, or the address your router gave it.
- Login: HTTP Basic authentication, default `admin` / `admin` (change it on **System → Web login**).
- Plain HTTP only (no HTTPS). See [Security and Reliability](EN-Security-and-Reliability).

When the browser's saved login expires, background API calls get a JSON `401` and the page shows a
"session expired" notice instead of a surprise login box.

## Menu

| Group | Page | What it is for |
|---|---|---|
| Status | **Dashboard** | Last heard list (callsign, symbol, path, comment/data, distance, audio level, aprs.fi link), statistics, radio, network, system, GPS and Bluetooth cards |
| | **TNC2 terminal** | Every decoded packet in TNC2 format, with an RX audio level meter (mVrms and dBV) |
| | **GPS** | Fix, position, satellites and the raw NMEA stream |
| | **Messages** | APRS messages as conversations (67 characters), with acknowledgement state |
| APRS | **Radio** | RF module (frequency, CTCSS, width, power, volume, squelch) and modem (type, FX.25, de-emphasis, time slot, preamble) |
| | **iGate** | Station, APRS-IS server, gateway rules, position, PHG, telemetry |
| | **Digipeater** | Station, repeat delay and types, position, telemetry |
| | **Tracker** | Station, position, SmartBeaconing, telemetry |
| | **Weather** | Station, position, which sensor feeds each weather value |
| | **Telemetry** | System telemetry: 5 analog and 8 digital channels |
| | **Objects** | Up to 5 APRS objects, with live state and a *Kill now* button |
| Network | **WiFi** | Access point, client networks, WiFi power, Bluetooth |
| | **VPN** | WireGuard |
| Hardware | **Sensors** | 10 sensor slots with live readings |
| | **Modules** | Radio wiring, GNSS, UARTs, I2C, 1-Wire, counters, Modbus, external TNC, KISS over TCP, PPPoS, AT command channels, CPU temperature correction |
| System | **System** | Host name, automatic reboot, clock, web login, user paths, power save, display, reboot, reload, factory reset |
| | **Diagnostics** | Start cause, supervisor restarts, loop stage, memory, radio module setup log, I2C scan, APRS-IS connections, own RF echo, Internet → RF decisions, KISS over TCP |
| | **Files** | LittleFS files: download, upload, delete, format |
| | **About** | Board, firmware, chip, flash, credits, WiFi details, firmware update |

## How saving works

Each configuration page is drawn from the current settings (`GET /api/config`). *Save* sends **only the
fields that changed** (`POST /api/config`); the firmware applies them, saves `/default.cfg` atomically and
answers whether a restart is needed:

- Radio, modem, APRS-IS, beacons, clock: applied at once.
- WiFi, Bluetooth and the **Modules** page (wiring): need a reboot; a banner offers one.
- Passwords and keys are never sent to the browser: they show as `********`. Leaving the mask untouched
  keeps the stored value.

## Dashboard counters

| Counter | Meaning |
|---|---|
| Packet RX | Frames decoded on RF |
| Packet TX (radio) | Frames transmitted on RF only |
| Sent to Internet | This station's own packets sent to APRS-IS |
| RF → INET / INET → RF | Packets gated in each direction |
| Digi | Packets repeated by the digipeater |
| Drop / error | Packets not gated or not repeated |
| FX.25 RX | Frames received as FX.25, and how many needed error correction |

## API endpoints

All endpoints require the login. Below 70 000 bytes of free heap (or a 24 000-byte largest block) the
`/api/*` endpoints answer `503 busy` with `Retry-After: 1`, and the page retries.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/config` | All settings (secrets masked) |
| POST | `/api/config` | Apply a partial JSON patch |
| GET | `/api/meta` | Lists for the forms (modules, modems, paths, sensor types, features of this build) |
| GET | `/api/info` | Live status (used by Dashboard and Diagnostics) |
| GET | `/api/lastheard`, `/api/monitor`, `/api/gnss` | Last heard, TNC2 monitor, GPS |
| GET/POST | `/api/messages`, `/api/messages/send` | Messages |
| GET/POST | `/api/objects`, `/api/objects/kill` | Objects |
| GET | `/api/sensors`, `/api/radiolog`, `/api/about` | Sensor readings, module log, About data |
| POST | `/api/time`, `/api/reboot`, `/api/reload`, `/api/factory` | Clock, reboot, reload settings, factory reset |
| GET/POST | `/api/files`, `/api/files/get`, `/api/files/upload`, `/api/files/delete`, `/api/files/format` | File manager |
| POST | `/update` | Firmware upload (multipart, field `update`) |

Example, reading the settings from a script:

```bash
curl -u admin:yourpassword http://192.168.4.1/api/config
```

## Screenshots

| | |
|---|---|
| ![TNC2 terminal](https://raw.githubusercontent.com/ltiisidii/ESP32APRS_Audio/master/docs/images/ui-terminal.png) | ![Radio](https://raw.githubusercontent.com/ltiisidii/ESP32APRS_Audio/master/docs/images/ui-radio.png) |
| ![iGate](https://raw.githubusercontent.com/ltiisidii/ESP32APRS_Audio/master/docs/images/ui-igate.png) | ![Objects](https://raw.githubusercontent.com/ltiisidii/ESP32APRS_Audio/master/docs/images/ui-objects.png) |
| ![Modules](https://raw.githubusercontent.com/ltiisidii/ESP32APRS_Audio/master/docs/images/ui-modules.png) | |

## Related pages

[First-Time Configuration](EN-First-Time-Configuration) · [Configuration Reference](EN-Configuration-Reference) ·
[Security and Reliability](EN-Security-and-Reliability)
