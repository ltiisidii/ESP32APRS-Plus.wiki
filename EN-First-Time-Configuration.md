**English** | [Español](ES-Configuracion-Inicial)

# First-Time Configuration

## Prerequisites

- Firmware installed ([Installation](EN-Installation)).
- An amateur radio licence and a callsign: the station transmits only with a valid callsign.
- A phone or computer with WiFi.

## Factory defaults that matter

| Setting | Default | Source |
|---|---|---|
| WiFi mode | Access point + client | `defaultConfig()` |
| Access point name / password | `ESP32APRS_Audio` / `esp32aprs` | `include/config.h` |
| Access point address | `http://192.168.4.1` | ESP32 soft-AP default |
| Web login | `admin` / `admin` | `defaultConfig()` |
| Callsigns of every role | `NOCALL` | `defaultConfig()` |
| Every role (iGate, digi, tracker, WX, telemetry) | Off | `defaultConfig()` |
| Radio frequency | 144.390 MHz RX/TX | `defaultConfig()` |
| Radio module control | Off, except T-TWR | `defaultConfig()` |
| Time zone | UTC−3 | `defaultConfig()` |
| Default position | −40.763, −71.635 (placeholder) | `include/config.h` |
| APRS-IS server | `rotate.aprs2.net:14580`, filter `m/10` | `include/config.h` |

> [!IMPORTANT]
> The default position is a placeholder. Enter your own coordinates before turning on any beacon.

## Step by step

### 1. Connect to the station

Join the WiFi network **ESP32APRS_Audio** (password `esp32aprs`) and open `http://192.168.4.1`.
Log in with `admin` / `admin`.

### 2. Change both passwords

- **System → Web login**: new user and password.
- **WiFi → Access point**: new password (at least 8 characters).

WiFi changes take effect after a reboot; the page offers one after saving.

### 3. Connect to your network

**WiFi → Client (multi station)**: enable it, then enable one or more of the 5 network slots and enter
SSID and password. The station joins the strongest enabled network in range. Keep the access point
enabled too, or you could lock yourself out (the page refuses to save with both disabled).

After the reboot, find the station's new address in your router, or keep using the access point.

### 4. Set the clock

**System → Clock**: time zone and NTP server (`pool.ntp.org` by default). Without Internet, use
*Set to this computer's time*. Objects need a valid UTC clock to be sent.

### 5. Radio

**Radio** page:

- On boards with an SA818/SA868 or SR_FRS module (ESP32DR SA868, T-TWR): *Enable*, choose the
  *Module type*, set TX/RX frequency (144.390 MHz in most of the Americas, 144.800 MHz in Europe).
- With an external radio: leave *Enable* off and set the frequency on the radio.
- Check the **Modules → Radio wiring** pins (PTT, SQL) — see [Hardware Wiring](EN-Hardware-Wiring).

### 6. Receive level

Open **TNC2 terminal** and watch the audio meter while packets arrive. Adjust the receive level
(radio volume, or the SPK trimmer on ESP32DR boards) until packets show **−10 to −20 dBV**.
Details: [Radio and Modem](EN-Radio-and-Modem#receive-audio-level).

### 7. Turn on what the station should do

| Role | Page | Minimum to set |
|---|---|---|
| iGate | [iGate](EN-APRS-iGate) | Callsign + SSID, server, position |
| Digipeater | [Digipeater](EN-APRS-Digipeater) | Callsign + SSID, position |
| Tracker | [Tracker](EN-Tracker-and-GPS) | Callsign + SSID, GPS or fixed position |
| Weather | [Weather](EN-Weather-and-Sensors) | Callsign + SSID, sensors |
| Telemetry | [Telemetry](EN-Telemetry) | Callsign + SSID |
| Objects | [Objects](EN-APRS-Objects) | Object name, position, symbol |

The APRS-IS passcode is computed by the station from the callsign; you do not enter it.

### 8. Watch it work

The **Dashboard** shows the last heard stations with their audio level, and counters for received,
transmitted, gated and dropped packets. **Diagnostics** shows the start cause, APRS-IS connection history
and whether a digipeater repeated your own packets.

## Example: a receive-only iGate with an external radio

| Page | Setting | Value |
|---|---|---|
| Radio | Enable | Off |
| Modules → Radio wiring | SQL GPIO | `-1` (not wired) |
| iGate | Enable | On |
| iGate | Callsign / SSID | your call / `-10` |
| iGate | Server / Port / Filter | `rotate.aprs2.net` / `14580` / `m/10` |
| iGate | RF → Internet | On |
| iGate | Internet → RF | Off |
| iGate → Position | Beacon / Location | On / Fixed, your latitude and longitude |
| iGate → Position | Send to RF / Send to Internet | Off / On |

## Related pages

[Web Interface](EN-Web-Interface) · [APRS iGate](EN-APRS-iGate) · [Troubleshooting](EN-Troubleshooting)
