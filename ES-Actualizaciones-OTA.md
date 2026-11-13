[English](EN-OTA-Updates) | **Español**

# Actualizaciones de firmware OTA

## Para qué sirve

Actualizar el firmware desde la página web, sin USB, conservando la configuración, con vuelta automática
al firmware anterior si el nuevo no funciona bien.

## Requisitos

- Una compilación con dos ranuras de aplicación: todos los entornos **excepto** `esp32-NOOTA`,
  `esp32c3-NOOTA` y `esp32s3-NOOTA`.
- El archivo `<env>-update.bin` **del mismo entorno** que tiene la placa (About muestra el nombre de la
  placa).
- Una conexión estable con la estación durante la subida.

## Procedimiento

1. **About → Firmware update**, elegí `<env>-update.bin`.
2. *Upload and install*, confirmá. Una barra muestra el avance de la subida.
3. La estación escribe el firmware en la otra ranura y reinicia.
4. El firmware nuevo corre **a prueba**. Después de **2 minutos** funcionando bien, el supervisor lo
   confirma.
5. Justo después de la confirmación la placa hace un reset completo (ver
   [Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad#reset-completo-después-de-un-reinicio-parcial)).
   Es normal ver dos reinicios y dos tandas de balizas de arranque.

Desde un script (el mismo endpoint que usa la página):

```bash
curl -u admin:tucontraseña -H "Expect:" -F "update=@esp32-sh1106-update.bin" http://192.168.4.1/update
```

El encabezado `-H "Expect:"` evita que la subida se trabe con algunas versiones de `curl`.

## Rollback

```mermaid
sequenceDiagram
    participant B as Navegador
    participant W as Servidor web (/update)
    participant F as Flash (ranuras OTA)
    participant BL as Bootloader
    participant S as Supervisor
    B->>W: POST /update (multipart "update")
    W->>W: pausa el audio RX
    W->>F: Update.begin / write / end
    alt subida cortada o imagen inválida
        W->>W: Update.abort(), RX se reanuda
    else imagen correcta
        W->>BL: reinicia en la ranura nueva (PENDING_VERIFY)
        BL->>S: arranca el firmware nuevo
        alt funciona bien durante 120 s
            S->>F: la marca válida (cancela el rollback)
            S->>S: reset completo (watchdog RTC)
        else cuelgue o reinicio antes de 120 s
            BL->>F: vuelve a la ranura anterior
        end
    end
```

- `verifyRollbackLater()` devuelve `true`, así el core de Arduino no marca la imagen nueva como válida al
  arrancar; lo hace el supervisor a los 120 s (`src/supervisor.cpp`).
- Si la subida se corta a la mitad (navegador cerrado, WiFi caído), la actualización se aborta y RX se
  reanuda de inmediato; se puede empezar otra subida. Se acepta una sola subida a la vez.
- Si RX queda en pausa más de 5 minutos por cualquier motivo, el supervisor reinicia la estación.

## Archivos de release y versiones

| Archivo | Uso |
|---|---|
| `<env>-update.bin` | Actualización web (imagen de aplicación) |
| `<env>-full.bin` | Instalación por USB en `0x0` (bootloader + particiones + datos OTA + aplicación) |
| `SHA256SUMS.txt` | Sumas de verificación |

Se pueden saltear versiones (1.8b → 1.8d está bien). El archivo de configuración es el mismo que el del
firmware original V1.8, así que se puede pasar de uno a otro en ambos sentidos; ver
[Instalación](ES-Instalacion).

## Actualización en línea (deshabilitada)

`/ota_url` (descargar un firmware desde una URL) y `/check_version` (comparar con un `version.json`)
existen en `src/webservice.cpp`. Necesitan `OTA_SERVER_URL` al compilar, que está **vacío** en todos los
entornos, así que la verificación en línea está apagada y la página About no la muestra.

## Limitaciones

- **El endpoint `/update` no verifica el login web.** Ver
  [Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad#limitaciones-conocidas).
- Sin verificación de firma de la imagen de firmware.
- Compilaciones `NOOTA`: actualización solo por USB, sin rollback.
- La página web no comprueba que el archivo corresponda a esta placa: elegí el archivo de tu entorno.

## Páginas relacionadas

[Instalación](ES-Instalacion) · [Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad) ·
[Solución de problemas](ES-Solucion-de-Problemas)
