**English** | [Español](ES-Conectividad-APRS-IS)

# APRS-IS Connectivity

## Purpose

APRS-IS is the Internet backbone of APRS. The iGate keeps one TCP connection to an APRS-IS server: it
uploads packets heard on RF and the station's own beacons, and receives the packets selected by its
server filter. This page also covers the network links that carry that connection.

## Network links

| Link | Where | Notes |
|---|---|---|
| WiFi client | **WiFi → Client** | Up to 5 networks; the strongest enabled one in range is used |
| WiFi access point | **WiFi → Access point** | Always useful as a maintenance entry; default on |
| Cellular (PPPoS) | **Modules → Cellular modem** | Builds with `PPPOS`; optional NAPT to share it over WiFi |
| WireGuard VPN | **VPN** | Tunnel to your own server, e.g. to reach the web page remotely |

WiFi recovery (`src/main.cpp` `taskNetwork()`): when the client link is down the station retries every
30 s; every 4th attempt scans all configured networks; after 10 failed attempts (about 5 minutes) it
restarts WiFi completely. The access point stays up meanwhile.

```mermaid
flowchart TD
    BOOT["Boot: load /default.cfg<br/>(or .bak)"] --> MODE{"WiFi mode"}
    MODE -- "AP" --> AP["Access point<br/>192.168.4.1"]
    MODE -- "STA / AP+STA" --> STA["wifiConnection():<br/>strongest enabled network"]
    STA --> UP{"Connected?"}
    UP -- no --> RETRY["Retry every 30 s<br/>scan every 4th try<br/>full WiFi restart after 10"] --> UP
    UP -- yes --> NTP["NTP time (daily)"]
    NTP --> VPN["WireGuard (if enabled)"]
    UP -- yes --> IS{"iGate enabled?"}
    IS -- yes --> CON["APRSConnect():<br/>TCP + login line"]
    CON --> RX["Read lines<br/>(# keepalive ~20 s)"]
    RX -- "120 s without data" --> DROP["Disconnect, retry in 5 s"] --> CON
    CON -- "connection lost" --> WAIT["Retry every 30 s"] --> CON
    PPP["PPPoS modem"] -. "alternative uplink" .-> IS
```

## Login

The firmware sends one login line after connecting (`APRSConnect()`):

```text
user LU1ABC-10 pass 12345 vers ESP32APRS_Audio V1.8d filter m/10
```

- **user**: iGate callsign and SSID, or the iGate **Item/Object name** when one is set.
- **pass**: computed from the callsign by the firmware.
- **filter**: the **Server filter** field (up to 29 characters).

Use port **14580** (filtered port). Server examples: `rotate.aprs2.net` (worldwide rotation, the default),
or a regional rotation of the APRS2 network.

## Server filter

Common filters (see the APRS-IS filter documentation linked from the iGate page):

| Filter | Receives |
|---|---|
| `m/10` | Everything within 10 km of the station's position (default) |
| `r/-40.76/-71.63/50` | Everything within 50 km of a point |
| `b/LU1ABC*` | Packets from these callsigns |
| `t/m` | Messages only |

The filter controls what the station **receives** from APRS-IS. With **Internet → RF** off, nothing
received is sent to RF; with it on, the [Internet → RF rules](EN-APRS-iGate#internet--rf) apply.
A broad filter costs memory and CPU; keep it small.

## Connection behaviour

| Event | Behaviour |
|---|---|
| Not connected | New attempt every 30 s |
| No data from the server for 120 s | Disconnect, new attempt after 5 s (the server sends a keepalive about every 20 s) |
| Reconnected | Own position sent again after 10 s **only** if APRS-IS missed the last one |
| Settings changed (call, server, port, filter, enable) | Reconnect |
| Busy for more than 2 s | The line is dropped (logged) rather than blocking the task |

**Diagnostics → APRS-IS** shows: connected or not, server, logins since start, connection losses, and the
time and reason of the last loss.

## Memory

Each line is read into a fixed 512-byte buffer (`taskNetwork()`), so a busy filter does not break the
heap into small pieces. With **Internet → RF** off, nothing received from the Internet is stored in the
last heard list.

## Related pages

[APRS iGate](EN-APRS-iGate) · [Advanced Configuration](EN-Advanced-Configuration) ·
[Security and Reliability](EN-Security-and-Reliability) · [Troubleshooting](EN-Troubleshooting)
