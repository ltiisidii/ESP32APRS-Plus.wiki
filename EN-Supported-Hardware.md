**English** | [Español](ES-Hardware-Soportado)

# Supported Hardware

The firmware is built for **13 PlatformIO environments** (`platformio.ini`). Each one targets a chip and a
display option. Pick the environment that matches your board; the release files are named after it
(`<env>-full.bin`, `<env>-update.bin`, see [Installation](EN-Installation)).

> [!IMPORTANT]
> "Builds" means the environment compiles in CI (`.github/workflows/build.yml`). It does not mean every
> board was tested on the air. What has been checked on real hardware is listed in
> [Documentation Status](EN-Documentation-Status).

## Hardware compatibility matrix

| Environment | Chip | Board definition | Flash layout | Display | Web update (OTA) | Bluetooth LE | PPPoS | 9600 G3RUH |
|---|---|---|---|---|---|---|---|---|
| `esp32-sh1106` | ESP32 | esp32doit-devkit-v1 | `min_spiffs.csv` (2 app slots) | SH1106 1.3" | Yes | No | No | No |
| `esp32-ssd1306` | ESP32 | esp32doit-devkit-v1 | `min_spiffs.csv` | SSD1306 0.96" | Yes | No | No | No |
| `esp32-nodisp` | ESP32 | esp32doit-devkit-v1 | `min_spiffs.csv` | None | Yes | No | Yes | No |
| `esp32-NOOTA` | ESP32 | esp32doit-devkit-v1 | `flash_NOOTA.csv` (1 app slot) | SH1106 | No | Flag set, inactive on this chip | Yes | No |
| `esp32c3-sh1106` | ESP32-C3 | esp32-c3-devkitm-1 | `min_spiffs.csv` | SH1106 | Yes | No | No | No |
| `esp32c3-ssd1306` | ESP32-C3 | esp32-c3-devkitm-1 | `min_spiffs.csv` | SSD1306 | Yes | No | No | No |
| `esp32c3-nodisp` | ESP32-C3 | esp32-c3-devkitm-1 | `min_spiffs.csv` | None | Yes | No | Yes | No |
| `esp32c3-NOOTA` | ESP32-C3 | esp32-c3-devkitm-1 | `flash_NOOTA.csv` | SH1106 | No | Yes | Yes | No |
| `esp32s3-sh1106` | ESP32-S3 | esp32-s3-devkitc-1 | `default_8MB.csv` | SH1106 | Yes | Yes | Yes | Yes |
| `esp32s3-NOOTA` | ESP32-S3 | lolin_s3_mini (PSRAM) | `flash_NOOTA.csv` | SH1106 | No | Yes | Yes | Yes |
| `esp32s3-N16R8` | ESP32-S3 | esp32s3box (16 MB flash, 8 MB PSRAM) | `default_16MB.csv` | SH1106 | Yes | Yes | Yes | Yes |
| `TTGO-TWR` | ESP32-S3 | esp32s3box (LilyGO T-TWR Plus) | `default_16MB.csv` | SH1106 via its own GUI | Yes | Yes | Yes | Yes |
| `esp32c6` | ESP32-C6 | esp32-c6-devkitm-1 | `min_spiffs.csv` | None | Yes | No | No | No |

Sources: `platformio.ini` (`build_flags`: `OLED`, `SH1106`, `BLUETOOTH`, `PPPOS`, `NO_OTA`, `GUI_LCD`),
`src/webapi.cpp` `apiMeta()` (modem list), `src/main.cpp` `bluetooth_init()`.

Notes:

- **Display**: `OLED` without `SH1106` means the SSD1306 driver. The display address is `0x3C` on I2C 0.
- **Web update**: the `NOOTA` builds have one large application slot. They cannot update from the web page
  and have no automatic rollback; update them by USB only.
- **PSRAM**: builds with `BOARD_HAS_PSRAM` keep larger lists (30 last-heard entries instead of 20, 10 TX
  queue slots instead of 5, 100 telemetry entries instead of 5) — `include/main.h`.
- **ESP32-C6**: compiles, has no display and no board-specific audio defaults (see below). Treat it as
  experimental.

