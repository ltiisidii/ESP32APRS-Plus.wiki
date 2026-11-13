**English** | [Español](ES-Cableado-de-Hardware)

# Hardware Wiring and Pinout

This page lists the pins the firmware uses and how it drives them. Values come from the source code;
board-level wiring comes from the schematics in the repository. Where neither confirms something, the
page says so.

> [!WARNING]
> The ESP32 is a 3.3 V device. This wiki does not give voltage levels, connector pinouts or PTT electrical
> requirements for any radio beyond what the repository's schematics show. Check your radio's manual and use
> an interface circuit such as the ESP32DR Simple (transistor PTT, coupling capacitors, level trimmers).

## Audio pins (fixed in the firmware)

The receive (ADC) and transmit (sigma-delta) audio pins are **hard-coded per chip**. The `adc_gpio` /
`dac_gpio` fields exist in the configuration structure but the audio driver does not use them.

| Chip / build | RX audio in (ADC) | TX audio out (sigma-delta) | Source |
|---|---|---|---|
| ESP32 (classic) | GPIO36 (VP) | GPIO26 | `lib/LibAPRS_ESP32/AFSK.cpp` `adc_pins[]`, `sigmadelta_init()` |
| ESP32-S3 | GPIO1 | GPIO2 | same |
| ESP32-S3 `TTGO-TWR` | GPIO1 | GPIO18 | same |
| ESP32-C3 | GPIO0 | GPIO1 | same |
| ESP32-C6 | GPIO0 | GPIO26 (default branch of the code) | same — **not verified on hardware**, check that this pin exists on your module |

The TX output is a pulse-density (sigma-delta) signal: it needs a low-pass filter before the radio's mic
input. Both ESP32DR boards have one (an RC network on the Simple board, an active filter on the SA868 board).

## Radio control pins (configurable)

Set on **Modules → Radio wiring**. `-1` means "not used". Changes take effect after a reboot.

| Function | Field (JSON key) | Default ESP32 | Default ESP32-S3 | Default ESP32-C3 | Default T-TWR |
|---|---|---|---|---|---|
| PTT | `rfPTT` / active `rfPTTAct` | GPIO32, active HIGH | GPIO5, active HIGH | GPIO3, active LOW | GPIO41, active LOW |
| Squelch input (SQL) | `rfSQL` / `rfSQLAct` | -1 | -1 | -1 | -1 |
| Module UART TX | `rfTx` | GPIO13 | GPIO17 | -1 | GPIO39 |
| Module UART RX | `rfRx` | GPIO14 | GPIO18 | -1 | GPIO48 |
| Module power-down (PD) | `rfPD` / `rfPDAct` | GPIO27, active HIGH | GPIO4, active HIGH | -1 | GPIO40, active HIGH |
| Module H/L power | `rfPWR` / `rfPWRAct` | -1 | -1 | -1 | GPIO38 |
| Module UART baud | `rfBaudrate` | 9600 | 9600 | 9600 | 9600 |

Source: `src/main.cpp` `defaultConfig()`.

### How the PTT pin is driven

From `setPtt()` in `lib/LibAPRS_ESP32/AFSK.cpp`:

- **PTT active HIGH**: push-pull output, HIGH while transmitting, LOW otherwise. Use it with a transistor
  that pulls the radio's PTT line to ground (as on both ESP32DR boards).
- **PTT active LOW**: open-drain output, pulled LOW while transmitting and released (high impedance)
  otherwise. Released means "not driven": the radio side must provide its own pull-up.

On the classic ESP32 the PTT is set with a guarded `pinMode()` (`pinModeSafe()`): setting GPIO32–39 as an
output used to also enable the output of GPIO0–7 (GPIO32 → GPIO0, the BOOT button), which froze the
station. This fork fixed it.

```mermaid
flowchart TD
    Q["Frame in TX queue"] --> W{"Quiet time over?<br/>(TX time slot)"}
    W -- no --> W
    W -- yes --> D{"Channel busy?<br/>(DCD)"}
    D -- "yes, retries < 8" --> R["Wait random 100–1000 ms"] --> D
    D -- "no, or 8 retries" --> ON["setPtt(true)<br/>PTT on, RX sampling paused"]
    ON --> PRE["Preamble (TX delay)<br/>flags"] --> DATA["Frame(s): AX.25 or FX.25"] --> OFF["ISR: modem stop<br/>pttOff flag"]
    OFF --> REL["taskAPRS: setPtt(false)<br/>back to RX"]
    ON -. "every 10 ms" .-> TO{"TX longer than<br/>Ax25TxTimeoutMs()?"}
    TO -- yes --> AB["Ax25TxAbort()<br/>queue dropped, PTT off"]
```

`Ax25TxTimeoutMs()` = 5000 ms + TX delay + TX tail + the time to send a full frame buffer at the current
baud rate (source: `lib/LibAPRS_ESP32/AX25.cpp`).

### Squelch (SQL) input

If the radio's squelch output is wired to the ESP32, set **SQL GPIO** and its active level: on the classic
ESP32 the firmware then samples audio only while the squelch is open. If it is **not wired**, set
**SQL GPIO = -1**; the station listens all the time and finds packets by the audio itself. A configured but
unconnected SQL pin reads a floating input and the station may never decode anything.

