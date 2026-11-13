**English** | [Español](ES-Funciones)

# Features and Capabilities

This is the verified feature inventory. Every row was checked in the source code; the **Source** column
says where. **Status** means:

- **Implemented**: present and wired into the firmware (read in the code).
- **Host-tested**: also covered by the automated PC tests in `test/host/` (run in CI).
- **Limited**: present, with a restriction described in the notes.
- **Not built**: code exists but no release firmware compiles it.

Hardware validation (what has been confirmed on a real board) is listed in
[Documentation Status](EN-Documentation-Status).

## Radio and modem

| Feature | Status | Notes | Source |
|---|---|---|---|
| AFSK 1200 bd Bell 202 (VHF APRS) | Host-tested | Default modem | `lib/LibAPRS_ESP32/modem.cpp`, `AFSK.cpp` `afskSetModem()` |
| AFSK 300 bd Bell 103 (HF) | Host-tested | | same |
| AFSK 1200 bd V.23 | Host-tested | | same |
| GFSK 9600 bd G3RUH | Limited | Offered only on ESP32-S3 builds (`apiMeta()` lists 4 modems only for S3) | `src/webapi.cpp`, `modem.cpp` |
| FX.25 (AX.25 with Reed-Solomon FEC) | Host-tested | Modes NONE / RX / RX+TX; default RX+TX; interoperability checked against Dire Wolf | `lib/LibAPRS_ESP32/fx25.cpp`, `AX25.cpp` |
| Channel busy detection (DCD) before TX | Implemented | Waits for a free channel, gives up after 8 retries and transmits | `AX25.cpp` `Ax25TransmitCheck()` |
| PTT time-out | Implemented | Forces RX if a transmission never ends | `src/main.cpp` `taskAPRS()`, `AX25.cpp` `Ax25TxTimeoutMs()` |
| Audio level meter (dBV) | Implemented | TNC2 terminal page and Last heard list | `web/app.js`, `src/main.cpp` |
| SA818/SA868 and SR_FRS module control | Implemented | Frequency, CTCSS, squelch, volume, power, width over UART; every command checked and retried | `src/main.cpp` `RF_MODULE_locked()`, `sa868Cmd()` |
| Module RSSI (noise floor) | Implemented | SA868, every 5 s, can be turned off | `src/main.cpp` `rfRssiTask()` |

## APRS functions

| Feature | Status | Notes | Source |
|---|---|---|---|
| iGate RF → APRS-IS | Implemented | Duplicate filter (30 s), RFONLY/NOGATE/TCPIP/qA filtering, `qAR` / `qAO` construction | `src/igate.cpp` `igateProcess()` |
| iGate APRS-IS → RF | Implemented | Off by default; messages-only by default; heard-on-RF rules; rate limit; log-only test mode | `src/inet2rf.cpp` |
| Digipeater | Host-tested | WIDEn-N (traceable), TRACEn-N, RFONLY, own-call, destination-SSID; 30 s duplicate suppression | `src/digirepeater.cpp` |
| Digipeater auto-enable while APRS-IS is down | Implemented | `digiAuto` | `src/main.cpp` |
| Tracker with SmartBeaconing | Implemented | Fixed position or GPS; compressed, Mic-E | `src/main.cpp` `smartbeacon()`, `trk_gps_postion()` |
| Weather reports | Implemented | Values taken from the Sensors page | `src/main.cpp` `wx_report()`, `src/weather.cpp` |
| System telemetry | Implemented | 5 analog + 8 digital channels | `src/main.cpp` `sendTelemetry_0()` |
| Per-role sensor telemetry | Implemented | iGate, Digi, Tracker: 5 channels each | `src/main.cpp` `sendTelemetry_*()` |
| APRS objects (up to 5) | Implemented | Decay schedule, kill, expiry | `src/objects.cpp` |
| APRS messages (send/receive, ack, retry) | Implemented | Web page; optional AES encryption (see legal note in [Security](EN-Security-and-Reliability)) | `src/message.cpp` |
| Status beacons | Host-tested | Kept at least 60 s away from the position beacon | `include/beacon_gap.h` |
| Own RF echo detection | Host-tested | Shows when a digipeater repeated this station's packet | `include/rfecho.h`, `src/rfecho.cpp` |
| New-N PATH presets | Implemented | WIDE2-1, WIDE2-2, WIDE1-1,WIDE2-1, WIDE1-1,WIDE2-2; obsolete paths hidden | `src/main.cpp` `getPath()`, `include/webservice.h` |