## Boards with a known design

| Board | Environment | Radio | Design files in the repository |
|---|---|---|---|
| **ESP32DR SA868** (HS5TQA) | `esp32-sh1106` (1.3" OLED) | Built-in SA818/SA868 module, VHF band-pass filter | `doc/ESP32DR_SA868/` (schematic PDF, Gerber, photos), [oshwlab project](https://oshwlab.com/APRSTH/esp32sa818) |
| **ESP32DR Simple** (HS5TQA) | `esp32-sh1106` / `esp32-ssd1306` / `esp32-nodisp` | External radio by cable (RJ11, 6 pins) | `doc/ESP32DR_Simple_Schematic.pdf`, `doc/Gerber_ESP32DR_Simple.zip`, PCB films |
| **ESP32-C3 APRS** (HS5TQA) | `esp32c3-*` | External radio | `doc/Schematic_ESPC3_APRS.pdf` |
| **LilyGO T-TWR Plus** | `TTGO-TWR` | Built-in SA868-type module, AXP2101 power IC, GNSS | Pins hard-coded in the firmware (`src/main.cpp` `defaultConfig()`) |
| **ESP32 DevKit v1** + your own interface | `esp32-*` | Any FM radio | Use the ESP32DR Simple circuit as a reference |

## Supported radio modules

The **Radio** page can program these modules over a UART (`RF_TYPE` in `include/main.h`):

| Value | Module | Band (as written in the firmware) |
|---|---|---|
| SA868_VHF | G-NiceRF SA818 / SA868 VHF | 134–174 MHz |
| SA868_UHF | G-NiceRF SA818 / SA868 UHF | 400–470 MHz |
| SA868_350 | G-NiceRF SA818 / SA868 350 | 320–400 MHz |
| SR110V_VHF | SUNRISE SR110V / FRS-1WV | 136–174 MHz |
| SR110U_UHF | SUNRISE SR110U / FRS-1WU | 400–470 MHz |
| SR350P | SUNRISE SR350P | 350–390 MHz |
| SR120V_VHF | SUNRISE SR120V / SR_2WVS | 136–174 MHz |
| SR120U_UHF | SUNRISE SR120U / SR_2WUS | 400–470 MHz |

Any other FM transceiver works through audio and PTT only (Radio page *Enable* off): the firmware then
does not touch its frequency or settings.

## Displays, sensors and peripherals

| Peripheral | Bus | Notes |
|---|---|---|
| SH1106 128×64 OLED | I2C 0 | `*-sh1106`, NOOTA and S3 builds |
| SSD1306 128×64 OLED | I2C 0 | `*-ssd1306` builds |
| WS2812 (NeoPixel) status LED | GPIO `STRIP_PIN` | S3: GPIO48 (T-TWR: GPIO42), C3: GPIO2. Other ESP32 builds use plain LEDs on GPIO4 (TX) and GPIO2 (RX) |
| BME280, BMP280, SI7021, CCS811, SHTxx | I2C 0 or I2C 1 | See [Weather and Sensors](EN-Weather-and-Sensors) |
| DS18B20 | 1-Wire | |
| PZEM, M701/M702, generic Modbus | Modbus RTU on a UART | |
| GNSS receiver (NMEA) | UART or TCP | |
| Cellular modem | UART (PPPoS) | Builds with PPPoS only |

## Limitations

- **Audio pins are fixed per chip** (not configurable on the web page): see
  [Hardware Wiring](EN-Hardware-Wiring).
- **ESP32-S3**: GPIO25–37 are reserved for flash/PSRAM. A PTT configured there is moved to GPIO5 at start
  (`setup()`, `setPtt()`).
- **Classic ESP32**: a PTT configured above GPIO34 is moved to GPIO32 (`setPtt()`); GPIO34–39 are input only.
- **CPU temperature on the classic ESP32**: the internal sensor is undocumented and gives readings on some
  chips only.

## Related pages

[Hardware Wiring](EN-Hardware-Wiring) · [Installation](EN-Installation) ·
[Radio and Modem](EN-Radio-and-Modem)
