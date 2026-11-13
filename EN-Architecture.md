**English** | [Español](ES-Arquitectura)

# Architecture and Internal Design

For developers and advanced users. Everything here is taken from the source code; file and function names
are given so you can follow it.

## Software stack

| Layer | Content |
|---|---|
| Framework | Arduino core on ESP-IDF (pioarduino platforms 53.03.13 / 55.03.39), FreeRTOS |
| Modem library | `lib/LibAPRS_ESP32/`: `AFSK.cpp` (ADC/DAC, ISRs, PTT), `modem.cpp` (demodulators, from vp-digi), `AX25.cpp` (HDLC, frame buffers, TX state machine), `fx25.cpp` + `lib/lwfec` (Reed-Solomon), `KISS.cpp` |
| Station logic | `src/main.cpp` (tasks, beacons, RX processing, display), `src/igate.cpp`, `src/digirepeater.cpp`, `src/inet2rf.cpp`, `src/objects.cpp`, `src/message.cpp`, `src/weather.cpp`, `src/sensor.cpp`, `src/rfecho.cpp`, `src/kisstcp.cpp` |
| Reliability | `src/supervisor.cpp`, `fullResetIfPartial()` in `src/main.cpp`, `src/config.cpp` (atomic save) |
| Web | `src/webservice.cpp` (server, firmware upload), `src/webapi.cpp` (JSON API), `src/webfeed.cpp` (ring buffers for the live pages), `web/` (static app), `lib/AsyncTCP` + `lib/ESPAsyncWebServer-esphome` (vendored) |
| Storage | LittleFS (`/default.cfg`, `.bak`), NVS (`Preferences`: supervisor reason, start cause) |
| Other | `src/handleATCommand.cpp` (AT commands), `src/wireguard_vpn.cpp`, `src/parse_aprs.cpp` (APRS parser) |

## Firmware architecture

```mermaid
flowchart TB
    subgraph ISR["Interrupts"]
        ADCISR["ADC sampling ISR<br/>→ ring buffer"]
        DACISR["DAC timer ISR<br/>→ sigma-delta tones"]
    end
    subgraph CORE_RT["Real-time tasks"]
        POLL["taskAPRSPoll (prio 11)<br/>AFSK_Poll: demodulate, HDLC, FX.25"]
        APRS["taskAPRS (prio 2)<br/>RX frames → iGate / digi / KISS<br/>beacons, WX, TLM, objects, messages<br/>TX queue, PTT time-out"]
    end
    subgraph CORE_NET["Network and UI"]
        NET["taskNetwork (prio 1)<br/>WiFi, PPPoS, NTP, VPN<br/>APRS-IS read/write, KISS TCP"]
        WEBT["async_tcp (library)<br/>web server + JSON API"]
        LOOP["Arduino loop()<br/>OLED, BOOT button, auto reboot"]
    end
    subgraph OPT["Optional tasks (started at boot if enabled)"]
        GPS["taskGPS (prio 4)"]
        SER["taskSerial (prio 5)<br/>external TNC, AT over UART"]
        SEN["taskSensor (prio 6)"]
        RSSI["rfRssi (prio 1)"]
    end
    SUP["taskSupervisor (prio 12)"]
    CFG[("LittleFS /default.cfg<br/>NVS")]

    ADCISR --> POLL --> APRS
    APRS --> DACISR
    APRS <--> NET
    NET <--> INTERNET(("APRS-IS / LAN"))
    WEBT <--> CFG
    WEBT -. "reads ring buffers" .-> APRS
    GPS --> APRS
    SEN --> APRS
    SER <--> APRS
    SUP -. "watches" .-> POLL & APRS & NET & LOOP
```

## Tasks

Created in `setup()` (`src/main.cpp`) and `supervisorStart()`. Stack sizes are in bytes.

