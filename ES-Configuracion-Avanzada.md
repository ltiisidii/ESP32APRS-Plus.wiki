[English](EN-Advanced-Configuration) | **Español**

# Configuración avanzada

Funciones más allá del armado básico de iGate/digipeater. La mayoría están en **Modules** (los cambios
necesitan reiniciar) y **System**.

## KISS sobre TCP

Permite que un programa APRS de la red (APRSdroid, Xastir, PinPoint, Dire Wolf, ...) use la estación como
TNC de red. **Modules → KISS over TCP**. Fuente: `src/kisstcp.cpp`.

| Campo | Clave | Por defecto |
|---|---|---|
| Enable | `kissTcpEn` | Apagado |
| Port | `kissTcpPort` | 8001 |
| Allow TX | `kissTcpTx` | Apagado |

- Cada trama escuchada por RF se envía al cliente como KISS.
- **Un cliente a la vez**; una conexión nueva reemplaza a la anterior.
- Con **Allow TX** apagado, las tramas del cliente se cuentan y se descartan. Encendido, las tramas de
  datos se transmiten por RF y se cuentan como TX de radio. Los comandos de parámetros KISS (TXDELAY, ...)
  se ignoran; valen los ajustes de la estación.
- **Sin contraseña.** Habilitá TX solo en una red de confianza.

**Diagnostics → KISS over TCP** muestra si hay un cliente conectado, las tramas recibidas de él y cuántas
salieron por RF.

## TNC externo por UART

**Modules → External TNC**: puerto (UART0, UART1, UART2, USB) y modo (`KISS`, `TNC2`, `YAESU`). Por defecto
modo TNC2, apagado. Las tramas escuchadas se envían a ese puerto (envueltas en KISS en modo KISS). Corre en
`taskSerial`, que se inicia al arrancar solo si esto está habilitado.

## Bluetooth LE

**WiFi → Bluetooth (BLE)**, solo en compilaciones con `BLUETOOTH` (compilaciones ESP32-S3, `esp32c3-NOOTA`).
Servicio Nordic UART con nombre, PIN (0 = sin autenticación), modo (NONE, TNC2, KISS) y UUIDs
configurables. En el ESP32 clásico (`esp32-NOOTA`) las opciones se muestran pero `bluetooth_init()` no
inicia ningún servicio Bluetooth.

## VPN WireGuard

Página **VPN**: dirección y puerto del servidor (por defecto 51820), dirección local, máscara, gateway,
clave pública del servidor, clave privada del cliente (enmascarada). El túnel se levanta después de que NTP
pone la hora. Fuente: `src/wireguard_vpn.cpp`, `src/main.cpp` `taskNetwork()`.

## Módem celular (PPPoS)

**Modules → Cellular modem (PPPoS)**, compilaciones con `PPPOS`: APN, PIN de la SIM (enmascarado), puerto
(UART0 o UART1; esa UART deja de estar disponible para otros usos), velocidad, pines RX/TX/reset, nivel y
demora del reset, *Modem GNSS*, *NAPT (share to WiFi)*. Si el enlace está caído, se reinicia cada 10
minutos.

> [!NOTE]
> PPPoS no se probó en hardware para esta wiki.

## Interfaz de comandos AT

Unos 300 comandos `AT+...` leen (`AT+CLAVE?`) o cambian (`AT+CLAVE=valor`) casi todas las opciones;
`AT+SAVECONFIG` guarda, `AT+RESET` reinicia. Fuente: `src/handleATCommand.cpp`. Canales, en **Modules → AT
command channels**, todos apagados por defecto:

| Canal | Clave | Notas |
|---|---|---|
| Puerto UART | `cmdOnUart` | Se lee en `taskSerial`, que solo corre si **External TNC** está habilitado |
| Mensaje APRS | `cmdOnMsg` | Mensajes dirigidos al indicativo de mensajes; la respuesta vuelve como mensaje |
| Bluetooth | `cmdOnBluetooth` | Compilaciones con BLE |
| MQTT | `cmdOnMqtt` | MQTT no se compila en ninguna compilación |

> [!CAUTION]
> Los comandos AT por mensajes APRS **no tienen autenticación** propia: cualquiera que pueda enviar un
> mensaje a la estación podría cambiar su configuración. Dejá `cmdOnMsg` apagado salvo que entiendas el
> riesgo. Ver [Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad).

## Ahorro de energía

**System → Power save**: habilitación, GPIO PWR y su nivel, intervalo de sueño, demora de espera, modo y
eventos de activación:

| Modo | Descripción en la página |
|---|---|
| A | Reduce la velocidad (PWR apagado) |
| B | Light sleep (WiFi/PWR apagados) |
| C | Deep sleep (todo apagado), se despierta con los eventos elegidos |

> [!WARNING]
> No verificado en hardware para esta wiki. No uses modos de sueño en un iGate o digipeater desatendido:
> una estación dormida no recibe.

## Pantalla

**System → Display** (compilaciones con pantalla): habilitación, invertir, mostrar paquetes TX/RX, rumbo
arriba, brillo, tiempo de los avisos, apagado de pantalla, **carrusel** (segundos por pantalla, 0 = solo
botón; por defecto 8 s), avisos de RF/Internet, distancia máxima, tipos de paquete de los avisos. Las 8
pantallas OLED (último paquete, estadísticas, radio, WiFi, sistema, conteo de paquetes, sensores, GPS) se
muestran en ese orden, salteando las que no aplican.

**Botón BOOT** (compilaciones con OLED): una pulsación corta muestra la pantalla siguiente y pausa el
carrusel durante un minuto. Una pulsación larga (> 2 s) actúa sobre la pantalla actual:

| Pantalla | Pulsación larga |
|---|---|
| Estadísticas | Envía la posición del tracker en ese momento (solo con el tracker encendido) |
| WiFi | WiFi apagado durante 10 minutos, o lo vuelve a encender |
| Sistema | Reinicia |
| GPS | Cambia el modo de visualización del GPS |

## Otras opciones

| Opción | Dónde | Notas |
|---|---|---|
| Host name | System → General | Nombre en la red |
| Automatic reboot | System → General | Minutos; 0 = nunca (recomendado) |
| User defined paths | System → User defined paths | 4 paths, elegibles como PATH (UserDefine 1–4) |
| UART0/1/2 | Modules | Pines y velocidad; la UART2 no tiene RTS |
| I2C 0 / I2C 1 | Modules | SDA, SCL, frecuencia (I2C 0 es el bus de la pantalla) |
| 1-Wire bus | Modules | Para DS18B20 |
| Counters 0/1 | Modules | Entradas de pulsos |
| Modbus | Modules | Puerto, dirección, GPIO DE |

## Páginas relacionadas

[Referencia de configuración](ES-Referencia-de-Configuracion) · [Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad) ·
[Interfaz web](ES-Interfaz-Web)
