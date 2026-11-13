**English** | [Español](ES-Objetos-APRS)

# APRS Objects

## Purpose

APRS objects put things that are not stations on the map: repeaters, events, meeting points, shelters.
This station can announce up to **5 objects** (APRS 1.01, chapter 11). Added by this fork.

## Prerequisites

- A callsign on the iGate page (objects are sent with the station callsign).
- A **real UTC clock** (NTP, GPS or set by hand on **System → Clock**). Objects carry a `DDHHMMz` time
  stamp, and nothing is sent without a valid clock.

## Settings (Objects page, one block per object)

| Field | Key | Default | Notes |
|---|---|---|---|
| On the air | `objEn` | Off | Turning it off sends it as **killed** |
| Name | `objName` | empty | 3–9 printable characters, unique on the network (repeaters: e.g. `147.030xx`) |
| Symbol | `objSym` | `/r` (repeater) | `E` event, `;` campground, `h` hospital... |
| Latitude / Longitude | `objLat` / `objLon` | placeholder | Decimal degrees |
| Comment | `objCmt` | empty | Up to 43 characters; repeaters: tone and offset first (`T088 -060 ...`) |
| Interval | `objInv` | 30 min | 10–120 min |
| PATH | `objPath` | WIDE2-1 | Direct, WIDE1-1, WIDE2-1, WIDE2-2 |
| Send to RF / Internet | `objRF` / `objIS` | On / On | |
| Remove after | `objExp` | 0 (never) | Hours; for temporary objects, killed automatically |

The page shows each object's live state and has a **Kill now** button.

## How they are sent

From `src/objects.cpp`:

- **New or edited object**: sent now, then at 30 s, 1, 2, 4, 8 and 16 min ("decay"), then every interval.
- **After a boot**: first slot 60 s after start (WiFi, APRS-IS and the clock come up first), then every
  interval.
- **Never together**: each object has its own slot, 20 s apart.
- **Turned off or expired**: sent as killed (`_`) 3 times (now, +1 min, +2 min) so maps and radios drop it.
- Path at most WIDE2-2: local information should not travel far.

Packet format:

```text
CALL-SSID>APE32A,WIDE2-1:;NAME_____*DDHHMMzDDMM.mmN/DDDMM.mmW$comment
```

`*` = live, `_` = killed; the name is padded to 9 characters.

## Example: a club repeater

| Field | Value |
|---|---|
| On the air | On |
| Name | `146.940LU` |
| Symbol | `/r` |
| Comment | `T088 -060 Club repeater` |
| Interval | 30 min |
| PATH | WIDE2-1 |

## Limitations

- 5 objects at most.
- No objects without a valid clock or callsign.

## Related pages

[APRS Fundamentals](EN-APRS-Fundamentals) · [Web Interface](EN-Web-Interface) · [APRS iGate](EN-APRS-iGate)
