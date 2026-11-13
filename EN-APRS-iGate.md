**English** | [Español](ES-APRS-iGate)

# APRS iGate Configuration

## Purpose

An iGate copies APRS packets heard on RF to the APRS-IS network (RF → Internet). It can also send
selected packets from APRS-IS to RF (Internet → RF), mostly messages for stations it can reach.

## Prerequisites

- Internet access (WiFi client or PPPoS) and the clock set (NTP).
- Correct receive audio level ([Radio and Modem](EN-Radio-and-Modem#receive-audio-level)).
- A licensed callsign. The APRS-IS passcode is computed by the firmware from the callsign
  (`aprsParse.passCode()`), so it is not entered anywhere.

## Settings (iGate page)

| Section | Field | Key | Default | Notes |
|---|---|---|---|---|
| Station | Enable | `igateEn` | Off | Also starts the APRS-IS connection |
| | Callsign / SSID | `igateMycall` / `igateSSID` | NOCALL / 1 | SSID -10 is the usual iGate SSID |
| | Item/Object name | `igateObject` | empty | 3–9 characters: the station logs in with this name and uses `qAO` |
| | Symbol | `igateSymbol` | `A&` | |
| | PATH | `igatePath` | WIDE2-1 | For the iGate's own beacon on RF |
| APRS-IS server | Server / Port | `igateHost` / `igatePort` | `rotate.aprs2.net` / 14580 | |
| | Server filter | `igateFilter` | `m/10` | aprs-is.net filter syntax |
| Text | Comment, Status text, Status interval | `igateComment`, `igateStatus`, `igateSTSIntv` | -, project URL, 1800 s | Status kept at least 60 s from the position beacon |
| Gateway | RF → Internet | `rf2inet` | On | |
| | RF → Internet types | `rf2inetFilter` | ALL | Bit mask of packet types |
| | Internet → RF | `inet2rf` | Off | |
| | Internet → RF types | `inet2rfFiltger` | Message | Key name spelled this way in the firmware |
| | Internet → RF test | `inet2rfLog` | Off | Decide and log, transmit nothing |
| | Internet → RF per minute | `inet2rfRate` | 4 | 1–16 |
| | Time stamp | `igateTime` | Off | |
| Position | Beacon, Interval, Location, Send to RF/Internet, Lat/Lon/Alt | `igateBcn`, `igateINV`, `igateGPS`, `igatePos2rf`, `igatePos2inet`, ... | Off, 600 s, Fixed, Off/On | |
| PHG | PHG text | `igatePHG` | empty | Calculator on the page |
| Telemetry | 5 sensor channels | `igateTlm*` | Off | See [Telemetry](EN-Telemetry) |

Changing callsign, server, port, filter or the enable switch reconnects to APRS-IS.

## RF → Internet

```mermaid
flowchart TD
    RX["Packet decoded on RF"] --> C1{"rf2inet on and<br/>APRS-IS connected?"}
    C1 -- no --> N["Not gated"]
    C1 -- yes --> C2{"Type in<br/>RF → Internet types?"}
    C2 -- no --> DROP["Dropped (counter)"]
    C2 -- yes --> DUP{"Same source + info<br/>gated in the last 30 s?"}
    DUP -- yes --> DUPC["Duplicate (counter)"]
    DUP -- no --> PATH{"Path has RFONLY, NOGATE,<br/>TCPIP or qA*?"}
    PATH -- yes --> DROP
    PATH -- no --> SAT{"Satellite alias in path?<br/>(RS0ISS, YBOX, YBSAT,<br/>PSAT, W3ADO, BJ1SI)"}
    SAT -- yes --> DROP
    SAT -- no --> HDR["Header + ',qAR,MYCALL-SSID'<br/>(or ',MYCALL*,qAO,OBJECT')"]
    HDR --> CRLF["Remove CR/LF from the info"]
    CRLF --> IS["aprsIsSendLine()<br/>counter RF → INET"]
```

Source: `src/igate.cpp` `igateProcess()`, `isDuplicatePacket()` (10-entry cache, 30 s, FNV-1a hash of
source, SSID and information field); `src/main.cpp` `taskAPRS()`.

The packet types for the type filters are: Message, Status, Telemetry, Weather, Object, Item, Query,
Buoy, Position (and Mic-E, third-party internally); **ALL** gates everything.

## Internet → RF

Off by default, and only **messages** by default: gating positions, weather or objects from the Internet
to RF floods the channel. The rules are in `src/inet2rf.cpp`:

1. A **message** goes to RF only when its addressee was **heard on RF in the last 30 minutes**,
2. its sender was **not** heard on RF in that time (otherwise it already went out on RF locally),
3. and the addressee is **not** connected directly to APRS-IS (a phone app gets it from there).
4. Messages addressed to this station are never gated.
5. Packets marked `NOGATE`, `RFONLY` or `TCPXX`, and packets that are already third-party (`}`), are never
   gated.
6. At most **Internet → RF per minute** packets per minute.
7. The packet is sent as a clean third-party frame:
   `MYCALL>APE32A,RFONLY:}SRC>DEST,TCPIP,MYCALL*:info`.

Other types, when selected, only pass rules 5–7. The firmware remembers 40 stations (heard on RF or seen
directly on APRS-IS).

### Test before enabling

Turn on **Internet → RF test** with **Internet → RF** off. Every decision is then logged with its reason
(`WOULD SEND`, `skip ... addressee not heard on RF`, ...) on **Diagnostics → Internet → RF decisions**,
and nothing is transmitted. The log keeps the last 16 decisions.

## Example: two-way iGate for messages

| Field | Value |
|---|---|
| Enable | On |
| Callsign / SSID | `LU1ABC` / `-10` |
| Server / Port / Filter | `rotate.aprs2.net` / `14580` / `m/30` |
| RF → Internet | On, types ALL |
| Internet → RF | On, types Message |
| Internet → RF per minute | 4 |
| Position | Beacon on, Fixed, Send to RF on, Send to Internet on, interval 1800 s |

## Limitations

- RF → Internet is only done while the APRS-IS connection is up; packets heard while it is down are not
  stored.
- Packets whose path contains a satellite alias (`RS0ISS`, `YBOX`, `YBSAT`, `PSAT`, `W3ADO`, `BJ1SI`) are
  **never** gated. The code intends to gate them once the satellite has repeated them, but it looks for a
  `*` inside the callsign field, and frames decoded from RF never have one (the "repeated" mark is a
  separate flag). See [Documentation Status](EN-Documentation-Status#findings-in-the-code).
- Rule 4 of the common iGate practice (sending the sender's position after a gated message) is not
  implemented.
- The "heard" table is in RAM: it is empty after a restart.

## Related pages

[APRS-IS Connectivity](EN-APRS-IS-Connectivity) · [APRS Digipeater](EN-APRS-Digipeater) ·
[Telemetry](EN-Telemetry) · [Troubleshooting](EN-Troubleshooting)
