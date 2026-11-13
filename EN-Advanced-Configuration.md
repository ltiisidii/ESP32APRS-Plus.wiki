**English** | [Español](ES-Configuracion-Avanzada)

# Advanced Configuration

Features beyond the basic iGate/digipeater setup. Most are on **Modules** (changes need a reboot) and
**System**.

## KISS over TCP

Lets an APRS program on the network (APRSdroid, Xastir, PinPoint, Dire Wolf, ...) use the station as a
network TNC. **Modules → KISS over TCP**. Source: `src/kisstcp.cpp`.

| Field | Key | Default |
|---|---|---|
| Enable | `kissTcpEn` | Off |
| Port | `kissTcpPort` | 8001 |
| Allow TX | `kissTcpTx` | Off |

- Every frame heard on RF is sent to the client as KISS.
- **One client at a time**; a new connection replaces the old one.
- With **Allow TX** off, frames from the client are counted and discarded. With it on, data frames are
  transmitted on RF and counted as radio TX. KISS parameter commands (TXDELAY, ...) are ignored; the
  station's own settings apply.
- **No password.** Allow TX only on a trusted network.

**Diagnostics → KISS over TCP** shows whether a client is connected, frames received from it, and how many
went to RF.

## External TNC on a UART

**Modules → External TNC**: port (UART0, UART1, UART2, USB) and mode (`KISS`, `TNC2`, `YAESU`). Default
mode TNC2, off. Heard frames are sent to that port (KISS-wrapped in KISS mode). Runs in `taskSerial`,
which starts at boot only when this is enabled.

## Bluetooth LE

**WiFi → Bluetooth (BLE)**, only in builds with `BLUETOOTH` (ESP32-S3 builds, `esp32c3-NOOTA`). Nordic
UART service with configurable name, PIN (0 = no authentication), mode (NONE, TNC2, KISS) and UUIDs.
On the classic ESP32 (`esp32-NOOTA`) the settings are shown but `bluetooth_init()` does not start any
Bluetooth service.

## WireGuard VPN

**VPN** page: server address and port (default 51820), local address, netmask, gateway, server public
key, client private key (masked). The tunnel starts after the clock is set by NTP. Source:
`src/wireguard_vpn.cpp`, `src/main.cpp` `taskNetwork()`.

## Cellular modem (PPPoS)

**Modules → Cellular modem (PPPoS)**, builds with `PPPOS`: APN, SIM PIN (masked), port (UART0 or UART1;
that UART is then not available for other uses), baud rate, RX/TX/reset pins, reset level and delay,
*Modem GNSS*, *NAPT (share to WiFi)*. If the link is down, it is restarted every 10 minutes.

> [!NOTE]
> PPPoS was not tested on hardware for this wiki.

## AT command interface

About 300 `AT+...` commands read (`AT+KEY?`) or set (`AT+KEY=value`) almost every setting; `AT+SAVECONFIG`
saves, `AT+RESET` restarts. Source: `src/handleATCommand.cpp`. Channels, on **Modules → AT command
channels**, all off by default:

| Channel | Key | Notes |
|---|---|---|
| UART port | `cmdOnUart` | Read in `taskSerial`, which only runs when **External TNC** is enabled |
| APRS message | `cmdOnMsg` | Messages addressed to the message callsign; the answer goes back as a message |
| Bluetooth | `cmdOnBluetooth` | BLE builds |
| MQTT | `cmdOnMqtt` | MQTT is not compiled in any build |

> [!CAUTION]
> AT commands over APRS messages have **no authentication** of their own: anyone who can send a message to
> the station could change its settings. Keep `cmdOnMsg` off unless you understand the risk. See
> [Security and Reliability](EN-Security-and-Reliability).

## Power save

**System → Power save**: enable, PWR GPIO and level, sleep interval, standby delay, mode and wake events:

| Mode | Description on the page |
|---|---|
| A | Reduce speed (PWR off) |
| B | Light sleep (WiFi/PWR off) |
| C | Deep sleep (all off), woken by the selected events |

> [!WARNING]
> Not verified on hardware for this wiki. Do not use sleep modes on an unattended iGate or digipeater: a
> sleeping station does not receive.

## Display

**System → Display** (display builds): enable, flip, show TX/RX packets, heading up, brightness, popup time,
screen sleep, **carousel** (seconds per screen, 0 = button only; default 8 s), popups from RF/Internet,
maximum distance, popup packet types. The 8 OLED screens (last packet, statistics, radio, WiFi, system,
packet count, sensors, GPS) are shown in that order, skipping those that do not apply.

**BOOT button** (OLED builds): a short press shows the next screen and pauses the carousel for a minute.
A long press (> 2 s) acts on the current screen:

| Screen | Long press |
|---|---|
| Statistics | Send the tracker position now (tracker on only) |
| WiFi | WiFi off for 10 minutes, or back on |
| System | Restart |
| GPS | Switch the GPS display mode |

## Other settings

| Setting | Where | Notes |
|---|---|---|
| Host name | System → General | Network name |
| Automatic reboot | System → General | Minutes; 0 = never (recommended) |
| User defined paths | System → User defined paths | 4 paths, selectable as PATH (UserDefine 1–4) |
| UART0/1/2 | Modules | Pins and baud rate; UART2 has no RTS setting |
| I2C 0 / I2C 1 | Modules | SDA, SCL, frequency (I2C 0 is the display bus) |
| 1-Wire bus | Modules | For DS18B20 |
| Counters 0/1 | Modules | Pulse inputs |
| Modbus | Modules | Port, address, DE GPIO |

## Related pages

[Configuration Reference](EN-Configuration-Reference) · [Security and Reliability](EN-Security-and-Reliability) ·
[Web Interface](EN-Web-Interface)
