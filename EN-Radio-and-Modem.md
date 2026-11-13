**English** | [Español](ES-Radio-y-Modem)

# Radio and Modem

How the software modem receives and transmits, and how to set the radio and the audio levels.

## Modem types

Set on **Radio → AFSK / TNC → Modem** (`rfModem`). The modem code derives from
[vp-digi](https://github.com/sq8vps/vp-digi) by SQ8VPS (`lib/LibAPRS_ESP32/modem.cpp`).

| Value | Modem | Typical use | Availability |
|---|---|---|---|
| 0 | AFSK 300 bd Bell 103 (1600/1800 Hz) | HF | All builds |
| 1 | AFSK 1200 bd Bell 202 (1200/2200 Hz) — **default** | VHF/UHF APRS | All builds |
| 2 | AFSK 1200 bd V.23 | | All builds |
| 3 | GFSK 9600 bd G3RUH | 9600 bd packet | ESP32-S3 builds only |

**FX.25** (`fx25Mode`): `NONE`, `RX` (decode FX.25 too), `RX+TX` (also transmit FX.25). Default `RX+TX`.
FX.25 adds Reed-Solomon error correction around a normal AX.25 frame; stations without FX.25 still decode
the AX.25 frame inside it. The dashboard counts FX.25 frames received and how many needed correction.

## Receive pipeline (AFSK 1200)

```mermaid
flowchart LR
    A["Radio audio"] --> ADC["ESP32 ADC<br/>(GPIO36 / 1 / 0)"]
    ADC --> SQ{"SQL GPIO set and<br/>squelch closed?"}
    SQ -- "yes (classic ESP32)" --> STOP["ADC sampling stopped"]
    SQ -- no --> FIFO["Ring buffer<br/>4096 samples (ISR)"]
    FIFO --> POLL["taskAPRSPoll<br/>priority 11: AFSK_Poll()"]
    POLL --> LVL["RMS level → mV / dBV<br/>(meter, last heard)"]
    POLL --> D0["Demodulator 0<br/>pre-emphasis or de-emphasis filter"]
    POLL --> D1["Demodulator 1<br/>flat"]
    D0 --> PLL0["PLL bit recovery + DCD"]
    D1 --> PLL1["PLL bit recovery + DCD"]
    PLL0 --> HDLC["Ax25BitParse()<br/>NRZI, bit unstuffing, flags, CRC"]
    PLL1 --> HDLC
    HDLC --> FX["FX.25 tag detect +<br/>Reed-Solomon correction"]
    HDLC --> BUF["Received frame buffer<br/>(3 frames, 5 on S3)"]
    FX --> BUF
    BUF --> TA["taskAPRS:<br/>Ax25ReadNextRxFrame()"]
```

- Two demodulators run in parallel for 1200 bd. With **De-emphasis** off (normal, filtered speaker audio)
  one uses a pre-emphasis filter and the other is flat. With **De-emphasis** on (flat audio from the
  discriminator), the first uses a de-emphasis filter, except when FX.25 is enabled.
  Source: `modem.cpp` `ModemInit()`.
- Sample rates on the classic ESP32: 9600 Hz for AFSK, 38400 Hz for 9600 bd (`AFSK.cpp` `afskSetModem()`).

## Transmit pipeline

```mermaid
flowchart LR
    APP["Beacon / digi / iGate / KISS"] --> Q["pkgTxPush()<br/>TX queue (5 or 10 slots)"]
    Q --> SEND["pkgTxSend()<br/>when the delay is over"]
    SEND --> ENC["AX.25 encode<br/>(+ FX.25 if RX+TX)"]
    ENC --> CSMA["Ax25TransmitCheck()<br/>time slot, DCD, retries"]
    CSMA --> PTT["setPtt(true)"]
    PTT --> ISR["DAC timer ISR:<br/>NRZI tones"]
    ISR --> SD["Sigma-delta output<br/>(GPIO26 / 2 / 1 / 18)"]
    SD --> LPF["Low-pass filter<br/>(board)"]
    LPF --> MIC["Radio mic input"]
```

Channel access (`AX25.cpp`):

| Step | Value |
|---|---|
| Wait before transmitting | **TX time slot** (`txTimeSlot`, default 2000 ms) plus a small random delay |
| Channel busy (DCD) | Retry after a random 100–1000 ms |
| After 8 busy retries | Transmit anyway |
| Preamble (TX delay) | `rfPreamble` × 100 ms (default 3 → 300 ms) |
| PTT time-out | 5 s + TX delay + TX tail + time for a full frame buffer |

## Radio module settings

Only when **Radio → Enable** is on and a module type is chosen. Applied at once (the module is
re-programmed).

| Field | Key | Default | Notes |
|---|---|---|---|
| Module type | `rfType` | SA868_VHF | See [Supported Hardware](EN-Supported-Hardware#supported-radio-modules) |
| TX / RX frequency | `rfFreqTX` / `rfFreqRX` | 144.3900 MHz | Range limited per module type |
| TX / RX CTCSS | `rfToneTX` / `rfToneRX` | Off | 38 standard tones |
| Narrow / wide | `rfBand` | 12.5 kHz | |
| TX power | `rfPwr` | LOW | Through the module's H/L pin when wired |
| Volume | `rfVolume` | 6 | 1–8 |
| Squelch level | `rfSql` | 1 | 0–8 |
| Read RSSI | `rfRssiPoll` | On | SA868: reads the signal level every 5 s (noise floor on the dashboard) |

Every module setup command is checked and retried; the commands and answers are shown on
**Diagnostics → Radio module** (`src/main.cpp` `sa868Cmd()`, `rfLogAdd()`).

## Receive audio level

The decoder needs a clean, unclipped signal.

1. Open **TNC2 terminal**. The meter shows the level of each packet in mVrms and dBV.
2. Adjust the receive level until packets show **−10 to −20 dBV** (green).
   - ESP32DR SA868: trimmer **SPK (RP1)**. ESP32DR Simple: **RP1**. External radio: its volume.
3. Above about −10 dBV the ADC clips and packets are lost; the decoder needs at least about 10 mV.

**ADC attenuation** (**Modules → Radio wiring**, `adcAtten`) sets the ADC input range:

| Value | Range (as labelled in the firmware) |
|---|---|
| 0 | 0 dB (100–950 mV) — default |
| 1 | 2.5 dB (100–1250 mV) |
| 2 | 6 dB (150–1750 mV) |
| 3 | 11 dB (150–2450 mV) |
| 4 | 12 dB (150–3300 mV) — T-TWR default |

**ADC DC offset** (`adcOffset`, default 600 mV) is the DC bias of the input.

## Transmit level

The TX level (deviation) is set on the board (MIC trimmer RP2 on the ESP32DR SA868, RP2 on the Simple) or
on the radio. The firmware has no TX audio level setting on the web page. Too much level causes
distortion and splatter; too little makes packets hard to decode. Use a service monitor, or check that
other stations decode you (Diagnostics → **Own RF echo** shows when a digipeater repeated your packet).

## Related pages

[Hardware Wiring](EN-Hardware-Wiring) · [APRS Fundamentals](EN-APRS-Fundamentals) ·
[Troubleshooting](EN-Troubleshooting) · [Architecture](EN-Architecture)
