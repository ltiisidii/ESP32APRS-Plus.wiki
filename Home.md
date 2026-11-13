**English** | [Español](ES-Inicio)

# ESP32APRS_Audio Wiki

ESP32APRS_Audio is an APRS station for Espressif ESP32 chips with a **software modem**: the ESP32 itself
generates and decodes the AFSK audio, so the only radio interface needed is speaker audio in, microphone
audio out, and a PTT line. One board can work as an **iGate**, a **digipeater**, a **tracker**, a
**weather station** and a **telemetry** source, configured from a web browser.

This wiki documents the fork maintained by Jonatan, LU6EWB:
[ltiisidii/ESP32APRS_Audio](https://github.com/ltiisidii/ESP32APRS_Audio). The firmware was created by
Somkiat Nakhonthai, HS5TQA ([nakhonthai/ESP32APRS_Audio](https://github.com/nakhonthai/ESP32APRS_Audio)).
The fork aims at stations that run unattended for long periods (for example a hilltop digipeater or iGate).

> [!NOTE]
> Everything in this wiki was written from the firmware source code (`master`, version 1.8d plus the
> changes merged after it). When something has not been confirmed on real hardware, the page says so.
> The full list is in [Documentation Status](EN-Documentation-Status).

## Start here

| I want to... | Read |
|---|---|
| Know what the firmware does | [Project Overview](EN-Project-Overview), [Features](EN-Features) |
| Check whether my board is supported | [Supported Hardware](EN-Supported-Hardware) |
| Connect a radio | [Hardware Wiring](EN-Hardware-Wiring), [Radio and Modem](EN-Radio-and-Modem) |
| Install the firmware | [Installation](EN-Installation) |
| Set up a new station | [First-Time Configuration](EN-First-Time-Configuration) |
| Run an iGate | [APRS iGate](EN-APRS-iGate), [APRS-IS Connectivity](EN-APRS-IS-Connectivity) |
| Run a digipeater | [APRS Digipeater](EN-APRS-Digipeater) |
| Fix a problem | [Troubleshooting](EN-Troubleshooting), [FAQ](EN-FAQ) |
| Change the code | [Building from Source](EN-Building-from-Source), [Architecture](EN-Architecture), [Development](EN-Development) |

## All pages

**Getting started**
[Project Overview](EN-Project-Overview) ·
[Features](EN-Features) ·
[Supported Hardware](EN-Supported-Hardware) ·
[Hardware Wiring](EN-Hardware-Wiring) ·
[Installation](EN-Installation) ·
[Building from Source](EN-Building-from-Source) ·
[First-Time Configuration](EN-First-Time-Configuration) ·
[Web Interface](EN-Web-Interface)

**APRS**
[APRS Fundamentals](EN-APRS-Fundamentals) ·
[Radio and Modem](EN-Radio-and-Modem) ·
[APRS iGate](EN-APRS-iGate) ·
[APRS Digipeater](EN-APRS-Digipeater) ·
[Tracker and GPS](EN-Tracker-and-GPS) ·
[Weather and Sensors](EN-Weather-and-Sensors) ·
[Telemetry](EN-Telemetry) ·
[APRS Objects](EN-APRS-Objects) ·
[APRS-IS Connectivity](EN-APRS-IS-Connectivity)

**Advanced and maintenance**
[Advanced Configuration](EN-Advanced-Configuration) ·
[Configuration Reference](EN-Configuration-Reference) ·
[Security and Reliability](EN-Security-and-Reliability) ·
[OTA Updates](EN-OTA-Updates) ·
[Architecture](EN-Architecture) ·
[Troubleshooting](EN-Troubleshooting) ·
[FAQ](EN-FAQ)

**Project**
[Development](EN-Development) ·
[Changelog and Attribution](EN-Changelog-and-Attribution) ·
[Documentation Status](EN-Documentation-Status)

## Licence and credits

The firmware is free software under the **GNU General Public License v3**
([LICENSE](https://github.com/ltiisidii/ESP32APRS_Audio/blob/master/LICENSE)). The original firmware and
the ESP32DR hardware designs are the work of
[HS5TQA](https://github.com/nakhonthai/ESP32APRS_Audio). The modem derives from
[vp-digi](https://github.com/sq8vps/vp-digi) (SQ8VPS); other credits are in
[Changelog and Attribution](EN-Changelog-and-Attribution).