| Board | SQL GPIO |
|---|---|
| ESP32DR Simple (external radio by cable) | `-1` |
| ESP32DR SA868 | `33`, active LOW (module `AUDIO_ON` output) — from the project README |
| Other radio with its squelch output wired | The GPIO it is wired to |

## ESP32DR SA868 board

Schematic: [`doc/ESP32DR_SA868/ESP32DR_SA868_sch.pdf`](https://github.com/ltiisidii/ESP32APRS_Audio/blob/master/doc/ESP32DR_SA868/ESP32DR_SA868_sch.pdf)
(rev 1.0, 2021-11-12, HS5TQA). Build environment: `esp32-sh1106`.

What the schematic shows:

| Block | Connection |
|---|---|
| RX audio | SA868 `AF_OUT` → trimmer **RP1 (SPK)** → active low-pass filter (MCP6242) → ESP32 `VP` (GPIO36) |
| TX audio | ESP32 `D26` → active low-pass filter (MCP6242) → trimmer **RP2 (MIC)** → SA868 `MIC_IN` |
| PTT | ESP32 GPIO → 2N3904 NPN transistor → SA868 `PTT` (so the GPIO is active HIGH) |
| Display | 0.96"/1.3" OLED on I2C (`D21` / `D22`) |
| GPS header | `H1` "UART2", 4 pins, through 100 Ω resistors to `TX2` / `RX2` |
| RF | SA868 `ANT` → VHF band-pass filter (144–148 MHz) → antenna connector |
| LEDs | PWR, RX, TX |

The module UART, PD and AUDIO_ON lines go to the GPIOs given by the firmware defaults above (UART 13/14,
PD 27) and the README (SQL 33). These individual nets were not traced in the schematic for this wiki.

**Receive level**: adjust **SPK (RP1)** only, until packets show **−10 to −20 dBV** on the TNC2 terminal
meter. Above about −10 dBV the ADC clips. **MIC (RP2)** sets the transmit deviation; do not use it to fix
reception. See [Radio and Modem](EN-Radio-and-Modem).

**GPS**: on ESP32 boards with an RF module, UART1 talks to the module. Use **UART2** for a GPS (the 4-pin
header on this board).

## ESP32DR Simple (external radio)

Schematic: [`doc/ESP32DR_Simple_Schematic.pdf`](https://github.com/ltiisidii/ESP32APRS_Audio/blob/master/doc/ESP32DR_Simple_Schematic.pdf).
A 64×58 mm single-sided board for an ESP32 DOIT DevKit, with a 6-pin RJ11 jack to the radio, a 2N3904 PTT
transistor, RP1 (10 kΩ, RX level) and RP2 (1 kΩ, TX level).

RJ11 connections for some radios, as published by the original project (README):

| Radio | RJ11-1 (+VIN) | RJ11-2 (SPK) | RJ11-3 (PTT) | RJ11-4 (GND) | RJ11-5 (MIC) | RJ11-6 (SQL) |
|---|---|---|---|---|---|---|
| Alinco DR-135 (DB9) | - | 2 | 7 | 5 | 9 | 1 |
| Icom IC-2200 (RJ45) | - | SP | 4 | 5 | 6 | - |
| Yaesu FT-2800 (RJ11) | - | SP | 1 | 3 | 2 | - |
| Handheld mic cable | - | SPK | PTT | GND | MIC | - |

Original notes for this board: R18 and R19 may be left out; D1/D2 may be replaced by 10 nF capacitors;
**when connecting to an external microphone input, change R4 to 100 kΩ**. Wiring drawings for each radio
are in the repository `image/` folder (`ESP32DR_DR135.png`, `ESP32DR_IC2200.png`, `ESP32DR_FT2800.png`,
`ESP32DR_HT.png`, `ESP32DR_RxOnly.png`).

> [!NOTE]
> These radio pinouts come from the original author and were not re-checked for this wiki. Confirm them
> against your radio's service manual before wiring.

## Other default pins

| Function | ESP32 | ESP32-S3 | ESP32-C3 | T-TWR |
|---|---|---|---|---|
| I2C 0 SDA / SCL (display builds) | 21 / 22 | 42 / 41 | 5 / 6 | 8 / 9 (forced at start) |
| UART0 RX / TX | 3 / 1 | 44 / 43 | 3 / 1 (same branch as ESP32) | 44 / 43 |
| UART1 RX / TX | 18 / 19 | 18 / 17 | 21 / 20 | 5 / 6 (enabled, GNSS) |
| Status LEDs | TX GPIO4, RX GPIO2 | NeoPixel GPIO48 | NeoPixel GPIO2 | NeoPixel GPIO42 |
| BOOT button | GPIO0 | board BOOT pin | board BOOT pin | board BOOT pin |

Source: `src/main.cpp` `defaultConfig()`, `platformio.ini` `STRIP_PIN`.

## Related pages

[Supported Hardware](EN-Supported-Hardware) · [Radio and Modem](EN-Radio-and-Modem) ·
[First-Time Configuration](EN-First-Time-Configuration) · [Troubleshooting](EN-Troubleshooting)