| Task | Priority | Core (dual-core chips) | Stack | Supervised | Role |
|---|---|---|---|---|---|
| `taskAPRSPoll` | 11 | 1 | 4096 | Yes (30 s) | Demodulator: `AFSK_Poll()` |
| `taskAPRS` | 2 | 1 | 8192 | Yes (60 s) | Packet processing, beacons, TX |
| `taskNetwork` | 1 | 1 | 12000 (6200 on single-core) | Yes (300 s) | WiFi, APRS-IS, NTP, VPN, PPPoS, KISS TCP |
| `loop()` (Arduino) | 1 | 1 | default | Yes (60 s) | Display, button |
| `taskSupervisor` | 12 | 0 | 3072 | Task watchdog | Health checks, OTA confirm |
| `taskGPS` | 4 | 0 | 4096 | No | NMEA parsing (if GNSS enabled) |
| `taskSerial` | 5 | 0 | 6144 | No | External TNC, AT over UART (if External TNC enabled) |
| `taskSensor` | 6 | 0 | 4096 | No | Sensors (if a slot is enabled) |
| `rfRssi` | 1 | any | 3072 | No | SA868 RSSI polling |
| `mainDisplay` | 1 | 1 | 8192 | No | T-TWR GUI only |

On single-core chips (ESP32-C3, C6) everything runs on core 0.

## Rules that keep it stable

- **Only `async_tcp` touches web connections.** Other tasks never send on the web server; live pages pull
  data from ring buffers (`src/webfeed.cpp`) through the API. This followed a watchdog restart seen when a
  dashboard was open.
- **Only `taskNetwork` touches TCP sockets for APRS-IS and KISS.** `taskAPRS` hands frames over through
  queues; the APRS-IS client is protected by a recursive mutex (`aprsIsLock()`), with a 2 s timeout for
  sends.
- **ISRs do no I/O.** The DAC ISR sets a `pttOff` flag; `taskAPRS` releases the PTT (the NeoPixel write is not
  ISR-safe).
- **Shared lists** (last heard, TX queue, messages) are guarded by `psramLock()`.
- **64-bit time** (`millis64()`) for intervals, so the 49.7-day `millis()` wrap does not matter.

## Packet flow

```mermaid
flowchart LR
    RF["RF"] --> DEM["Demodulator"] --> RXB["RX frame buffer"] --> TA["taskAPRS"]
    TA --> IG["igateProcess()"] --> ISQ["aprsIsSendLine()"] --> ISNET["APRS-IS"]
    TA --> DG["digiProcess()"] --> TXQ["TX queue<br/>pkgTxPush()"]
    TA --> KQ["KISS queue"] --> NETT["taskNetwork"] --> KC["KISS TCP client"]
    ISNET --> NETT --> I2R["inet2rfLine()"] --> TXQ
    BCN["Beacons, WX, TLM,<br/>objects, messages"] --> TXQ
    BCN --> ISQ
    TXQ --> SEND["pkgTxSend()"] --> MODTX["AX.25/FX.25 TX"] --> RF
```

## GPS, sensors and telemetry

```mermaid
flowchart LR
    NMEA["GNSS (UART/TCP)"] --> TG["taskGPS<br/>TinyGPS++"] --> GPSOBJ["gps object<br/>position, speed, course"]
    GPSOBJ --> SB["smartbeacon()"] --> TRK["Tracker beacon"]
    GPSOBJ --> POSR["iGate / Digi / WX position<br/>(Location = GPS)"]
    BUS["I2C / 1-Wire / ADC /<br/>counters / Modbus"] --> TS["taskSensor"] --> SENV["sen[] sample + average"]
    SENV --> WXR["wx_report()"]
    SENV --> B91["Per-role telemetry (base91)"]
    CNT["status counters"] --> T0["System telemetry T#"]
```

## Boot sequence

1. `fullResetIfPartial()`: a partial restart becomes a full RTC-watchdog reset (unless a new OTA image is
   on trial).
2. Allocate lists (PSRAM when available), mount LittleFS, load `/default.cfg` (fallback `.bak`, then
   defaults).
3. I2C bus and scan (for Diagnostics), display splash with a 3-second countdown; BOOT held at the end →
   defaults in memory.
4. UARTs, Modbus, radio module (`RF_MODULE()`), RSSI task.
5. Create tasks (network, poll, APRS, optional GPS/serial/sensor), then `supervisorStart()`.

## Memory budget

| Build | Last heard | TX queue | Telemetry list |
|---|---|---|---|
| With PSRAM | 30 | 10 | 100 |
| Without PSRAM | 20 | 5 | 5 |

The web assets are served gzip-compressed from flash; the firmware never builds HTML.

## Related pages

[Development](EN-Development) · [Security and Reliability](EN-Security-and-Reliability) ·
[Radio and Modem](EN-Radio-and-Modem)
