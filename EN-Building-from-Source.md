**English** | [Español](ES-Compilar-desde-el-Codigo)

# Building from Source

## Prerequisites

- [PlatformIO](https://platformio.org/) (VS Code extension or the `pio` command line) and Python 3.
- Git.
- About 2 GB of disk for the toolchains (downloaded on the first build).

## Get the code

```bash
git clone https://github.com/ltiisidii/ESP32APRS_Audio.git
cd ESP32APRS_Audio
```

## Build one environment

```bash
pio run -e esp32-sh1106
```

The environment names are in [Supported Hardware](EN-Supported-Hardware). `platformio.ini` sets
`default_envs = TTGO-TWR`, so `pio run` without `-e` builds only the T-TWR firmware.

Upload by USB and open the serial monitor (115200 baud):

```bash
pio run -e esp32-sh1106 -t upload
pio device monitor -b 115200
```

## What happens during a build

| Step | Script | Result |
|---|---|---|
| Before compiling | `tools/embed_web.py` | Every file in `web/` is gzip-compressed into `include/web_assets.h` (only when something changed). This header is generated and is in `.gitignore`. |
| Compile and link | PlatformIO | `.pio/build/<env>/firmware.bin` |
| After linking | `copy_firmware.py` | Copies the firmware to `.pio/build/firmware/<NAME>_V18<build>.bin` and writes `version.json` |

The version shown on the web page comes from `-DVERSION="1.8"` and `-DVERSION_BUILD="d"` in
`platformio.ini`.

## Platforms (toolchain pinning)

| Environments | Platform |
|---|---|
| ESP32 classic and ESP32-C3 (`[esp32dev_base]`, `[esp32c3_base]`) | `pioarduino/platform-espressif32` release **53.03.13** |
| ESP32-S3 and ESP32-C6 (default `[env]`) | `pioarduino/platform-espressif32` release **55.03.39** |

Both are pinned to a release URL so builds are reproducible.

> [!TIP]
> The two platforms share `~/.platformio/packages`. If an S3/C6 build fails with
> "tool-esptoolpy does not appear to be a Python project" or a missing `g++`, a package from the other
> platform overwrote it. Removing the damaged package folder under `~/.platformio/packages` so PlatformIO
> downloads it again is the usual fix. If the C6 build complains about "file in wrong format", delete
> `.pio/build/port` and build again.

## Important build flags

| Flag | Meaning |
|---|---|
| `OLED`, `SH1106` | OLED driver; `OLED` alone = SSD1306 |
| `GUI_LCD`, `TTGO_TWR`, `AXP21XX` | LilyGO T-TWR Plus display/menu and power IC |
| `BLUETOOTH` | NimBLE + Nordic UART service (`lib_extra/NuS-NimBLE-Serial`) |
| `PPPOS` | Cellular modem support |
| `NO_OTA` | No web firmware update (with `flash_NOOTA.csv`) |
| `STRIP_PIN=<n>` | WS2812 status LED pin |
| `BOARD_HAS_PSRAM` | Larger lists in PSRAM |
| `ENABLE_FX25`, `RFMODULE` | Set for every build |
| `OTA_SERVER_URL` | Not set: online update disabled (see [OTA Updates](EN-OTA-Updates)) |
| `MQTT` | Not set in any environment: MQTT code is not compiled |

`build_flags_reduce` (classic ESP32 and C3) disables C++ exceptions and RTTI; `esp32c3-NOOTA`
re-enables exceptions because the BLE serial library throws.

## Build every environment like CI

The workflow `.github/workflows/build.yml` builds all 13 environments on every push and pull request,
runs the host tests, and on a `v*` tag creates a **draft** release with `<env>-full.bin`,
`<env>-update.bin` and `SHA256SUMS.txt`. The full image is produced with:

```bash
esptool.py --chip <chip> merge_bin -o <env>-full.bin \
  <boot_offset> bootloader.bin 0x8000 partitions.bin 0xe000 boot_app0.bin 0x10000 firmware.bin
```

`<boot_offset>` is `0x1000` for the classic ESP32 and `0x0` for C3, S3 and C6.

## Host tests (no hardware)

See [Development](EN-Development#tests).

## Related pages

[Development](EN-Development) · [Architecture](EN-Architecture) · [Installation](EN-Installation)
