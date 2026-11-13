[English](EN-Security-and-Reliability) | **Español**

# Seguridad y confiabilidad

## Seguridad

### Qué protege a la estación

| Elemento | Protección | Fuente |
|---|---|---|
| Páginas web y `/api/*` | Login HTTP Basic (`httpUser` / `httpPass`) | `src/webapi.cpp` `authOk()` |
| `/ota_url`, `/check_version` | Login HTTP Basic | `src/webservice.cpp` |
| Contraseñas y claves en la API | Nunca se envían al navegador (`********`) | `src/config.cpp` `configMaskSecrets()` |
| Punto de acceso | Contraseña WPA2 (al menos 8 caracteres) | Página WiFi |
| BLE | Passkey opcional (`btPin`) | `src/main.cpp` `bluetooth_init()` |

### Limitaciones conocidas

> [!WARNING]
> Leé esto antes de exponer la estación a cualquier red que no controles por completo.

| Limitación | Consecuencia | Qué hacer |
|---|---|---|
| **El endpoint de subida de firmware `/update` no verifica el login** (igual que en el firmware original V1.8) | Cualquiera que llegue al puerto web puede subir un firmware | Mantené la estación en una red de confianza; nunca redirijas su puerto web a Internet; usá la VPN WireGuard para el acceso remoto |
| HTTP sin cifrar (sin TLS) | La contraseña de Basic-auth viaja en base64, legible en la red | Cambiá la contraseña por defecto; usá la VPN o una LAN de confianza |
| Credenciales por defecto `admin` / `admin` y contraseña del AP `esp32aprs` | Cualquiera cerca puede conectarse e ingresar | Cambiá ambas en la configuración inicial |
| KISS sobre TCP no tiene contraseña | Con *Allow TX* encendido, cualquiera en la red puede transmitir a través de la estación | Dejá *Allow TX* apagado salvo en una red de confianza |
| Comandos AT por mensajes APRS (`cmdOnMsg`) | Cualquiera que pueda enviar un mensaje al indicativo de la estación podría cambiar opciones | Dejalo apagado |
| Los archivos de firmware no están firmados | Solo se publica una lista de sumas de verificación | Descargá desde la página oficial de Releases y verificá `SHA256SUMS.txt` |
| OTA en línea (`/ota_url`) descarga desde la URL que se le indique | Sin verificación de firma | La interfaz web no lo usa; `OTA_SERVER_URL` está vacío por defecto |

### Cifrado de mensajes — nota legal

La función de mensajes puede cifrar el texto con AES (`msgEncrypt`, `msgAESKey`; la clave por defecto es
la misma en todos los firmwares). **Muchos países prohíben el contenido cifrado en las frecuencias de
radioaficionados.** Revisá las condiciones de tu licencia antes de activarlo; viene apagado por defecto.

## Confiabilidad

El objetivo principal del fork es una estación que funcione sola. Los mecanismos de abajo están en el
código; la mayoría los agregó este fork.

### Supervisor de tareas

`src/supervisor.cpp` ejecuta una tarea de alta prioridad (prioridad 12) que revisa la estación cada
segundo:

| Control | Límite | Acción |
|---|---|---|
| `taskAPRS` viva (cola de TX, balizas, iGate/digi) | 60 s sin señal de vida | Reinicio |
| `taskAPRSPoll` viva (demodulador) | 30 s | Reinicio |
| `taskNetwork` viva (WiFi, APRS-IS, NTP) | 300 s | Reinicio |
| `loop()` vivo (OLED, botón) | 60 s | Reinicio, indicando la etapa donde se trabó |
| Muestreo de audio RX activo (no durante TX ni con squelch cerrado) | 30 s sin muestras nuevas | Reinicio |
| RX pausado a propósito (OTA, guardado) | 300 s | Reinicio |
| Mayor bloque libre del heap | por debajo de 8192 bytes durante 180 s | Reinicio ("heap in pieces") |
| Informe de salud en el log | cada 10 min | Heap, mayor bloque, cuenta del ADC, muestras perdidas, margen de pila de las tareas |
| Firmware OTA nuevo | tras 120 s funcionando bien | Lo confirma (cancela el rollback) |

El motivo de un reinicio del supervisor se guarda en NVS y se muestra en el Dashboard y en
**Diagnostics → Supervisor restart**. Al supervisor lo vigila a su vez el task watchdog de ESP-IDF.

