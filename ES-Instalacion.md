[English](EN-Installation) | **Español**

# Instalación y grabación del firmware

> **La forma más fácil: el [instalador web](https://ltiisidii.github.io/ESP32APRS-Plus/).** Conectá la placa por USB, abrí la página en Chrome o Edge,
> elegí la versión y tu placa y tocá *Install*. No hay que instalar nada. Los pasos de abajo hacen lo mismo a mano.

## Requisitos

- Una placa soportada (ver [Hardware soportado](ES-Hardware-Soportado)) y un cable USB de datos.
- Una computadora con Chrome o Edge (para el grabador web), o Python con `esptool`.
- Los archivos de firmware de tu placa, de la
  [página de Releases](https://github.com/ltiisidii/ESP32APRS-Plus/releases).

## 1. Elegí los archivos de tu placa

Cada release generada por CI trae dos archivos por entorno, más `SHA256SUMS.txt`:

| Archivo | Uso |
|---|---|
| `<env>-full.bin` | **Primera instalación por USB.** Bootloader, tabla de particiones, datos OTA y aplicación en una sola imagen, que se graba en la dirección `0x0`. |
| `<env>-update.bin` | **Actualizaciones** desde la página web (About → Firmware update), o por USB en `0x10000`. Solo la aplicación. |

| Tu placa | Entorno |
|---|---|
| ESP32DR SA868, o ESP32DR Simple / DevKit v1 con OLED SH1106 de 1,3" | `esp32-sh1106` |
| ESP32 DevKit v1 con OLED SSD1306 de 0,96" | `esp32-ssd1306` |
| ESP32 DevKit v1 sin pantalla | `esp32-nodisp` |
| ESP32-C3 con SH1106 / SSD1306 / sin pantalla | `esp32c3-sh1106`, `esp32c3-ssd1306`, `esp32c3-nodisp` |
| ESP32-S3 DevKitC (8 MB de flash) con OLED SH1106 | `esp32s3-sh1106` |
| ESP32-S3 N16R8 (16 MB de flash, 8 MB de PSRAM) | `esp32s3-N16R8` |
| LilyGO T-TWR Plus | `TTGO-TWR` |
| ESP32-C6 (experimental) | `esp32c6` |
| Solo si sabés que necesitás una única ranura de app grande | `esp32-NOOTA`, `esp32c3-NOOTA`, `esp32s3-NOOTA` (sin actualización web ni rollback) |

Verificá la descarga (Linux/macOS: `sha256sum -c SHA256SUMS.txt --ignore-missing`; Windows PowerShell:
`Get-FileHash <archivo> -Algorithm SHA256` y comparar con la lista).

> [!NOTE]
> Los archivos de las releases no están firmados. La lista de sumas solo protege contra una descarga dañada.

## 2. Primera instalación (USB)

Para una placa nueva, una placa con otro firmware o una placa que ya no arranca.

**Navegador (Chrome/Edge)**: abrí [ESP Tool](https://espressif.github.io/esptool-js/), *Connect*, elegí el
puerto, agregá `<env>-full.bin` en la dirección `0x0` y presioná *Program*.

**Línea de comandos**:

```bash
pip install esptool
esptool.py write_flash 0x0 esp32-sh1106-full.bin
```

**Flash Download Tool de Espressif** (Windows): un solo archivo, `<env>-full.bin`, en `0x0`.

Si el puerto no responde, mantené presionado el botón **BOOT** (GPIO0 a GND en placas ESP32) mientras se
conecta.

La configuración guardada en la placa se conserva, porque vive en el sistema de archivos
(`/default.cfg` en LittleFS) y la imagen completa no pisa esa partición. Para empezar de cero, borrá
primero:

```bash
esptool.py erase_flash
esptool.py write_flash 0x0 esp32-sh1106-full.bin
```

## 3. Comprobá que arranca

Después del reset la placa muestra una cuenta regresiva de 3 segundos (OLED o LEDs de estado). A 115200
baudios el puerto serie imprime `Start ESP32APRS_Audio V1.8` y
`Push BOOT after 3 sec for Factory Default config.`

Después seguí con [Configuración inicial](ES-Configuracion-Inicial).

## 4. Actualizaciones posteriores

Desde la página web: **About → Firmware update**, elegí `<env>-update.bin`, *Upload and install*. La
configuración se conserva. Ver [Actualizaciones OTA](ES-Actualizaciones-OTA) para el comportamiento de
rollback.

## Si venís del firmware original (nakhonthai V1.8)

El fork mantiene el mismo esquema de flash y el mismo archivo de configuración, así que podés actualizar
desde la página de actualización del firmware original con `<env>-update.bin` y conservar tu
configuración. Las opciones que no existían en el original (objetos, KISS sobre TCP, reglas Internet → RF,
...) arrancan con sus valores por defecto. Los marcadores a las páginas web viejas ya no funcionan: abrí
`http://<dirección de la estación>/`.

Para volver al firmware original, instalá su `.bin` de la misma forma. La configuración queda; las opciones
agregadas por este fork se ignoran.

## Restablecer valores de fábrica

| Método | Efecto |
|---|---|
| **System → Factory reset** (web, escribir `RESET`) | Escribe los valores por defecto en `/default.cfg` y reinicia. Permanente. |
| Mantener **BOOT** al final de la cuenta regresiva de 3 s al encender | Carga los valores por defecto **en memoria** para esa ejecución; se escriben en la flash solo cuando después se guarda alguna opción. Sin guardar, el próximo reinicio vuelve a cargar el archivo guardado. |
| `esptool.py erase_flash` + reinstalar | Borra todo (configuración, archivos, estado OTA). |

Fuentes: `src/webapi.cpp` `apiFactory()`, `src/main.cpp` `setup()`.

## Páginas relacionadas

[Hardware soportado](ES-Hardware-Soportado) · [Configuración inicial](ES-Configuracion-Inicial) ·
[Actualizaciones OTA](ES-Actualizaciones-OTA) · [Compilar desde el código](ES-Compilar-desde-el-Codigo)
