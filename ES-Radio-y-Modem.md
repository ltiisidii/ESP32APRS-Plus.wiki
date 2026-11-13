[English](EN-Radio-and-Modem) | **Español**

# Radio y módem

Cómo recibe y transmite el módem por software, y cómo ajustar la radio y los niveles de audio.

## Tipos de módem

Se elige en **Radio → AFSK / TNC → Modem** (`rfModem`). El código del módem deriva de
[vp-digi](https://github.com/sq8vps/vp-digi) de SQ8VPS (`lib/LibAPRS_ESP32/modem.cpp`).

| Valor | Módem | Uso típico | Disponibilidad |
|---|---|---|---|
| 0 | AFSK 300 bd Bell 103 (1600/1800 Hz) | HF | Todas las compilaciones |
| 1 | AFSK 1200 bd Bell 202 (1200/2200 Hz) — **por defecto** | APRS en VHF/UHF | Todas las compilaciones |
| 2 | AFSK 1200 bd V.23 | | Todas las compilaciones |
| 3 | GFSK 9600 bd G3RUH | Packet a 9600 bd | Solo compilaciones ESP32-S3 |

**FX.25** (`fx25Mode`): `NONE`, `RX` (decodifica también FX.25), `RX+TX` (también transmite FX.25). Por
defecto `RX+TX`. FX.25 agrega corrección de errores Reed-Solomon alrededor de una trama AX.25 normal; las
estaciones sin FX.25 igual decodifican la trama AX.25 de adentro. El dashboard cuenta las tramas FX.25
recibidas y cuántas necesitaron corrección.

## Cadena de recepción (AFSK 1200)

```mermaid
flowchart LR
    A["Audio de la radio"] --> ADC["ADC del ESP32<br/>(GPIO36 / 1 / 0)"]
    ADC --> SQ{"¿SQL GPIO configurado<br/>y squelch cerrado?"}
    SQ -- "sí (ESP32 clásico)" --> STOP["Muestreo del ADC detenido"]
    SQ -- no --> FIFO["Buffer circular<br/>4096 muestras (ISR)"]
    FIFO --> POLL["taskAPRSPoll<br/>prioridad 11: AFSK_Poll()"]
    POLL --> LVL["Nivel RMS → mV / dBV<br/>(medidor, últimos escuchados)"]
    POLL --> D0["Demodulador 0<br/>filtro de pre-énfasis o de-énfasis"]
    POLL --> D1["Demodulador 1<br/>plano"]
    D0 --> PLL0["Recuperación de bits por PLL + DCD"]
    D1 --> PLL1["Recuperación de bits por PLL + DCD"]
    PLL0 --> HDLC["Ax25BitParse()<br/>NRZI, bit unstuffing, flags, CRC"]
    PLL1 --> HDLC
    HDLC --> FX["Detección de tag FX.25 +<br/>corrección Reed-Solomon"]
    HDLC --> BUF["Buffer de tramas recibidas<br/>(3 tramas, 5 en S3)"]
    FX --> BUF
    BUF --> TA["taskAPRS:<br/>Ax25ReadNextRxFrame()"]
```

- Para 1200 bd corren dos demoduladores en paralelo. Con **De-emphasis** apagado (audio normal de parlante,
  ya filtrado) uno usa un filtro de pre-énfasis y el otro es plano. Con **De-emphasis** encendido (audio
  plano del discriminador), el primero usa un filtro de de-énfasis, salvo que FX.25 esté habilitado.
  Fuente: `modem.cpp` `ModemInit()`.
- Frecuencias de muestreo en el ESP32 clásico: 9600 Hz para AFSK, 38400 Hz para 9600 bd
  (`AFSK.cpp` `afskSetModem()`).

## Cadena de transmisión

```mermaid
flowchart LR
    APP["Baliza / digi / iGate / KISS"] --> Q["pkgTxPush()<br/>cola de TX (5 o 10 lugares)"]
    Q --> SEND["pkgTxSend()<br/>cuando vence la demora"]
    SEND --> ENC["Codificación AX.25<br/>(+ FX.25 si RX+TX)"]
    ENC --> CSMA["Ax25TransmitCheck()<br/>time slot, DCD, reintentos"]
    CSMA --> PTT["setPtt(true)"]
    PTT --> ISR["ISR del timer del DAC:<br/>tonos NRZI"]
    ISR --> SD["Salida sigma-delta<br/>(GPIO26 / 2 / 1 / 18)"]
    SD --> LPF["Filtro pasabajos<br/>(placa)"]
    LPF --> MIC["Entrada de micrófono de la radio"]
```

Acceso al canal (`AX25.cpp`):

| Paso | Valor |
|---|---|
| Espera antes de transmitir | **TX time slot** (`txTimeSlot`, por defecto 2000 ms) más una pequeña demora aleatoria |
| Canal ocupado (DCD) | Reintenta tras 100–1000 ms aleatorios |
| Tras 8 reintentos con canal ocupado | Transmite igual |
| Preámbulo (TX delay) | `rfPreamble` × 100 ms (por defecto 3 → 300 ms) |
| Tiempo máximo de PTT | 5 s + TX delay + TX tail + el tiempo de un buffer de tramas completo |

## Configuración del módulo de radio

Solo cuando **Radio → Enable** está encendido y hay un tipo de módulo elegido. Se aplica al instante (el
módulo se vuelve a programar).

| Campo | Clave | Por defecto | Notas |
|---|---|---|---|
| Module type | `rfType` | SA868_VHF | Ver [Hardware soportado](ES-Hardware-Soportado#módulos-de-radio-soportados) |
| TX / RX frequency | `rfFreqTX` / `rfFreqRX` | 144,3900 MHz | Rango limitado según el tipo de módulo |
| TX / RX CTCSS | `rfToneTX` / `rfToneRX` | Off | 38 tonos estándar |
| Narrow / wide | `rfBand` | 12,5 kHz | |
| TX power | `rfPwr` | LOW | Mediante el pin H/L del módulo cuando está cableado |
| Volume | `rfVolume` | 6 | 1–8 |
| Squelch level | `rfSql` | 1 | 0–8 |
| Read RSSI | `rfRssiPoll` | On | SA868: lee el nivel de señal cada 5 s (piso de ruido en el dashboard) |

Cada comando de configuración del módulo se verifica y reintenta; los comandos y respuestas se ven en
**Diagnostics → Radio module** (`src/main.cpp` `sa868Cmd()`, `rfLogAdd()`).

## Nivel de audio de recepción

El decodificador necesita una señal limpia, sin saturar.

1. Abrí **TNC2 terminal**. El medidor muestra el nivel de cada paquete en mVrms y dBV.
2. Ajustá el nivel de recepción hasta que los paquetes marquen **−10 a −20 dBV** (verde).
   - ESP32DR SA868: preset **SPK (RP1)**. ESP32DR Simple: **RP1**. Radio externa: su volumen.
3. Por encima de unos −10 dBV el ADC satura y se pierden paquetes; el decodificador necesita al menos unos
   10 mV.

**ADC attenuation** (**Modules → Radio wiring**, `adcAtten`) fija el rango de entrada del ADC:

| Valor | Rango (como lo rotula el firmware) |
|---|---|
| 0 | 0 dB (100–950 mV) — por defecto |
| 1 | 2,5 dB (100–1250 mV) |
| 2 | 6 dB (150–1750 mV) |
| 3 | 11 dB (150–2450 mV) |
| 4 | 12 dB (150–3300 mV) — por defecto en T-TWR |

**ADC DC offset** (`adcOffset`, por defecto 600 mV) es la polarización de continua de la entrada.

## Nivel de transmisión

El nivel de TX (desviación) se ajusta en la placa (preset MIC RP2 en la ESP32DR SA868, RP2 en la Simple) o
en la radio. El firmware no tiene un ajuste de nivel de audio de TX en la web. Demasiado nivel produce
distorsión y ensanchamiento; muy poco hace que cueste decodificar. Usá un monitor de servicio, o comprobá
que otras estaciones te decodifiquen (Diagnostics → **Own RF echo** muestra cuándo un digipeater repitió
tu paquete).

## Páginas relacionadas

[Cableado del hardware](ES-Cableado-de-Hardware) · [Fundamentos de APRS](ES-Fundamentos-de-APRS) ·
[Solución de problemas](ES-Solucion-de-Problemas) · [Arquitectura](ES-Arquitectura)
