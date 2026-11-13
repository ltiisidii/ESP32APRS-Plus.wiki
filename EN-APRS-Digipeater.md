**English** | [Español](ES-APRS-Digipeater)

# APRS Digipeater Configuration

## Purpose

A digipeater (digital repeater) retransmits APRS packets on the same frequency so they reach farther. This
firmware follows the **New-N paradigm**: it repeats `WIDEn-N` and inserts its own callsign so the path is
traceable, and it suppresses duplicates.

## Prerequisites

- A radio with PTT wired and a correct transmit level ([Hardware Wiring](EN-Hardware-Wiring),
  [Radio and Modem](EN-Radio-and-Modem)).
- A callsign. Coordinate with your local APRS network before putting a wide-coverage digipeater on the air.

## Settings (Digipeater page)

| Section | Field | Key | Default | Notes |
|---|---|---|---|---|
| Station | Enable | `digiEn` | Off | |
| | Auto enable | `digiAuto` | Off | Digipeater active only while APRS-IS is disconnected |
| | Callsign / SSID | `digiMycall` / `digiSSID` | NOCALL / 3 | The callsign inserted in repeated paths |
| | Symbol | `digiSymbol` | `A#` | |
| | PATH | `digiPath` | WIDE2-1 | For the digipeater's own beacon |
| Repeating | Repeat delay | `digiDelay` | 0 ms | 0 = no extra delay; any other value = random delay from 0 up to it |
| | Repeat types | `digiFilter` | All APRS types | Message, Status, Telemetry, Weather, Object, Item, Query, Buoy, Position |
| Text | Comment, Status text, Status interval | `digiComment`, `digiStatus`, `digiSTSIntv` | -, project URL, 1800 s | |
| Position | Beacon, Interval, Location, Send to RF/Internet, Lat/Lon/Alt, Time stamp | `digiBcn`, `digiINV`, `digiGPS`, `digiPos2rf`, `digiPos2inet`, ..., `digiTime` | Off, 600 s, Fixed, On/Off | |
| PHG | PHG text | `digiPHG` | empty | |
| Telemetry | 5 sensor channels | `digiTlm*` | Off | |

The **TX time slot** on the Radio page (default 2000 ms) applies to every transmission, including repeats.

## Path rules

`digiProcess()` in `src/digirepeater.cpp` looks at the first path field not yet used (no `*`):

| First unused path field | Action | Example (digipeater `LU1DIG-3`) |
|---|---|---|
| `WIDEn-N`, N > 1 | Decrement N and insert own call before it (traceable) | `WIDE2-2` → `LU1DIG-3*,WIDE2-1` |
| `WIDEn-N`, N = 1 | Replace with own call, marked used | `WIDE1-1` → `LU1DIG-3*` |
| `TRACEn-N` | Insert own call, decrement N; at 0 replace | `TRACE2-2` → `LU1DIG-3*,TRACE2-1` |
| `RFONLY` | Mark used and repeat | |
| Own call and SSID | Mark used and repeat **without delay** | `LU1DIG-3` → `LU1DIG-3*` |
| Plain `WIDE`, `RELAY`, `GATE`, `ECHO`, another callsign, anything else | Not repeated | |

If the path is already full (8 fields), `WIDEn-N` is only decremented, without inserting the call.

Always dropped: source `NOCALL` or `MYCALL`, frames with fewer than 5 information bytes, any path field
starting with `qA` or `TCP`. Destination-SSID digipeating (SSID 1–7 in the destination) is also processed;
it is obsolete and rarely used.

> [!NOTE]
> The firmware does not cap the N value of `WIDEn-N` (a `WIDE7-7` is repeated like any other).

## Duplicate suppression

Two mechanisms work together:

1. **Recently repeated** (`digiIsDuplicate()` / `digiRemember()`): a 32-entry table of FNV-1a hashes of
   source, destination and information field. A packet repeated in the last **30 s** is not repeated
   again, even when it comes back with a different path (repeated by a neighbour digipeater).
2. **Still waiting in the TX queue** (`pkgTxDuplicate()`): if this station is waiting to repeat a packet
   (repeat delay) and hears the same packet repeated by another station, it drops its own pending copy.

```mermaid
flowchart TD
    RX["Packet decoded on RF"] --> ON{"digiEn, or digiAuto<br/>and APRS-IS down?"}
    ON -- no --> N["Not repeated"]
    ON -- yes --> TYPE{"Type in<br/>Repeat types?"}
    TYPE -- no --> DROP["Drop counter"]
    TYPE -- yes --> PEND["pkgTxDuplicate():<br/>same packet pending in TX queue?<br/>→ cancel the pending copy"]
    PEND --> DUP{"Repeated by us<br/>in the last 30 s?"}
    DUP -- yes --> N
    DUP -- no --> RULE["digiProcess(): path rules"]
    RULE -- "0: no rule matched" --> N
    RULE -- "1: own call" --> NOW["Delay 0"]
    RULE -- "2: WIDEn-N / TRACEn-N / RFONLY" --> DLY["Delay 0, or random(digiDelay)"]
    NOW --> REM["digiRemember()<br/>counter Digi"]
    DLY --> REM
    REM --> Q["pkgTxPush(..., RF_CHANNEL)"]
    Q --> TX["TX: time slot, DCD, PTT"]
```

## Example: fill-in digipeater (WIDE1-1 only)

The firmware repeats any `WIDEn-N` as soon as the digipeater is enabled; it has no "fill-in only" switch.
To limit what it repeats, use **Repeat types** and coordinate the location and height of the station with
the local network.

## Example: digipeater that also works as iGate

| Page | Field | Value |
|---|---|---|
| iGate | Enable, RF → Internet | On |
| Digipeater | Enable | On |
| Digipeater | Callsign / SSID | `LU1DIG` / `-1` |
| Digipeater | Repeat delay | `0` |
| Digipeater → Position | Beacon on, PATH `WIDE2-1`, interval 1800 s, Send to RF on | |

Or, to repeat only when the Internet link is down: **Enable** off, **Auto enable** on.

## Limitations

- One RF channel: the digipeater repeats on the frequency it receives.
- The duplicate tables live in RAM and are cleared by a restart.
- Repeated packets go through the same TX queue as beacons (5 slots, 10 with PSRAM).

## Related pages

[APRS Fundamentals](EN-APRS-Fundamentals) · [APRS iGate](EN-APRS-iGate) ·
[Radio and Modem](EN-Radio-and-Modem) · [Troubleshooting](EN-Troubleshooting)
