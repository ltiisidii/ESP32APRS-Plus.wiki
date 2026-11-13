[English](EN-Features) | **Español**

# Funciones y capacidades

Este es el inventario verificado de funciones. Cada fila se comprobó en el código fuente; la columna
**Fuente** dice dónde. **Estado** significa:

- **Implementada**: presente y conectada al firmware (leída en el código).
- **Con tests**: además cubierta por los tests automáticos en PC de `test/host/` (corren en CI).
- **Limitada**: presente, con una restricción descrita en las notas.
- **No compilada**: el código existe pero ningún firmware publicado lo compila.

La validación en hardware (lo confirmado en una placa real) está en
[Estado de la documentación](ES-Estado-de-la-Documentacion).

## Radio y módem

| Función | Estado | Notas | Fuente |
|---|---|---|---|
| AFSK 1200 bd Bell 202 (APRS en VHF) | Con tests | Módem por defecto | `lib/LibAPRS_ESP32/modem.cpp`, `AFSK.cpp` `afskSetModem()` |
| AFSK 300 bd Bell 103 (HF) | Con tests | | ídem |
| AFSK 1200 bd V.23 | Con tests | | ídem |
| GFSK 9600 bd G3RUH | Limitada | Solo se ofrece en compilaciones ESP32-S3 (`apiMeta()` lista 4 módems solo en S3) | `src/webapi.cpp`, `modem.cpp` |
| FX.25 (AX.25 con FEC Reed-Solomon) | Con tests | Modos NONE / RX / RX+TX; por defecto RX+TX; interoperabilidad comprobada con Dire Wolf | `lib/LibAPRS_ESP32/fx25.cpp`, `AX25.cpp` |
| Detección de canal ocupado (DCD) antes de transmitir | Implementada | Espera canal libre; tras 8 reintentos transmite igual | `AX25.cpp` `Ax25TransmitCheck()` |
| Tiempo máximo de PTT | Implementada | Fuerza RX si una transmisión no termina | `src/main.cpp` `taskAPRS()`, `AX25.cpp` `Ax25TxTimeoutMs()` |
| Medidor de nivel de audio (dBV) | Implementada | Terminal TNC2 y lista de últimos escuchados | `web/app.js`, `src/main.cpp` |
| Control de módulos SA818/SA868 y SR_FRS | Implementada | Frecuencia, CTCSS, squelch, volumen, potencia, ancho por UART; cada comando se verifica y reintenta | `src/main.cpp` `RF_MODULE_locked()`, `sa868Cmd()` |
| RSSI del módulo (piso de ruido) | Implementada | SA868, cada 5 s, se puede apagar | `src/main.cpp` `rfRssiTask()` |

## Funciones APRS

| Función | Estado | Notas | Fuente |
|---|---|---|---|
| iGate RF → APRS-IS | Implementada | Filtro de duplicados (30 s), filtrado RFONLY/NOGATE/TCPIP/qA, armado de `qAR` / `qAO` | `src/igate.cpp` `igateProcess()` |
| iGate APRS-IS → RF | Implementada | Apagado por defecto; solo mensajes por defecto; reglas de escuchado en RF; límite por minuto; modo de prueba solo-log | `src/inet2rf.cpp` |
| Digipeater | Con tests | WIDEn-N (trazable), TRACEn-N, RFONLY, indicativo propio, SSID de destino; supresión de duplicados de 30 s | `src/digirepeater.cpp` |
| Digipeater automático mientras APRS-IS está caído | Implementada | `digiAuto` | `src/main.cpp` |
| Tracker con SmartBeaconing | Implementada | Posición fija o GPS; comprimida, Mic-E | `src/main.cpp` `smartbeacon()`, `trk_gps_postion()` |
| Informes meteorológicos | Implementada | Valores tomados de la página Sensors | `src/main.cpp` `wx_report()`, `src/weather.cpp` |
| Telemetría del sistema | Implementada | 5 canales analógicos + 8 digitales | `src/main.cpp` `sendTelemetry_0()` |
| Telemetría de sensores por rol | Implementada | iGate, Digi, Tracker: 5 canales cada uno | `src/main.cpp` `sendTelemetry_*()` |
| Objetos APRS (hasta 5) | Implementada | Esquema de repeticiones decrecientes, kill, vencimiento | `src/objects.cpp` |
| Mensajes APRS (enviar/recibir, ack, reintentos) | Implementada | Página web; cifrado AES opcional (ver nota legal en [Seguridad](ES-Seguridad-y-Confiabilidad)) | `src/message.cpp` |
| Balizas de estado | Con tests | Separadas al menos 60 s de la baliza de posición | `include/beacon_gap.h` |
| Detección del eco propio por RF | Con tests | Muestra cuándo un digipeater repitió un paquete de esta estación | `include/rfecho.h`, `src/rfecho.cpp` |
| Paths predefinidos New-N | Implementada | WIDE2-1, WIDE2-2, WIDE1-1,WIDE2-1, WIDE1-1,WIDE2-2; los obsoletos se ocultan | `src/main.cpp` `getPath()`, `include/webservice.h` |

