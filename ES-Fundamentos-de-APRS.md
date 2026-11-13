[English](EN-APRS-Fundamentals) | **Español**

# Fundamentos de APRS

Una introducción breve a los conceptos de APRS que se usan en esta wiki, y cómo los aplica este firmware.
Para el protocolo en sí, ver la especificación APRS 1.01 y las notas sobre el
[paradigma New-N](http://www.aprs.org/fix14439.html) de WB4APR.

## APRS en un párrafo

APRS (Automatic Packet Reporting System) envía **tramas AX.25 UI** cortas en una frecuencia compartida
(144,390 MHz en la mayor parte de América, 144,800 MHz en Europa; verificá la de tu región). Las estaciones
envían posiciones, estado, meteorología, telemetría, objetos y mensajes. Los **digipeaters** repiten
paquetes por RF para extender el alcance. Los **iGates** copian los paquetes escuchados por RF a la red
**APRS-IS** en Internet, que alimenta mapas como aprs.fi.

## Anatomía de un paquete (formato de texto TNC2)

El firmware muestra y registra los paquetes en formato TNC2:

```text
LU1ABC-9>APE32A,WIDE1-1,WIDE2-1:!4045.78S/07138.10W>Mobile
└──┬──┘ └──┬─┘ └──────┬──────┘ └────────────┬────────────┘
 origen  destino        path            campo de información
```

| Parte | Significado |
|---|---|
| Origen | Indicativo y SSID de quien envía (SSID 0–15) |
| Destino | En APRS suele ser un identificador del software (este firmware usa `APE32A`, y `APE32L` para mensajes) o datos codificados Mic-E |
| Path | Hasta 8 campos de digipeater; un `*` marca los ya usados |
| Información | El primer carácter es el tipo de dato: `!` `=` `/` `@` posición, `>` estado, `:` mensaje, `;` objeto, `)` ítem, `_` meteorología, `T` telemetría, `` ` `` `'` Mic-E, `}` tercero (third-party) |

## SSIDs

Los formularios web listan la convención habitual de SSID (SSIDs.txt de aprs.org) y marcan con una
estrella el habitual de cada página:

| SSID | Uso habitual | Valor por defecto en este firmware |
|---|---|---|
| -0 | Estación principal | Telemetría |
| -1 | Genérico / digipeater | |
| -3 | Genérico | Digipeater (`digi_ssid = 3`) |
| -7 | Portátil | Tracker (`trk_ssid = 7`) |
| -9 | Móvil | Recomendado para el tracker |
| -10 | iGate / Internet | Recomendado para el iGate (el valor por defecto es 1) |
| -13 | Estación meteorológica | Meteorología (`wx_ssid = 13`) |

## Paths y el paradigma New-N

| Path | Uso | Índice en este firmware |
|---|---|---|
| *(vacío)* | Solo directo: lo escuchan las estaciones e iGates al alcance | 0 (OFF) |
| `WIDE2-1` | Estaciones fijas, balizas propias de los digipeaters | 17 |
| `WIDE2-2` | Estación fija sin digipeater cerca | 18 |
| `WIDE1-1,WIDE2-1` | Móviles y trackers | 19 |
| `WIDE1-1,WIDE2-2` | Móviles en zonas rurales sin iGates | 20 |

`RELAY`, `WIDE` (sin n-N), `TRACEn-N`, `GATE`, `ECHO` y `DST-TRACE` son obsoletos. Los formularios web los
ocultan salvo que ya estén elegidos, y el digipeater ya no repite `RELAY`, `GATE`, `ECHO` ni un `WIDE`
simple. Se pueden definir cuatro paths propios en **System → User defined paths**.

## El q-construct

Un iGate agrega un q-construct cuando envía un paquete a APRS-IS. Este firmware agrega `,qAR,<indicativo
del iGate>` (escuchado directo por RF), o `,<indicativo>*,qAO,<objeto>` cuando hay un nombre de objeto
de iGate configurado (`src/igate.cpp`).

## Paquetes de terceros (third-party)

Los paquetes que pasan de APRS-IS a RF se envuelven como tramas de terceros:

```text
MYCALL-10>APE32A,RFONLY:}SRCCALL>DEST,TCPIP,MYCALL-10*:información original
```

`RFONLY` evita que otros iGates lo devuelvan a Internet (`src/inet2rf.cpp`).

## Cómo se procesa un paquete recibido

```mermaid
flowchart TD
    F["Trama AX.25 del demodulador<br/>(CRC OK, corregida por FX.25 si hizo falta)"] --> DEC["ax25_decode()<br/>origen, destino, path, info"]
    DEC --> VAL{"¿Caracteres de indicativo<br/>válidos?"}
    VAL -- no --> X["Ignorada"]
    VAL -- sí --> RAW["packet2Raw(): texto TNC2<br/>pkgType(): tipo de dato"]
    RAW --> LH["Lista de últimos escuchados<br/>(dashboard)"]
    RAW --> KISS["KISS sobre TCP / TNC externo<br/>(si está habilitado)"]
    RAW --> ECHO["Control de eco RF propio"]
    RAW --> HEARD["Anota el origen como 'escuchado en RF'<br/>(reglas Internet → RF)"]
    RAW --> IG{"¿iGate encendido y<br/>APRS-IS conectado?"}
    IG -- sí --> IGP["igateProcess()<br/>ver iGate APRS"]
    RAW --> DG{"¿Digipeater encendido, o automático<br/>y APRS-IS caído?"}
    DG -- sí --> DGP["digiProcess()<br/>ver Digipeater APRS"]
```

Fuente: `src/main.cpp` `taskAPRS()`.

## Páginas relacionadas

[Radio y módem](ES-Radio-y-Modem) · [iGate APRS](ES-APRS-iGate) · [Digipeater APRS](ES-APRS-Digipeater) ·
[Conectividad APRS-IS](ES-Conectividad-APRS-IS)
