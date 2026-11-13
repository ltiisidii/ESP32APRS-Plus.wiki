[English](EN-Supported-Hardware) | **Español**

# Hardware soportado

El firmware se compila para **13 entornos de PlatformIO** (`platformio.ini`). Cada uno apunta a un chip y
una opción de pantalla. Elegí el entorno que corresponde a tu placa; los archivos de cada release llevan
su nombre (`<env>-full.bin`, `<env>-update.bin`, ver [Instalación](ES-Instalacion)).

> [!IMPORTANT]
> "Compila" significa que el entorno compila en CI (`.github/workflows/build.yml`). No significa que cada
> placa se haya probado en el aire. Lo comprobado en hardware real está en
> [Estado de la documentación](ES-Estado-de-la-Documentacion).

## Matriz de compatibilidad de hardware

| Entorno | Chip | Definición de placa | Particiones | Pantalla | Actualización web (OTA) | Bluetooth LE | PPPoS | 9600 G3RUH |
|---|---|---|---|---|---|---|---|---|
| `esp32-sh1106` | ESP32 | esp32doit-devkit-v1 | `min_spiffs.csv` (2 ranuras de app) | SH1106 1,3" | Sí | No | No | No |
| `esp32-ssd1306` | ESP32 | esp32doit-devkit-v1 | `min_spiffs.csv` | SSD1306 0,96" | Sí | No | No | No |
| `esp32-nodisp` | ESP32 | esp32doit-devkit-v1 | `min_spiffs.csv` | Ninguna | Sí | No | Sí | No |
| `esp32-NOOTA` | ESP32 | esp32doit-devkit-v1 | `flash_NOOTA.csv` (1 ranura) | SH1106 | No | Definido, inactivo en este chip | Sí | No |
| `esp32c3-sh1106` | ESP32-C3 | esp32-c3-devkitm-1 | `min_spiffs.csv` | SH1106 | Sí | No | No | No |
| `esp32c3-ssd1306` | ESP32-C3 | esp32-c3-devkitm-1 | `min_spiffs.csv` | SSD1306 | Sí | No | No | No |
| `esp32c3-nodisp` | ESP32-C3 | esp32-c3-devkitm-1 | `min_spiffs.csv` | Ninguna | Sí | No | Sí | No |
| `esp32c3-NOOTA` | ESP32-C3 | esp32-c3-devkitm-1 | `flash_NOOTA.csv` | SH1106 | No | Sí | Sí | No |
| `esp32s3-sh1106` | ESP32-S3 | esp32-s3-devkitc-1 | `default_8MB.csv` | SH1106 | Sí | Sí | Sí | Sí |
| `esp32s3-NOOTA` | ESP32-S3 | lolin_s3_mini (PSRAM) | `flash_NOOTA.csv` | SH1106 | No | Sí | Sí | Sí |
| `esp32s3-N16R8` | ESP32-S3 | esp32s3box (16 MB flash, 8 MB PSRAM) | `default_16MB.csv` | SH1106 | Sí | Sí | Sí | Sí |
| `TTGO-TWR` | ESP32-S3 | esp32s3box (LilyGO T-TWR Plus) | `default_16MB.csv` | SH1106 con su propia GUI | Sí | Sí | Sí | Sí |
| `esp32c6` | ESP32-C6 | esp32-c6-devkitm-1 | `min_spiffs.csv` | Ninguna | Sí | No | No | No |

Fuentes: `platformio.ini` (`build_flags`: `OLED`, `SH1106`, `BLUETOOTH`, `PPPOS`, `NO_OTA`, `GUI_LCD`),
`src/webapi.cpp` `apiMeta()` (lista de módems), `src/main.cpp` `bluetooth_init()`.

Notas:

- **Pantalla**: `OLED` sin `SH1106` significa el driver SSD1306. La dirección de la pantalla es `0x3C` en
  el bus I2C 0.
- **Actualización web**: las compilaciones `NOOTA` tienen una sola ranura de aplicación grande. No se
  pueden actualizar desde la web y no tienen rollback automático; se actualizan solo por USB.
- **PSRAM**: las compilaciones con `BOARD_HAS_PSRAM` guardan listas más grandes (30 últimos escuchados en
  lugar de 20, 10 lugares en la cola de TX en lugar de 5, 100 entradas de telemetría en lugar de 5) —
  `include/main.h`.
- **ESP32-C6**: compila, no tiene pantalla ni valores de audio propios de una placa (ver abajo).
  Considerarlo experimental.

