**English** | [Español](ES-Telemetria)

# Telemetry

## Purpose

APRS telemetry sends numbers (5 analog channels) and on/off states (8 bits) with their names, units and
scaling equations. This firmware has two kinds:

| Kind | Page | Content | Format |
|---|---|---|---|
| **System telemetry** | Telemetry | Station counters and mode states | Separate `T#` packets + `PARM`/`UNIT`/`EQNS`/`BITS` messages |
| **Sensor telemetry per role** | iGate, Digipeater, Tracker (Telemetry section) | Up to 5 sensor values | Compressed (base91) inside the role's position beacon |

## System telemetry

### Settings (Telemetry page)

| Field | Key | Default | Notes |
|---|---|---|---|
| Enable | `tlmEn` | Off | |
| Callsign / SSID | `tlmMycall` / `tlmSSID` | NOCALL / 0 | |
| PATH | `tlmPath` | OFF (direct) | Low priority traffic: direct or WIDE2-1 at most |
| Comment | `tlmComment` | `SYSTEM STATUS` | |
| Info interval | `tlmInfoInv` | 3600 s | Parameter names, units, equations, bits |
| Data interval | `tlmDataInv` | 600 s | `T#` packets |
| Send to RF / Internet | `tlmTx2rf` / `tlmTx2inet` | On / On | |

### Channels

| Channel | Default source | Default name / unit |
|---|---|---|
| A1 | RF2INET | `RF->INET` / Pkts |
| A2 | INET2RF | `INET->RF` / Pkts |
| A3 | DIGI | `Repeater` / Pkts |
| A4 | All Count | `AllCount` / Pkts |
| A5 | All Drop | `AllDrop` / Pkts |
| B1–B8 | IGATE mode, DIGI mode, WEATHER mode, SAT status, INET status, VPN status, GSM status, FX.25 status | `IGATE`, `DIGI`, `WX`, `SAT`, `INET`, `VPN`, `4G`, `FX.25` |

Analog sources available: NONE, All Count, RF2INET, INET2RF, DIGI, All Drop. Counters are the number of
packets **since the previous data packet**. Each analog channel has an equation `a·v² + b·v + c`
(default 0, 1, 0). **Active HIGH** sets the `BITS` sense of each digital channel.

Source: `src/main.cpp` `sendTelemetry_0()`, `getState()`, `getBits()`; `include/webservice.h`
`SYSTEM_NAME`, `SYSTEM_BITS_NAME`.

## Sensor telemetry per role

On the iGate, Digipeater and Tracker pages, the **Telemetry** section maps up to 5 sensors
(SENSOR#1–#10 from the Sensors page) to channels A1–A5:

| Field | Meaning |
|---|---|
| Interval | In **packets**: 0 = do not send, 1 = with every position beacon, N = every Nth beacon |
| Sensor | Which sensor slot feeds the channel |
| Name / Unit | `PARM` / `UNIT` text (9 / 7 characters) |
| Precision | Decimal places kept; changing it sets `b = 1/10^precision` |
| Offset | Added before scaling; changing it sets `c = −offset` |
| a, b, c | Equation sent in `EQNS` |

The value sent is `(sample + offset) × 10^precision`, limited to 0–8280, encoded in base91 and appended
to the position comment. The `PARM`/`UNIT`/`EQNS` messages are sent again every 100 telemetry sequences.

```mermaid
flowchart LR
    SEN["Sensor slot<br/>(sample)"] --> SC["(value + offset) × 10^precision<br/>clamped 0..8280"]
    SC --> B91["telemetry_base91()"]
    B91 --> POS["Position beacon comment<br/>(every N beacons)"]
    POS --> OUT["RF / APRS-IS"]
    CNT["Station counters<br/>RX, digi, gated, drops"] --> T0["sendTelemetry_0()<br/>T#seq,A1..A5,B1..B8"]
    T0 --> OUT
    DEF["PARM / UNIT / EQNS / BITS"] --> OUT
```

## Example: system telemetry over the Internet only

| Field | Value |
|---|---|
| Enable | On |
| Callsign / SSID | your iGate call / same SSID as the iGate |
| Send to RF / Internet | Off / On |
| Data interval / Info interval | 600 s / 3600 s |

## Limitations

- Counters are kept in memory; a full reset starts them again.
- Per-role telemetry is only sent together with that role's position beacon.

## Related pages

[Weather and Sensors](EN-Weather-and-Sensors) · [APRS iGate](EN-APRS-iGate) · [Tracker and GPS](EN-Tracker-and-GPS)