## Conectividad

| Función | Estado | Notas | Fuente |
|---|---|---|---|
| WiFi punto de acceso + cliente (hasta 5 redes) | Implementada | Por defecto AP+STA | `src/main.cpp` `taskNetwork()`, `wifiConnection()` |
| Cliente APRS-IS | Implementada | Passcode calculado a partir del indicativo; reconexión; 120 s sin datos = reconectar | `src/main.cpp` `APRSConnect()` |
| Hora por NTP | Implementada | Por defecto `pool.ntp.org` | `src/main.cpp` `taskNetwork()` |
| KISS sobre TCP | Implementada | Apagado por defecto; solo RX salvo "Allow TX"; sin contraseña | `src/kisstcp.cpp` |
| TNC externo por UART (KISS / TNC2 / Yaesu) | Implementada | | `src/main.cpp` `taskSerial()` |
| Bluetooth LE (servicio Nordic UART) | Limitada | Compilado (`-DBLUETOOTH`) en las compilaciones ESP32-S3 y `esp32c3-NOOTA`; `esp32-NOOTA` también lo define, pero en el ESP32 clásico la inicialización no hace nada | `src/main.cpp` `bluetooth_init()` |
| PPPoS (módem celular) | Implementada | Compilaciones con `-DPPPOS` | `src/main.cpp` `PPPOS_Start()` |
| VPN WireGuard | Implementada | | `src/wireguard_vpn.cpp` |
| GNSS por UART o TCP | Implementada | NMEA, TinyGPS++ | `src/main.cpp` `taskGPS()` |
| Interfaz de comandos AT | Implementada | Por UART, mensaje APRS, Bluetooth; cada canal apagado salvo que se habilite | `src/handleATCommand.cpp` |
| MQTT | No compilada | El código existe bajo `#ifdef MQTT`; ningún entorno define `MQTT` | `include/config.h`, `platformio.ini` |

## Interfaz web y administración

| Función | Estado | Notas | Fuente |
|---|---|---|---|
| Aplicación web offline de una sola página + API JSON | Con tests (API de configuración) | JS/CSS planos, comprimidos con gzip en la flash | `web/`, `src/webapi.cpp`, `tools/embed_web.py` |
| Login HTTP Basic | Implementada | Por defecto `admin`/`admin`; la subida de firmware `/update` **no** lo verifica | `src/webapi.cpp` `authOk()`, `src/webservice.cpp` |
| Actualización de firmware desde el navegador | Implementada | No en las compilaciones `*-NOOTA`; rollback si el firmware nuevo falla | `src/webservice.cpp`, `src/supervisor.cpp` |
| Página Diagnostics | Implementada | Causa de arranque, reinicios del supervisor, log de configuración del módulo, escaneo I2C, caídas de APRS-IS, eco RF, log Internet → RF, KISS | `web/diag.js`, `src/webapi.cpp` |
| Pantalla OLED (SH1106 / SSD1306) con carrusel | Implementada | 8 pantallas, saltea las que no aplican | `src/main.cpp` |
| Gestor de archivos (LittleFS) | Implementada | | `web/admin.js`, `src/webapi.cpp` |

## Confiabilidad

| Función | Estado | Notas | Fuente |
|---|---|---|---|
| Supervisor de tareas | Con tests | Reinicia ante una tarea trabada, audio RX detenido o heap fragmentado | `src/supervisor.cpp` |
| Confirmación de OTA a los 2 min + rollback | Implementada | | `src/supervisor.cpp` `otaConfirmIfPending()` |
| Reset completo tras un reinicio parcial | Implementada | Necesario para la placa SA868 | `src/main.cpp` `fullResetIfPartial()` |
| Guardado atómico de la configuración con respaldo | Con tests | Rotación `.tmp` → verificación → `.bak` | `src/config.cpp` `saveConfiguration()` |
| Protección de la API web con poca memoria | Implementada | HTTP 503 con menos de 70 KB libres | `src/webapi.cpp` |
| Reinicio periódico automático | Implementada | Apagado por defecto (`resetTimeout = 0`) | `src/main.cpp` `loop()` |

## No soportado

- Paquetes que contengan un byte NUL (0x00).
- Más de un canal de RF o módem a la vez.
- LoRa: `config.h` tiene constantes LoRa/SX12xx, pero este firmware no compila ningún driver de radio LoRa.
- OTA en línea desde un servidor: el código existe, pero `OTA_SERVER_URL` está vacío por defecto y queda
  deshabilitado.

## Páginas relacionadas

[Hardware soportado](ES-Hardware-Soportado) · [Referencia de configuración](ES-Referencia-de-Configuracion) ·
[Estado de la documentación](ES-Estado-de-la-Documentacion)
