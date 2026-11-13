[English](EN-Hardware-Wiring) | **Español**

# Cableado del hardware y pines

Esta página lista los pines que usa el firmware y cómo los maneja. Los valores salen del código fuente; el
cableado de cada placa sale de los esquemáticos del repositorio. Cuando ninguno de los dos confirma algo,
la página lo indica.

> [!WARNING]
> El ESP32 es un dispositivo de 3,3 V. Esta wiki no da niveles de tensión, conexiones de conectores ni
> requisitos eléctricos de PTT de ninguna radio más allá de lo que muestran los esquemáticos del
> repositorio. Revisá el manual de tu radio y usá un circuito de interfaz como el ESP32DR Simple (PTT con
> transistor, capacitores de acople, preset de nivel).

## Pines de audio (fijos en el firmware)

Los pines de audio de recepción (ADC) y transmisión (sigma-delta) están **fijados en el código según el
chip**. Los campos `adc_gpio` / `dac_gpio` existen en la estructura de configuración, pero el driver de
audio no los usa.

| Chip / compilación | Entrada de audio RX (ADC) | Salida de audio TX (sigma-delta) | Fuente |
|---|---|---|---|
| ESP32 (clásico) | GPIO36 (VP) | GPIO26 | `lib/LibAPRS_ESP32/AFSK.cpp` `adc_pins[]`, `sigmadelta_init()` |
| ESP32-S3 | GPIO1 | GPIO2 | ídem |
| ESP32-S3 `TTGO-TWR` | GPIO1 | GPIO18 | ídem |
| ESP32-C3 | GPIO0 | GPIO1 | ídem |
| ESP32-C6 | GPIO0 | GPIO26 (rama por defecto del código) | ídem — **no verificado en hardware**, comprobá que ese pin exista en tu módulo |

La salida de TX es una señal de densidad de pulsos (sigma-delta): necesita un filtro pasabajos antes de la
entrada de micrófono de la radio. Las dos placas ESP32DR lo tienen (red RC en la Simple, filtro activo en la
SA868).

## Pines de control de la radio (configurables)

Se configuran en **Modules → Radio wiring**. `-1` significa "no usado". Los cambios se aplican después de
reiniciar.

| Función | Campo (clave JSON) | ESP32 | ESP32-S3 | ESP32-C3 | T-TWR |
|---|---|---|---|---|---|
| PTT | `rfPTT` / nivel `rfPTTAct` | GPIO32, activo ALTO | GPIO5, activo ALTO | GPIO3, activo BAJO | GPIO41, activo BAJO |
| Entrada de squelch (SQL) | `rfSQL` / `rfSQLAct` | -1 | -1 | -1 | -1 |
| TX de la UART del módulo | `rfTx` | GPIO13 | GPIO17 | -1 | GPIO39 |
| RX de la UART del módulo | `rfRx` | GPIO14 | GPIO18 | -1 | GPIO48 |
| Apagado del módulo (PD) | `rfPD` / `rfPDAct` | GPIO27, activo ALTO | GPIO4, activo ALTO | -1 | GPIO40, activo ALTO |
| Potencia H/L del módulo | `rfPWR` / `rfPWRAct` | -1 | -1 | -1 | GPIO38 |
| Velocidad de la UART del módulo | `rfBaudrate` | 9600 | 9600 | 9600 | 9600 |

Fuente: `src/main.cpp` `defaultConfig()`.

### Cómo se maneja el pin de PTT

Según `setPtt()` en `lib/LibAPRS_ESP32/AFSK.cpp`:

- **PTT activo ALTO**: salida push-pull, ALTO mientras transmite y BAJO el resto del tiempo. Se usa con un
  transistor que lleva a masa la línea de PTT de la radio (como en las dos placas ESP32DR).
- **PTT activo BAJO**: salida open-drain, en BAJO mientras transmite y liberada (alta impedancia) el resto
  del tiempo. Liberada significa "no manejada": del lado de la radio tiene que haber un pull-up propio.

