**English** | [Español](ES-Tracker-y-GPS)

# APRS Tracker and GPS

## Purpose

The tracker role sends this station's position: from a GNSS receiver (moving station) or a fixed
position. With **SmartBeaconing** the rate follows speed and turns. The GNSS receiver can also provide the
position of the iGate, digipeater and weather roles (*Location: GPS* on their pages).

## Prerequisites

- For GPS: an NMEA receiver on a UART, or an NMEA stream over TCP. The LilyGO T-TWR Plus has one built in
  (UART1, enabled by default in that build).
- A transmit-capable radio if positions go to RF.

## GNSS setup (Modules → GNSS)

| Field | Key | Default | Notes |
|---|---|---|---|
| Enable | `gnssEn` | Off (T-TWR: on) | Starts `taskGPS` at boot (reboot after changing) |
| Port | `gnssCH` | NONE (T-TWR: UART1) | NONE, UART0, UART1, UART2, TCP |
| AT command | `gnssAT` | empty | Sent to the receiver at start |
| TCP host / port | `gnssTCPHost` / `gnssTCPPort` | 192.168.0.1 / 8080 | For port TCP: the station connects to this NMEA server |

Enable the UART itself on **Modules → UARTx** (pins and baud rate). On ESP32 boards with an RF module,
UART1 is the module's port: use **UART2** for the GPS (on the ESP32DR SA868, its 4-pin header).

NMEA is parsed with TinyGPS++ (`src/main.cpp` `taskGPS()`). The **GPS** page shows the fix, satellites,
HDOP and the raw sentences.

## Tracker settings (Tracker page)

| Section | Field | Key | Default |
|---|---|---|---|
| Station | Enable | `trkEn` | Off |
| | Callsign / SSID | `trkMycall` / `trkSSID` | NOCALL / 7 (the page recommends -9) |
| | Item/Object name | `trkItem` | empty |
| | Symbol | `trkSymbol` | `/[` |
| | PATH | `trkPath` | WIDE1-1,WIDE2-1 |
| Text | Comment, Status text, Status interval | `trkComment`, `trkStatus`, `trkSTSIntv` | -, project URL, 1800 s |
| Position | Interval | `trkINV` | 600 s |
| | Location | `trkGPS` | Fixed |
| | Send to RF / Send to Internet | `trkPos2rf` / `trkPos2inet` | On / Off |
| | Latitude, Longitude, Altitude | `trkLAT`, `trkLON`, `trkALT` | placeholder, 0 |
| | Time stamp | `trkTime` | Off |
| | Compressed | `trkCompress` | On |
| | Mic-E type | `trkMicEType` | Off Duty — used when compressed is on and no item/object or time stamp is used |
| | Telemetry | `trkLog` | On |
| | Altitude | `trkOptAlt` | On |
| | Audio request | `trkOptRSSI` | Off — see below |
| Smart beacon | Enable | `trkSmart` | On |
| | Moving / Stopped symbol | `trkSymbolMove` / `trkSymbolStop` | `/>` / `\>` |
| | High speed | `trkHSpeed` | 120 km/h |
| | Low speed | `trkLSpeed` | 5 km/h |
| | Slow interval | `trkSlowInv` | 600 s |
| | Max interval | `trkMaxInv` | 30 s |
| | Min interval | `trkMinInv` | 5 s |
| | Min angle | `trkMinDir` | 25° |
| Telemetry | 5 sensor channels | `trkTlm*` | Off |

### SmartBeaconing as implemented

From `smartbeacon()` in `src/main.cpp`:

| Condition | Beacon interval |
|---|---|
| Speed ≥ High speed | Max interval |
| Speed ≤ Low speed | Slow interval |
| In between | `trkINV × High speed / speed`, at least 5 s, at most Max interval |
| Heading change > Min angle (moving) | Beacon now, if more than Min interval has passed |

> [!NOTE]
> These are the units shown on the web page. The defaults (`Max interval` 30 s, `Min interval` 5 s) are
> very short for VHF APRS; choose values that suit your local network.

### Audio request

With **Audio request** on, the tracker adds ` ?AULVL` to its comment. A station running this firmware
that hears the packet replaces it with `[Audio:<level>dBV]` (the level it received) before gating it.
On aprs.fi you can then see how strong each iGate heard you. Source: `src/main.cpp` `taskAPRS()`.

### Manual beacon

With an OLED build, a long press (> 2 s) of **BOOT** on the statistics screen sends the tracker position
now (only when the tracker is enabled). On the GPS screen the long press switches the GPS display mode.

## Example: car tracker with GPS on UART2

| Page | Field | Value |
|---|---|---|
| Modules → UART2 | Enable, RX GPIO, TX GPIO, Baudrate | On, your pins, 9600 |
| Modules → GNSS | Enable, Port | On, UART2 |
| Tracker | Enable, Callsign, SSID | On, your call, -9 |
| Tracker | Location, Send to RF | GPS, On |
| Tracker | PATH | WIDE1-1,WIDE2-1 |
| Tracker → Smart beacon | Enable, High speed, Low speed, Slow interval | On, 90 km/h, 5 km/h, 1800 s |

Reboot after changing the GNSS or UART settings.

## Limitations

- The GPS task starts only at boot when GNSS is enabled.
- One GNSS source at a time.
- `PPPoS` modems with a built-in GNSS: the *Modem GNSS* option exists on the PPPoS settings; it was not
  verified for this wiki.

## Related pages

[Telemetry](EN-Telemetry) · [Hardware Wiring](EN-Hardware-Wiring) · [APRS Fundamentals](EN-APRS-Fundamentals)
