[English](EN-Web-Interface) | **Español**

# Interfaz web

La estación se configura y supervisa desde un navegador en una computadora o un teléfono. La interfaz es
una pequeña aplicación offline: HTML, CSS y JavaScript planos guardados comprimidos con gzip en el firmware
(`web/`, empaquetados por `tools/embed_web.py`). No carga fuentes, scripts ni frameworks de Internet. Las
páginas hablan con el firmware mediante una API JSON (`src/webapi.cpp`).

![Dashboard](https://raw.githubusercontent.com/ltiisidii/ESP32APRS_Audio/master/docs/images/ui-dashboard.png)

## Acceso

- Dirección: `http://192.168.4.1` en el punto de acceso de la estación, o la dirección que le dio tu router.
- Login: autenticación HTTP Basic, por defecto `admin` / `admin` (cambialo en **System → Web login**).
- Solo HTTP (sin HTTPS). Ver [Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad).

Cuando vence el login guardado en el navegador, las llamadas a la API en segundo plano reciben un `401`
JSON y la página muestra un aviso de "sesión vencida" en lugar de una ventana de login inesperada.

## Menú

| Grupo | Página | Para qué sirve |
|---|---|---|
| Status | **Dashboard** | Lista de últimos escuchados (indicativo, símbolo, path, comentario/datos, distancia, nivel de audio, enlace a aprs.fi), estadísticas, radio, red, sistema, GPS y Bluetooth |
| | **TNC2 terminal** | Cada paquete decodificado en formato TNC2, con medidor de nivel de audio RX (mVrms y dBV) |
| | **GPS** | Fix, posición, satélites y el flujo NMEA crudo |
| | **Messages** | Mensajes APRS como conversaciones (67 caracteres), con estado de confirmación |
| APRS | **Radio** | Módulo de RF (frecuencia, CTCSS, ancho, potencia, volumen, squelch) y módem (tipo, FX.25, de-énfasis, time slot, preámbulo) |
| | **iGate** | Estación, servidor APRS-IS, reglas de pasarela, posición, PHG, telemetría |
| | **Digipeater** | Estación, demora y tipos a repetir, posición, telemetría |
| | **Tracker** | Estación, posición, SmartBeaconing, telemetría |
| | **Weather** | Estación, posición, qué sensor alimenta cada valor meteorológico |
| | **Telemetry** | Telemetría del sistema: 5 canales analógicos y 8 digitales |
| | **Objects** | Hasta 5 objetos APRS, con estado en vivo y botón *Kill now* |
| Network | **WiFi** | Punto de acceso, redes cliente, potencia WiFi, Bluetooth |
| | **VPN** | WireGuard |
| Hardware | **Sensors** | 10 lugares de sensores con lecturas en vivo |
| | **Modules** | Cableado de la radio, GNSS, UARTs, I2C, 1-Wire, contadores, Modbus, TNC externo, KISS sobre TCP, PPPoS, canales de comandos AT, corrección de temperatura de CPU |
| System | **System** | Nombre de host, reinicio automático, reloj, login web, paths de usuario, ahorro de energía, pantalla, reiniciar, recargar, valores de fábrica |
| | **Diagnostics** | Causa de arranque, reinicios del supervisor, etapa del loop, memoria, log de configuración del módulo, escaneo I2C, conexiones APRS-IS, eco RF propio, decisiones Internet → RF, KISS sobre TCP |
| | **Files** | Archivos de LittleFS: descargar, subir, borrar, formatear |
| | **About** | Placa, firmware, chip, flash, créditos, datos de WiFi, actualización de firmware |

## Cómo se guarda

Cada página de configuración se arma con la configuración actual (`GET /api/config`). *Save* envía **solo
los campos que cambiaron** (`POST /api/config`); el firmware los aplica, guarda `/default.cfg` de forma
atómica y responde si hace falta reiniciar:

- Radio, módem, APRS-IS, balizas, reloj: se aplican al instante.
- WiFi, Bluetooth y la página **Modules** (cableado): necesitan reiniciar; un aviso lo ofrece.
- Contraseñas y claves nunca se envían al navegador: se muestran como `********`. Si se deja la máscara
  sin tocar, se conserva el valor guardado.

## Contadores del Dashboard

| Contador | Significado |
|---|---|
| Packet RX | Tramas decodificadas por RF |
| Packet TX (radio) | Tramas transmitidas solo por RF |
| Sent to Internet | Paquetes propios de esta estación enviados a APRS-IS |
| RF → INET / INET → RF | Paquetes pasados en cada sentido |
| Digi | Paquetes repetidos por el digipeater |
| Drop / error | Paquetes no pasados o no repetidos |
| FX.25 RX | Tramas recibidas como FX.25, y cuántas necesitaron corrección |

## Endpoints de la API

Todos requieren login. Con menos de 70 000 bytes de heap libre (o un bloque libre máximo de 24 000 bytes)
los endpoints `/api/*` responden `503 busy` con `Retry-After: 1`, y la página reintenta.

| Método | Ruta | Uso |
|---|---|---|
| GET | `/api/config` | Toda la configuración (secretos enmascarados) |
| POST | `/api/config` | Aplicar un parche JSON parcial |
| GET | `/api/meta` | Listas para los formularios (módulos, módems, paths, tipos de sensor, funciones de esta compilación) |
| GET | `/api/info` | Estado en vivo (usado por Dashboard y Diagnostics) |
| GET | `/api/lastheard`, `/api/monitor`, `/api/gnss` | Últimos escuchados, monitor TNC2, GPS |
| GET/POST | `/api/messages`, `/api/messages/send` | Mensajes |
| GET/POST | `/api/objects`, `/api/objects/kill` | Objetos |
| GET | `/api/sensors`, `/api/radiolog`, `/api/about` | Lecturas de sensores, log del módulo, datos de About |
| POST | `/api/time`, `/api/reboot`, `/api/reload`, `/api/factory` | Reloj, reinicio, recargar configuración, valores de fábrica |
| GET/POST | `/api/files`, `/api/files/get`, `/api/files/upload`, `/api/files/delete`, `/api/files/format` | Gestor de archivos |
| POST | `/update` | Subida de firmware (multipart, campo `update`) |

Ejemplo, leer la configuración desde un script:

```bash
curl -u admin:tucontraseña http://192.168.4.1/api/config
```

## Capturas de pantalla

| | |
|---|---|
| ![TNC2 terminal](https://raw.githubusercontent.com/ltiisidii/ESP32APRS_Audio/master/docs/images/ui-terminal.png) | ![Radio](https://raw.githubusercontent.com/ltiisidii/ESP32APRS_Audio/master/docs/images/ui-radio.png) |
| ![iGate](https://raw.githubusercontent.com/ltiisidii/ESP32APRS_Audio/master/docs/images/ui-igate.png) | ![Objects](https://raw.githubusercontent.com/ltiisidii/ESP32APRS_Audio/master/docs/images/ui-objects.png) |
| ![Modules](https://raw.githubusercontent.com/ltiisidii/ESP32APRS_Audio/master/docs/images/ui-modules.png) | |

## Páginas relacionadas

[Configuración inicial](ES-Configuracion-Inicial) · [Referencia de configuración](ES-Referencia-de-Configuracion) ·
[Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad)
