[English](EN-APRS-IS-Connectivity) | **Español**

# Conectividad APRS-IS

## Para qué sirve

APRS-IS es la columna vertebral de APRS en Internet. El iGate mantiene una conexión TCP con un servidor
APRS-IS: sube los paquetes escuchados por RF y las balizas propias, y recibe los paquetes que selecciona su
filtro de servidor. Esta página también cubre los enlaces de red que llevan esa conexión.

## Enlaces de red

| Enlace | Dónde | Notas |
|---|---|---|
| Cliente WiFi | **WiFi → Client** | Hasta 5 redes; se usa la habilitada con mejor señal |
| Punto de acceso WiFi | **WiFi → Access point** | Siempre útil como entrada de mantenimiento; encendido por defecto |
| Celular (PPPoS) | **Modules → Cellular modem** | Compilaciones con `PPPOS`; NAPT opcional para compartirlo por WiFi |
| VPN WireGuard | **VPN** | Túnel a tu propio servidor, p. ej. para entrar a la web a distancia |

Recuperación del WiFi (`src/main.cpp` `taskNetwork()`): cuando el enlace cliente está caído la estación
reintenta cada 30 s; cada 4.º intento escanea todas las redes configuradas; después de 10 intentos fallidos
(unos 5 minutos) reinicia el WiFi por completo. Mientras tanto el punto de acceso sigue activo.

```mermaid
flowchart TD
    BOOT["Arranque: carga /default.cfg<br/>(o .bak)"] --> MODE{"Modo WiFi"}
    MODE -- "AP" --> AP["Punto de acceso<br/>192.168.4.1"]
    MODE -- "STA / AP+STA" --> STA["wifiConnection():<br/>red habilitada con mejor señal"]
    STA --> UP{"¿Conectado?"}
    UP -- no --> RETRY["Reintenta cada 30 s<br/>escanea cada 4.º intento<br/>reinicia el WiFi tras 10"] --> UP
    UP -- sí --> NTP["Hora por NTP (diaria)"]
    NTP --> VPN["WireGuard (si está habilitado)"]
    UP -- sí --> IS{"¿iGate habilitado?"}
    IS -- sí --> CON["APRSConnect():<br/>TCP + línea de login"]
    CON --> RX["Lee líneas<br/>(# keepalive ~20 s)"]
    RX -- "120 s sin datos" --> DROP["Desconecta, reintenta en 5 s"] --> CON
    CON -- "conexión perdida" --> WAIT["Reintenta cada 30 s"] --> CON
    PPP["Módem PPPoS"] -. "enlace alternativo" .-> IS
```

## Login

El firmware envía una línea de login después de conectarse (`APRSConnect()`):

```text
user LU1ABC-10 pass 12345 vers ESP32APRS_Audio V1.8d filter m/10
```

- **user**: indicativo y SSID del iGate, o el **Item/Object name** del iGate cuando hay uno.
- **pass**: lo calcula el firmware a partir del indicativo.
- **filter**: el campo **Server filter** (hasta 29 caracteres).

Usá el puerto **14580** (puerto con filtro). Ejemplos de servidor: `rotate.aprs2.net` (rotación mundial,
el valor por defecto), o una rotación regional de la red APRS2.

## Filtro de servidor

Filtros habituales (ver la documentación de filtros de APRS-IS enlazada desde la página iGate):

| Filtro | Recibe |
|---|---|
| `m/10` | Todo lo que está a menos de 10 km de la posición de la estación (por defecto) |
| `r/-40.76/-71.63/50` | Todo lo que está a menos de 50 km de un punto |
| `b/LU1ABC*` | Paquetes de esos indicativos |
| `t/m` | Solo mensajes |

El filtro controla lo que la estación **recibe** de APRS-IS. Con **Internet → RF** apagado, nada de lo
recibido sale por RF; con él encendido, se aplican las
[reglas Internet → RF](ES-APRS-iGate#internet--rf). Un filtro amplio cuesta memoria y CPU; mantenelo chico.

## Comportamiento de la conexión

| Evento | Comportamiento |
|---|---|
| Sin conexión | Nuevo intento cada 30 s |
| 120 s sin datos del servidor | Desconecta y reintenta a los 5 s (el servidor envía un keepalive cada ~20 s) |
| Reconectado | La posición propia se reenvía a los 10 s **solo** si APRS-IS no recibió la última |
| Cambio de configuración (indicativo, servidor, puerto, filtro, habilitación) | Reconecta |
| Ocupado más de 2 s | La línea se descarta (queda registrado) en lugar de bloquear la tarea |

**Diagnostics → APRS-IS** muestra: si está conectado, el servidor, los logins desde el arranque, las caídas
de conexión, y la hora y el motivo de la última caída.

## Memoria

Cada línea se lee en un buffer fijo de 512 bytes (`taskNetwork()`), así un filtro con mucho tráfico no
fragmenta el heap. Con **Internet → RF** apagado, nada de lo recibido de Internet se guarda en la lista de
últimos escuchados.

## Páginas relacionadas

[iGate APRS](ES-APRS-iGate) · [Configuración avanzada](ES-Configuracion-Avanzada) ·
[Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad) · [Solución de problemas](ES-Solucion-de-Problemas)