## Connectivity

| Feature | Status | Notes | Source |
|---|---|---|---|
| WiFi access point + client (up to 5 networks) | Implemented | Default AP+STA | `src/main.cpp` `taskNetwork()`, `wifiConnection()` |
| APRS-IS client | Implemented | Passcode computed from the callsign; reconnects; 120 s silence = reconnect | `src/main.cpp` `APRSConnect()` |
| NTP time | Implemented | Default `pool.ntp.org` | `src/main.cpp` `taskNetwork()` |
| KISS over TCP | Implemented | Off by default; RX only unless "Allow TX"; no password | `src/kisstcp.cpp` |
| External TNC on a UART (KISS / TNC2 / Yaesu) | Implemented | | `src/main.cpp` `taskSerial()` |
| Bluetooth LE (Nordic UART service) | Limited | Compiled (`-DBLUETOOTH`) in the ESP32-S3 builds and `esp32c3-NOOTA`; `esp32-NOOTA` also defines it, but on the classic ESP32 the init does nothing | `src/main.cpp` `bluetooth_init()` |
| PPPoS (cellular modem) | Implemented | Builds with `-DPPPOS` | `src/main.cpp` `PPPOS_Start()` |
| WireGuard VPN | Implemented | | `src/wireguard_vpn.cpp` |
| GNSS over UART or TCP | Implemented | NMEA, TinyGPS++ | `src/main.cpp` `taskGPS()` |
| AT command interface | Implemented | Over UART, APRS message, Bluetooth; each off unless enabled | `src/handleATCommand.cpp` |
| MQTT | Not built | Code exists under `#ifdef MQTT`; no environment defines `MQTT` | `include/config.h`, `platformio.ini` |

## Web interface and management

| Feature | Status | Notes | Source |
|---|---|---|---|
| Offline single-page web app + JSON API | Host-tested (config API) | Plain JS/CSS, gzipped into flash | `web/`, `src/webapi.cpp`, `tools/embed_web.py` |
| HTTP Basic login | Implemented | Default `admin`/`admin`; firmware upload `/update` does **not** check it | `src/webapi.cpp` `authOk()`, `src/webservice.cpp` |
| Firmware upload from the browser | Implemented | Not in `*-NOOTA` builds; rollback if the new firmware fails | `src/webservice.cpp`, `src/supervisor.cpp` |
| Diagnostics page | Implemented | Start cause, supervisor restarts, radio setup log, I2C scan, APRS-IS drops, RF echo, Internet → RF log, KISS | `web/diag.js`, `src/webapi.cpp` |
| OLED display (SH1106 / SSD1306) with carousel | Implemented | 8 screens, skips the ones that do not apply | `src/main.cpp` |
| File manager (LittleFS) | Implemented | | `web/admin.js`, `src/webapi.cpp` |

## Reliability

| Feature | Status | Notes | Source |
|---|---|---|---|
| Task supervisor | Host-tested | Restarts on stalled task, stopped RX audio, fragmented heap | `src/supervisor.cpp` |
| OTA confirm after 2 min + rollback | Implemented | | `src/supervisor.cpp` `otaConfirmIfPending()` |
| Full reset after a partial restart | Implemented | Needed by the SA868 board | `src/main.cpp` `fullResetIfPartial()` |
| Atomic configuration save with backup | Host-tested | `.tmp` → verify → `.bak` rotation | `src/config.cpp` `saveConfiguration()` |
| Low-memory protection of the web API | Implemented | HTTP 503 below 70 KB free | `src/webapi.cpp` |
| Automatic periodic reboot | Implemented | Off by default (`resetTimeout = 0`) | `src/main.cpp` `loop()` |

## Not supported

- Packets containing a NUL (0x00) byte.
- More than one RF channel or modem at a time.
- LoRa: `config.h` has LoRa/SX12xx constants, but no LoRa radio driver is compiled in this firmware.
- Online OTA from a server: the code exists, but `OTA_SERVER_URL` is empty by default, so it is disabled.

## Related pages

[Supported Hardware](EN-Supported-Hardware) · [Configuration Reference](EN-Configuration-Reference) ·
[Documentation Status](EN-Documentation-Status)