```mermaid
flowchart TD
    T1["taskAPRS"] -- "supervisorFeed()" --> SV
    T2["taskAPRSPoll"] -- "supervisorFeed()" --> SV
    T3["taskNetwork"] -- "supervisorFeed()" --> SV
    T4["loop()"] -- "supervisorFeed()" --> SV
    ADC["Contador de la ISR del ADC"] --> SV
    HEAP["Mayor bloque libre del heap"] --> SV
    SV["taskSupervisor<br/>cada 1 s, prioridad 12"] --> CHK{"¿Se superó<br/>algún límite?"}
    CHK -- no --> OTA{"¿120 s en marcha y OTA<br/>pendiente de verificar?"}
    OTA -- sí --> CONF["esp_ota_mark_app_valid_cancel_rollback()"]
    CHK -- sí --> NVS["Guarda el motivo en NVS<br/>'supervisor/why'"]
    NVS --> RST["esp_restart()"]
    RST --> BOOT["setup(): fullResetIfPartial()"]
    BOOT --> FULL["Reset completo por watchdog RTC<br/>(la radio vuelve a funcionar)"]
    TWDT["Task watchdog de ESP-IDF"] -. vigila .-> SV
```

### Reset completo después de un reinicio parcial

Un reinicio por software, un cuelgue o un reset de watchdog reinician la CPU pero no el dominio RTC; en la
placa ESP32DR SA868 la radio quedaba sorda. Al principio de `setup()`, `fullResetIfPartial()` convierte ese
reinicio en un reset completo mediante el watchdog RTC (como presionar EN). La causa original se guarda en
NVS y se muestra como "Last start". Si un firmware recién instalado todavía está a prueba, el reset completo
espera hasta que el supervisor lo confirma.

Por eso, **después de una actualización OTA la placa se reinicia una vez más unos 2 minutos después**: es la
confirmación seguida del reset completo, y la estación vuelve a enviar sus balizas de arranque.

### Otras protecciones

| Protección | Detalle | Fuente |
|---|---|---|
| Tiempo máximo de PTT | Fuerza RX si una transmisión no termina | `taskAPRS()`, `Ax25TxTimeoutMs()` |
| Guardado atómico de la configuración | `.tmp` + verificación + `.bak` | `src/config.cpp` |
| La API web rechaza trabajo con poca memoria | HTTP 503 con menos de 70 KB de heap libre o 24 KB de mayor bloque | `src/webapi.cpp` |
| Servidor web reforzado | AsyncTCP incluido con controles de asignación y límite de clientes; cola de 128 | `lib/AsyncTCP`, `platformio.ini` |
| APRS-IS sin fragmentar el heap | Buffer de línea fijo de 512 bytes | `taskNetwork()` |
| Buffers acotados desde RF y APRS-IS | Control de longitud en cada copia | `src/igate.cpp`, `src/main.cpp` |
| Desborde de `millis()` a los 49,7 días | Tiempo de 64 bits para los timers de balizas y telemetría | `millis64()` |
| Separación de la baliza de estado | Al menos 60 s de la baliza de posición | `include/beacon_gap.h` |
| Botón BOOT seguro | La pulsación larga reinicia en lugar de apagar; WiFi apagado solo 10 minutos | `src/main.cpp` `loop()` |
| Fuga GPIO32 → GPIO0 (ESP32 clásico) | `pinMode()` protegido para PTT/PWR | `AFSK.cpp` `pinModeSafe()` |

## Recomendaciones para una estación desatendida

1. Cambiá todas las contraseñas por defecto; mantené la estación fuera de Internet público (VPN para el
   acceso remoto).
2. Dejá **Automatic reboot** en 0: el supervisor se ocupa de las fallas reales.
3. Usá un `-update.bin` de la página de Releases; esperá el reinicio de confirmación después de actualizar.
4. Revisá **Diagnostics** después de unos días: reinicios del supervisor, caídas de APRS-IS, eco RF propio.
5. Mantené apagados KISS TX y los comandos AT por mensajes.

## Páginas relacionadas

[Actualizaciones OTA](ES-Actualizaciones-OTA) · [Arquitectura](ES-Arquitectura) · [Solución de problemas](ES-Solucion-de-Problemas)
