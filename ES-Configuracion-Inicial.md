[English](EN-First-Time-Configuration) | **Español**

# Configuración inicial

## Requisitos

- Firmware instalado ([Instalación](ES-Instalacion)).
- Licencia de radioaficionado e indicativo: la estación solo transmite con un indicativo válido.
- Un teléfono o computadora con WiFi.

## Valores de fábrica que importan

| Opción | Valor por defecto | Fuente |
|---|---|---|
| Modo WiFi | Punto de acceso + cliente | `defaultConfig()` |
| Nombre / contraseña del punto de acceso | `ESP32APRS_Audio` / `esp32aprs` | `include/config.h` |
| Dirección del punto de acceso | `http://192.168.4.1` | Valor por defecto del soft-AP del ESP32 |
| Login web | `admin` / `admin` | `defaultConfig()` |
| Indicativos de todos los roles | `NOCALL` | `defaultConfig()` |
| Todos los roles (iGate, digi, tracker, WX, telemetría) | Apagados | `defaultConfig()` |
| Frecuencia de radio | 144,390 MHz RX/TX | `defaultConfig()` |
| Control del módulo de radio | Apagado, salvo T-TWR | `defaultConfig()` |
| Zona horaria | UTC−3 | `defaultConfig()` |
| Posición por defecto | −40,763, −71,635 (de relleno) | `include/config.h` |
| Servidor APRS-IS | `rotate.aprs2.net:14580`, filtro `m/10` | `include/config.h` |

> [!IMPORTANT]
> La posición por defecto es solo de relleno. Cargá tus propias coordenadas antes de activar cualquier
> baliza.

## Paso a paso

### 1. Conectarse a la estación

Conectate a la red WiFi **ESP32APRS_Audio** (contraseña `esp32aprs`) y abrí `http://192.168.4.1`.
Ingresá con `admin` / `admin`.

### 2. Cambiar las dos contraseñas

- **System → Web login**: nuevo usuario y contraseña.
- **WiFi → Access point**: nueva contraseña (al menos 8 caracteres).

Los cambios de WiFi se aplican después de reiniciar; la página lo ofrece al guardar.

### 3. Conectarse a tu red

**WiFi → Client (multi station)**: habilitalo y después habilitá uno o más de los 5 lugares de red con su
SSID y contraseña. La estación se conecta a la red habilitada con mejor señal. Dejá también el punto de
acceso habilitado, o podrías quedarte sin acceso (la página no deja guardar con los dos deshabilitados).

Después del reinicio, buscá la nueva dirección de la estación en tu router, o seguí usando el punto de
acceso.

### 4. Poner la hora

**System → Clock**: zona horaria y servidor NTP (`pool.ntp.org` por defecto). Sin Internet, usá
*Set to this computer's time*. Los objetos necesitan una hora UTC válida para enviarse.

### 5. Radio

Página **Radio**:

- En placas con módulo SA818/SA868 o SR_FRS (ESP32DR SA868, T-TWR): *Enable*, elegí *Module type* y la
  frecuencia de TX/RX (144,390 MHz en la mayor parte de América, 144,800 MHz en Europa).
- Con una radio externa: dejá *Enable* apagado y fijá la frecuencia en la radio.
- Revisá los pines de **Modules → Radio wiring** (PTT, SQL) — ver
  [Cableado del hardware](ES-Cableado-de-Hardware).

### 6. Nivel de recepción

Abrí **TNC2 terminal** y mirá el medidor de audio cuando llegan paquetes. Ajustá el nivel de recepción
(volumen de la radio, o el preset SPK en las placas ESP32DR) hasta que los paquetes marquen
**−10 a −20 dBV**. Detalles: [Radio y módem](ES-Radio-y-Modem#nivel-de-audio-de-recepción).

### 7. Activar lo que debe hacer la estación

| Rol | Página | Mínimo a configurar |
|---|---|---|
| iGate | [iGate](ES-APRS-iGate) | Indicativo + SSID, servidor, posición |
| Digipeater | [Digipeater](ES-APRS-Digipeater) | Indicativo + SSID, posición |
| Tracker | [Tracker](ES-Tracker-y-GPS) | Indicativo + SSID, GPS o posición fija |
| Meteorología | [Meteorología](ES-Meteorologia-y-Sensores) | Indicativo + SSID, sensores |
| Telemetría | [Telemetría](ES-Telemetria) | Indicativo + SSID |
| Objetos | [Objetos](ES-Objetos-APRS) | Nombre del objeto, posición, símbolo |

El passcode de APRS-IS lo calcula la estación a partir del indicativo; no se ingresa.

### 8. Verlo funcionar

El **Dashboard** muestra las últimas estaciones escuchadas con su nivel de audio y contadores de paquetes
recibidos, transmitidos, pasados a Internet y descartados. **Diagnostics** muestra la causa del arranque,
el historial de la conexión APRS-IS y si un digipeater repitió tus propios paquetes.

## Ejemplo: iGate de solo recepción con radio externa

| Página | Opción | Valor |
|---|---|---|
| Radio | Enable | Apagado |
| Modules → Radio wiring | SQL GPIO | `-1` (no cableado) |
| iGate | Enable | Encendido |
| iGate | Callsign / SSID | tu indicativo / `-10` |
| iGate | Server / Port / Filter | `rotate.aprs2.net` / `14580` / `m/10` |
| iGate | RF → Internet | Encendido |
| iGate | Internet → RF | Apagado |
| iGate → Position | Beacon / Location | Encendido / Fixed, tu latitud y longitud |
| iGate → Position | Send to RF / Send to Internet | Apagado / Encendido |

## Páginas relacionadas

[Interfaz web](ES-Interfaz-Web) · [iGate APRS](ES-APRS-iGate) · [Solución de problemas](ES-Solucion-de-Problemas)