En el ESP32 clásico el PTT se configura con un `pinMode()` protegido (`pinModeSafe()`): configurar
GPIO32–39 como salida también habilitaba la salida de GPIO0–7 (GPIO32 → GPIO0, el botón BOOT), lo que
congelaba la estación. Este fork lo corrigió.

```mermaid
flowchart TD
    Q["Trama en la cola de TX"] --> W{"¿Pasó el tiempo de espera?<br/>(TX time slot)"}
    W -- no --> W
    W -- sí --> D{"¿Canal ocupado?<br/>(DCD)"}
    D -- "sí, reintentos < 8" --> R["Espera aleatoria 100–1000 ms"] --> D
    D -- "no, o 8 reintentos" --> ON["setPtt(true)<br/>PTT activo, muestreo RX en pausa"]
    ON --> PRE["Preámbulo (TX delay)<br/>flags"] --> DATA["Trama(s): AX.25 o FX.25"] --> OFF["ISR: fin del módem<br/>bandera pttOff"]
    OFF --> REL["taskAPRS: setPtt(false)<br/>vuelve a RX"]
    ON -. "cada 10 ms" .-> TO{"¿TX más larga que<br/>Ax25TxTimeoutMs()?"}
    TO -- sí --> AB["Ax25TxAbort()<br/>cola descartada, PTT liberado"]
```

`Ax25TxTimeoutMs()` = 5000 ms + TX delay + TX tail + el tiempo de enviar un buffer de tramas completo a la
velocidad actual (fuente: `lib/LibAPRS_ESP32/AX25.cpp`).

### Entrada de squelch (SQL)

Si la salida de squelch de la radio está cableada al ESP32, configurá **SQL GPIO** y su nivel activo: en el
ESP32 clásico el firmware solo muestrea audio mientras el squelch está abierto. Si **no está cableada**,
poné **SQL GPIO = -1**; la estación escucha todo el tiempo y detecta los paquetes por el propio audio. Un
pin SQL configurado pero sin conectar lee una entrada flotante y la estación puede no decodificar nada.

| Placa | SQL GPIO |
|---|---|
| ESP32DR Simple (radio externa por cable) | `-1` |
| ESP32DR SA868 | `33`, activo BAJO (salida `AUDIO_ON` del módulo) — según el README del proyecto |
| Otra radio con la salida de squelch cableada | El GPIO al que está conectada |

## Placa ESP32DR SA868

