[English](EN-Architecture) | **Español**

# Arquitectura y diseño interno

Para desarrolladores y usuarios avanzados. Todo sale del código fuente; se indican archivos y funciones
para poder seguirlo.

## Capas de software

| Capa | Contenido |
|---|---|
| Framework | Core de Arduino sobre ESP-IDF (plataformas pioarduino 53.03.13 / 55.03.39), FreeRTOS |
| Librería del módem | `lib/LibAPRS_ESP32/`: `AFSK.cpp` (ADC/DAC, ISRs, PTT), `modem.cpp` (demoduladores, de vp-digi), `AX25.cpp` (HDLC, buffers de tramas, máquina de estados de TX), `fx25.cpp` + `lib/lwfec` (Reed-Solomon), `KISS.cpp` |
| Lógica de la estación | `src/main.cpp` (tareas, balizas, procesamiento de RX, pantalla), `src/igate.cpp`, `src/digirepeater.cpp`, `src/inet2rf.cpp`, `src/objects.cpp`, `src/message.cpp`, `src/weather.cpp`, `src/sensor.cpp`, `src/rfecho.cpp`, `src/kisstcp.cpp` |
| Confiabilidad | `src/supervisor.cpp`, `fullResetIfPartial()` en `src/main.cpp`, `src/config.cpp` (guardado atómico) |
| Web | `src/webservice.cpp` (servidor, subida de firmware), `src/webapi.cpp` (API JSON), `src/webfeed.cpp` (buffers circulares para las páginas en vivo), `web/` (app estática), `lib/AsyncTCP` + `lib/ESPAsyncWebServer-esphome` (incluidas en el repo) |
| Almacenamiento | LittleFS (`/default.cfg`, `.bak`), NVS (`Preferences`: motivo del supervisor, causa de arranque) |
| Otros | `src/handleATCommand.cpp` (comandos AT), `src/wireguard_vpn.cpp`, `src/parse_aprs.cpp` (parser APRS) |

## Arquitectura del firmware

```mermaid
flowchart TB
    subgraph ISR["Interrupciones"]
        ADCISR["ISR de muestreo del ADC<br/>→ buffer circular"]
        DACISR["ISR del timer del DAC<br/>→ tonos sigma-delta"]
    end
    subgraph CORE_RT["Tareas de tiempo real"]
        POLL["taskAPRSPoll (prio 11)<br/>AFSK_Poll: demodula, HDLC, FX.25"]
        APRS["taskAPRS (prio 2)<br/>tramas RX → iGate / digi / KISS<br/>balizas, WX, TLM, objetos, mensajes<br/>cola de TX, tiempo máximo de PTT"]
    end
    subgraph CORE_NET["Red e interfaz"]
        NET["taskNetwork (prio 1)<br/>WiFi, PPPoS, NTP, VPN<br/>lectura/escritura APRS-IS, KISS TCP"]
        WEBT["async_tcp (librería)<br/>servidor web + API JSON"]
        LOOP["loop() de Arduino<br/>OLED, botón BOOT, reinicio automático"]
    end
    subgraph OPT["Tareas opcionales (se crean al arrancar si están habilitadas)"]
        GPS["taskGPS (prio 4)"]
        SER["taskSerial (prio 5)<br/>TNC externo, AT por UART"]
        SEN["taskSensor (prio 6)"]
        RSSI["rfRssi (prio 1)"]
    end
    SUP["taskSupervisor (prio 12)"]
    CFG[("LittleFS /default.cfg<br/>NVS")]

    ADCISR --> POLL --> APRS
    APRS --> DACISR
    APRS <--> NET
    NET <--> INTERNET(("APRS-IS / LAN"))
    WEBT <--> CFG
    WEBT -. "lee buffers circulares" .-> APRS
    GPS --> APRS
    SEN --> APRS
    SER <--> APRS
    SUP -. "vigila" .-> POLL & APRS & NET & LOOP
```

## Tareas

Se crean en `setup()` (`src/main.cpp`) y `supervisorStart()`. Los tamaños de pila están en bytes.

| Tarea | Prioridad | Núcleo (chips de dos núcleos) | Pila | Supervisada | Función |
|---|---|---|---|---|---|
| `taskAPRSPoll` | 11 | 1 | 4096 | Sí (30 s) | Demodulador: `AFSK_Poll()` |
| `taskAPRS` | 2 | 1 | 8192 | Sí (60 s) | Procesamiento de paquetes, balizas, TX |
| `taskNetwork` | 1 | 1 | 12000 (6200 en un núcleo) | Sí (300 s) | WiFi, APRS-IS, NTP, VPN, PPPoS, KISS TCP |
| `loop()` (Arduino) | 1 | 1 | por defecto | Sí (60 s) | Pantalla, botón |
| `taskSupervisor` | 12 | 0 | 3072 | Task watchdog | Controles de salud, confirmación OTA |
| `taskGPS` | 4 | 0 | 4096 | No | Interpretación NMEA (si GNSS está habilitado) |
| `taskSerial` | 5 | 0 | 6144 | No | TNC externo, AT por UART (si External TNC está habilitado) |
| `taskSensor` | 6 | 0 | 4096 | No | Sensores (si hay un lugar habilitado) |
| `rfRssi` | 1 | cualquiera | 3072 | No | Lectura de RSSI del SA868 |
| `mainDisplay` | 1 | 1 | 8192 | No | Solo GUI de la T-TWR |

