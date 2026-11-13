**English** | [Español](ES-Estado-de-la-Documentacion)

# Documentation Status

How this wiki was written, what it covers, and what is still unverified. Updated: 2026-11-13, firmware
`master` after version 1.8d (pull requests up to #64).

## Method

- Every page was written from the source code of `ltiisidii/ESP32APRS_Audio` (`src/`, `include/`, `lib/`,
  `web/`, `platformio.ini`, CI workflow) and the documents in the repository (README, `docs/test-plan.md`,
  `test/host/README.md`, schematics in `doc/`).
- Statements about behaviour cite the file and function they come from.
- Configuration tables were generated from `configToJson()` and `defaultConfig()`.
- Nothing was flashed or measured for this wiki. Hardware statements come from the schematics, the README,
  or are marked as not verified.

## Hardware validation

| Item | Evidence | Status |
|---|---|---|
| ESP32 DevKit v1, `esp32-sh1106`, external radio, iGate | Long-run use reported by the maintainer | Used in the field |
| ESP32DR SA868 board, `esp32-sh1106` | README screenshots and SA868 fixes (deaf after restart, GPIO32/BOOT, RX level calibration) | Used by the maintainer |
| Decoding performance | WA8LMF TNC Test CD and Dire Wolf interop, **demodulator on a PC** (`test/host/README.md`) | Host-tested, not on the ESP32 ADC |
| All 13 environments | CI builds on every push | Build only |
| ESP32-C3, ESP32-S3, T-TWR Plus, ESP32-C6 boards | No test record in the repository | **Not verified** |
| G3RUH 9600 bd over the air | Host loopback only | **Not verified** |
| Sensors (BME280, BMP280, SI7021, CCS811, SHT, DS18B20, Modbus, PZEM, counters) | Code present (original firmware) | **Not verified** |
| PPPoS, WireGuard, Bluetooth LE, power save modes | Code present | **Not verified** |
| Radio cable pinouts (DR-135, IC-2200, FT-2800, HT) | Original README | **Not re-checked** |
| ESP32DR SA868 module UART/PD/SQL nets | Firmware defaults + README; not traced on the schematic | **Partly verified** |

## Findings in the code

Behaviour found while auditing that users should know. None of these was changed for this wiki (no
firmware changes were made).

| # | Finding | Where | Documented in |
|---|---|---|---|
| 1 | The firmware upload endpoint `/update` does not check the web login (also in the original V1.8) | `src/webservice.cpp` | [Security](EN-Security-and-Reliability#known-limitations), [OTA](EN-OTA-Updates) |
| 2 | iGate: packets with a satellite alias in the path (RS0ISS, YBOX, YBSAT, PSAT, W3ADO, BJ1SI) are never gated: the check looks for `*` inside the callsign field, which decoded RF frames never contain | `src/igate.cpp` `igateProcess()` | [iGate](EN-APRS-iGate#limitations) |
| 3 | AT commands over a UART are read in `taskSerial`, which only starts when External TNC is enabled | `src/main.cpp` `setup()`, `taskSerial()` | [Advanced](EN-Advanced-Configuration#at-command-interface) |
| 4 | `esp32-NOOTA` defines `BLUETOOTH`, but `bluetooth_init()` does nothing on the classic ESP32 | `src/main.cpp` | [Advanced](EN-Advanced-Configuration#bluetooth-le) |
| 5 | Holding BOOT at start loads the defaults in memory only; they are not saved until a setting is saved | `src/main.cpp` `setup()` | [Installation](EN-Installation#factory-reset) |
| 6 | Sensor ports `UART0_CSV`, `UART1_CSV`, `I2C_0`, `I2C_1` have no reader | `src/sensor.cpp` `getSensor()` | [Weather and Sensors](EN-Weather-and-Sensors) |
| 7 | `adc_gpio` / `dac_gpio` exist in the configuration but the audio pins are fixed per chip | `lib/LibAPRS_ESP32/AFSK.cpp` | [Hardware Wiring](EN-Hardware-Wiring) |
| 8 | ESP32-C6: the TX sigma-delta pin falls to the default branch (GPIO26) | `AFSK.cpp` `sigmadelta_init()` | [Hardware Wiring](EN-Hardware-Wiring) |
| 9 | Digipeater "Repeat delay 0 = auto" (web hint): the auto branch uses 0 ms | `src/main.cpp` `taskAPRS()` | [Digipeater](EN-APRS-Digipeater) |
| 10 | The digipeater does not cap N in `WIDEn-N` | `src/digirepeater.cpp` | [Digipeater](EN-APRS-Digipeater) |
| 11 | MQTT is not compiled in any build, but the "AT command over MQTT" switch is shown | `platformio.ini`, `web/hw.js` | [Advanced](EN-Advanced-Configuration) |
| 12 | The default message AES key is the same in every firmware | `defaultConfig()` | [Security](EN-Security-and-Reliability) |
| 13 | AT commands over APRS messages have no authentication of their own | `src/message.cpp` | [Security](EN-Security-and-Reliability) |
| 14 | Historic key spellings `inet2rfFiltger`, `vpnNetmark` | `src/config.cpp` | [Configuration Reference](EN-Configuration-Reference) |
| 15 | iGate default SSID is 1 while the page recommends -10 | `defaultConfig()`, `web/forms.js` | [iGate](EN-APRS-iGate) |

## Coverage

| Requested topic | Page | Status |
|---|---|---|
| Home and navigation | [Home](Home), `_Sidebar.md`, `_Footer.md`, [ES-Inicio](ES-Inicio) | Complete |
| Project Overview | [Project Overview](EN-Project-Overview) | Complete |
| Features and Capabilities | [Features](EN-Features) | Complete (verified inventory) |
| Supported Hardware | [Supported Hardware](EN-Supported-Hardware) | Complete (compatibility matrix) |
| Hardware Wiring and Pinout | [Hardware Wiring](EN-Hardware-Wiring) | Complete, with marked gaps |
| Installation and Flashing | [Installation](EN-Installation) | Complete |
| Building from Source | [Building from Source](EN-Building-from-Source) | Complete |
| First-Time Configuration | [First-Time Configuration](EN-First-Time-Configuration) | Complete |
| Web Interface | [Web Interface](EN-Web-Interface) | Complete |
| APRS Fundamentals | [APRS Fundamentals](EN-APRS-Fundamentals) | Complete |
| APRS iGate | [APRS iGate](EN-APRS-iGate) | Complete |
| APRS Digipeater | [APRS Digipeater](EN-APRS-Digipeater) | Complete |
| Tracker and GPS | [Tracker and GPS](EN-Tracker-and-GPS) | Complete |
| Weather and Sensors | [Weather and Sensors](EN-Weather-and-Sensors) | Complete; drivers not hardware-verified |
| Telemetry | [Telemetry](EN-Telemetry) | Complete |
| APRS-IS Connectivity | [APRS-IS Connectivity](EN-APRS-IS-Connectivity) | Complete |
| Advanced Configuration | [Advanced Configuration](EN-Advanced-Configuration) | Complete; PPPoS/VPN/BLE/power save not hardware-verified |
| Security and Reliability | [Security and Reliability](EN-Security-and-Reliability) | Complete |
| OTA Updates | [OTA Updates](EN-OTA-Updates) | Complete |
| Architecture | [Architecture](EN-Architecture) | Complete |
| Troubleshooting | [Troubleshooting](EN-Troubleshooting) | Complete |
| FAQ | [FAQ](EN-FAQ) | Complete |
| Development and Contributions | [Development](EN-Development) | Complete |
| Changelog and Attribution | [Changelog and Attribution](EN-Changelog-and-Attribution) | Complete (upstream comparison) |
| *Additional:* Radio and Modem | [Radio and Modem](EN-Radio-and-Modem) | Modem, levels, module settings |
| *Additional:* APRS Objects | [APRS Objects](EN-APRS-Objects) | Feature added by the fork |
| *Additional:* Configuration Reference | [Configuration Reference](EN-Configuration-Reference) | Generated from the code |
| *Additional:* Documentation Status | this page | |

Every English page has a Spanish counterpart with the same structure.

### Diagrams

| Diagram | Page |
|---|---|
| Firmware architecture | [Architecture](EN-Architecture) |
| AFSK receive pipeline | [Radio and Modem](EN-Radio-and-Modem) |
| AFSK transmit pipeline | [Radio and Modem](EN-Radio-and-Modem) |
| AX.25 packet processing | [APRS Fundamentals](EN-APRS-Fundamentals), packet flow in [Architecture](EN-Architecture) |
| iGate RF → APRS-IS | [APRS iGate](EN-APRS-iGate) |
| Digipeater routing and duplicate filtering | [APRS Digipeater](EN-APRS-Digipeater) |
| PTT control and transmit protection | [Hardware Wiring](EN-Hardware-Wiring) |
| Task supervision and watchdog recovery | [Security and Reliability](EN-Security-and-Reliability) |
| OTA rollback | [OTA Updates](EN-OTA-Updates) |
| GPS, sensors and telemetry | [Architecture](EN-Architecture), [Weather and Sensors](EN-Weather-and-Sensors), [Telemetry](EN-Telemetry) |
| Network connectivity | [APRS-IS Connectivity](EN-APRS-IS-Connectivity) |
| Configuration storage | [Configuration Reference](EN-Configuration-Reference) |

## Not supported (explicitly)

LoRa radios (constants only, no driver), MQTT (not built), online OTA (no server configured), more than one
RF channel, packets with a NUL byte, HTTPS.

## Missing information

- Measured TX deviation and audio levels for each board.
- Pin assignments verified on real ESP32-C3, ESP32-S3 and ESP32-C6 boards.
- A schematic for the LilyGO T-TWR Plus wiring used by the firmware (only the hard-coded pins are known).
- Power consumption figures.
- Long-run results on boards other than the classic ESP32.

## Related pages

[Features](EN-Features) · [Changelog and Attribution](EN-Changelog-and-Attribution) · [Development](EN-Development)
