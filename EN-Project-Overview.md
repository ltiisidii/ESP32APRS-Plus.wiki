**English** | [Español](ES-Descripcion-General)

# Project Overview

## What it is

ESP32APRS_Audio turns an ESP32 board and an FM radio into a complete APRS station. The ESP32 samples the
radio's receive audio with its ADC, demodulates it in software, and generates the transmit audio itself
(sigma-delta output, filtered to analog). No external TNC chip is used.

The same firmware can run several roles at once:

| Role | What it does | Page |
|---|---|---|
| iGate | Sends packets heard on RF to the APRS-IS Internet network; optionally gates selected packets from the Internet to RF | [APRS iGate](EN-APRS-iGate) |
| Digipeater | Repeats packets on RF following WIDEn-N / TRACEn-N rules, with duplicate suppression | [APRS Digipeater](EN-APRS-Digipeater) |
| Tracker | Sends its own position (fixed or GPS), with SmartBeaconing | [Tracker and GPS](EN-Tracker-and-GPS) |
| Weather | Sends APRS weather reports from external sensors | [Weather and Sensors](EN-Weather-and-Sensors) |
| Telemetry | Sends station counters and sensor values as APRS telemetry | [Telemetry](EN-Telemetry) |
| Objects | Announces up to 5 fixed APRS objects (repeaters, events, places) | [APRS Objects](EN-APRS-Objects) |
| Messages | Sends and receives APRS messages from the web page | [Web Interface](EN-Web-Interface) |

Each role has its own callsign/SSID, symbol, path and beacon settings.

## Who it is for

- **Operators** who want a low-cost iGate or digipeater: a ready board (ESP32DR SA868, LilyGO T-TWR Plus) or
  an ESP32 DevKit wired to an existing radio.
- **Hardware integrators** building their own interface: the radio control GPIOs are configurable from the
  web page (the audio pins are fixed per chip, see [Hardware Wiring](EN-Hardware-Wiring)).
- **Developers**: PlatformIO project, Arduino framework on ESP-IDF, host tests that run the modem on a PC.

## The fork and its goal

This fork starts from the original firmware **V1.8** (upstream commit `9a41b72`, 2026-07-12). Its goal is a
station that can run unattended for years, at least as reliable as a dedicated hardware TNC. Most changes
are about stability: a task supervisor, OTA rollback, a PTT time-out, atomic configuration saves, and a
rewritten web interface. See [Changelog and Attribution](EN-Changelog-and-Attribution).

## How it works, in one picture

```mermaid
flowchart LR
    RADIO["FM radio / SA868 module"] -- "RX audio" --> ADC["ESP32 ADC"]
    ADC --> DEMOD["Software demodulator<br/>(AFSK 1200/300, V.23, G3RUH 9600*)"]
    DEMOD --> AX25["AX.25 / FX.25 decoder"]
    AX25 --> APP["Station logic<br/>iGate · Digi · Tracker · WX · TLM"]
    APP --> TXQ["TX queue"]
    TXQ --> MOD["Modulator<br/>sigma-delta output"]
    MOD -- "TX audio + PTT" --> RADIO
    APP <--> NET["WiFi / PPPoS<br/>APRS-IS · web · KISS TCP"]
    WEB["Web browser"] <--> NET
```

\* G3RUH 9600 bd is offered only on ESP32-S3 builds.

## Limits to know before you start

- **Text packets only.** The firmware works with APRS text (TNC2 format) and does not support a NUL byte
  (0x00) inside a packet.
- **One radio channel.** There is one modem and one RF port.
- **Audio levels matter.** Receive audio must be set correctly or packets are lost; see
  [Radio and Modem](EN-Radio-and-Modem).
- **Security is basic.** The web login uses HTTP Basic authentication over plain HTTP. See
  [Security and Reliability](EN-Security-and-Reliability).

## Related pages

[Features](EN-Features) · [Supported Hardware](EN-Supported-Hardware) ·
[Architecture](EN-Architecture) · [APRS Fundamentals](EN-APRS-Fundamentals)
