[English](EN-FAQ) | **Español**

# Preguntas frecuentes

### ¿Necesito un TNC?
No. El ESP32 es el TNC: genera y decodifica el audio por software. Necesitás una interfaz de audio (niveles,
filtrado, PTT) entre el ESP32 y la radio, como las placas ESP32DR.

### ¿Qué radios funcionan?
Cualquier radio FM con salida de audio de parlante/discriminador, entrada de micrófono y PTT. Los módulos
SA818/SA868 y SUNRISE SR_FRS además pueden ser programados por la estación (frecuencia, tonos, squelch,
potencia). Ver [Hardware soportado](ES-Hardware-Soportado).

### ¿Puede ser iGate y digipeater al mismo tiempo?
Sí. Cada rol tiene su propio interruptor. El digipeater también puede encenderse solo mientras el enlace
APRS-IS está caído (*Auto enable*).

### ¿Qué es el passcode de APRS-IS?
La estación lo calcula a partir del indicativo. No hay ningún campo de passcode para completar.

### ¿Qué SSID uso?
iGate -10, digipeater -1 o -2 (costumbre local), tracker -9 (móvil) o -7 (portátil), meteorología -13.
Los formularios web marcan el habitual con una estrella.

### ¿Qué path uso?
Estaciones fijas `WIDE2-1`, móviles `WIDE1-1,WIDE2-1`. Ver
[Fundamentos de APRS](ES-Fundamentos-de-APRS#paths-y-el-paradigma-new-n).

### ¿Hace 9600 bd?
Solo las compilaciones ESP32-S3 ofrecen G3RUH 9600 bd, y la radio tiene que dar audio plano (apto para
9600).

### ¿FX.25 es compatible con las estaciones APRS comunes?
Sí. Una trama FX.25 contiene una trama AX.25 normal; las estaciones sin FX.25 decodifican esa parte. FX.25
RX+TX es el valor por defecto. Poné **Radio → FX.25 = NONE** si preferís AX.25 puro.

### ¿Funciona sin Internet?
Sí, como digipeater, tracker, estación meteorológica o fuente de telemetría por RF. Si no hay NTP ni GPS,
poné la hora a mano en **System → Clock** (los objetos necesitan una hora válida).

### ¿Puedo usarla con APRSdroid o Xastir?
Sí: **KISS sobre TCP** (puerto 8001) por la red, o Bluetooth LE en las compilaciones que lo tienen. KISS TCP
es solo recepción salvo que actives *Allow TX*.

### ¿Soporta MQTT?
El código existe, pero ninguna compilación lo habilita. MQTT no está disponible en el firmware publicado.

### ¿Una actualización borra mi configuración?
No. La configuración está en `/default.cfg`, que las actualizaciones no tocan. Solo la borran un reset a
valores de fábrica o un borrado completo de la flash.

### ¿Por qué la estación se reinicia dos veces después de actualizar?
El primer reinicio arranca el firmware nuevo a prueba; a los 2 minutos el supervisor lo confirma y hace un
reset completo (necesario para la radio SA868). Ver [Actualizaciones OTA](ES-Actualizaciones-OTA).

### ¿Conviene activar el reinicio automático?
No. Dejalo en 0. El supervisor reinicia la estación solo cuando algo falla de verdad, y registra el motivo.

### ¿Puedo volver al firmware original de nakhonthai?
Sí. Instalá su `.bin` desde la página de actualización web o por USB; tu configuración queda, y las opciones
agregadas por este fork se ignoran.

### ¿Es seguro exponer la página web a Internet?
No. Ver [Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad): usá una VPN.

### ¿Dónde reporto un problema?
En los issues de GitHub de [ltiisidii/ESP32APRS_Audio](https://github.com/ltiisidii/ESP32APRS_Audio/issues),
con la versión del firmware, la placa, lo que muestra Diagnostics y, si es posible, un log serie.

## Páginas relacionadas

[Solución de problemas](ES-Solucion-de-Problemas) · [Configuración inicial](ES-Configuracion-Inicial)
