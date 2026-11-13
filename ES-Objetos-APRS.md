[English](EN-APRS-Objects) | **Español**

# Objetos APRS

## Para qué sirven

Los objetos APRS ponen en el mapa cosas que no son estaciones: repetidoras, eventos, puntos de encuentro,
refugios. Esta estación puede anunciar hasta **5 objetos** (APRS 1.01, capítulo 11). Agregado por este
fork.

## Requisitos

- Un indicativo en la página iGate (los objetos se envían con el indicativo de la estación).
- Una **hora UTC real** (NTP, GPS o configurada a mano en **System → Clock**). Los objetos llevan una marca
  de tiempo `DDHHMMz`, y no se envía nada sin una hora válida.

## Opciones (página Objects, un bloque por objeto)

| Campo | Clave | Por defecto | Notas |
|---|---|---|---|
| On the air | `objEn` | Apagado | Al apagarlo se envía como **eliminado** (killed) |
| Name | `objName` | vacío | 3–9 caracteres imprimibles, único en la red (repetidoras: p. ej. `147.030xx`) |
| Symbol | `objSym` | `/r` (repetidora) | `E` evento, `;` campamento, `h` hospital... |
| Latitude / Longitude | `objLat` / `objLon` | de relleno | Grados decimales |
| Comment | `objCmt` | vacío | Hasta 43 caracteres; repetidoras: tono y desplazamiento primero (`T088 -060 ...`) |
| Interval | `objInv` | 30 min | 10–120 min |
| PATH | `objPath` | WIDE2-1 | Directo, WIDE1-1, WIDE2-1, WIDE2-2 |
| Send to RF / Internet | `objRF` / `objIS` | Encendido / Encendido | |
| Remove after | `objExp` | 0 (nunca) | Horas; para objetos temporales, se elimina solo |

La página muestra el estado en vivo de cada objeto y tiene un botón **Kill now**.

## Cómo se envían

Según `src/objects.cpp`:

- **Objeto nuevo o editado**: se envía en el momento, luego a los 30 s, 1, 2, 4, 8 y 16 min (repeticiones
  decrecientes, "decay"), y después cada intervalo.
- **Después de un arranque**: primer turno 60 s después de iniciar (antes se levantan WiFi, APRS-IS y la
  hora), y después cada intervalo.
- **Nunca juntos**: cada objeto tiene su propio turno, separados 20 s.
- **Apagado o vencido**: se envía como eliminado (`_`) 3 veces (en el momento, +1 min, +2 min) para que
  mapas y radios lo quiten.
- Path como máximo WIDE2-2: la información local no debería viajar lejos.

Formato del paquete:

```text
CALL-SSID>APE32A,WIDE2-1:;NAME_____*DDHHMMzDDMM.mmN/DDDMM.mmW$comment
```

`*` = vigente, `_` = eliminado; el nombre se completa con espacios hasta 9 caracteres.

## Ejemplo: repetidora de un radio club

| Campo | Valor |
|---|---|
| On the air | Encendido |
| Name | `146.940LU` |
| Symbol | `/r` |
| Comment | `T088 -060 Club repeater` |
| Interval | 30 min |
| PATH | WIDE2-1 |

## Limitaciones

- Como máximo 5 objetos.
- No hay objetos sin una hora válida o sin indicativo.

## Páginas relacionadas

[Fundamentos de APRS](ES-Fundamentos-de-APRS) · [Interfaz web](ES-Interfaz-Web) · [iGate APRS](ES-APRS-iGate)
