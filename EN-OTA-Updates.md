**English** | [Español](ES-Actualizaciones-OTA)

# OTA Firmware Updates

## Purpose

Update the firmware from the web page, without USB, keeping the settings, with an automatic return to the
previous firmware if the new one does not run properly.

## Prerequisites

- A build with two application slots: every environment **except** `esp32-NOOTA`, `esp32c3-NOOTA` and
  `esp32s3-NOOTA`.
- The `<env>-update.bin` file of **the same environment** the board runs (About shows the board name).
- A stable connection to the station during the upload.

## Procedure

1. **About → Firmware update**, choose `<env>-update.bin`.
2. *Upload and install*, confirm. A progress bar shows the upload.
3. The station writes the firmware to the other slot and restarts.
4. The new firmware runs **on trial**. After **2 minutes** of healthy running the supervisor confirms it.
5. Right after the confirmation the board performs one full reset (see
   [Security and Reliability](EN-Security-and-Reliability#full-reset-after-a-partial-restart)). It is
   normal to see two restarts and two rounds of start-up beacons.

From a script (same endpoint as the page):

```bash
curl -u admin:yourpassword -H "Expect:" -F "update=@esp32-sh1106-update.bin" http://192.168.4.1/update
```

The `-H "Expect:"` header avoids a stalled upload with some `curl` versions.

## Rollback

```mermaid
sequenceDiagram
    participant B as Browser
    participant W as Web server (/update)
    participant F as Flash (OTA slots)
    participant BL as Bootloader
    participant S as Supervisor
    B->>W: POST /update (multipart "update")
    W->>W: pause RX audio
    W->>F: Update.begin / write / end
    alt upload cut or bad image
        W->>W: Update.abort(), RX resumes
    else image OK
        W->>BL: restart into the new slot (PENDING_VERIFY)
        BL->>S: new firmware starts
        alt healthy for 120 s
            S->>F: mark valid (cancel rollback)
            S->>S: full reset (RTC watchdog)
        else crash or restart before 120 s
            BL->>F: roll back to the previous slot
        end
    end
```

- `verifyRollbackLater()` returns `true`, so the Arduino core does not mark the new image valid at boot;
  the supervisor does it after 120 s (`src/supervisor.cpp`).
- If the upload is cut halfway (browser closed, WiFi lost), the update is aborted and RX resumes
  immediately; a new upload can start. Only one upload at a time is accepted.
- If RX stays paused for more than 5 minutes for any reason, the supervisor restarts the station.

## Release files and versions

| File | Use |
|---|---|
| `<env>-update.bin` | Web update (application image) |
| `<env>-full.bin` | USB install at `0x0` (bootloader + partitions + OTA data + application) |
| `SHA256SUMS.txt` | Checksums |

Versions can be skipped (1.8b → 1.8d is fine). The settings file is shared with the original V1.8
firmware, so you can move between them in both directions; see [Installation](EN-Installation).

## Online update (disabled)

`/ota_url` (download a firmware from a URL) and `/check_version` (compare with a `version.json`) exist in
`src/webservice.cpp`. They need `OTA_SERVER_URL` at build time, which is **empty** in every environment, so
the online check is off and the About page does not show it.

## Limitations

- **The `/update` endpoint does not check the web login.** See
  [Security and Reliability](EN-Security-and-Reliability#known-limitations).
- No signature verification of the firmware image.
- `NOOTA` builds: update by USB only, no rollback.
- The web page does not check that the file belongs to this board: choose the file of your environment.

## Related pages

[Installation](EN-Installation) · [Security and Reliability](EN-Security-and-Reliability) ·
[Troubleshooting](EN-Troubleshooting)
