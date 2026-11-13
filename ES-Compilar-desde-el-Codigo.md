[English](EN-Building-from-Source) | **Español**

# Compilar desde el código

## Requisitos

- [PlatformIO](https://platformio.org/) (extensión de VS Code o el comando `pio`) y Python 3.
- Git.
- Unos 2 GB de disco para las toolchains (se descargan en la primera compilación).

## Obtener el código

```bash
git clone https://github.com/ltiisidii/ESP32APRS_Audio.git
cd ESP32APRS_Audio
```

## Compilar un entorno

```bash
pio run -e esp32-sh1106
```

Los nombres de los entornos están en [Hardware soportado](ES-Hardware-Soportado). `platformio.ini` define
`default_envs = TTGO-TWR`, así que `pio run` sin `-e` compila solo el firmware de la T-TWR.

Grabar por USB y abrir el monitor serie (115200 baudios):

```bash
pio run -e esp32-sh1106 -t upload
pio device monitor -b 115200
```

## Qué pasa durante una compilación

| Paso | Script | Resultado |
|---|---|---|
| Antes de compilar | `tools/embed_web.py` | Cada archivo de `web/` se comprime con gzip dentro de `include/web_assets.h` (solo si algo cambió). Ese header es generado y está en `.gitignore`. |
| Compilar y enlazar | PlatformIO | `.pio/build/<env>/firmware.bin` |
| Después de enlazar | `copy_firmware.py` | Copia el firmware a `.pio/build/firmware/<NOMBRE>_V18<build>.bin` y escribe `version.json` |

La versión que muestra la web sale de `-DVERSION="1.8"` y `-DVERSION_BUILD="d"` en `platformio.ini`.

## Plataformas (versiones fijadas)

| Entornos | Plataforma |
|---|---|
| ESP32 clásico y ESP32-C3 (`[esp32dev_base]`, `[esp32c3_base]`) | `pioarduino/platform-espressif32` release **53.03.13** |
| ESP32-S3 y ESP32-C6 (`[env]` por defecto) | `pioarduino/platform-espressif32` release **55.03.39** |

Las dos están fijadas a la URL de una release para que las compilaciones sean reproducibles.

> [!TIP]
> Las dos plataformas comparten `~/.platformio/packages`. Si una compilación S3/C6 falla con
> "tool-esptoolpy does not appear to be a Python project" o falta `g++`, un paquete de la otra plataforma
> lo pisó. La solución habitual es borrar la carpeta del paquete dañado en `~/.platformio/packages` para que
> PlatformIO lo vuelva a descargar. Si la compilación de C6 se queja de "file in wrong format", borrá
> `.pio/build/port` y compilá de nuevo.

## Flags de compilación importantes

| Flag | Significado |
|---|---|
| `OLED`, `SH1106` | Driver de OLED; `OLED` solo = SSD1306 |
| `GUI_LCD`, `TTGO_TWR`, `AXP21XX` | Pantalla/menú y PMIC de la LilyGO T-TWR Plus |
| `BLUETOOTH` | NimBLE + servicio Nordic UART (`lib_extra/NuS-NimBLE-Serial`) |
| `PPPOS` | Soporte de módem celular |
| `NO_OTA` | Sin actualización web de firmware (con `flash_NOOTA.csv`) |
| `STRIP_PIN=<n>` | Pin del LED de estado WS2812 |
| `BOARD_HAS_PSRAM` | Listas más grandes en PSRAM |
| `ENABLE_FX25`, `RFMODULE` | Definidos en todas las compilaciones |
| `OTA_SERVER_URL` | No definido: actualización en línea deshabilitada (ver [Actualizaciones OTA](ES-Actualizaciones-OTA)) |
| `MQTT` | No definido en ningún entorno: el código MQTT no se compila |

`build_flags_reduce` (ESP32 clásico y C3) deshabilita las excepciones de C++ y RTTI; `esp32c3-NOOTA` vuelve
a habilitar las excepciones porque la librería serie BLE las usa.

## Compilar todos los entornos como CI

El workflow `.github/workflows/build.yml` compila los 13 entornos en cada push y pull request, corre los
tests de host y, con un tag `v*`, crea una release en **borrador** con `<env>-full.bin`,
`<env>-update.bin` y `SHA256SUMS.txt`. La imagen completa se arma con:

```bash
esptool.py --chip <chip> merge_bin -o <env>-full.bin \
  <boot_offset> bootloader.bin 0x8000 partitions.bin 0xe000 boot_app0.bin 0x10000 firmware.bin
```

`<boot_offset>` es `0x1000` para el ESP32 clásico y `0x0` para C3, S3 y C6.

## Tests en PC (sin hardware)

Ver [Desarrollo](ES-Desarrollo#tests).

## Páginas relacionadas

[Desarrollo](ES-Desarrollo) · [Arquitectura](ES-Arquitectura) · [Instalación](ES-Instalacion)
