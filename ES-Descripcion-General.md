[English](EN-Project-Overview) | **Español**

# Descripción general

## Qué es

ESP32APRS_Audio convierte una placa ESP32 y una radio de FM en una estación APRS completa. El ESP32
muestrea el audio de recepción con su ADC, lo demodula por software y genera él mismo el audio de
transmisión (salida sigma-delta, filtrada a analógica). No usa un chip TNC externo.

El mismo firmware puede cumplir varios roles a la vez:

| Rol | Qué hace | Página |
|---|---|---|
| iGate | Envía los paquetes escuchados por RF a la red APRS-IS en Internet; opcionalmente pasa paquetes elegidos de Internet a RF | [iGate APRS](ES-APRS-iGate) |
| Digipeater | Repite paquetes por RF según las reglas WIDEn-N / TRACEn-N, con supresión de duplicados | [Digipeater APRS](ES-APRS-Digipeater) |
| Tracker | Envía su propia posición (fija o GPS), con SmartBeaconing | [Tracker y GPS](ES-Tracker-y-GPS) |
| Meteorología | Envía informes meteorológicos APRS a partir de sensores externos | [Meteorología y sensores](ES-Meteorologia-y-Sensores) |
| Telemetría | Envía contadores de la estación y valores de sensores como telemetría APRS | [Telemetría](ES-Telemetria) |
| Objetos | Anuncia hasta 5 objetos APRS fijos (repetidoras, eventos, lugares) | [Objetos APRS](ES-Objetos-APRS) |
| Mensajes | Envía y recibe mensajes APRS desde la página web | [Interfaz web](ES-Interfaz-Web) |

Cada rol tiene su propio indicativo/SSID, símbolo, path y configuración de balizas.

## Para quién es

- **Operadores** que quieren un iGate o digipeater económico: una placa lista (ESP32DR SA868, LilyGO T-TWR
  Plus) o un ESP32 DevKit cableado a una radio existente.
- **Integradores de hardware** que arman su propia interfaz: los GPIO de control de la radio se configuran
  desde la web (los pines de audio son fijos por chip, ver [Cableado del hardware](ES-Cableado-de-Hardware)).
- **Desarrolladores**: proyecto PlatformIO, framework Arduino sobre ESP-IDF, tests que corren el módem en
  una PC.

## El fork y su objetivo

Este fork parte del firmware original **V1.8** (commit `9a41b72` de upstream, 2026-07-12). Su objetivo es
una estación que funcione sola durante años, al menos tan confiable como un TNC de hardware dedicado. La
mayoría de los cambios apuntan a la estabilidad: supervisor de tareas, rollback de OTA, tiempo máximo de
PTT, guardado atómico de la configuración y una interfaz web reescrita. Ver
[Cambios y atribución](ES-Cambios-y-Atribucion).

## Cómo funciona, en un dibujo

```mermaid
flowchart LR
    RADIO["Radio FM / módulo SA868"] -- "audio RX" --> ADC["ADC del ESP32"]
    ADC --> DEMOD["Demodulador por software<br/>(AFSK 1200/300, V.23, G3RUH 9600*)"]
    DEMOD --> AX25["Decodificador AX.25 / FX.25"]
    AX25 --> APP["Lógica de la estación<br/>iGate · Digi · Tracker · WX · TLM"]
    APP --> TXQ["Cola de TX"]
    TXQ --> MOD["Modulador<br/>salida sigma-delta"]
    MOD -- "audio TX + PTT" --> RADIO
    APP <--> NET["WiFi / PPPoS<br/>APRS-IS · web · KISS TCP"]
    WEB["Navegador web"] <--> NET
```

\* G3RUH 9600 bd solo se ofrece en las compilaciones para ESP32-S3.

## Límites a conocer antes de empezar

- **Solo paquetes de texto.** El firmware trabaja con texto APRS (formato TNC2) y no admite un byte NUL
  (0x00) dentro de un paquete.
- **Un solo canal de radio.** Hay un módem y un puerto de RF.
- **Los niveles de audio importan.** El audio de recepción debe estar bien ajustado o se pierden paquetes;
  ver [Radio y módem](ES-Radio-y-Modem).
- **La seguridad es básica.** El login web usa autenticación HTTP Basic sobre HTTP sin cifrar. Ver
  [Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad).

## Páginas relacionadas

[Funciones](ES-Funciones) · [Hardware soportado](ES-Hardware-Soportado) ·
[Arquitectura](ES-Arquitectura) · [Fundamentos de APRS](ES-Fundamentos-de-APRS)
