**English** | [Español](ES-Fundamentos-de-APRS)

# APRS Fundamentals

A short introduction to the APRS concepts used across this wiki, with the way this firmware applies them.
For the protocol itself see the APRS 1.01 specification and the
[New-N paradigm](http://www.aprs.org/fix14439.html) notes by WB4APR.

## APRS in one paragraph

APRS (Automatic Packet Reporting System) sends short **AX.25 UI frames** on a shared frequency
(144.390 MHz in most of the Americas, 144.800 MHz in Europe; check your region). Stations send positions,
status, weather, telemetry, objects and messages. **Digipeaters** repeat packets on RF to extend range.
**iGates** copy packets heard on RF to the **APRS-IS** Internet network, which feeds maps such as aprs.fi.

## Packet anatomy (TNC2 text format)

The firmware shows and logs packets in TNC2 format:

```text
LU1ABC-9>APE32A,WIDE1-1,WIDE2-1:!4045.78S/07138.10W>Mobile
└──┬──┘ └──┬─┘ └──────┬──────┘ └────────────┬────────────┘
 source  destination   path              information field
```

| Part | Meaning |
|---|---|
| Source | Callsign and SSID of the sender (SSID 0–15) |
| Destination | For APRS, usually a software identifier (this firmware uses `APE32A`, and `APE32L` for messages) or Mic-E encoded data |
| Path | Up to 8 digipeater fields; a `*` marks the ones already used |
| Information | First character = data type: `!` `=` `/` `@` position, `>` status, `:` message, `;` object, `)` item, `_` weather, `T` telemetry, `` ` `` `'` Mic-E, `}` third-party |

## SSIDs

The web forms list the usual SSID convention (aprs.org SSIDs.txt) and star the usual one for each page:

| SSID | Usual use | Default in this firmware |
|---|---|---|
| -0 | Primary station | Telemetry |
| -1 | Generic / digipeater | |
| -3 | Generic | Digipeater (`digi_ssid = 3`) |
| -7 | Handheld | Tracker (`trk_ssid = 7`) |
| -9 | Mobile | Recommended for the tracker |
| -10 | iGate / Internet | Recommended for the iGate (default value is 1) |
| -13 | Weather station | Weather (`wx_ssid = 13`) |

## Paths and the New-N paradigm

| Path | Use | Index in this firmware |
|---|---|---|
| *(empty)* | Direct only: heard by stations and iGates in range | 0 (OFF) |
| `WIDE2-1` | Fixed stations, digipeaters' own beacons | 17 |
| `WIDE2-2` | Fixed station with no digipeater nearby | 18 |
| `WIDE1-1,WIDE2-1` | Mobiles and trackers | 19 |
| `WIDE1-1,WIDE2-2` | Mobiles in rural areas without iGates | 20 |

`RELAY`, `WIDE` (without n-N), `TRACEn-N`, `GATE`, `ECHO` and `DST-TRACE` are obsolete. The web forms
hide them unless one is already selected, and the digipeater no longer repeats `RELAY`, `GATE`, `ECHO` or a
plain `WIDE`. Four user-defined paths can be set on **System → User defined paths**.

## The q-construct

An iGate adds a q-construct when it sends a packet to APRS-IS. This firmware adds `,qAR,<iGate call>`
(heard directly on RF), or `,<call>*,qAO,<object>` when an iGate object name is configured
(`src/igate.cpp`).

## Third-party packets

Packets gated from APRS-IS to RF are wrapped as third-party frames:

```text
MYCALL-10>APE32A,RFONLY:}SRCCALL>DEST,TCPIP,MYCALL-10*:original information
```

`RFONLY` keeps other iGates from sending it back to the Internet (`src/inet2rf.cpp`).

## How a received packet is processed

```mermaid
flowchart TD
    F["AX.25 frame from the demodulator<br/>(CRC OK, FX.25 corrected if needed)"] --> DEC["ax25_decode()<br/>source, destination, path, info"]
    DEC --> VAL{"Valid callsign<br/>characters?"}
    VAL -- no --> X["Ignored"]
    VAL -- yes --> RAW["packet2Raw(): TNC2 text<br/>pkgType(): data type"]
    RAW --> LH["Last heard list<br/>(dashboard)"]
    RAW --> KISS["KISS over TCP / external TNC<br/>(if enabled)"]
    RAW --> ECHO["Own RF echo check"]
    RAW --> HEARD["Note source as 'heard on RF'<br/>(Internet → RF rules)"]
    RAW --> IG{"iGate on and<br/>APRS-IS connected?"}
    IG -- yes --> IGP["igateProcess()<br/>see APRS iGate"]
    RAW --> DG{"Digipeater on, or auto<br/>and APRS-IS down?"}
    DG -- yes --> DGP["digiProcess()<br/>see APRS Digipeater"]
```

Source: `src/main.cpp` `taskAPRS()`.

## Related pages

[Radio and Modem](EN-Radio-and-Modem) · [APRS iGate](EN-APRS-iGate) · [APRS Digipeater](EN-APRS-Digipeater) ·
[APRS-IS Connectivity](EN-APRS-IS-Connectivity)
