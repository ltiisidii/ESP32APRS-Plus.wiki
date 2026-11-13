[English](EN-APRS-iGate) | **Español**

# Configuración del iGate APRS

## Para qué sirve

Un iGate copia los paquetes APRS escuchados por RF a la red APRS-IS (RF → Internet). También puede enviar
paquetes elegidos de APRS-IS a RF (Internet → RF), sobre todo mensajes para estaciones que alcanza.

## Requisitos

- Acceso a Internet (cliente WiFi o PPPoS) y la hora configurada (NTP).
- Nivel de audio de recepción correcto ([Radio y módem](ES-Radio-y-Modem#nivel-de-audio-de-recepción)).
- Un indicativo con licencia. El passcode de APRS-IS lo calcula el firmware a partir del indicativo
  (`aprsParse.passCode()`), por eso no se carga en ningún lado.

## Opciones (página iGate)

| Sección | Campo | Clave | Por defecto | Notas |
|---|---|---|---|---|
| Station | Enable | `igateEn` | Apagado | También inicia la conexión APRS-IS |
| | Callsign / SSID | `igateMycall` / `igateSSID` | NOCALL / 1 | -10 es el SSID habitual de un iGate |
| | Item/Object name | `igateObject` | vacío | 3–9 caracteres: la estación se loguea con este nombre y usa `qAO` |
| | Symbol | `igateSymbol` | `A&` | |
| | PATH | `igatePath` | WIDE2-1 | Para la baliza propia del iGate por RF |
| APRS-IS server | Server / Port | `igateHost` / `igatePort` | `rotate.aprs2.net` / 14580 | |
| | Server filter | `igateFilter` | `m/10` | Sintaxis de filtros de aprs-is.net |
| Text | Comment, Status text, Status interval | `igateComment`, `igateStatus`, `igateSTSIntv` | -, URL del proyecto, 1800 s | El estado se separa al menos 60 s de la baliza de posición |
| Gateway | RF → Internet | `rf2inet` | Encendido | |
| | RF → Internet types | `rf2inetFilter` | ALL | Máscara de bits de tipos de paquete |
| | Internet → RF | `inet2rf` | Apagado | |
| | Internet → RF types | `inet2rfFiltger` | Message | La clave se escribe así en el firmware |
| | Internet → RF test | `inet2rfLog` | Apagado | Decide y registra, no transmite nada |
| | Internet → RF per minute | `inet2rfRate` | 4 | 1–16 |
| | Time stamp | `igateTime` | Apagado | |
| Position | Beacon, Interval, Location, Send to RF/Internet, Lat/Lon/Alt | `igateBcn`, `igateINV`, `igateGPS`, `igatePos2rf`, `igatePos2inet`, ... | Apagado, 600 s, Fixed, Apagado/Encendido | |
| PHG | PHG text | `igatePHG` | vacío | Calculadora en la página |
| Telemetry | 5 canales de sensores | `igateTlm*` | Apagado | Ver [Telemetría](ES-Telemetria) |

Cambiar indicativo, servidor, puerto, filtro o el interruptor de habilitación reconecta a APRS-IS.

## RF → Internet

```mermaid
flowchart TD
    RX["Paquete decodificado por RF"] --> C1{"¿rf2inet encendido y<br/>APRS-IS conectado?"}
    C1 -- no --> N["No se pasa"]
    C1 -- sí --> C2{"¿Tipo dentro de<br/>RF → Internet types?"}
    C2 -- no --> DROP["Descartado (contador)"]
    C2 -- sí --> DUP{"¿Mismo origen + info<br/>pasado en los últimos 30 s?"}
    DUP -- sí --> DUPC["Duplicado (contador)"]
    DUP -- no --> PATH{"¿El path tiene RFONLY, NOGATE,<br/>TCPIP o qA*?"}
    PATH -- sí --> DROP
    PATH -- no --> SAT{"¿Alias de satélite en el path?<br/>(RS0ISS, YBOX, YBSAT,<br/>PSAT, W3ADO, BJ1SI)"}
    SAT -- sí --> DROP
    SAT -- no --> HDR["Encabezado + ',qAR,MYCALL-SSID'<br/>(o ',MYCALL*,qAO,OBJETO')"]
    HDR --> CRLF["Quita CR/LF de la info"]
    CRLF --> IS["aprsIsSendLine()<br/>contador RF → INET"]
```

Fuente: `src/igate.cpp` `igateProcess()`, `isDuplicatePacket()` (caché de 10 entradas, 30 s, hash FNV-1a
de origen, SSID y campo de información); `src/main.cpp` `taskAPRS()`.

Los tipos de paquete de los filtros son: Message, Status, Telemetry, Weather, Object, Item, Query, Buoy,
Position (y Mic-E y third-party internamente); **ALL** pasa todo.

## Internet → RF

Apagado por defecto, y por defecto solo **mensajes**: pasar posiciones, meteorología u objetos de
Internet a RF satura el canal. Las reglas están en `src/inet2rf.cpp`:

1. Un **mensaje** va a RF solo si su destinatario fue **escuchado por RF en los últimos 30 minutos**,
2. su remitente **no** fue escuchado por RF en ese tiempo (si no, el mensaje ya salió por RF localmente),
3. y el destinatario **no** está conectado directamente a APRS-IS (una app de teléfono lo recibe por ahí).
4. Los mensajes dirigidos a esta estación nunca se pasan.
5. Los paquetes marcados `NOGATE`, `RFONLY` o `TCPXX`, y los que ya son de terceros (`}`), nunca se pasan.
6. Como máximo **Internet → RF per minute** paquetes por minuto.
7. El paquete se envía como trama de terceros limpia:
   `MYCALL>APE32A,RFONLY:}SRC>DEST,TCPIP,MYCALL*:info`.

Los demás tipos, si se eligen, solo pasan por las reglas 5–7. El firmware recuerda 40 estaciones
(escuchadas por RF o vistas directamente en APRS-IS).

### Probar antes de habilitar

Encendé **Internet → RF test** con **Internet → RF** apagado. Cada decisión queda registrada con su motivo
(`WOULD SEND`, `skip ... addressee not heard on RF`, ...) en **Diagnostics → Internet → RF decisions**, y no
se transmite nada. El log guarda las últimas 16 decisiones.

## Ejemplo: iGate bidireccional para mensajes

| Campo | Valor |
|---|---|
| Enable | Encendido |
| Callsign / SSID | `LU1ABC` / `-10` |
| Server / Port / Filter | `rotate.aprs2.net` / `14580` / `m/30` |
| RF → Internet | Encendido, tipos ALL |
| Internet → RF | Encendido, tipos Message |
| Internet → RF per minute | 4 |
| Position | Beacon encendido, Fixed, Send to RF encendido, Send to Internet encendido, intervalo 1800 s |

## Limitaciones

- RF → Internet solo funciona mientras la conexión APRS-IS está activa; los paquetes escuchados mientras
  está caída no se guardan.
- Los paquetes con un alias de satélite en el path (`RS0ISS`, `YBOX`, `YBSAT`, `PSAT`, `W3ADO`, `BJ1SI`)
  **nunca** se pasan. El código intenta pasarlos una vez que el satélite los repitió, pero busca un `*`
  dentro del campo del indicativo, y las tramas decodificadas de RF nunca lo tienen (la marca de "repetido"
  es una bandera aparte). Ver [Estado de la documentación](ES-Estado-de-la-Documentacion#hallazgos-en-el-código).
- La regla 4 de la práctica habitual de los iGates (enviar la posición del remitente después de un mensaje
  pasado) no está implementada.
- La tabla de "escuchados" está en RAM: queda vacía después de un reinicio.

## Páginas relacionadas

[Conectividad APRS-IS](ES-Conectividad-APRS-IS) · [Digipeater APRS](ES-APRS-Digipeater) ·
[Telemetría](ES-Telemetria) · [Solución de problemas](ES-Solucion-de-Problemas)
