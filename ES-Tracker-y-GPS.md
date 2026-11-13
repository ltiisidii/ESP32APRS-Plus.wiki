[English](EN-Tracker-and-GPS) | **Español**

# Tracker APRS y GPS

## Para qué sirve

El rol de tracker envía la posición de esta estación: desde un receptor GNSS (estación móvil) o una
posición fija. Con **SmartBeaconing** la frecuencia de envío sigue la velocidad y los giros. El receptor
GNSS también puede dar la posición de los roles iGate, digipeater y meteorología (*Location: GPS* en sus
páginas).

## Requisitos

- Para GPS: un receptor NMEA en una UART, o un flujo NMEA por TCP. La LilyGO T-TWR Plus trae uno (UART1,
  habilitada por defecto en esa compilación).
- Una radio que pueda transmitir si las posiciones van a RF.

## Configuración del GNSS (Modules → GNSS)

| Campo | Clave | Por defecto | Notas |
|---|---|---|---|
| Enable | `gnssEn` | Apagado (T-TWR: encendido) | Inicia `taskGPS` al arrancar (reiniciar después de cambiarlo) |
| Port | `gnssCH` | NONE (T-TWR: UART1) | NONE, UART0, UART1, UART2, TCP |
| AT command | `gnssAT` | vacío | Se envía al receptor al arrancar |
| TCP host / port | `gnssTCPHost` / `gnssTCPPort` | 192.168.0.1 / 8080 | Para el puerto TCP: la estación se conecta a este servidor NMEA |

Habilitá la UART en **Modules → UARTx** (pines y velocidad). En placas ESP32 con módulo de RF, la UART1 es
el puerto del módulo: usá la **UART2** para el GPS (en la ESP32DR SA868, su conector de 4 pines).

El NMEA se interpreta con TinyGPS++ (`src/main.cpp` `taskGPS()`). La página **GPS** muestra el fix, los
satélites, el HDOP y las sentencias crudas.

## Opciones del tracker (página Tracker)

| Sección | Campo | Clave | Por defecto |
|---|---|---|---|
| Station | Enable | `trkEn` | Apagado |
| | Callsign / SSID | `trkMycall` / `trkSSID` | NOCALL / 7 (la página recomienda -9) |
| | Item/Object name | `trkItem` | vacío |
| | Symbol | `trkSymbol` | `/[` |
| | PATH | `trkPath` | WIDE1-1,WIDE2-1 |
| Text | Comment, Status text, Status interval | `trkComment`, `trkStatus`, `trkSTSIntv` | -, URL del proyecto, 1800 s |
| Position | Interval | `trkINV` | 600 s |
| | Location | `trkGPS` | Fixed |
| | Send to RF / Send to Internet | `trkPos2rf` / `trkPos2inet` | Encendido / Apagado |
| | Latitude, Longitude, Altitude | `trkLAT`, `trkLON`, `trkALT` | de relleno, 0 |
| | Time stamp | `trkTime` | Apagado |
| | Compressed | `trkCompress` | Encendido |
| | Mic-E type | `trkMicEType` | Off Duty — se usa con compresión encendida y sin ítem/objeto ni time stamp |
| | Telemetry | `trkLog` | Encendido |
| | Altitude | `trkOptAlt` | Encendido |
| | Audio request | `trkOptRSSI` | Apagado — ver abajo |
| Smart beacon | Enable | `trkSmart` | Encendido |
| | Moving / Stopped symbol | `trkSymbolMove` / `trkSymbolStop` | `/>` / `\>` |
| | High speed | `trkHSpeed` | 120 km/h |
| | Low speed | `trkLSpeed` | 5 km/h |
| | Slow interval | `trkSlowInv` | 600 s |
| | Max interval | `trkMaxInv` | 30 s |
| | Min interval | `trkMinInv` | 5 s |
| | Min angle | `trkMinDir` | 25° |
| Telemetry | 5 canales de sensores | `trkTlm*` | Apagado |

### SmartBeaconing tal como está implementado

Según `smartbeacon()` en `src/main.cpp`:

| Condición | Intervalo de baliza |
|---|---|
| Velocidad ≥ High speed | Max interval |
| Velocidad ≤ Low speed | Slow interval |
| Entre ambas | `trkINV × High speed / velocidad`, mínimo 5 s, máximo Max interval |
| Cambio de rumbo > Min angle (en movimiento) | Baliza inmediata, si pasó más de Min interval |

> [!NOTE]
> Estas son las unidades que muestra la página web. Los valores por defecto (`Max interval` 30 s,
> `Min interval` 5 s) son muy cortos para APRS en VHF; elegí valores adecuados para tu red local.

### Audio request

Con **Audio request** encendido, el tracker agrega ` ?AULVL` a su comentario. Una estación con este
firmware que escucha el paquete lo reemplaza por `[Audio:<nivel>dBV]` (el nivel con que lo recibió) antes
de pasarlo a Internet. En aprs.fi se ve entonces con qué fuerza te escuchó cada iGate. Fuente:
`src/main.cpp` `taskAPRS()`.

### Baliza manual

En compilaciones con OLED, una pulsación larga (> 2 s) de **BOOT** en la pantalla de estadísticas envía la
posición del tracker en ese momento (solo con el tracker habilitado). En la pantalla de GPS, la pulsación
larga cambia el modo de visualización del GPS.

## Ejemplo: tracker de auto con GPS en UART2

| Página | Campo | Valor |
|---|---|---|
| Modules → UART2 | Enable, RX GPIO, TX GPIO, Baudrate | Encendido, tus pines, 9600 |
| Modules → GNSS | Enable, Port | Encendido, UART2 |
| Tracker | Enable, Callsign, SSID | Encendido, tu indicativo, -9 |
| Tracker | Location, Send to RF | GPS, Encendido |
| Tracker | PATH | WIDE1-1,WIDE2-1 |
| Tracker → Smart beacon | Enable, High speed, Low speed, Slow interval | Encendido, 90 km/h, 5 km/h, 1800 s |

Reiniciá después de cambiar la configuración de GNSS o UART.

## Limitaciones

- La tarea de GPS solo se inicia al arrancar cuando GNSS está habilitado.
- Una sola fuente GNSS a la vez.
- Módems `PPPoS` con GNSS integrado: la opción *Modem GNSS* existe en la configuración de PPPoS; no se
  verificó para esta wiki.

## Páginas relacionadas

[Telemetría](ES-Telemetria) · [Cableado del hardware](ES-Cableado-de-Hardware) · [Fundamentos de APRS](ES-Fundamentos-de-APRS)