## Placas con diseño conocido

| Placa | Entorno | Radio | Archivos de diseño en el repositorio |
|---|---|---|---|
| **ESP32DR SA868** (HS5TQA) | `esp32-sh1106` (OLED 1,3") | Módulo SA818/SA868 integrado, filtro pasabanda de VHF | `doc/ESP32DR_SA868/` (esquemático PDF, Gerber, fotos), [proyecto en oshwlab](https://oshwlab.com/APRSTH/esp32sa818) |
| **ESP32DR Simple** (HS5TQA) | `esp32-sh1106` / `esp32-ssd1306` / `esp32-nodisp` | Radio externa por cable (RJ11 de 6 pines) | `doc/ESP32DR_Simple_Schematic.pdf`, `doc/Gerber_ESP32DR_Simple.zip`, fotolitos |
| **ESP32-C3 APRS** (HS5TQA) | `esp32c3-*` | Radio externa | `doc/Schematic_ESPC3_APRS.pdf` |
| **LilyGO T-TWR Plus** | `TTGO-TWR` | Módulo tipo SA868 integrado, PMIC AXP2101, GNSS | Pines fijados en el firmware (`src/main.cpp` `defaultConfig()`) |
| **ESP32 DevKit v1** + tu propia interfaz | `esp32-*` | Cualquier radio FM | Usar el circuito ESP32DR Simple como referencia |

## Módulos de radio soportados

La página **Radio** puede programar estos módulos por UART (`RF_TYPE` en `include/main.h`):

| Valor | Módulo | Banda (como figura en el firmware) |
|---|---|---|
| SA868_VHF | G-NiceRF SA818 / SA868 VHF | 134–174 MHz |
| SA868_UHF | G-NiceRF SA818 / SA868 UHF | 400–470 MHz |
| SA868_350 | G-NiceRF SA818 / SA868 350 | 320–400 MHz |
| SR110V_VHF | SUNRISE SR110V / FRS-1WV | 136–174 MHz |
| SR110U_UHF | SUNRISE SR110U / FRS-1WU | 400–470 MHz |
| SR350P | SUNRISE SR350P | 350–390 MHz |
| SR120V_VHF | SUNRISE SR120V / SR_2WVS | 136–174 MHz |
| SR120U_UHF | SUNRISE SR120U / SR_2WUS | 400–470 MHz |

Cualquier otro transceptor de FM funciona solo con audio y PTT (página Radio, *Enable* apagado): el
firmware entonces no toca su frecuencia ni su configuración.

## Pantallas, sensores y periféricos

| Periférico | Bus | Notas |
|---|---|---|
| OLED SH1106 128×64 | I2C 0 | Compilaciones `*-sh1106`, NOOTA y S3 |
| OLED SSD1306 128×64 | I2C 0 | Compilaciones `*-ssd1306` |
| LED de estado WS2812 (NeoPixel) | GPIO `STRIP_PIN` | S3: GPIO48 (T-TWR: GPIO42), C3: GPIO2. Las demás compilaciones usan LEDs comunes en GPIO4 (TX) y GPIO2 (RX) |
| BME280, BMP280, SI7021, CCS811, SHTxx | I2C 0 o I2C 1 | Ver [Meteorología y sensores](ES-Meteorologia-y-Sensores) |
| DS18B20 | 1-Wire | |
| PZEM, M701/M702, Modbus genérico | Modbus RTU por UART | |
| Receptor GNSS (NMEA) | UART o TCP | |
| Módem celular | UART (PPPoS) | Solo compilaciones con PPPoS |

## Limitaciones

- **Los pines de audio son fijos por chip** (no se configuran en la web): ver
  [Cableado del hardware](ES-Cableado-de-Hardware).
- **ESP32-S3**: GPIO25–37 están reservados para flash/PSRAM. Un PTT configurado ahí se mueve a GPIO5 al
  arrancar (`setup()`, `setPtt()`).
- **ESP32 clásico**: un PTT configurado por encima de GPIO34 se mueve a GPIO32 (`setPtt()`); GPIO34–39 son
  solo entrada.
- **Temperatura de CPU en el ESP32 clásico**: el sensor interno no está documentado y solo da lecturas en
  algunos chips.

## Páginas relacionadas

[Cableado del hardware](ES-Cableado-de-Hardware) · [Instalación](ES-Instalacion) ·
[Radio y módem](ES-Radio-y-Modem)
