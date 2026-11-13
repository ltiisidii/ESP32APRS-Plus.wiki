**English** | [Español](ES-Cambios-y-Atribucion)

# Changelog and Upstream Attribution

## Origin

| | |
|---|---|
| Original project | [nakhonthai/ESP32APRS_Audio](https://github.com/nakhonthai/ESP32APRS_Audio) |
| Original author | Somkiat Nakhonthai, **HS5TQA** (Atten), Bangkok, Thailand |
| Fork | [ltiisidii/ESP32APRS_Audio](https://github.com/ltiisidii/ESP32APRS_Audio), maintained by Jonatan, **LU6EWB** |
| Fork base | Upstream firmware **V1.8**, commit `9a41b72` (2026-07-12); first fork commit 2026-10-08 |
| Licence | GNU General Public License v3 (unchanged) |

The original firmware, the ESP32DR hardware designs (`doc/`, `image/`) and the project concept are the work
of HS5TQA. The original author's credits, links and donation page are kept in the README and on the
firmware's About page. To support the original author:
[GitHub Sponsors](https://github.com/sponsors/nakhonthai).

## Credits

| Component | Author / project | Used for |
|---|---|---|
| ESP32APRS_Audio (original) | HS5TQA | Firmware and hardware |
| [vp-digi](https://github.com/sq8vps/vp-digi) | SQ8VPS | Modem, AX.25 and FX.25 code (`lib/LibAPRS_ESP32`) |
| [ESP32TNC](https://github.com/amedes/ESP32TNC) | amedes | Credited by the original project |
| [LibAPRS](https://github.com/markqvist/LibAPRS) | markqvist | Credited by the original project |
| Vendored libraries in `lib/` | Adafruit GFX/SSD1306, AsyncTCP, ESPAsyncWebServer (esphome), LittleFS_esp32, esp_wireguard, lwfec, ESP32Ping, ESPCPUTemp, MenuSystem, OneWire, TimeLib, Queue | Each keeps its own licence file in its folder |
| PlatformIO dependencies | TinyGPSPlus, ArduinoJson, Adafruit NeoPixel / BME280 / BMP280 / Si7021 / CCS811, arduino-sht, ModbusMaster, EspSoftwareSerial, base64, NimBLE-Arduino, Adafruit_ESP32_SH1106, XPowersLib, Ai Esp32 Rotary Encoder, QRCode | Declared in `platformio.ini` |

## Upstream comparison

What the fork changed compared with the original V1.8 (from the README "Changes in this fork" and the
merged pull requests #1–#64 of the fork):

| Area | Original V1.8 | This fork |
|---|---|---|
| Unattended operation | No supervision | Task supervisor (stalled tasks, stopped RX audio, fragmented heap), reason kept and shown |
| Firmware update | Image marked valid at boot | Confirmed after 2 min of healthy running, otherwise automatic rollback; cut uploads abort cleanly |
| Restart of the SA868 board | Radio could stay deaf after a software restart | Full RTC-watchdog reset at boot |
| Configuration save | File rewritten in place | Atomic save with `.tmp` verification and `.bak` fallback |
| PTT | Could stay on | PTT time-out |
| Timers | `millis()` wrap at 49.7 days flooded beacons/telemetry | 64-bit timers |
| Web interface | Server-generated pages with jQuery | Offline single-page app + JSON API, every setting kept; session-expired notice; memory guard |
| Web server | Crashed under bursts | Vendored AsyncTCP with checks, larger queue, client limit; only `async_tcp` touches connections |
| APRS-IS | Heap fragmentation with busy filters; reconnects not tracked | Fixed line buffer; reconnect history in Diagnostics; no extra position on reconnect |
| Digipeater | Repeated RELAY/GATE/ECHO/WIDE; no duplicate suppression | New-N rules, traceable WIDEn-N, 30 s duplicate suppression |
| PATH presets | Old aliases | New-N presets with a recommended one per page; obsolete ones hidden |
| Internet → RF | Gated by type | Heard-on-RF rules, rate limit, log-only test, clean third-party format |
| iGate | Weak duplicate hash, CR/LF passed to APRS-IS | 64-bit FNV-1a hash of the whole packet; CR/LF removed |
| Statistics | Internet uploads counted as radio TX | Radio TX and Internet counted apart; FX.25 counters |
| New features | — | APRS objects, KISS over TCP, Diagnostics page, own RF echo, OLED carousel, SA868 RSSI and RX level meter, checked SA868 setup, CPU temperature with air estimate |
| BOOT button | Long press could power the station off | Restart instead; WiFi off for 10 minutes only |
| ESP32 GPIO32 PTT | Also turned GPIO0 (BOOT) into an output held low | Guarded `pinMode()` |
| Defaults | Thailand-specific servers and settings | Neutral (`rotate.aprs2.net`, `pool.ntp.org`, generic AP name) |
| Code and build | Mixed-language comments, unpinned platform | English comments, pinned platforms, CI building 13 environments, draft releases |
| Testing | — | Host tests with sanitizers, Dire Wolf interoperability, WA8LMF results, hardware test plan |

Unchanged: the same flash layout and the same settings file, so either firmware can be installed over the
other.

## Releases of the fork

| Version | Highlights |
|---|---|
| **1.8b** | First release: stability work, new web interface, objects, SA868 support |
| **1.8c** | SA868 receives after updates and restarts; APRS-IS heap fragmentation fixed; safe BOOT button; radio and Internet TX counted apart |
| **1.8d** | KISS over TCP (off by default, RX only unless TX is allowed); Internet → RF rules with a log-only test; FX.25 counter; iGate uploads no longer counted as radio TX; path column and About page fixes |

### Merged after 1.8d (not in a release yet)

| PR | Change |
|---|---|
| #57 | Telemetry sent once, not twice |
| #58 | Internet → RF never re-wraps a third-party packet; the log shows the packet |
| #59 | Diagnostics page: start and health, radio module setup log, Internet → RF decisions, KISS over TCP; I2C bus scan |
| #60 | Status beacon kept at least 60 s away from the position beacon |
| #61 | APRS-IS reconnects in Diagnostics, no extra position on reconnect, a cut OTA no longer leaves RX deaf |
| #62 | Diagnostics: own RF echo |
| #63 | PATH: New-N presets, recommended one per page; digipeater no longer repeats obsolete aliases |
| #64 | CPU temperature on the classic ESP32 with an air-temperature correction |

The full history is in the repository's Git log and pull requests.

## Related pages

[Project Overview](EN-Project-Overview) · [Documentation Status](EN-Documentation-Status) ·
[Development](EN-Development)
