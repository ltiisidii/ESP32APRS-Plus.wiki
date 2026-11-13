[English](EN-APRS-Digipeater) | **Español**

# Configuración del digipeater APRS

## Para qué sirve

Un digipeater (repetidor digital) retransmite paquetes APRS en la misma frecuencia para que lleguen más
lejos. Este firmware sigue el **paradigma New-N**: repite `WIDEn-N` e inserta su propio indicativo para
que el path sea trazable, y suprime duplicados.

## Requisitos

- Una radio con el PTT cableado y un nivel de transmisión correcto
  ([Cableado del hardware](ES-Cableado-de-Hardware), [Radio y módem](ES-Radio-y-Modem)).
- Un indicativo. Coordiná con tu red APRS local antes de poner en el aire un digipeater de gran cobertura.

## Opciones (página Digipeater)

| Sección | Campo | Clave | Por defecto | Notas |
|---|---|---|---|---|
| Station | Enable | `digiEn` | Apagado | |
| | Auto enable | `digiAuto` | Apagado | Digipeater activo solo mientras APRS-IS está desconectado |
| | Callsign / SSID | `digiMycall` / `digiSSID` | NOCALL / 3 | Indicativo que se inserta en los paths repetidos |
| | Symbol | `digiSymbol` | `A#` | |
| | PATH | `digiPath` | WIDE2-1 | Para la baliza propia del digipeater |
| Repeating | Repeat delay | `digiDelay` | 0 ms | 0 = sin demora adicional; cualquier otro valor = demora aleatoria de 0 hasta ese valor |
| | Repeat types | `digiFilter` | Todos los tipos APRS | Message, Status, Telemetry, Weather, Object, Item, Query, Buoy, Position |
| Text | Comment, Status text, Status interval | `digiComment`, `digiStatus`, `digiSTSIntv` | -, URL del proyecto, 1800 s | |
| Position | Beacon, Interval, Location, Send to RF/Internet, Lat/Lon/Alt, Time stamp | `digiBcn`, `digiINV`, `digiGPS`, `digiPos2rf`, `digiPos2inet`, ..., `digiTime` | Apagado, 600 s, Fixed, Encendido/Apagado | |
| PHG | PHG text | `digiPHG` | vacío | |
| Telemetry | 5 canales de sensores | `digiTlm*` | Apagado | |

El **TX time slot** de la página Radio (por defecto 2000 ms) se aplica a todas las transmisiones,
incluidas las repeticiones.

## Reglas del path

`digiProcess()` en `src/digirepeater.cpp` mira el primer campo del path todavía no usado (sin `*`):

| Primer campo no usado | Acción | Ejemplo (digipeater `LU1DIG-3`) |
|---|---|---|
| `WIDEn-N`, N > 1 | Decrementa N e inserta el indicativo propio antes (trazable) | `WIDE2-2` → `LU1DIG-3*,WIDE2-1` |
| `WIDEn-N`, N = 1 | Lo reemplaza por el indicativo propio, marcado como usado | `WIDE1-1` → `LU1DIG-3*` |
| `TRACEn-N` | Inserta el indicativo propio, decrementa N; en 0 lo reemplaza | `TRACE2-2` → `LU1DIG-3*,TRACE2-1` |
| `RFONLY` | Lo marca como usado y repite | |
| Indicativo y SSID propios | Lo marca como usado y repite **sin demora** | `LU1DIG-3` → `LU1DIG-3*` |
| `WIDE` simple, `RELAY`, `GATE`, `ECHO`, otro indicativo, cualquier otra cosa | No se repite | |

Si el path ya está lleno (8 campos), `WIDEn-N` solo se decrementa, sin insertar el indicativo.

Siempre se descartan: origen `NOCALL` o `MYCALL`, tramas con menos de 5 bytes de información, cualquier
campo del path que empiece con `qA` o `TCP`. También se procesa el digipeating por SSID de destino (SSID 1–7
en el destino); es obsoleto y casi no se usa.

> [!NOTE]
> El firmware no limita el valor N de `WIDEn-N` (un `WIDE7-7` se repite como cualquier otro).

## Supresión de duplicados

Trabajan dos mecanismos juntos:

1. **Repetido hace poco** (`digiIsDuplicate()` / `digiRemember()`): una tabla de 32 entradas con hashes
   FNV-1a de origen, destino y campo de información. Un paquete repetido en los últimos **30 s** no se
   vuelve a repetir, aunque llegue con otro path (repetido por un digipeater vecino).
2. **Todavía esperando en la cola de TX** (`pkgTxDuplicate()`): si esta estación está esperando para
   repetir un paquete (demora de repetición) y escucha el mismo paquete repetido por otra estación,
   descarta su copia pendiente.

```mermaid
flowchart TD
    RX["Paquete decodificado por RF"] --> ON{"¿digiEn, o digiAuto<br/>y APRS-IS caído?"}
    ON -- no --> N["No se repite"]
    ON -- sí --> TYPE{"¿Tipo dentro de<br/>Repeat types?"}
    TYPE -- no --> DROP["Contador de descartes"]
    TYPE -- sí --> PEND["pkgTxDuplicate():<br/>¿mismo paquete pendiente en la cola?<br/>→ cancela la copia pendiente"]
    PEND --> DUP{"¿Lo repetimos<br/>en los últimos 30 s?"}
    DUP -- sí --> N
    DUP -- no --> RULE["digiProcess(): reglas del path"]
    RULE -- "0: ninguna regla" --> N
    RULE -- "1: indicativo propio" --> NOW["Demora 0"]
    RULE -- "2: WIDEn-N / TRACEn-N / RFONLY" --> DLY["Demora 0, o random(digiDelay)"]
    NOW --> REM["digiRemember()<br/>contador Digi"]
    DLY --> REM
    REM --> Q["pkgTxPush(..., RF_CHANNEL)"]
    Q --> TX["TX: time slot, DCD, PTT"]
```

## Ejemplo: digipeater de relleno (solo WIDE1-1)

El firmware repite cualquier `WIDEn-N` apenas el digipeater está habilitado; no tiene un interruptor de
"solo relleno". Para limitar lo que repite, usá **Repeat types** y coordiná la ubicación y altura de la
estación con la red local.

## Ejemplo: digipeater que también es iGate

| Página | Campo | Valor |
|---|---|---|
| iGate | Enable, RF → Internet | Encendido |
| Digipeater | Enable | Encendido |
| Digipeater | Callsign / SSID | `LU1DIG` / `-1` |
| Digipeater | Repeat delay | `0` |
| Digipeater → Position | Beacon encendido, PATH `WIDE2-1`, intervalo 1800 s, Send to RF encendido | |

O, para repetir solo cuando se cae el enlace a Internet: **Enable** apagado, **Auto enable** encendido.

## Limitaciones

- Un solo canal de RF: el digipeater repite en la frecuencia en la que recibe.
- Las tablas de duplicados están en RAM y se borran con un reinicio.
- Los paquetes repetidos pasan por la misma cola de TX que las balizas (5 lugares, 10 con PSRAM).

## Páginas relacionadas

[Fundamentos de APRS](ES-Fundamentos-de-APRS) · [iGate APRS](ES-APRS-iGate) ·
[Radio y módem](ES-Radio-y-Modem) · [Solución de problemas](ES-Solucion-de-Problemas)
