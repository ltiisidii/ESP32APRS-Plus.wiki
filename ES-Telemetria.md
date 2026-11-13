[English](EN-Telemetry) | **Español**

# Telemetría

## Para qué sirve

La telemetría APRS envía números (5 canales analógicos) y estados encendido/apagado (8 bits) con sus
nombres, unidades y ecuaciones de escala. Este firmware tiene dos tipos:

| Tipo | Página | Contenido | Formato |
|---|---|---|---|
| **Telemetría del sistema** | Telemetry | Contadores de la estación y estado de los modos | Paquetes `T#` separados + mensajes `PARM`/`UNIT`/`EQNS`/`BITS` |
| **Telemetría de sensores por rol** | iGate, Digipeater, Tracker (sección Telemetry) | Hasta 5 valores de sensores | Comprimida (base91) dentro de la baliza de posición del rol |

## Telemetría del sistema

### Opciones (página Telemetry)

| Campo | Clave | Por defecto | Notas |
|---|---|---|---|
| Enable | `tlmEn` | Apagado | |
| Callsign / SSID | `tlmMycall` / `tlmSSID` | NOCALL / 0 | |
| PATH | `tlmPath` | OFF (directo) | Tráfico de baja prioridad: directo o WIDE2-1 como máximo |
| Comment | `tlmComment` | `SYSTEM STATUS` | |
| Info interval | `tlmInfoInv` | 3600 s | Nombres de parámetros, unidades, ecuaciones, bits |
| Data interval | `tlmDataInv` | 600 s | Paquetes `T#` |
| Send to RF / Internet | `tlmTx2rf` / `tlmTx2inet` | Encendido / Encendido | |

### Canales

| Canal | Fuente por defecto | Nombre / unidad por defecto |
|---|---|---|
| A1 | RF2INET | `RF->INET` / Pkts |
| A2 | INET2RF | `INET->RF` / Pkts |
| A3 | DIGI | `Repeater` / Pkts |
| A4 | All Count | `AllCount` / Pkts |
| A5 | All Drop | `AllDrop` / Pkts |
| B1–B8 | IGATE mode, DIGI mode, WEATHER mode, SAT status, INET status, VPN status, GSM status, FX.25 status | `IGATE`, `DIGI`, `WX`, `SAT`, `INET`, `VPN`, `4G`, `FX.25` |

Fuentes analógicas disponibles: NONE, All Count, RF2INET, INET2RF, DIGI, All Drop. Los contadores son la
cantidad de paquetes **desde el paquete de datos anterior**. Cada canal analógico tiene una ecuación
`a·v² + b·v + c` (por defecto 0, 1, 0). **Active HIGH** fija el sentido `BITS` de cada canal digital.

Fuente: `src/main.cpp` `sendTelemetry_0()`, `getState()`, `getBits()`; `include/webservice.h`
`SYSTEM_NAME`, `SYSTEM_BITS_NAME`.

## Telemetría de sensores por rol

En las páginas iGate, Digipeater y Tracker, la sección **Telemetry** asigna hasta 5 sensores
(SENSOR#1–#10 de la página Sensors) a los canales A1–A5:

| Campo | Significado |
|---|---|
| Interval | En **paquetes**: 0 = no enviar, 1 = con cada baliza de posición, N = cada N balizas |
| Sensor | Qué lugar de sensor alimenta el canal |
| Name / Unit | Texto `PARM` / `UNIT` (9 / 7 caracteres) |
| Precision | Decimales que se conservan; cambiarlo pone `b = 1/10^precisión` |
| Offset | Se suma antes de escalar; cambiarlo pone `c = −offset` |
| a, b, c | Ecuación que se envía en `EQNS` |

El valor enviado es `(muestra + offset) × 10^precisión`, limitado a 0–8280, codificado en base91 y
agregado al comentario de posición. Los mensajes `PARM`/`UNIT`/`EQNS` se reenvían cada 100 secuencias de
telemetría.

```mermaid
flowchart LR
    SEN["Lugar de sensor<br/>(muestra)"] --> SC["(valor + offset) × 10^precisión<br/>limitado a 0..8280"]
    SC --> B91["telemetry_base91()"]
    B91 --> POS["Comentario de la baliza de posición<br/>(cada N balizas)"]
    POS --> OUT["RF / APRS-IS"]
    CNT["Contadores de la estación<br/>RX, digi, pasados, descartes"] --> T0["sendTelemetry_0()<br/>T#seq,A1..A5,B1..B8"]
    T0 --> OUT
    DEF["PARM / UNIT / EQNS / BITS"] --> OUT
```

## Ejemplo: telemetría del sistema solo por Internet

| Campo | Valor |
|---|---|
| Enable | Encendido |
| Callsign / SSID | el indicativo de tu iGate / el mismo SSID del iGate |
| Send to RF / Internet | Apagado / Encendido |
| Data interval / Info interval | 600 s / 3600 s |

## Limitaciones

- Los contadores se guardan en memoria; un reset completo los vuelve a empezar.
- La telemetría por rol solo se envía junto con la baliza de posición de ese rol.

## Páginas relacionadas

[Meteorología y sensores](ES-Meteorologia-y-Sensores) · [iGate APRS](ES-APRS-iGate) · [Tracker y GPS](ES-Tracker-y-GPS)
