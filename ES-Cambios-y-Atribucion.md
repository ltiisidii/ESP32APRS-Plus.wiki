[English](EN-Changelog-and-Attribution) | **Español**

# Cambios y atribución al proyecto original

## Origen

| | |
|---|---|
| Proyecto original | [nakhonthai/ESP32APRS_Audio](https://github.com/nakhonthai/ESP32APRS_Audio) |
| Autor original | Somkiat Nakhonthai, **HS5TQA** (Atten), Bangkok, Tailandia |
| Fork | [ltiisidii/ESP32APRS_Audio](https://github.com/ltiisidii/ESP32APRS_Audio), mantenido por Jonatan, **LU6EWB** |
| Base del fork | Firmware original **V1.8**, commit `9a41b72` (2026-07-12); primer commit del fork 2026-10-08 |
| Licencia | GNU General Public License v3 (sin cambios) |

El firmware original, los diseños de hardware ESP32DR (`doc/`, `image/`) y la idea del proyecto son obra
de HS5TQA. Los créditos, enlaces y la página de donaciones del autor original se conservan en el README y en
la página About del firmware. Para apoyar al autor original:
[GitHub Sponsors](https://github.com/sponsors/nakhonthai).

## Créditos

| Componente | Autor / proyecto | Se usa para |
|---|---|---|
| ESP32APRS_Audio (original) | HS5TQA | Firmware y hardware |
| [vp-digi](https://github.com/sq8vps/vp-digi) | SQ8VPS | Código del módem, AX.25 y FX.25 (`lib/LibAPRS_ESP32`) |
| [ESP32TNC](https://github.com/amedes/ESP32TNC) | amedes | Acreditado por el proyecto original |
| [LibAPRS](https://github.com/markqvist/LibAPRS) | markqvist | Acreditado por el proyecto original |
| Librerías incluidas en `lib/` | Adafruit GFX/SSD1306, AsyncTCP, ESPAsyncWebServer (esphome), LittleFS_esp32, esp_wireguard, lwfec, ESP32Ping, ESPCPUTemp, MenuSystem, OneWire, TimeLib, Queue | Cada una conserva su archivo de licencia en su carpeta |
| Dependencias de PlatformIO | TinyGPSPlus, ArduinoJson, Adafruit NeoPixel / BME280 / BMP280 / Si7021 / CCS811, arduino-sht, ModbusMaster, EspSoftwareSerial, base64, NimBLE-Arduino, Adafruit_ESP32_SH1106, XPowersLib, Ai Esp32 Rotary Encoder, QRCode | Declaradas en `platformio.ini` |

## Comparación con el original

Lo que cambió el fork respecto del V1.8 original (según la sección "Changes in this fork" del README y los
pull requests #1–#64 del fork):

| Área | V1.8 original | Este fork |
|---|---|---|
| Funcionamiento desatendido | Sin supervisión | Supervisor de tareas (tareas trabadas, audio RX detenido, heap fragmentado), con motivo guardado y visible |
| Actualización de firmware | Imagen marcada válida al arrancar | Confirmada tras 2 min funcionando bien, si no rollback automático; las subidas cortadas se abortan limpiamente |
| Reinicio de la placa SA868 | La radio podía quedar sorda tras un reinicio por software | Reset completo por watchdog RTC al arrancar |
| Guardado de configuración | Archivo reescrito en el lugar | Guardado atómico con verificación `.tmp` y respaldo `.bak` |
| PTT | Podía quedar activado | Tiempo máximo de PTT |
| Timers | El desborde de `millis()` a los 49,7 días inundaba balizas/telemetría | Timers de 64 bits |
| Interfaz web | Páginas generadas por el servidor con jQuery | App offline de una sola página + API JSON, con todas las opciones; aviso de sesión vencida; protección de memoria |
| Servidor web | Se caía con ráfagas | AsyncTCP incluido con controles, cola más grande, límite de clientes; solo `async_tcp` toca las conexiones |
| APRS-IS | Fragmentación del heap con filtros de mucho tráfico; reconexiones sin registro | Buffer de línea fijo; historial de reconexiones en Diagnostics; sin posición extra al reconectar |
| Digipeater | Repetía RELAY/GATE/ECHO/WIDE; sin supresión de duplicados | Reglas New-N, WIDEn-N trazable, supresión de duplicados de 30 s |
| Paths predefinidos | Alias viejos | Paths New-N con uno recomendado por página; los obsoletos se ocultan |
| Internet → RF | Pasaba por tipo | Reglas de escuchado en RF, límite por minuto, prueba solo-log, formato de terceros limpio |
| iGate | Hash de duplicados débil, CR/LF pasaban a APRS-IS | Hash FNV-1a de 64 bits del paquete completo; CR/LF eliminados |
| Estadísticas | Las subidas a Internet contaban como TX de radio | TX de radio e Internet contados por separado; contadores FX.25 |
| Funciones nuevas | — | Objetos APRS, KISS sobre TCP, página Diagnostics, eco RF propio, carrusel OLED, RSSI y medidor de nivel RX del SA868, configuración del SA868 verificada, temperatura de CPU con estimación del aire |
| Botón BOOT | La pulsación larga podía apagar la estación | Reinicia en su lugar; WiFi apagado solo 10 minutos |
| PTT en GPIO32 del ESP32 | También convertía GPIO0 (BOOT) en salida en BAJO | `pinMode()` protegido |
| Valores por defecto | Servidores y opciones específicos de Tailandia | Neutros (`rotate.aprs2.net`, `pool.ntp.org`, nombre de AP genérico) |
| Código y compilación | Comentarios en varios idiomas, plataforma sin fijar | Comentarios en inglés, plataformas fijadas, CI que compila 13 entornos, releases en borrador |
| Pruebas | — | Tests de host con sanitizers, interoperabilidad con Dire Wolf, resultados WA8LMF, plan de pruebas en hardware |

Sin cambios: el mismo esquema de flash y el mismo archivo de configuración, así que cualquiera de los dos
firmwares se puede instalar sobre el otro.

## Versiones del fork

| Versión | Lo principal |
|---|---|
| **1.8b** | Primera versión: trabajo de estabilidad, interfaz web nueva, objetos, soporte SA868 |
| **1.8c** | El SA868 recibe después de actualizar y reiniciar; corregida la fragmentación del heap por APRS-IS; botón BOOT seguro; TX de radio e Internet contados por separado |
| **1.8d** | KISS sobre TCP (apagado por defecto, solo RX salvo que se permita TX); reglas Internet → RF con prueba solo-log; contador FX.25; las subidas del iGate ya no cuentan como TX de radio; correcciones en la columna de path y en la página About |

### Incorporado después de 1.8d (todavía sin release)

| PR | Cambio |
|---|---|
| #57 | La telemetría se envía una vez, no dos |
| #58 | Internet → RF nunca vuelve a envolver un paquete de terceros; el log muestra el paquete |
| #59 | Página Diagnostics: arranque y salud, log de configuración del módulo, decisiones Internet → RF, KISS sobre TCP; escaneo del bus I2C |
| #60 | Baliza de estado separada al menos 60 s de la baliza de posición |
| #61 | Reconexiones de APRS-IS en Diagnostics, sin posición extra al reconectar, una OTA cortada ya no deja RX sordo |
| #62 | Diagnostics: eco RF propio |
| #63 | PATH: paths New-N, uno recomendado por página; el digipeater ya no repite alias obsoletos |
| #64 | Temperatura de CPU en el ESP32 clásico con corrección para la temperatura del aire |

El historial completo está en el log de Git y en los pull requests del repositorio.

## Páginas relacionadas

[Descripción general](ES-Descripcion-General) · [Estado de la documentación](ES-Estado-de-la-Documentacion) ·
[Desarrollo](ES-Desarrollo)