Esquemático: [`doc/ESP32DR_SA868/ESP32DR_SA868_sch.pdf`](https://github.com/ltiisidii/ESP32APRS_Audio/blob/master/doc/ESP32DR_SA868/ESP32DR_SA868_sch.pdf)
(rev 1.0, 2021-11-12, HS5TQA). Entorno de compilación: `esp32-sh1106`.

Lo que muestra el esquemático:

| Bloque | Conexión |
|---|---|
| Audio RX | `AF_OUT` del SA868 → preset **RP1 (SPK)** → filtro pasabajos activo (MCP6242) → `VP` del ESP32 (GPIO36) |
| Audio TX | `D26` del ESP32 → filtro pasabajos activo (MCP6242) → preset **RP2 (MIC)** → `MIC_IN` del SA868 |
| PTT | GPIO del ESP32 → transistor NPN 2N3904 → `PTT` del SA868 (por eso el GPIO es activo ALTO) |
| Pantalla | OLED de 0,96"/1,3" por I2C (`D21` / `D22`) |
| Conector de GPS | `H1` "UART2", 4 pines, con resistencias de 100 Ω a `TX2` / `RX2` |
| RF | `ANT` del SA868 → filtro pasabanda de VHF (144–148 MHz) → conector de antena |
| LEDs | PWR, RX, TX |

Las líneas UART, PD y AUDIO_ON del módulo van a los GPIO que indican los valores por defecto del firmware
(UART 13/14, PD 27) y el README (SQL 33). Esas conexiones individuales no se siguieron en el esquemático
para esta wiki.

**Nivel de recepción**: ajustá solo **SPK (RP1)** hasta que los paquetes marquen **−10 a −20 dBV** en el
medidor de la terminal TNC2. Por encima de unos −10 dBV el ADC satura. **MIC (RP2)** fija la desviación de
transmisión; no lo uses para corregir la recepción. Ver [Radio y módem](ES-Radio-y-Modem).

**GPS**: en placas ESP32 con módulo de RF, la UART1 habla con el módulo. Usá la **UART2** para un GPS (el
conector de 4 pines de esta placa).

## ESP32DR Simple (radio externa)

Esquemático: [`doc/ESP32DR_Simple_Schematic.pdf`](https://github.com/ltiisidii/ESP32APRS_Audio/blob/master/doc/ESP32DR_Simple_Schematic.pdf).
Placa de 64×58 mm de una sola faz para un ESP32 DOIT DevKit, con un conector RJ11 de 6 pines hacia la
radio, transistor de PTT 2N3904, RP1 (10 kΩ, nivel de RX) y RP2 (1 kΩ, nivel de TX).

Conexiones RJ11 para algunas radios, según las publicó el proyecto original (README):

| Radio | RJ11-1 (+VIN) | RJ11-2 (SPK) | RJ11-3 (PTT) | RJ11-4 (GND) | RJ11-5 (MIC) | RJ11-6 (SQL) |
|---|---|---|---|---|---|---|
| Alinco DR-135 (DB9) | - | 2 | 7 | 5 | 9 | 1 |
| Icom IC-2200 (RJ45) | - | SP | 4 | 5 | 6 | - |
| Yaesu FT-2800 (RJ11) | - | SP | 1 | 3 | 2 | - |
| Cable de micrófono de portátil | - | SPK | PTT | GND | MIC | - |

Notas originales de esta placa: R18 y R19 se pueden omitir; D1/D2 se pueden reemplazar por capacitores de
10 nF; **para conectar a una entrada de micrófono externo, cambiar R4 por 100 kΩ**. Los dibujos de cableado
para cada radio están en la carpeta `image/` del repositorio (`ESP32DR_DR135.png`, `ESP32DR_IC2200.png`,
`ESP32DR_FT2800.png`, `ESP32DR_HT.png`, `ESP32DR_RxOnly.png`).

> [!NOTE]
> Estas conexiones de radios vienen del autor original y no se volvieron a verificar para esta wiki.
> Confirmalas con el manual de servicio de tu radio antes de cablear.

## Otros pines por defecto

| Función | ESP32 | ESP32-S3 | ESP32-C3 | T-TWR |
|---|---|---|---|---|
| I2C 0 SDA / SCL (compilaciones con pantalla) | 21 / 22 | 42 / 41 | 5 / 6 | 8 / 9 (forzados al arrancar) |
| UART0 RX / TX | 3 / 1 | 44 / 43 | 3 / 1 (misma rama que ESP32) | 44 / 43 |
| UART1 RX / TX | 18 / 19 | 18 / 17 | 21 / 20 | 5 / 6 (habilitada, GNSS) |
| LEDs de estado | TX GPIO4, RX GPIO2 | NeoPixel GPIO48 | NeoPixel GPIO2 | NeoPixel GPIO42 |
| Botón BOOT | GPIO0 | pin BOOT de la placa | pin BOOT de la placa | pin BOOT de la placa |

Fuente: `src/main.cpp` `defaultConfig()`, `platformio.ini` `STRIP_PIN`.

## Páginas relacionadas

[Hardware soportado](ES-Hardware-Soportado) · [Radio y módem](ES-Radio-y-Modem) ·
[Configuración inicial](ES-Configuracion-Inicial) · [Solución de problemas](ES-Solucion-de-Problemas)
