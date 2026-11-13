**English** | [Español](ES-Seguridad-y-Confiabilidad)

# Security and Reliability

## Security

### What protects the station

| Item | Protection | Source |
|---|---|---|
| Web pages and `/api/*` | HTTP Basic login (`httpUser` / `httpPass`) | `src/webapi.cpp` `authOk()` |
| `/ota_url`, `/check_version` | HTTP Basic login | `src/webservice.cpp` |
| Passwords and keys in the API | Never sent to the browser (`********`) | `src/config.cpp` `configMaskSecrets()` |
| Access point | WPA2 password (at least 8 characters) | WiFi page |
| BLE | Optional passkey (`btPin`) | `src/main.cpp` `bluetooth_init()` |

### Known limitations

> [!WARNING]
> Read these before exposing the station to any network you do not fully control.

| Limitation | Consequence | What to do |
|---|---|---|
| **The firmware upload endpoint `/update` does not check the login** (the same as in the original V1.8 firmware) | Anyone who can reach the web port can upload a firmware | Keep the station on a trusted network; never forward its web port to the Internet; use the WireGuard VPN for remote access |
| Plain HTTP (no TLS) | The Basic-auth password travels base64-encoded, readable on the network | Change the default password; use the VPN or a trusted LAN |
| Default credentials `admin` / `admin` and AP password `esp32aprs` | Anyone nearby can join and log in | Change both on the first setup |
| KISS over TCP has no password | With *Allow TX* on, anyone on the network can transmit through the station | Leave *Allow TX* off unless the network is trusted |
| AT commands over APRS messages (`cmdOnMsg`) | Anyone who can message the station's callsign may change settings | Leave it off |
| Firmware files are not signed | Only a checksum list is published | Download from the official Releases page and check `SHA256SUMS.txt` |
| Online OTA (`/ota_url`) downloads over the URL you give | No signature check | Not used by the web interface; `OTA_SERVER_URL` is empty by default |

### Message encryption — legal note

The Messages feature can encrypt message text with AES (`msgEncrypt`, `msgAESKey`; the default key is the
same in every firmware). **Many countries forbid encrypted content on amateur radio frequencies.** Check
your licence conditions before turning it on; it is off by default.

## Reliability

The fork's main goal is a station that runs unattended. The mechanisms below are in the code; most of them
were added by this fork.

### Task supervisor

`src/supervisor.cpp` runs a high-priority task (priority 12) that checks the station every second:

| Check | Limit | Action |
|---|---|---|
| `taskAPRS` alive (TX queue, beacons, iGate/digi) | 60 s without a feed | Restart |
| `taskAPRSPoll` alive (demodulator) | 30 s | Restart |
| `taskNetwork` alive (WiFi, APRS-IS, NTP) | 300 s | Restart |
| `loop()` alive (OLED, button) | 60 s | Restart, with the stage where it hung |
| RX audio sampling running (not during TX or a closed squelch) | 30 s without new samples | Restart |
| RX deliberately paused (OTA, saving) | 300 s | Restart |
| Largest free heap block | below 8192 bytes for 180 s | Restart ("heap in pieces") |
| Health report in the log | every 10 min | Heap, largest block, ADC count, dropped samples, task stack margins |
| New OTA firmware | after 120 s of healthy running | Confirm it (cancel rollback) |

The reason of a supervisor restart is kept in NVS and shown on the Dashboard and in **Diagnostics →
Supervisor restart**. The supervisor itself is watched by the ESP-IDF task watchdog.

```mermaid
flowchart TD
    T1["taskAPRS"] -- "supervisorFeed()" --> SV
    T2["taskAPRSPoll"] -- "supervisorFeed()" --> SV
    T3["taskNetwork"] -- "supervisorFeed()" --> SV
    T4["loop()"] -- "supervisorFeed()" --> SV
    ADC["ADC ISR counter"] --> SV
    HEAP["heap largest block"] --> SV
    SV["taskSupervisor<br/>every 1 s, priority 12"] --> CHK{"Any limit<br/>exceeded?"}
    CHK -- no --> OTA{"120 s up and OTA<br/>pending verify?"}
    OTA -- yes --> CONF["esp_ota_mark_app_valid_cancel_rollback()"]
    CHK -- yes --> NVS["Save reason in NVS<br/>'supervisor/why'"]
    NVS --> RST["esp_restart()"]
    RST --> BOOT["setup(): fullResetIfPartial()"]
    BOOT --> FULL["RTC watchdog full reset<br/>(radio comes back)"]
    TWDT["ESP-IDF task watchdog"] -. watches .-> SV
```

### Full reset after a partial restart

A software restart, a crash or a watchdog reset restarts the CPU but not the RTC domain; on the ESP32DR
SA868 board the radio then stayed deaf. At the start of `setup()`, `fullResetIfPartial()` turns such a
restart into a full reset through the RTC watchdog (like pressing EN). The original cause is kept in NVS
and shown as "Last start". If a newly installed firmware is still on trial, the full reset waits until
the supervisor confirms it.

As a result, **after an OTA update the board restarts once more about 2 minutes later**: that is the
confirmation followed by the full reset, and the station sends its start-up beacons again.

### Other protections

| Protection | Detail | Source |
|---|---|---|
| PTT time-out | Forces RX if a transmission never ends | `taskAPRS()`, `Ax25TxTimeoutMs()` |
| Atomic configuration save | `.tmp` + verify + `.bak` | `src/config.cpp` |
| Web API refuses work when memory is low | HTTP 503 below 70 KB free heap or 24 KB largest block | `src/webapi.cpp` |
| Web server hardening | Vendored AsyncTCP with allocation checks and a client limit; queue 128 | `lib/AsyncTCP`, `platformio.ini` |
| APRS-IS without heap fragmentation | Fixed 512-byte line buffer | `taskNetwork()` |
| Bounded buffers from RF and APRS-IS | Length checks on every copy | `src/igate.cpp`, `src/main.cpp` |
| `millis()` wrap at 49.7 days | 64-bit time for beacon and telemetry timers | `millis64()` |
| Status beacon spacing | At least 60 s from the position beacon | `include/beacon_gap.h` |
| BOOT button safe | Long press restarts instead of powering off; WiFi off only for 10 minutes | `src/main.cpp` `loop()` |
| GPIO32 → GPIO0 leak (classic ESP32) | Guarded `pinMode()` for PTT/PWR | `AFSK.cpp` `pinModeSafe()` |

## Recommendations for an unattended station

1. Change every default password; keep the station off the public Internet (VPN for remote access).
2. Leave **Automatic reboot** at 0: the supervisor handles real failures.
3. Use a `-update.bin` from the Releases page; wait for the confirmation restart after an update.
4. Check **Diagnostics** after a few days: supervisor restarts, APRS-IS drops, own RF echo.
5. Keep KISS TX and AT commands over messages off.

## Related pages

[OTA Updates](EN-OTA-Updates) · [Architecture](EN-Architecture) · [Troubleshooting](EN-Troubleshooting)