En chips de un solo núcleo (ESP32-C3, C6) todo corre en el núcleo 0.

## Reglas que lo mantienen estable

- **Solo `async_tcp` toca las conexiones web.** Las demás tareas nunca envían por el servidor web; las
  páginas en vivo leen datos de buffers circulares (`src/webfeed.cpp`) mediante la API. Esto surgió de un
  reinicio por watchdog visto con un dashboard abierto.
- **Solo `taskNetwork` toca los sockets TCP de APRS-IS y KISS.** `taskAPRS` le pasa las tramas por colas;
  el cliente APRS-IS está protegido por un mutex recursivo (`aprsIsLock()`), con 2 s de espera máxima para
  los envíos.
- **Las ISR no hacen E/S.** La ISR del DAC pone una bandera `pttOff`; `taskAPRS` libera el PTT (la escritura
  del NeoPixel no es segura desde una ISR).
- **Las listas compartidas** (últimos escuchados, cola de TX, mensajes) se protegen con `psramLock()`.
- **Tiempo de 64 bits** (`millis64()`) para los intervalos, así el desborde de `millis()` a los 49,7 días no
  importa.

## Flujo de paquetes

```mermaid
flowchart LR
    RF["RF"] --> DEM["Demodulador"] --> RXB["Buffer de tramas RX"] --> TA["taskAPRS"]
    TA --> IG["igateProcess()"] --> ISQ["aprsIsSendLine()"] --> ISNET["APRS-IS"]
    TA --> DG["digiProcess()"] --> TXQ["Cola de TX<br/>pkgTxPush()"]
    TA --> KQ["Cola KISS"] --> NETT["taskNetwork"] --> KC["Cliente KISS TCP"]
    ISNET --> NETT --> I2R["inet2rfLine()"] --> TXQ
    BCN["Balizas, WX, TLM,<br/>objetos, mensajes"] --> TXQ
    BCN --> ISQ
    TXQ --> SEND["pkgTxSend()"] --> MODTX["TX AX.25/FX.25"] --> RF
```

## GPS, sensores y telemetría

```mermaid
flowchart LR
    NMEA["GNSS (UART/TCP)"] --> TG["taskGPS<br/>TinyGPS++"] --> GPSOBJ["objeto gps<br/>posición, velocidad, rumbo"]
    GPSOBJ --> SB["smartbeacon()"] --> TRK["Baliza del tracker"]
    GPSOBJ --> POSR["Posición de iGate / Digi / WX<br/>(Location = GPS)"]
    BUS["I2C / 1-Wire / ADC /<br/>contadores / Modbus"] --> TS["taskSensor"] --> SENV["sen[] muestra + promedio"]
    SENV --> WXR["wx_report()"]
    SENV --> B91["Telemetría por rol (base91)"]
    CNT["contadores status"] --> T0["Telemetría del sistema T#"]
```

## Secuencia de arranque

1. `fullResetIfPartial()`: un reinicio parcial se convierte en un reset completo por watchdog RTC (salvo
   que una imagen OTA nueva esté a prueba).
2. Reserva de listas (en PSRAM si hay), montaje de LittleFS, carga de `/default.cfg` (respaldo `.bak`,
   después valores por defecto).
3. Bus I2C y escaneo (para Diagnostics), pantalla de inicio con cuenta regresiva de 3 segundos; BOOT
   presionado al final → valores por defecto en memoria.
4. UARTs, Modbus, módulo de radio (`RF_MODULE()`), tarea de RSSI.
5. Creación de tareas (red, poll, APRS, GPS/serie/sensores opcionales), después `supervisorStart()`.

## Presupuesto de memoria

| Compilación | Últimos escuchados | Cola de TX | Lista de telemetría |
|---|---|---|---|
| Con PSRAM | 30 | 10 | 100 |
| Sin PSRAM | 20 | 5 | 5 |

Los recursos web se sirven comprimidos con gzip desde la flash; el firmware nunca arma HTML.

## Páginas relacionadas

[Desarrollo](ES-Desarrollo) · [Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad) ·
[Radio y módem](ES-Radio-y-Modem)
