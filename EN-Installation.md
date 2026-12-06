**English** | [Español](ES-Instalacion)

# Installation and Firmware Flashing

> **Easiest way: the [web installer](https://ltiisidii.github.io/ESP32APRS-Plus/).** Plug the board in by USB, open the page in Chrome or Edge,
> pick the version and your board and press *Install*. No tools to install. The steps below do the same by hand.

## Prerequisites

- A supported board (see [Supported Hardware](EN-Supported-Hardware)) and a USB data cable.
- A computer with Chrome or Edge (for the browser flasher), or Python with `esptool`.
- The firmware files for your board from the
  [Releases page](https://github.com/ltiisidii/ESP32APRS-Plus/releases).

## 1. Pick the files for your board

Every release built by CI carries two files per environment, plus `SHA256SUMS.txt`:

| File | Use |
|---|---|
| `<env>-full.bin` | **First install by USB.** Bootloader, partition table, OTA data and application merged into one image, written at address `0x0`. |
| `<env>-update.bin` | **Updates** from the web page (About → Firmware update), or by USB at `0x10000`. Application only. |

| Your board | Environment |
|---|---|
| ESP32DR SA868, or ESP32DR Simple / DevKit v1 with a 1.3" SH1106 OLED | `esp32-sh1106` |
| ESP32 DevKit v1 with a 0.96" SSD1306 OLED | `esp32-ssd1306` |
| ESP32 DevKit v1 without a display | `esp32-nodisp` |
| ESP32-C3 with SH1106 / SSD1306 / no display | `esp32c3-sh1106`, `esp32c3-ssd1306`, `esp32c3-nodisp` |
| ESP32-S3 DevKitC (8 MB flash) with an SH1106 OLED | `esp32s3-sh1106` |
| ESP32-S3 N16R8 (16 MB flash, 8 MB PSRAM) | `esp32s3-N16R8` |
| LilyGO T-TWR Plus | `TTGO-TWR` |
| ESP32-C6 (experimental) | `esp32c6` |
| Only if you know you need one large app slot | `esp32-NOOTA`, `esp32c3-NOOTA`, `esp32s3-NOOTA` (no web update, no rollback) |

Check the download (Linux/macOS: `sha256sum -c SHA256SUMS.txt --ignore-missing`; Windows PowerShell:
`Get-FileHash <file> -Algorithm SHA256`, then compare with the list).

> [!NOTE]
> The release files are not signed. The checksum list only protects against a damaged download.

## 2. First install (USB)

Use this for a new board, a board running other firmware, or a board that no longer starts.

**Browser (Chrome/Edge)**: open [ESP Tool](https://espressif.github.io/esptool-js/), *Connect*, select the
port, add `<env>-full.bin` at address `0x0`, press *Program*.

**Command line**:

```bash
pip install esptool
esptool.py write_flash 0x0 esp32-sh1106-full.bin
```

**Espressif Flash Download Tool** (Windows): one file, `<env>-full.bin`, at `0x0`.

If the port does not answer, hold the **BOOT** button (GPIO0 to GND on ESP32 boards) while connecting.

Settings already stored on the board are kept, because the configuration lives in the file system
(`/default.cfg` in LittleFS) and the full image does not overwrite that partition. To start clean, erase
first:

```bash
esptool.py erase_flash
esptool.py write_flash 0x0 esp32-sh1106-full.bin
```

## 3. Check that it runs

After reset the board shows a 3-second countdown (OLED, or the status LEDs). At 115200 baud the serial
port prints `Start ESP32APRS_Audio V1.8` and `Push BOOT after 3 sec for Factory Default config.`

Then follow [First-Time Configuration](EN-First-Time-Configuration).

## 4. Later updates

From the web page: **About → Firmware update**, choose `<env>-update.bin`, *Upload and install*.
Settings are kept. See [OTA Updates](EN-OTA-Updates) for the rollback behaviour.

## Coming from the original firmware (nakhonthai V1.8)

The fork keeps the same flash layout and the same settings file, so you can update from the original
firmware's update page with `<env>-update.bin` and keep your settings. Settings that did not exist in the
original (objects, KISS over TCP, Internet → RF rules, ...) start with their defaults. Old bookmarks to the
original web pages no longer work: open `http://<station address>/`.

To go back to the original firmware, install its `.bin` the same way. Settings stay; the ones added by
this fork are ignored.

## Factory reset

| Method | Effect |
|---|---|
| **System → Factory reset** (web, type `RESET`) | Writes the defaults to `/default.cfg` and restarts. Permanent. |
| Hold **BOOT** at the end of the 3-second countdown at power-on | Loads the defaults **in memory** for that run; they are written to flash only when settings are saved afterwards. Without a save, the next restart loads the stored file again. |
| `esptool.py erase_flash` + reinstall | Erases everything (settings, files, OTA state). |

Sources: `src/webapi.cpp` `apiFactory()`, `src/main.cpp` `setup()`.

## Related pages

[Supported Hardware](EN-Supported-Hardware) · [First-Time Configuration](EN-First-Time-Configuration) ·
[OTA Updates](EN-OTA-Updates) · [Building from Source](EN-Building-from-Source)
