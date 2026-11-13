[English](EN-Documentation-Status) | **Español**

# Estado de la documentación

Cómo se escribió esta wiki, qué cubre y qué falta verificar. Actualizado: 2026-11-13, firmware `master`
posterior a la versión 1.8d (pull requests hasta el #64).

## Método

- Cada página se escribió a partir del código fuente de `ltiisidii/ESP32APRS_Audio` (`src/`, `include/`,
  `lib/`, `web/`, `platformio.ini`, workflow de CI) y de los documentos del repositorio (README,
  `docs/test-plan.md`, `test/host/README.md`, esquemáticos en `doc/`).
- Las afirmaciones sobre el comportamiento citan el archivo y la función de donde salen.
- Las tablas de configuración se generaron a partir de `configToJson()` y `defaultConfig()`.
- Para esta wiki no se grabó ni se midió nada. Lo dicho sobre hardware sale de los esquemáticos, del README,
  o está marcado como no verificado.

## Validación en hardware

| Elemento | Evidencia | Estado |
|---|---|---|
| ESP32 DevKit v1, `esp32-sh1106`, radio externa, iGate | Uso prolongado informado por el mantenedor | Usado en el campo |
| Placa ESP32DR SA868, `esp32-sh1106` | Capturas del README y correcciones específicas del SA868 (sordera tras reinicio, GPIO32/BOOT, calibración del nivel RX) | Usada por el mantenedor |
| Desempeño de decodificación | WA8LMF TNC Test CD e interoperabilidad con Dire Wolf, **demodulador en PC** (`test/host/README.md`) | Con tests de host, no en el ADC del ESP32 |
| Los 13 entornos | CI compila en cada push | Solo compilación |
| Placas ESP32-C3, ESP32-S3, T-TWR Plus, ESP32-C6 | Sin registro de pruebas en el repositorio | **No verificado** |
| G3RUH 9600 bd en el aire | Solo lazo cerrado en el host | **No verificado** |
| Sensores (BME280, BMP280, SI7021, CCS811, SHT, DS18B20, Modbus, PZEM, contadores) | Código presente (firmware original) | **No verificado** |
| PPPoS, WireGuard, Bluetooth LE, modos de ahorro de energía | Código presente | **No verificado** |
| Conexiones de cables de radios (DR-135, IC-2200, FT-2800, portátil) | README original | **No revisado de nuevo** |
| Conexiones UART/PD/SQL del módulo en la ESP32DR SA868 | Valores por defecto del firmware + README; no seguidas en el esquemático | **Verificado en parte** |

## Hallazgos en el código

Comportamientos encontrados durante la auditoría que conviene que los usuarios conozcan. Ninguno se
modificó para esta wiki (no se hicieron cambios en el firmware).

| # | Hallazgo | Dónde | Documentado en |
|---|---|---|---|
| 1 | El endpoint de subida de firmware `/update` no verifica el login web (también en el V1.8 original) | `src/webservice.cpp` | [Seguridad](ES-Seguridad-y-Confiabilidad#limitaciones-conocidas), [OTA](ES-Actualizaciones-OTA) |
| 2 | iGate: los paquetes con un alias de satélite en el path (RS0ISS, YBOX, YBSAT, PSAT, W3ADO, BJ1SI) nunca se pasan: el control busca un `*` dentro del campo del indicativo, que las tramas decodificadas de RF nunca tienen | `src/igate.cpp` `igateProcess()` | [iGate](ES-APRS-iGate#limitaciones) |
| 3 | Los comandos AT por UART se leen en `taskSerial`, que solo se inicia si External TNC está habilitado | `src/main.cpp` `setup()`, `taskSerial()` | [Avanzada](ES-Configuracion-Avanzada#interfaz-de-comandos-at) |
| 4 | `esp32-NOOTA` define `BLUETOOTH`, pero `bluetooth_init()` no hace nada en el ESP32 clásico | `src/main.cpp` | [Avanzada](ES-Configuracion-Avanzada#bluetooth-le) |
| 5 | Mantener BOOT al arrancar carga los valores por defecto solo en memoria; no se guardan hasta que se guarda alguna opción | `src/main.cpp` `setup()` | [Instalación](ES-Instalacion#restablecer-valores-de-fábrica) |
| 6 | Los puertos de sensor `UART0_CSV`, `UART1_CSV`, `I2C_0`, `I2C_1` no tienen lectura | `src/sensor.cpp` `getSensor()` | [Meteorología y sensores](ES-Meteorologia-y-Sensores) |
| 7 | `adc_gpio` / `dac_gpio` existen en la configuración pero los pines de audio son fijos por chip | `lib/LibAPRS_ESP32/AFSK.cpp` | [Cableado](ES-Cableado-de-Hardware) |
| 8 | ESP32-C6: el pin de TX sigma-delta cae en la rama por defecto (GPIO26) | `AFSK.cpp` `sigmadelta_init()` | [Cableado](ES-Cableado-de-Hardware) |
| 9 | Digipeater "Repeat delay 0 = auto" (texto de ayuda de la web): la rama automática usa 0 ms | `src/main.cpp` `taskAPRS()` | [Digipeater](ES-APRS-Digipeater) |
| 10 | El digipeater no limita N en `WIDEn-N` | `src/digirepeater.cpp` | [Digipeater](ES-APRS-Digipeater) |
| 11 | MQTT no se compila en ninguna compilación, pero se muestra el interruptor "AT command over MQTT" | `platformio.ini`, `web/hw.js` | [Avanzada](ES-Configuracion-Avanzada) |
| 12 | La clave AES de mensajes por defecto es la misma en todos los firmwares | `defaultConfig()` | [Seguridad](ES-Seguridad-y-Confiabilidad) |
| 13 | Los comandos AT por mensajes APRS no tienen autenticación propia | `src/message.cpp` | [Seguridad](ES-Seguridad-y-Confiabilidad) |
| 14 | Grafías históricas de claves `inet2rfFiltger`, `vpnNetmark` | `src/config.cpp` | [Referencia de configuración](ES-Referencia-de-Configuracion) |
| 15 | El SSID por defecto del iGate es 1, mientras la página recomienda -10 | `defaultConfig()`, `web/forms.js` | [iGate](ES-APRS-iGate) |

## Cobertura

| Tema pedido | Página | Estado |
|---|---|---|
| Inicio y navegación | [Inicio](ES-Inicio), `_Sidebar.md`, `_Footer.md`, [Home](Home) | Completo |
| Descripción general | [Descripción general](ES-Descripcion-General) | Completo |
| Funciones y capacidades | [Funciones](ES-Funciones) | Completo (inventario verificado) |
| Hardware soportado | [Hardware soportado](ES-Hardware-Soportado) | Completo (matriz de compatibilidad) |
| Cableado y pines | [Cableado del hardware](ES-Cableado-de-Hardware) | Completo, con huecos marcados |
| Instalación y grabación | [Instalación](ES-Instalacion) | Completo |
| Compilar desde el código | [Compilar desde el código](ES-Compilar-desde-el-Codigo) | Completo |
| Configuración inicial | [Configuración inicial](ES-Configuracion-Inicial) | Completo |
| Interfaz web | [Interfaz web](ES-Interfaz-Web) | Completo |
| Fundamentos de APRS | [Fundamentos de APRS](ES-Fundamentos-de-APRS) | Completo |
| iGate APRS | [iGate APRS](ES-APRS-iGate) | Completo |
| Digipeater APRS | [Digipeater APRS](ES-APRS-Digipeater) | Completo |
| Tracker y GPS | [Tracker y GPS](ES-Tracker-y-GPS) | Completo |
| Meteorología y sensores | [Meteorología y sensores](ES-Meteorologia-y-Sensores) | Completo; drivers no verificados en hardware |
| Telemetría | [Telemetría](ES-Telemetria) | Completo |
| Conectividad APRS-IS | [Conectividad APRS-IS](ES-Conectividad-APRS-IS) | Completo |
| Configuración avanzada | [Configuración avanzada](ES-Configuracion-Avanzada) | Completo; PPPoS/VPN/BLE/ahorro de energía no verificados en hardware |
| Seguridad y confiabilidad | [Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad) | Completo |
| Actualizaciones OTA | [Actualizaciones OTA](ES-Actualizaciones-OTA) | Completo |
| Arquitectura | [Arquitectura](ES-Arquitectura) | Completo |
| Solución de problemas | [Solución de problemas](ES-Solucion-de-Problemas) | Completo |
| Preguntas frecuentes | [Preguntas frecuentes](ES-Preguntas-Frecuentes) | Completo |
| Desarrollo y contribuciones | [Desarrollo](ES-Desarrollo) | Completo |
| Cambios y atribución | [Cambios y atribución](ES-Cambios-y-Atribucion) | Completo (comparación con el original) |
| *Adicional:* Radio y módem | [Radio y módem](ES-Radio-y-Modem) | Módem, niveles, configuración del módulo |
| *Adicional:* Objetos APRS | [Objetos APRS](ES-Objetos-APRS) | Función agregada por el fork |
| *Adicional:* Referencia de configuración | [Referencia de configuración](ES-Referencia-de-Configuracion) | Generada desde el código |
| *Adicional:* Estado de la documentación | esta página | |

Cada página en inglés tiene su par en español con la misma estructura.

### Diagramas

| Diagrama | Página |
|---|---|
| Arquitectura del firmware | [Arquitectura](ES-Arquitectura) |
| Cadena de recepción AFSK | [Radio y módem](ES-Radio-y-Modem) |
| Cadena de transmisión AFSK | [Radio y módem](ES-Radio-y-Modem) |
| Procesamiento de paquetes AX.25 | [Fundamentos de APRS](ES-Fundamentos-de-APRS), flujo de paquetes en [Arquitectura](ES-Arquitectura) |
| iGate RF → APRS-IS | [iGate APRS](ES-APRS-iGate) |
| Ruteo y filtrado de duplicados del digipeater | [Digipeater APRS](ES-APRS-Digipeater) |
| Control de PTT y protección de transmisión | [Cableado del hardware](ES-Cableado-de-Hardware) |
| Supervisión de tareas y recuperación por watchdog | [Seguridad y confiabilidad](ES-Seguridad-y-Confiabilidad) |
| Rollback de OTA | [Actualizaciones OTA](ES-Actualizaciones-OTA) |
| GPS, sensores y telemetría | [Arquitectura](ES-Arquitectura), [Meteorología y sensores](ES-Meteorologia-y-Sensores), [Telemetría](ES-Telemetria) |
| Conectividad de red | [Conectividad APRS-IS](ES-Conectividad-APRS-IS) |
| Almacenamiento de la configuración | [Referencia de configuración](ES-Referencia-de-Configuracion) |

## No soportado (explícitamente)

Radios LoRa (solo constantes, sin driver), MQTT (no compilado), OTA en línea (sin servidor configurado),
más de un canal de RF, paquetes con un byte NUL, HTTPS.

## Información faltante

- Desviación de TX y niveles de audio medidos para cada placa.
- Asignación de pines verificada en placas reales ESP32-C3, ESP32-S3 y ESP32-C6.
- Un esquemático del cableado de la LilyGO T-TWR Plus que usa el firmware (solo se conocen los pines
  fijados en el código).
- Cifras de consumo.
- Resultados de funcionamiento prolongado en placas distintas del ESP32 clásico.

## Páginas relacionadas

[Funciones](ES-Funciones) · [Cambios y atribución](ES-Cambios-y-Atribucion) · [Desarrollo](ES-Desarrollo)
