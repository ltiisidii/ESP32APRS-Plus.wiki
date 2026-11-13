[English](EN-Troubleshooting) | **Español**

# Solución de problemas

Empezá por **Diagnostics** y el **Dashboard**: muestran la causa del arranque, los reinicios del
supervisor, el log del módulo de radio, el escaneo I2C, las caídas de APRS-IS y el nivel de audio de cada
paquete. Un monitor serie a **115200 baudios** muestra los mensajes de arranque.

## No decodifica paquetes

| Revisar | Cómo |
|---|---|
| Llega audio al ESP32 | El medidor de **TNC2 terminal** se mueve cuando hay actividad en el canal |
| El nivel es correcto | Paquetes a **−10 a −20 dBV**. Más bajo: subí el nivel de RX. Por encima de −10 dBV: satura, bajalo |
| Pin SQL | Si el squelch no está cableado, **Modules → SQL GPIO = −1**. Un pin SQL configurado pero flotante puede bloquear la recepción |
| Squelch del módulo | SA868: squelch 1 es un buen comienzo; muy alto oculta los paquetes débiles |
| Módem | **Radio → Modem** = AFSK 1200 para APRS en VHF |
| De-énfasis | Apagado para audio normal de parlante; encendido solo para audio plano (discriminador) |
| Frecuencia | 144,390 / 144,800 MHz o la frecuencia APRS de tu región; la misma que la red local |
| Configuración del módulo | **Diagnostics → Radio module**: "every setting accepted", y el módulo responde a `AT+VERSION` |

La ESP32DR SA868 tenía un problema de "sorda después de reiniciar" que este fork corrigió con un reset
completo al arrancar. Si igual ocurre, apagá y encendé la placa y reportalo.

## Escucha paquetes pero no aparecen en aprs.fi

| Revisar | Cómo |
|---|---|
| iGate habilitado, indicativo distinto de `NOCALL` | Página iGate |
| APRS-IS conectado | **Diagnostics → APRS-IS**: "connected", logins, caídas y motivo |
| Internet | Cliente WiFi conectado (Dashboard → Network) |
| RF → Internet encendido y sus tipos | iGate → Gateway |
| Duplicados | Un paquete ya pasado en los últimos 30 s no se vuelve a pasar |
| Marcas en el path | Los paquetes con `RFONLY`, `NOGATE`, `TCPIP`, `qA*` o un alias de satélite no se pasan, por diseño |

## La estación no transmite

| Revisar | Cómo |
|---|---|
| Pin y nivel de PTT | **Modules → Radio wiring**: el GPIO de PTT y su nivel *active* coinciden con tu interfaz (placas ESP32DR: activo ALTO) |
| Indicativo configurado | Las balizas necesitan un indicativo real |
| Baliza habilitada y "Send to RF" | Páginas de cada rol |
| Nivel de TX | Preset MIC / ganancia de micrófono de la radio; comprobá tu propio eco en **Diagnostics → Own RF echo** |
| Canal ocupado | El firmware espera canal libre (hasta 8 intentos, después transmite igual) |
| PTT trabado | El tiempo máximo de PTT lo libera; el log muestra `PTT time-out` |

En el ESP32 clásico, un PTT configurado por encima de GPIO34 se mueve a GPIO32; en el ESP32-S3, un PTT en
GPIO25–37 se mueve a GPIO5.

## Página web

| Síntoma | Causa / solución |
|---|---|
| No encuentro la estación | Conectate a su punto de acceso `ESP32APRS_Audio` y abrí `http://192.168.4.1` |
| Aviso de "sesión vencida" | El navegador olvidó el login guardado: recargá la página e ingresá |
| "busy" / reintentando | Memoria libre por debajo del límite de la API (70 KB): la página reintenta; si persiste, revisá Diagnostics → RAM free y largest block |
| Los marcadores viejos no hacen nada | La interfaz web se reescribió; empezá desde `/` |
| Los cambios de Modules o WiFi no se aplican | Necesitan reiniciar (la página lo ofrece) |
| Olvidé la contraseña | Valores de fábrica: mantené BOOT al final de la cuenta regresiva de arranque y después guardá cualquier opción; o borrá la flash por USB |

## Reinicios

| Diagnostics muestra | Significado |
|---|---|
| Supervisor restart "taskX stalled Ns" | Una tarea dejó de funcionar; el supervisor reinició la estación |
| "loop stalled ... at <etapa>" | El loop principal se trabó en esa etapa |
| "RX ADC sampling stopped" | El muestreo de audio se detuvo durante 30 s |
| "RX ADC paused too long" | Una subida OTA o un guardado dejó RX en pausa más de 5 minutos |
| "heap in pieces (largest block N)" | Fragmentación de memoria durante 3 minutos |
| Dos reinicios después de actualizar | Normal: confirmación del firmware nuevo + reset completo |

Si hay reinicios del supervisor repetidos, reportalos con el texto del motivo y el log serie.

## Pantalla

| Síntoma | Solución |
|---|---|
| Pantalla negra | **Diagnostics → I2C 0**: la pantalla debería aparecer en `0x3C`. Nada encontrado = cableado o alimentación. "no display driver" = grabá una compilación con pantalla (`*-sh1106`, `*-ssd1306`) |
| Tipo de pantalla equivocado | SH1106 (1,3") y SSD1306 (0,96") necesitan compilaciones distintas |
| Las pantallas no cambian | **System → Display → Carousel**: 0 = solo con el botón |

## Actualizaciones

| Síntoma | Solución |
|---|---|
| La subida falla de inmediato | Hay otra subida en curso, o la imagen no es válida; RX se reanuda, probá de nuevo |
| La subida se traba con `curl` | Agregá `-H "Expect:"` |
| El firmware volvió a la versión anterior | El nuevo no funcionó bien 120 s: se colgó o se reinició; revisá Diagnostics |
| Compilación `NOOTA` | Sin actualización web: usá USB |

## GPS

| Síntoma | Solución |
|---|---|
| Sin datos en la página GPS | Habilitá la UART en Modules (pines, velocidad), después GNSS con ese puerto; reiniciá |
| Placa ESP32 con módulo de RF | Usá la UART2 para el GPS; la UART1 es del módulo |

## Páginas relacionadas

[Preguntas frecuentes](ES-Preguntas-Frecuentes) · [Radio y módem](ES-Radio-y-Modem) · [Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad)
